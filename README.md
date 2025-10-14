
import random

# Function to split text into chunks
def split_len(seq, length):
    return [seq[i:i + length] for i in range(0, len(seq), length)]

# Function to generate a random key
def generate_key(length):
    nums = list(range(1, length + 1))
    random.shuffle(nums)
    return ''.join(str(n) for n in nums)

# Encoding function
def encode(key, plaintext):
    # Padding if plaintext is shorter than key
    
    if len(plaintext) % len(key) != 0:
        extra = len(key) - (len(plaintext) % len(key))
        plaintext += ' ' * extra  

    order = {int(val): num for num, val in enumerate(key)}
    ciphertext = ''

    for part in split_len(plaintext, len(key)):
        for index in sorted(order.keys()):
            try:
                ciphertext += part[order[index]]
            except IndexError:
                pass
    return ciphertext

# Decoding function
def decode(key, ciphertext):
    order = {int(val): num for num, val in enumerate(key)}
    text_parts = split_len(ciphertext, len(key))
    plaintext = ''

    for part in text_parts:
        temp = [''] * len(key)
        for index in sorted(order.keys()):
            try:
                temp[order[index]] = part[sorted(order.keys()).index(index)]
            except IndexError:
                pass
        plaintext += ''.join(temp)
    return plaintext.strip() 

# --- MENU SYSTEM ---
while True:
    print("\n--- Transposition Cipher ---")
    print("1. Encode a message")
    print("2. Decode a message")
    print("3. Exit")

    choice = input("Enter your choice: ")

    if choice == '1':
        plaintext = input("Enter text to encrypt: ")
        key = input("Enter key (or press Enter to auto-generate): ")
        if key == '':
            key = generate_key(len(plaintext))
            print("Generated key:", key)
        print("Ciphertext:", encode(key, plaintext))

    elif choice == '2':
        ciphertext = input("Enter text to decrypt: ")
        key = input("Enter key used for encryption: ")
        print("Plaintext:", decode(key, ciphertext))

    elif choice == '3':
        print("Goodbye!")
        break
    else:
        print("Invalid choice, try again.")
