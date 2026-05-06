#  File Encryption & Decryption Tool (Python)

##  Description

This project is a Python-based file encryption and decryption tool that uses **Fernet symmetric encryption** from the cryptography library. It enables users to securely encrypt and decrypt files to protect sensitive data.

---

##  Features

* Encrypt files using secure Fernet encryption
* Decrypt files using the same key
* Automatic key generation and storage (`Secret.key`)
* Simple command-line interface
* Error handling for invalid decryption keys

---

##  Technologies Used

* Python
* Cryptography Library (`Fernet`)
* File Handling
* OS Module

---

##  How to Run

### 1. Install dependency

```bash
pip install cryptography
```

### 2. Run the program

```bash
python main.py
```

### 3. Usage

* Enter `E` to encrypt a file
* Enter `D` to decrypt a file
* Provide the file name with extension

---

##  How It Works

* Generates a secret key and stores it in `Secret.key`
* Encrypts file data and overwrites the original file
* Decrypts file using the same key
* Displays an error if an invalid key is used

---

##  Important Notes

* Do NOT delete `Secret.key`, or decryption will not be possible
* Keep the key file secure
* The original file is overwritten during encryption/decryption

---

##  Future Improvements

* Add password-based encryption
* Build a graphical user interface (GUI)
* Support multiple file encryption
* Add backup before encryption

---

##  Author

Raj Desai
