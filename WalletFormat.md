We support [NanoWallet](https://github.com/NemProject/NanoWallet)'s 100% compatible wallet in [Base64-encoded](https://en.wikipedia.org/wiki/Base64) file format (`*.wlt`) which contains a private key encoded with AES (Rijndael) cipher in CBC mode with PKCS7 padding and a 128-bit key (`AES/CBC/PKCS7Padding`).

## Structure

Decoded from  wallet file:

```json
{
  "privateKey": "",
  "name": "Some arbitrary name",
  "accounts": {
    "0": {
      "brain": false,
      "algo": "pass:enc",
      "encrypted": "14e980dcd411d27aed5431c7a4f9afbf036df2bfc3d9fdaeb23281c6d08902017c71c34cd5653defc38bc889be1b473a",
      "iv": "846e971d8deb3d02f80876119cc30f43",
      "address": "TBJB5UDXJ3S3ZZB6OBWPLIQAWG63CTUOPD5LRT27",
      "label": "Primary",
      "network": -104,
      "child": "27db77cadb0b3afd780f64beb4c2349c5c748557bad431e2c2addc4e6fec2e3e"
    }
  }
}
```

## Encoding

Wallet file contains 32 byte private jkey encoded using [AES-256]() cipher in [CBC mode]().
Field `child` contains "alike" BIP32 derived accounts. 

> Note:
> `nem-toolchain` omits generation of `child` section. 
> This can be done inside NanoWallet during wallet file import.
