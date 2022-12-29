For detailed documentation, kindly refer to official libsodium.

# HMAC-SHA256

## Single part message

**Initial Functions**
```
public static Byte[] ComputeMAC(Byte[] Message,Byte[] Key,Boolean ClearKey=false)
public static Boolean VerifyMAC(Byte[] MAC,Byte[] Message, Byte[] Key,Boolean ClearKey=false)
```

**Example Code**
```
Byte[] Key = SodiumHMACSHA256.GenerateKey();
Byte[] RandomMessage = SodiumRNG.GetRandomBytes(22);
Byte[] ComputedHMAC = SodiumHMACSHA256.ComputeMAC(RandomMessage, Key);
Boolean VerifyHMAC = SodiumHMACSHA256.VerifyMAC(ComputedHMAC, RandomMessage, Key);
MessageBox.Show(VerifyHMAC.ToString());
```

# HMAC-SHA512

## Single part message

**Initial Functions**
```
public static Byte[] ComputeMAC(Byte[] Message,Byte[] Key,Boolean ClearKey=false)
public static Boolean VerifyMAC(Byte[] MAC,Byte[] Message, Byte[] Key,Boolean ClearKey=false)
```

**Example Code**
```
Byte[] Key = SodiumHMACSHA512.GenerateKey();
Byte[] RandomMessage = SodiumRNG.GetRandomBytes(22);
Byte[] ComputedHMAC = SodiumHMACSHA512.ComputeMAC(RandomMessage, Key);
Boolean VerifyHMAC = SodiumHMACSHA512.VerifyMAC(ComputedHMAC, RandomMessage, Key);
MessageBox.Show(VerifyHMAC.ToString());
```