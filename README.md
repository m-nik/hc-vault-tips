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
```
