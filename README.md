# Cryptography Toolkit

A Java console program that encrypts and decrypts messages with five ciphers and demonstrates a Diffie-Hellman key exchange. Course project for CS285 Discrete Mathematics at Prince Sultan University (Spring 2026).

## Methods

| # | Method | Type |
|---|---|---|
| 1 | Caesar cipher | Classical substitution (shift of 3) |
| 2 | Shift cipher | Substitution with any key |
| 3 | Affine cipher | E(x) = (a·x + b) mod 26, where `a` must be coprime with 26 |
| 4 | AES block cipher | Modern symmetric encryption (Java `javax.crypto`) |
| 5 | Diffie-Hellman | Key exchange: two parties agree on a shared secret |
| 6 | RSA | Public-key encryption with a generated key pair (Java `KeyPairGenerator`) |

The classical ciphers and Diffie-Hellman use number theory from the course: modular arithmetic, modular inverses, gcd and coprime numbers, and modular exponentiation.

## Run it

Needs Java 17+ and Maven:

```bash
mvn compile exec:java -Dexec.mainClass=com.mycompany.mainmenu.MainMenu
```

Or open the folder in NetBeans or IntelliJ and run `MainMenu`.

```
===== Cryptography Project Menu =====
1. Caesar Cipher
2. Shift Cipher
3. Affine Cipher
4. Block Cipher (AES)
5. Diffie-Hellman Key Exchange
6. RSA Encryption/Decryption
7. Exit
```

Example: Caesar cipher, encrypt `HELLO` → `KHOOR`
