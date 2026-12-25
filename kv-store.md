
# kv v1
```
vault kv list kv/apps/hr/employee
vault kv put kv/apps/hr/employee/001 id=402948100
vault kv get kv/apps/hr/employee/001
vault kv get kv/apps/hr/employee/001 -format=json
vault kv delete kv/apps/hr/employee/001
vault kv put kv/apps/hr/employee/002 user=joe pass=Pass2
vault kv put kv/apps/hr/employee/003 @secrets.json
```
### update KVs
```
# override all key-values:
vault kv put kv/apps/hr/employee/002 api=abc
# only update one kv
vault kv patch kv/apps/hr/employee/002 user=john
```
# kv v2
```
# enable kv version 2
vault enable kv-v2
# or
vault enable kv -version=2

# upgrade to v2
vault kv enable-versioning kv/
```

```
vault kv get -version=1 kv/apps/db
vault kv rollback -version=1 kv/apps/db
# soft delete: can rollback/undelete
vault kv delete kv/apps/db
vault kv undelete -versions=3 kv/apps/db
# Permanent delete a version
vault kv destroy -version=3 kv/apps/db
```

### metadata
```
vault kv metadata get kv/apps/db
vault kv metadata put kv/apps/db note=blabla
vault kv metadata delete kv/apps/db
```



### Policies on v2
```hc
path "kv/data/apps/db" {
  capabilities = ["read"]
}

path "kv/metadata/apps/db" {
  capabilities = ["read", "list"]
}
```
