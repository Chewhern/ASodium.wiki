**For this section of the functions which describes the wrapper functions based on libsodium library..**

**Although the code is working but there's a lot of concerns from my side as I don't know whether I have implemented this securely and properly.**

**Use this at your own risks..**

# Initial Functions
```
public static int GetABytesLength()
public static int GetKeyLength()
public static Byte GetTagMessageByte()
public static Byte GetTagPushByte()
public static Byte GetTagRekeyByte()
public static Byte GetTagFinalByte()
public static Byte[] KeyGen()
public static long GetMessageBytesMaxLength()
public static int GetStateBytesLength()
public static int GetHeaderBytesLength()
public static SecretStreamInitPushBox SecretStreamInitPush(Byte[] KeyByte,Boolean IsClearKey=false)
public static SecretStreamPushBox SecretStreamPush(Byte[] StateByte, Byte[] Message,Byte[] AdditionalData, long AdditionalDataLength, Byte Tag)
public static Byte[] SecretStreamInitPull(Byte[] HeaderByte,Byte[] KeyByte)
public static SecretStreamPullBox SecretStreamPull(Byte[] StateByte, Byte TagByte, Byte[] CipheredText, Byte[] AdditionalData,long AdditionalDataLength)
public static Byte[] SecretStreamReKey(Byte[] StateByte)
```

## Stream encryption

## Stream decryption

## File encryption

## File decryption