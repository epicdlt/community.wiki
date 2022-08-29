Epic has identity/naming service built in as a first class service. This is based on [Decentralized Identitifiers](https://www.w3.org/TR/did-core/) and some ideas based on Ethereum based name service add-ons like [ENS](https://ens.domains/).

The advantage of this is that everyone can have a human friendly "username" that people can send things to, such as `@elonmusk`. Instead of the long, human unfriendly addresses we use today like 0xASDFKLASKDJFKLAJSDFFLKJASFKDKASDFDLKJSAFD.

These names will store an array of addresses, but may also contain other data, such as links to websites, a profile picture, etc. 

## Data Model

A lookup on a name will return:

```jsonc
{
    "name": "username",
    "description": "...",
    "image": "https://URL",
    "addresses": ["0xADDRESS0"],
    "signers": [{id:"@username"}],
    "minSignatures": 2, // eg: 2 out of 3 signers
    // other data such as URLs for DNS, etc.
}
```

