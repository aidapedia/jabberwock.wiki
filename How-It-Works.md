# Structure Directory
This is structure directory on Jabberwock template. To help understand and how to write on this template, we will explain for the structure.
```
Makefile
README.md
cmd
   |-- http
   |   |-- main.go
files
   |-- casbin
   |   |-- model.conf
   |   |-- policy.csv
   |-- jabberwock
   |   |-- development
   |   |   |-- main.json
   |   |   |-- storage.json
   |   |-- secret.json
go.mod
go.sum
internal
   |-- app
   |   |-- provider.go
   |   |-- wire.go
   |   |-- wire_gen.go
   |-- common
   |   |-- constant
   |   |   |-- error.go
   |   |-- error.go
   |-- interface
   |   |-- http
   |   |   |-- handler
   |   |   |   |-- auth.go
   |   |   |   |-- handler.go
   |   |   |   |-- model
   |   |   |   |   |-- auth.go
   |   |   |-- middleware
   |   |   |   |-- auth.go
   |   |   |   |-- middleware.go
   |   |   |-- route
   |   |   |   |-- route.go
   |   |   |-- server.go
   |-- repository
   |   |-- session
   |   |   |-- init.go
   |   |   |-- session.go
   |   |   |-- type.go
   |   |-- user
   |   |   |-- init.go
   |   |   |-- type.go
   |   |   |-- user.go
   |-- usecase
   |   |-- authenticated
   |   |   |-- attempt.go
   |   |   |-- authenticated.go
   |   |   |-- init.go
   |   |   |-- token.go
   |   |   |-- type.go
   |   |   |-- util.go
   |   |   |-- validation.go
   |   |-- userdatacenter
   |   |   |-- init.go
   |   |   |-- type.go
   |   |   |-- userdatacenter.go
pkg
   |-- config
   |   |-- config.go
   |   |-- model
   |   |   |-- app.go
   |   |   |-- model.go
   |   |   |-- storage.go
   |   |   |-- vendor.go
   |   |-- secret
   |   |   |-- secret.go
   |-- jwt
   |   |-- jwt.go
   |-- log
   |   |-- metadata.go
scripts 
   |-- wire.sh
```

* **pkg** : Contains modul wrapper and global module.
* **scripts** : Contains scripts that help related developement and deployment