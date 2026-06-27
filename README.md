# RANDOM-EMAIL-GENERATOR
# this is the random email generator and you can change the names of your email by just editing the code
import random
import string
from typing import List

class GmailGenerator:
    def __init__(self):
        self.first_names = ['john', 'jane', 'mike', 'sarah', 'david', 'emma']
        self.last_names = ['smith', 'johnson', 'williams', 'brown', 'jones', 'garcia']
    
    def random_username(self, length=10):
        """Generate random username"""
        return ''.join(random.choices(string.ascii_lowercase + string.digits, k=length))
    
    def name_based(self, first_name=None, last_name=None, separator='.', add_number=True):
        """Generate name-based Gmail"""
        if not first_name:
            first_name = random.choice(self.first_names)
        if not last_name:
            last_name = random.choice(self.last_names)
        
        username = f"{first_name}{separator}{last_name}"
        
        if add_number:
            username += str(random.randint(1, 999))
        
        return f"{username}@gmail.com"
    
    def with_year(self, name=None, year=None):
        """Generate Gmail with year"""
        if not name:
            name = random.choice(self.first_names)
        if not year:
            year = random.randint(1980, 2005)
        
        return f"{name}{year}@gmail.com"
    
    def bulk_generate(self, count=10, method='random'):
        """Generate multiple Gmail addresses"""
        emails = []
        for _ in range(count):
            if method == 'random':
                emails.append(self.random_username() + '@gmail.com')
            elif method == 'name':
                emails.append(self.name_based())
            elif method == 'year':
                emails.append(self.with_year())
        return emails
    
    def dot_variations(self, username):
        """Generate dot variations"""
        variations = set()
        
        def add_dots(s, index=0, current=''):
            if index == len(s):
                if current and current != username:
                    variations.add(f"{current}@gmail.com")
                return
            
            # Without dot
            add_dots(s, index + 1, current + s[index])
            
            # With dot (not at the beginning)
            if current:
                add_dots(s, index + 1, current + '.' + s[index])
        
        variations.add(f"{username}@gmail.com")
        add_dots(username)
        return list(variations)[:20]  # Limit to 20 variations
    
    def plus_variations(self, username, tags=None):
        """Generate plus (+) variations"""
        if tags is None:
            tags = ['news', 'shop', 'social', 'work', 'personal', 'test']
        
        return [f"{username}+{tag}@gmail.com" for tag in tags]

# Usage Examples
generator = GmailGenerator()

print("=== Random Emails ===")
for _ in range(5):
    print(generator.random_username() + '@gmail.com')

print("\n=== Name-based Emails ===")
for _ in range(5):
    print(generator.name_based())

print("\n=== Year-based Emails ===")
print(generator.with_year("john", 1995))
print(generator.with_year("sarah", 2000))

print("\n=== Bulk Generation ===")
bulk_emails = generator.bulk_generate(5, method='name')
for email in bulk_emails:
    print(email)

print("\n=== Dot Variations ===")
dot_vars = generator.dot_variations("johndoe")
for email in dot_vars[:5]:
    print(email)

print("\n=== Plus Variations ===")
plus_vars = generator.plus_variations("johndoe")
for email in plus_vars:
    print(email)
