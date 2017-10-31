Here is some command-line magis with `nem-toolchain`:

* create account and pack it into wallet file
```bash
CHAIN=testnet nem account generate --strip | nem wallet generate > new_account.wlt
```

* generate new account -> create wallet -> show found address:
```bash
CHAIN=testnet nem account generate --strip | \
{ nem wallet generate > new_account.wlt; CHAIN=testnet nem account info --address-only}
``` 

* read wallet file and show account's address
```bash
nem wallet read < new_account.wlt | CHAIN=testnet nem account info --address-only
```