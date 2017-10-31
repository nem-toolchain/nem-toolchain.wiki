# Console one-liners

## Wallet

Generate a new account and pack it into a wallet file:

```console
CHAIN=testnet nem account generate --strip | nem wallet generate > new_account.wlt
```

Generate a new account, then pack in wallet and finally show public address:

```console
CHAIN=testnet nem account generate --strip | \
{ nem wallet generate > new_account.wlt; CHAIN=testnet nem account info --address-only}
``` 

Read wallet file and extract an account public address:

```console
nem wallet read < new_account.wlt | CHAIN=testnet nem account info --address-only
```

# Useful links

* Article series [Bash One-Liners Explained](http://www.catonmat.net/series/bash-one-liners-explained).