# hc-vault-tips

```
vault login
# token will be stored in .vault-token
```
```
vault auth list
vault auth enable approle
```
```
vault write /auth/approle/role/engineering policies=engineering-policy 
```
```
vault read /auth/approle/role/engineering
```
