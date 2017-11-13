We support [NanoWallet](https://github.com/NemProject/NanoWallet)'s 100% compatible wallet as [Base64-encoded](https://en.wikipedia.org/wiki/Base64) JSON file (`*.wlt`) which contains a 32-byte private key encoded with AES (Rijndael) cipher in CBC mode with PKCS7 padding and a 128-bit block size (`AES-128/CBC/PKCS7Padding`).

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
> Wallet can contain several accounts at the same time. We omit generation of `child` element ([BIP-32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) derived harvesting address), this can be done by NanoWallet automatically during the import procedure.

## Encoding

As a first step for every give password calculated a 32-byte derived key as a result of 20 times recursively applied `KECCAK-256` hash function.

### Test vectors

Empty test vector:

* **password** - empty string
* **derived key** - `c63750c62c700d20b5364524cfde0a7c5077b17092edfdffe13705e646ed8aae`
* **private key** - `0000000000000000000000000000000000000000000000000000000000000000`
* **initial vector (iv)** - `00000000000000000000000000000000`
* **encrypted** - `90dcb3aabfe1df18dca68f94a2e2d38a16cec6c272b135da009c33e35c63dda43872a1e5eb5bf1d82ffde96df7196f62`

Test vector for early given example:

* **password** - `12345`
* **derived key** - `ad40ae7b162ebe4744ecba9e509648c0fad29fce4efe3a625dcce969e253722a`
* **private key** - `6945c1c5db2aba903a18d12d9c5401fdbdb6eec8d3807455856a1f98f83b5880`
* **initial vector (iv)** - `846e971d8deb3d02f80876119cc30f43`
* **encrypted** - `14e980dcd411d27aed5431c7a4f9afbf036df2bfc3d9fdaeb23281c6d08902017c71c34cd5653defc38bc889be1b473a`

## Useful links

* [Export in lightwallet format](https://github.com/NemProject/NemCommunityClient/blob/master/nem-client-api/src/main/java/org/nem/ncc/controller/WalletController.java#L194) from NemCommunityClient (NCC).