# Mnemonic Strength Analyzer

A CLI tool that analyzes BIP-39 mnemonic phrases for entropy, wordlist validity, and estimated strength, and prints key-derivation (KDF) recommendations.

## Purpose

This tool calculates the entropy of BIP-39 mnemonic phrases and rates their cryptographic strength. It helps developers and security engineers check that a seed phrase has a valid BIP-39 length and English wordlist membership, and it reports the entropy implied by that word count.

## Features

- **Entropy calculation** — BIP-39 entropy from word count (128–256 bits for 12–24 words)
- **Strength classification** — weak / moderate / strong with descriptions
- **Cracking time estimates** — GPU-cluster attack scenario at 100,000 guesses/second
- **KDF recommendations** — scrypt, argon2, and pbkdf2 parameters
- **BIP-39 validation** — Checks each word against the English BIP-39 wordlist
- **Language detection** — Reports a language guess from the first word
- **CLI interface** — Human-readable, verbose, or JSON output

## What is BIP-39?

When you create a crypto wallet, it typically generates a **mnemonic phrase** — a list of words that encodes entropy used to derive keys:

```
Random bytes (128-256 bits) → BIP-39 wordlist → Your seed phrase
```

**Example:**
```
abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about
```

A 12-word phrase of this form represents 128 bits of entropy plus a 4-bit checksum.

## Installation

```bash
git clone https://github.com/benjaminrhodes/mnemonic-analyzer.git
cd mnemonic-analyzer
pip install -e .
```

## Usage

Run these commands from the repository root.

### Analyze a mnemonic phrase

```bash
python -m src.cli analyze "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about"
```

Output:
```
🔐 Mnemonic Strength Analysis
=============================================
  Word Count:     12
  Language:       EN
  Wordlist Valid: ✅ Yes

  Entropy:
    Bits:         128
    Checksum:      4 bits
    Total:         132 bits

  Strength:       MODERATE
    Acceptable for most use cases. Consider 24 words for higher security.

  Cracking Time (estimated):
    1.08e+26 years

  KDF Recommendations:
    SCRYPT:
      Memory-hard function, recommended for key derivation
    ARGON2:
      Winner of Password Hashing Competition
    PBKDF2:
      Widely supported, NIST approved
```

### Verbose mode (detailed breakdown)

```bash
python -m src.cli analyze "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about" --verbose
```

### JSON output (for scripting)

```bash
python -m src.cli analyze "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about" --json
```

```json
{
  "word_count": 12,
  "entropy_bits": 128,
  "checksum_bits": 4,
  "total_bits": 132,
  "language": "en",
  "wordlist_valid": true,
  "strength": "moderate",
  "strength_description": "Acceptable for most use cases. Consider 24 words for higher security.",
  "cracking_time_years": 1.0790283070806014e+26,
  "kdf_recommendations": {
    "scrypt": { "n": 262144, "r": 8, "p": 1 },
    "argon2": { "type": "id", "m": 65536, "t": 3, "p": 4 },
    "pbkdf2": { "iterations": 600000, "hash": "sha256" }
  }
}
```

### Supported wordlists

```bash
python -m src.cli wordlist
```

## Understanding the Output

### Entropy Bits

| Words | Entropy | Checksum | Total |
|-------|---------|----------|-------|
| 12    | 128     | 4        | 132   |
| 15    | 160     | 5        | 165   |
| 18    | 192     | 6        | 198   |
| 21    | 224     | 7        | 231   |
| 24    | 256     | 8        | 264   |

Checksum length is derived from word count. This tool does not verify the BIP-39 checksum bits encoded in the last word.

### Strength Classification

- **weak** (<128 bits): Vulnerable to brute-force. Not recommended.
- **moderate** (128–255 bits): Acceptable for most use cases. 24 words recommended for higher security.
- **strong** (≥256 bits): Industry standard. Resistant to current brute-force capabilities.

### Cracking Time

Estimates assume a dedicated GPU cluster performing 100,000 guesses/second against a properly configured KDF (scrypt/argon2). This is a simplified model of brute-force search over the entropy space.

## Development

```bash
# Clone and install with dev dependencies
git clone https://github.com/benjaminrhodes/mnemonic-analyzer.git
cd mnemonic-analyzer
pip install -e ".[dev]"

# Run tests
pytest tests/ -v

# Lint
ruff check src/ tests/
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution workflow.

## Security

- **Uses synthetic seeds only** for testing
- **Does not store or transmit** any sensitive data
- **Local computation only** — no network requests
- **For educational purposes** — do not paste real wallet mnemonics into this tool

## Disclaimer

This code is for learning about mnemonic entropy and BIP-39 structure. Do not use it to generate real wallets or handle actual cryptocurrency without understanding the full security implications.

## License

MIT

---

Built by [Benjamin Rhodes](https://github.com/benjaminrhodes) | [Follow @basicbeny](https://twitter.com/basicbeny)
