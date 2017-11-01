## Account

Show account's details by a randomly generated private key for `testnet`:

```console
nem account generate --strip | CHAIN=testnet nem account info
```
Or by using an intermediate `secret` file to store the private key:

```console
nem account generate --strip >secret && CHAIN=testnet nem account info <secret
```

You how just check account's details for every given private key, for example for zero one:

```console
CHAIN=testnet nem account info <<< $(printf "0%0.s" {0..63})
```

## Vanity address

Find an account address without even numbers and with a prefix defined with the help of brace expansion mechanism for `testnet`:

```console
CHAIN=testnet nem account vanity --exclude 246 T{AC,BD}___-{3,5,7}{3,5,7}{3,5,7}
```

## Wallet

Generate a new account, then show public address and pack the generated private key into a wallet file:

```console
nem account generate --strip |\
{ CHAIN=testnet nem account info --address-only; nem wallet generate >new_account.wlt }
``` 

Extract a private key from a wallet file and show the detailed account info in multi-line pretty format for `testnet`:

```console
nem wallet read <new_account.wlt | CHAIN=testnet nem account info
```

Or with the help of the process substitution mechanism:

```console
CHAIN=testnet nem account info <(nem wallet read <new_account.wlt)
```

## Useful links

* Article series [Bash One-Liners Explained](http://www.catonmat.net/series/bash-one-liners-explained).