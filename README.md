# text-to-morse.py

#!/usr/bin/env python3
"""
text_morse_hash.py

Tool for Kali Linux:
Convert Plain Text → Morse Code and SHA-256 Hash
"""

import hashlib

# Morse code dictionary
TEXT_TO_MORSE = {
    'A': '.-', 'B': '-...', 'C': '-.-.', 'D': '-..',
    'E': '.', 'F': '..-.', 'G': '--.', 'H': '....',
    'I': '..', 'J': '.---', 'K': '-.-', 'L': '.-..',
    'M': '--', 'N': '-.', 'O': '---', 'P': '.--.',
    'Q': '--.-', 'R': '.-.', 'S': '...', 'T': '-',
    'U': '..-', 'V': '...-', 'W': '.--', 'X': '-..-',
    'Y': '-.--', 'Z': '--..',
    '0': '-----', '1': '.----', '2': '..---', '3': '...--',
    '4': '....-', '5': '.....', '6': '-....', '7': '--...',
    '8': '---..', '9': '----.',
    ' ': '/'  # separator for words
}

def text_to_morse(text: str) -> str:
    """Convert text to Morse code."""
    text = text.upper()
    morse_list = []
    for ch in text:
        morse_list.append(TEXT_TO_MORSE.get(ch, '?'))
    return ' '.join(morse_list)

def text_to_hash(text: str) -> str:
    """Convert text to SHA-256 hash."""
    return hashlib.sha256(text.encode('utf-8')).hexdigest()

def main():
    print("====================================")
    print("🔐  Plain Text → Morse & SHA-256 Tool")
    print("====================================")
    text = input("Enter your text: ").strip()

    morse = text_to_morse(text)
    hash_code = text_to_hash(text)

    print("\n--- Morse Code ---")
    print(morse)

    print("\n--- SHA-256 Hash ---")
    print(hash_code)

    print("\n✅ Conversion complete!")

if __name__ == "__main__":
    main()
