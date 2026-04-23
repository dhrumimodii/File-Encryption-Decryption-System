#  File Encryption & Decryption System

A simple and secure web app to **encrypt and decrypt files** using Python and Streamlit.

##  Features

*  Encrypt any file securely
*  Generate a secret key for decryption
*  Decrypt files using the correct key
* Interactive UI with Streamlit

##  Run the App

```bash id="run123"
streamlit run app.py
```

##  How It Works

1. Upload a file
2. Click **Encrypt File**
3. Download the secret key
4. Use the key to decrypt the file

##  Tech Stack

* Python
* Streamlit
* Cryptography (Fernet)

##  Files

* app.py
* secret.key (generated)

##  Important

* Keep your secret key safe
* Without the key, the file cannot be decrypted

##  Author

Dhrumi Modi
