# aws
```
vault secret enable aws

vault write aws/config/root access_key=blabla secret_key=blabla region=us-east-1

vault read aws/config/root
```

### self rotate root-key
```
vault write -f aws/config/rotate-root
```
### create a role
```
vault write aws/roles/myrole policy_arns=arn:aws:iam::aws:policy/ReadOnlyAccess credential_type=iam_user
```
### generate a dynamic user
```
vault read aws/roles/myrole
```
### revoke generated user
```
vault lease revoke aws/creds/myrole/Dfcfdger...
```
### revoke generated from a prefix
```
vault lease revoke -prefix aws/
```
