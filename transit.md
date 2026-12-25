
# transit secret engine
```
vault secrets enable transit
```
### create an encryption key
```
vault write -f transit/keys/app01
vault write -f transit/keys/app02 type="rsa-4096"
vault read transit/keys/app01
```

### encrypt and decrypt data
```
vault write transit/encrypt/app02 plaintext=$(base64 <<< "sample text")
vault write transit/decrypt/app02 ciphertext="vault:v1:FfhgasdWrtsfs..."
```
### rotate keys
```
vault write -f transit/keys/app02/rotate
```

### Set minimum decryption key version
```
vault write -f transit/keys/app02/config min_decryption_key_version=4
```

### rewrapping data fron an old to the latest version
```
vault write transit/rewrap/app02 ciphertext="vault:v1:FfhgasdWrtsfs..."
```
