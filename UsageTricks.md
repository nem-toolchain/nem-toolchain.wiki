## Account

How to check account's details for zero private key for `testnet`:

```console
$ CHAIN=testnet nem account info <<< $(printf "00%0.s" {1..32})
----
Address: TBONKW-COWBZY-ZB2I5J-D3LSDB-QVBYHB-757VN3-SKPP
Public key: 462ee976890916e54fa825d26bdd0235f5eb5b6a143c199ab0ae5ee9328e08ce
Private key: 0000000000000000000000000000000000000000000000000000000000000000
```

## Vanity address

Find an account address without even numbers and with a prefix defined with the help of brace expansion mechanism for `testnet`:

```console
$ CHAIN=testnet nem account vanity --exclude 246 T{AC,BD}___-{3,5,7}{3,5,7}{3,5,7}
Calculate accounts rate... 17951 accounts/sec
Estimate search times: 1m25s (50%), 3m17s (80%), 9m26s (99.9%)
----
Address: TBDF3Z-533RGJ-ILZHAV-QAHWQW-HEPHNX-EKBZSJ-BAPJ
Public key: 6c481bbfd701ae17b663f4a913388c4c770f5c919e07f274c5cfc5c82072bce7
Private key: 1799b2ae394394cab12f55691f84ff023b85680d6a63293a1435e4dc715d2a80
```
Or combine several commands together:

```console
$ CHAIN=testnet nem account vanity --strip -n 3 --exclude 246 T{AC,BD} |\
    xargs -L 1 -I % sh -c "CHAIN=testnet nem account info --address <<< %"
TACEPO-QCZQKJ-YXJNBZ-XSC5FM-BZYLCK-MYSVDE-WKU7
TBDWB3-IERWUE-I5WG7T-F5UBGY-5HYA3M-XDXZTN-FPKG
TACJEM-MPOX3P-CWXGXX-EIBANP-ADSX5Q-PVV3RU-R5CT
```

## Wallet

Generate a new account, then show public address for `testnet` and encode the generated private key into a wallet file:

```console
$ nem account generate --strip |\
    tee >(CHAIN=testnet nem account info --address) | nem wallet encode >new_account.wlt
TBD
``` 

## Useful links

* Article series [Bash One-Liners Explained](http://www.catonmat.net/series/bash-one-liners-explained) [:crystal_ball:](https://i.imgur.com/4y8f0g.jpg)