## Wallet file structure
[Nano-wallet](https://github.com/NemProject/NanoWallet) provides files (with extension `*.wlt`) wich contains private key encoded with AES cippher, with some additional info and packed inside JSON format. This JSON file is encoded using `base64`.

## Structure
Decoded from base64 wallet file:
```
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

