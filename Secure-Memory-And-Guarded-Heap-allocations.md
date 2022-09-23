**Secure Memory** generally have these corresponding functions which are **zeroing memory** which **clears an array of data through mutating it**, **locking/unlocking memory** and **Guarded Heap allocations** which their corresponding functionalities have been described at official libsodium documentation page.

**Note: To understand on mutable and immutable data type, kindly refers to computerphile's video or the following layman's video made by me(https://www.youtube.com/watch?v=g2d3uCirWQg&list=PLCCjQamH_8r1MGV-zrpMvh7TPWCu4HtMD&index=22)**

**Critical: Please avoid using any functions that has** ``String/string`` ** or ** ``char/Char`` ** in them as the corresponding string and char data type have not properly define their length**

# Zeroing memory (Initial function)
```public static void MemZero(IntPtr intPtr, long Length)```

C# have a constraints on the length of array. C# only allows long data type as their array length. You will need to first convert the data regardless of its data type into an ```IntPtr``` data type which is equivalent to C's ``variable**``. As pointer data type don't have a specified length like an array, you will have to know the length of the array before converting it into ```IntPtr``` data type.

The following is an example of using this method/function.

```
Byte[] RandomByte = new Byte[32];
Byte[] ZeroByte = new Byte[32];
RNGCryptoServiceProvider rngCsp = new RNGCryptoServiceProvider();
rngCsp.GetBytes(RandomByte);
//Assume the RandomByte variable is extremely sensitive so you should
//clear it from memory is best option
//but we have to do it securely
//==GCHandle==
GCHandle MyGeneralGCHandle = GCHandle.Alloc(RandomByte, GCHandleType.Pinned);
SodiumSecureMemory.MemZero(MyGeneralGCHandle.AddrOfPinnedObject(), RandomByte.Length);
MyGeneralGCHandle.Free();
```

Similarly we can also do this on other datatypes array but it's not recommended as you need to know the size of the data type being used and you can't guarantee that they are **mutable data type**

# Zeroing Memory(Helpers)

If the initial zeroing memory is too troublesome for developers, there're a few functions which helps to simplify the works needed.
```
public static void SecureClearBytes(Byte[] Source)
public static void SecureClearString(String Source)
public static void SecureClearCharArray(Char[] Source)
```

# Locking/Unlocking Memory (Initial Function)

The official function descriptions can be found through libsodium documentation.

**The functions**
```
public static void MemLock(IntPtr intPtr, long Length)
public static void MemUnlock(IntPtr intPtr, long Length)
```

Here's an example of using the function.

```
Byte[] RandomByte = new Byte[32];
Byte[] ZeroByte = new Byte[32];
RNGCryptoServiceProvider rngCsp = new RNGCryptoServiceProvider();
rngCsp.GetBytes(RandomByte);
//Assume the RandomByte variable is extremely sensitive so you should
//clear it from memory is best option
//but we have to do it securely
//==GCHandle==
GCHandle MyGeneralGCHandle = GCHandle.Alloc(RandomByte, GCHandleType.Pinned);
SodiumSecureMemory.MemLock(MyGeneralGCHandle.AddrOfPinnedObject(), RandomByte.Length);
SodiumSecureMemory.MemUnlock(MyGeneralGCHandle.AddrOfPinnedObject(), RandomByte.Length);
MessageBox.Show(RandomByte.SequenceEqual(ZeroByte).ToString()); //Compare 2 byte arrays after locking and unlocking the array from memory
MyGeneralGCHandle.Free();
//Most of the times we use MemLock and MemUnlock in a sequence because by not doing so, you may have encounter memory lock/unlock limits..
//MemLock and MemUnlock can be used but they are not as general purpose as Sodium MemZero in my opinion..
//MemUnlock will also call "sodium_memzero()" function.
```

# Locking/Unlocking Memory (Helpers)

**List of helper functions**
```
public static void SecureMemoryLockBytes(Byte[] Source)
public static void SecureMemoryLockString(String Source)
public static void SecureMemoryLockCharArray(Char[] Source)
public static void SecureMemoryUnlockBytes(Byte[] Source)
public static void SecureMemoryUnlockString(String Source)
public static void SecureMemoryUnlockCharArray(Char[] Source)
```

# Guarded Heap Allocations
