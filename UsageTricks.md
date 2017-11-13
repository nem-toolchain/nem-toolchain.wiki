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
    nem account vanity -n 3 --strip _{AC,BD} | nem account info --address
TBDUEK-SZC4PR-MTU2NW-FMVMUP-6LP32Y-GLY2VK-DU5G
TBDZT6-33IPDJ-AKM4SE-SQMXQZ-TWMZMV-D7HBLY-KOPJ
TACKIG-64DFJU-MBASZZ-75GX3B-66IXXD-KBUWXD-XS3U
```

## (TBD) Wallet

Generate a new account, then encode generated private key into a wallet and additionally show public address for `testnet`:

```console
$ export CHAIN=testnet;\
    nem account generate --strip |\
    nem wallet encode --name "a test" --password $SECRET | tee >new_account.wlt |\
    base64 --decode | grep address
TBD
``` 

## Useful links

* [WalletController](https://github.com/NemProject/NemCommunityClient/blob/master/nem-client-api/src/main/java/org/nem/ncc/controller/WalletController.java#L194)'s lightwallet export impl. from NemCommunityClient project.