# status
```
vault status
```

# Login

```
vault login
# token will be stored in .vault-token
```
# Approle auth method
```
vault auth list
vault auth enable approle
```
```
vault write /auth/approle/role/engineering policies=engineering-policy 
vault write /auth/approle/role/engineering token_ttl=24h token_max_ttl=300h
vault read /auth/approle/role/engineering
vault read /auth/approle/role/engineering/role-id

# generate approle secret-id
vault write -f auth/approle/role/engineering/secret-id
# Get a login token 
vault write auth/approle/login -format=json role_id=52a070b5-b93d-5b56-85ba-71bea17b1219 secret_id=7fc00d91-1d42-0428-b51d-851a34d4de0f

# list roles
vault list auth/approle/role
```
# userpass
```
vault auth enable userpass
vault auth enable userpass
vault list auth/userpass/users
vault write auth/userpass/users/steve password=pass__a token_ttl=8h policies=cloud-policy
vault read auth/userpass/users/steve
```


# policies
```
vault policy list
vault policy read default
vault policy write my-policy ./my-policy.hcl
vault policy delete my-policy
```

# tokens
```
# list issued tokens
vault list auth/token/accessors

# create rioot token
vault token create

# show token 
vault token lookup -accessor PwkcxrQqVk5huFLE2OEvzf2E
# Revoke token
vault token revoke -accessor PwkcxrQqVk5huFLE2OEvzf2E
# or 
vault token revoke -accessor PwkcxrQqVk5huFLE2OEvzf2E

# single use token
vault token create -use-limit=1

# create batch token(does not have accessor and not listed in auth/token/accessors)
vault token create -type=batch -policy=vault-admin -ttl=1h
```

# secret managers
```
vault secrets list -detailed
vault enable kv
```
[kv-store](kv-store.md)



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



















