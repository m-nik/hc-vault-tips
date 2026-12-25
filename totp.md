# TOTP
```
vault secrets enable totp
vault write totp totp/keys/aws url="otpauth://totp/Amazon...:totp@5466777?secret=adwerwe..."
vault read totp/code/aws
```
