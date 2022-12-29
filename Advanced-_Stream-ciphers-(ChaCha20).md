For detailed documentation, kindly refer to official libsodium.

**There's a straight encrypt and decrypt variant, I know what it does.. but I have no idea how to explain it in this documentation.. (not quite sure if it's clear or vague or wrong)**

**Let's assume you have 3 messages, each with 32 bytes respectively, the initial counter of the stream cipher is 1, it will produce a temporary key which we called as A, A will then be XOR with Message A to get cipher text or vice versa. For Message B and C, the initial counter will be 2 and 3 which will produce temporary Key B and C.**

**Straight encrypt or decrypt refers to you adjust the initial counter to produce a different key to XOR with your message/data.**

(https://github.com/Chewhern/ASodium/blob/main/Source/SodiumStreamCipherChaCha20.cs)

# ChaCha20 encryption and decryption

**Initial Functions**
```
public static Byte[] ChaCha20Encrypt(Byte[] Message, Byte[] Nonce, Byte[] Key,Boolean ClearKey=false)
public static Byte[] ChaCha20Decrypt(Byte[] CipherText,Byte[] Nonce,Byte[] Key,Boolean ClearKey=false)
```

**Example Code**
```
Byte[] RandomMessage = SodiumRNG.GetRandomBytes(128);
Byte[] Key = SodiumStreamCipherChaCha20.ChaCha20GenerateKey();
Byte[] Nonce = SodiumStreamCipherChaCha20.GenerateChaCha20Nonce();
Byte[] EncryptedMessage = SodiumStreamCipherChaCha20.ChaCha20Encrypt(RandomMessage, Nonce, Key);
Byte[] DecryptedMessage = SodiumStreamCipherChaCha20.ChaCha20Decrypt(EncryptedMessage, Nonce, Key);
```

# ChaCha20 IETF encryption and decryption

**Initial Functions**
```
public static Byte[] ChaCha20IETFEncrypt(Byte[] Message, Byte[] Nonce, Byte[] Key, Boolean ClearKey = false)
public static Byte[] ChaCha20IETFDecrypt(Byte[] CipherText, Byte[] Nonce, Byte[] Key, Boolean ClearKey = false)
```

**Example Code**
```
Byte[] RandomMessage = SodiumRNG.GetRandomBytes(128);
Byte[] Key = SodiumStreamCipherChaCha20.ChaCha20IETFGenerateKey();
Byte[] Nonce = SodiumStreamCipherChaCha20.GenerateChaCha20IETFNonce();
Byte[] EncryptedMessage = SodiumStreamCipherChaCha20.ChaCha20IETFEncrypt(RandomMessage, Nonce, Key);
Byte[] DecryptedMessage = SodiumStreamCipherChaCha20.ChaCha20IETFDecrypt(EncryptedMessage, Nonce, Key);
```