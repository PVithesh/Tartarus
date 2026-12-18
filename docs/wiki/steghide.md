---
title: Steghide
slug: steghide
tags: [steganography, steghide, jpeg, bmp, ctf]
---

# Steghide

## What is Steghide?

Steghide is an open-source command-line steganography tool used to hide secret files inside image and audio files without changing how they look or sound. It supports **JPEG**, **BMP**, **WAV**, and **AU** cover files. Noticeably, it does **not** support PNG images. Because Steghide can lock hidden data behind a passphrase, it shows up often in beginner and intermediate CTF challenges.

## How does it work?

Unlike simple LSB tools that overwrite pixels in order from top to bottom, Steghide spreads hidden data across the cover file in a pseudo-random order generated from the passphrase. Instead of blindly flipping bits, it uses a **graph-theoretic matching algorithm** to swap pairs of similar pixel or frequency values. That preserves first-order statistical properties such as the overall color histogram, making changes hard to notice by eye or with basic histogram checks.

Before embedding, Steghide compresses the payload and encrypts it (defaulting to Rijndael-128 / AES in CBC mode) using the passphrase:

```text
Secret File ---> Compress ---> Encrypt (Passphrase)
                                      |
                                      v
Cover File (JPEG/BMP) ---> Pseudo-random Graph Matching ---> Stego File
```

Basic usage from the command line:

```bash
# Hide secret.txt inside cover.jpg and save to a separate stego.jpg file
# (Omitting -sf modifies cover.jpg in place)
steghide embed -cf cover.jpg -ef secret.txt -sf stego.jpg -p mypassphrase

# Extract hidden data from stego.jpg (use -p "" to test an empty passphrase)
steghide extract -sf stego.jpg -p mypassphrase
```

## How to detect it?

Because Steghide encrypts the payload and preserves basic color histograms, running `strings` or viewing raw bit planes usually reveals nothing. In CTFs, analysts typically check for Steghide using these steps:

- **Inspect with an empty passphrase:** Run `steghide info <image>` to see if a file is embedded without a password (or with an empty one).
- **Check clues for passphrases:** Look at EXIF comments, filenames, or challenge text for hinted passwords.
- **Dictionary cracking:** If the passphrase is unknown, tools like **stegseek** or **stegcracker** can test a JPEG or BMP against wordlists such as `rockyou.txt` in seconds.
- **Statistical inspection:** Large embedded payloads can leave subtle anomalies in JPEG DCT coefficient distributions.

## Which Tartarus tool finds it?

In **TARTARUS**, the upload workflow accepts an image alongside an optional password. The backend **Steghide analyzer** runs `steghide` on supported image formats (JPEG and BMP) using both an empty passphrase and any user-supplied password, surfacing any discovered filename and extracted payload directly on the results page.

## Sources

- Steghide Official Manual: https://steghide.sourceforge.net/documentation/manpage.php
- HackTricks - Stego Tricks: https://book.hacktricks.wiki/en/crypto-and-stego/stego-tricks.html
- CTF101 - Steganography: https://ctf101.org/forensics/what-is-stegonagraphy/
