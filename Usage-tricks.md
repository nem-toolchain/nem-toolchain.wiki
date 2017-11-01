## Account

Show account's details by a randomly generated private key for `testnet`:

```console
nem account generate --strip | CHAIN=testnet nem account info
```
Or by using an intermediate `secret` file to store the private key:

```console
nem account generate --strip >secret && CHAIN=testnet nem account info <secret
```

How to check account's details for zero private key for `testnet`:

```console
CHAIN=testnet nem account info <<< $(printf "00%0.s" {1..32})
```

## Vanity address

Find an account address without even numbers and with a prefix defined with the help of brace expansion mechanism for `testnet`:

```console
CHAIN=testnet nem account vanity --exclude 246 T{AC,BD}___-{3,5,7}{3,5,7}{3,5,7}
```

## Wallet

Generate a new account, then show public address for `testnet` and encode the generated private key into a wallet file:

```console
nem account generate --strip |\
{ CHAIN=testnet nem account info --address-only; nem wallet encode >new_account.wlt; }
``` 

Decode a private key from a wallet file and show the detailed account info in multi-line pretty format for `testnet`:

```console
nem wallet decode <new_account.wlt | CHAIN=testnet nem account info
```

Or without piping at all:

```console
CHAIN=testnet nem account info <<< $(nem wallet decode <new_account.wlt)
```

## Useful links

* Article series [Bash One-Liners Explained](http://www.catonmat.net/series/bash-one-liners-explained) ([:crystal_ball:](https://i.imgur.com/4y8f0g.jpg)).