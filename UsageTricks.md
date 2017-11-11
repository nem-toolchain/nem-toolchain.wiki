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
$ CHAIN=testnet nem account vanity --exclude 246 T{AC,BD}___-{3,5,7}
Calculate accounts rate... 16327 accounts/sec
Estimate search times: 1s (50%), 2s (80%), 6s (99.9%)
----
Address: TACSNF-3ITTWF-TKSONO-M7KEY7-DEVVBB-75UDNO-XDAC
Public key: 26f2c37010c518940f3fd538bc939506afeed95d51b24feaded8060dcf29b54b
Private key: 7c61104582e15b8a7c64dc0a59869f520a1dae01b6b0b6d23cdfb9c5ef9ff0c9
```

Search three accounts and show only founded public addresses for `testnet`:

```console
$ export CHAIN=testnet;\
    nem account vanity -n 3 --strip _{AC,BD} |\
    nem account info --address
TBD5PM-3BDFKD-3HJCPK-Z7URVR-OQDLG3-VUGK7B-NOTU
TBDW7Y-7DSJPD-AXMXWR-C5OZW5-LSOCQO-U77KSW-DAGC
TBDIVE-7JRBIB-CSGUWP-CMZFJP-7ATMIU-CADFZY-YHFI
```

## (TBD) Wallet

Generate a new account, then show public address and encode the generated private key into a wallet file with name `a test` for `testnet`:

```console
$ export CHAIN=testnet;\
    nem account generate --strip |\
    tee >(nem account info --address) |\
    nem wallet encode --name "a test" --password $SECRET >new_account.wlt
TBD
``` 

## Useful links

* Article series [Bash One-Liners Explained](http://www.catonmat.net/series/bash-one-liners-explained) [:crystal_ball:](https://i.imgur.com/4y8f0g.jpg)