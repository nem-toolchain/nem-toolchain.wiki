We support [NanoWallet](https://github.com/NemProject/NanoWallet)'s 100% compatible wallet as [Base64-encoded](https://en.wikipedia.org/wiki/Base64) JSON file (`*.wlt`) which contains a 32-bytes private key encoded with AES (Rijndael) cipher in CBC mode with PKCS7 padding and a 128-bit block size (`AES-128/CBC/PKCS7Padding`).

## Structure

```json
{
  "name": "An example",
  "accounts": {
    "0": {
      "brain": false,
      "algo": "pass:enc",
      "encrypted": "14e980dcd411d27aed5431c7a4f9afbf036df2bfc3d9fdaeb23281c6d08902017c71c34cd5653defc38bc889be1b473a",
      "iv": "846e971d8deb3d02f80876119cc30f43",
      "address": "TBJB5UDXJ3S3ZZB6OBWPLIQAWG63CTUOPD5LRT27",
      "network": -104
    }
  }
}
```

> Note:
> Wallet can contain several accounts at the same time. We omit generation of `child` element ([BIP-32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) derived harvesting address), this can be done by NanoWallet automatically during import procedure.

## Encoding

As a first step every give password

### Test vectors

???

## Useful links

* [Export in lightwallet format](https://github.com/NemProject/NemCommunityClient/blob/master/nem-client-api/src/main/java/org/nem/ncc/controller/WalletController.java#L194) from NemCommunityClient (NCC).