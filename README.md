# codesoft_taskno3
# password_generator.py
import random
import string

def generate_password(length):
    if length < 4:
        return "Password length too short!"

    chars = string.ascii_letters + string.digits + string.punctuation
    password = ''.join(random.choice(chars) for _ in range(length))
    return password

print("==== PASSWORD GENERATOR ====")
length = int(input("Enter desired password length: "))
print("Generated Password:", generate_password(length))
