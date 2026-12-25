
# transit secret engine
```
vault secrets enable transit
vault write -f transit/keys/app01
vault write -f transit/keys/app02 type="rsa-4096"
vault write transit/encrypt/app02 plaintext=$(base64 <<< "sample text")
vault write transit/decrypt/app02 ciphertext="vault:v1:FfhgasdWrtsfs..."

# rotate keys
vault write -f transit/keys/app02/rotate


# minimum decryption key version
vault write -f transit/keys/app02/config min_decryption_key_version=4
```
