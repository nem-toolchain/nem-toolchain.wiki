## Account

TBD

## Wallet

Generate a new account and pack it into a wallet file:

```console
nem account generate --strip | nem wallet generate > new_account.wlt
```

Generate a new account, then show public address and pack in a wallet in parallel:

```console
nem account generate --strip | \
{ CHAIN=testnet nem account info --address-only; nem wallet generate > new_account.wlt }
``` 

Read wallet file and extract an account public address:

```console
nem wallet read < new_account.wlt | CHAIN=testnet nem account info --address-only
```

## Useful links

* Article series [Bash One-Liners Explained](http://www.catonmat.net/series/bash-one-liners-explained).