If you get this error trying a cipher like blowfish or a hashing function like MD4:

<krypton -e blowfish -k secret -i msg.txt -o msg.enc
[ERROR] EncryptInit: 603E0000:error:12800067:DSO support routines:win32_load:could not load the shared library:../openssl-3.6.1/crypto/dso/dso_win32.c:108:filename(C:\Users\bhleb\Code\Projects\C++\lib\ossl-modules\legacy.dll)
603E0000:error:12800067:DSO support routines:DSO_load:could not load the shared library:../openssl-3.6.1/crypto/dso/dso_lib.c:147:
603E0000:error:07880025:common libcrypto routines:provider_init:reason(37):../openssl-3.6.1/crypto/provider_core.c:1026:name=legacy
603E0000:error:0308010C:digital envelope routines:inner_evp_generic_fetch:unsupported:../openssl-3.6.1/crypto/evp/evp_fetch.c:376:Global default library context, Algorithm (BF-CBC : 17), Properties ()/>

Locate the file legacy.dll (most probably in C:\Program Files\OpenSSL-Win64\bin) and put it in ..\lib\ossl-modules\ (the \lib folder being at the same level as your \krypton folder).
