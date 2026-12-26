# Strong Password Generator

A single-file, offline password generator. No server, no tracking, no dependencies.

Open `passwords.html` in any modern browser — everything runs locally on your device.

## What it generates

### 1. Random Passwords (x3)
- Default: 20 characters
- Configurable length: 12–64
- Character sets (toggle on/off):
    - `A-Z`
    - `a-z`
    - `0-9`
    - Symbols: `!@#$%^&*()-_=+[]{};:,.<>?`
    - Avoid ambiguous: `0/O`, `1/l/I`
- Shows estimated entropy in bits

### 2. Memorable Passphrases (x3)
- `correct-horse-battery-staple` style
- Default: 4 words, `-` separator, Capitalized, + 2-digit number
    - Example: `Correct-Horse-Battery-Staple-42`
- Configurable:
    - Words: 3–7
    - Separator: `-`, space, `_`, `.`
    - Add number on/off
    - Capitalize words on/off
- Wordlist: ~300 common, easy-to-type words embedded in the file
- Shows estimated entropy

## Security

- Uses `crypto.getRandomValues()` — **not** `Math.random()`
- Passphrase selection uses rejection sampling to avoid modulo bias
- Nothing is sent over the network, stored, or logged
- Passwords exist only in the page until you refresh / regenerate

## Entropy guide

| Type | Approx. entropy | Rating |
| --- | --- | --- |
| 4-word passphrase | ~33 bits (+7 with number) | Strong |
| 5-word passphrase | ~41 bits (+7 with number) | Very Strong |
| 20-char random (all sets) | ~125 bits | Excellent |

> For important accounts (email, bank, password manager), use 5–6 word passphrases or 20+ char random passwords, and enable 2FA.

## Usage

1. Double-click `passwords.html` or drag it into your browser
2. Adjust length / options if you want
3. Click **Generate All ↻**
4. Click **Copy** next to the one you want to use
5. Paste it into your password manager — don't reuse it elsewhere

## Files

- `passwords.html` — the generator (only file you need)
- `README.md` — this file

## Tips

- Use a different password for every site
- Use a password manager (Bitwarden, 1Password, KeePassXC, etc.)
- Length beats complexity — a long passphrase you can remember is better than a short complex one you can't

