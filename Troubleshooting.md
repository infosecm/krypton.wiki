## ⚠️ Legacy cipher / hash error (OpenSSL)

### Problem
You may encounter an error like this one after compiling on Windows and when using legacy algorithms such as Blowfish or MD4:

```bash
krypton -e blowfish -k secret -i msg.txt -o msg.enc

[ERROR] EncryptInit: 603E0000:error:12800067:DSO support routines:win32_load:could not load the shared library:../openssl-3.6.1/crypto/dso/dso_win32.c:108:filename(C:\Users\bhleb\Code\Projects\C++\lib\ossl-modules\legacy.dll)
603E0000:error:12800067:DSO support routines:DSO_load:could not load the shared library:../openssl-3.6.1/crypto/dso/dso_lib.c:147:
603E0000:error:07880025:common libcrypto routines:provider_init:reason(37):../openssl-3.6.1/crypto/provider_core.c:1026:name=legacy
603E0000:error:0308010C:digital envelope routines:inner_evp_generic_fetch:unsupported:../openssl-3.6.1/crypto/evp/evp_fetch.c:376:Global default library context, Algorithm (BF-CBC : 17), Properties ()
```

### Cause

Modern OpenSSL versions (3.x) disable legacy algorithms by default.
Ciphers like Blowfish (BF-CBC) and hashes like MD4 require the legacy provider, which is not loaded automatically.

### Fix

[!IMPORTANT]
You must manually provide the OpenSSL legacy provider module.

1. Locate the file legacy.dll
(typically found here):

```bash
C:\Program Files\OpenSSL-Win64\bin
```

2. Copy it into your project’s OpenSSL modules directory:

```bash
..\lib\ossl-modules\
```

3. Ensure your folder structure looks like this:

```bash
project_root/
├── krypton/
└── lib/
    └── ossl-modules/
        └── legacy.dll
```

💡 Notes

This only affects deprecated / legacy algorithms
Modern algorithms (e.g., AES-GCM, SHA-256) work without this step
This is expected behavior in OpenSSL ≥ 3.0
