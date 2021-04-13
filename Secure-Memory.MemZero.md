When cryptographic/sensitive data is no longer needed, it is best to set all the elements of a variable to zero or null in a secure way(cryptographically), by setting it all to zero in a secure way, we as developer can just leave the elements of a variable in memory without ever worrying important data could be leaked in memory while waiting for Garbage Collector to do its job.

Sample Code
MemZero in a tested environment can only be applied to char[] or byte[] or string. The other data types seemed to not able to clear through MemZero

```
using System;
using System.Runtime.InteropServices;
using ASodium;

Byte[] SecretKey = SodiumRNG.GetRandomBytes(32);

//Do some stuffs with secretkey 

GCHandle MyGeneralGCHandle = GCHandle.Alloc(SecretKey, GCHandleType.Pinned);
SodiumSecureMemory.MemZero(MyGeneralGCHandle.AddrOfPinnedObject(), SecretKey.Length);
MyGeneralGCHandle.Free();
```

