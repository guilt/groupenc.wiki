# Data format of Vault

This is how a typical Vault looks like:

```json
{
    "group_keys": {
        "a3436e524870d4bea0b9d36a83e9b0d937a88f8e92bd2e99d6d383beb5a67641": "ZcArkNAKyy0OipsS5yOan+/8JvzUSygsrcnceNMM5b06uxUw6FuP61jfoXiDBVSJBG2P7XuOJTV28HJKHETRxA=="
    },
    "public_keys": {
        "a3436e524870d4bea0b9d36a83e9b0d937a88f8e92bd2e99d6d383beb5a67641": "-----BEGIN PUBLIC KEY-----\nMFwwDQYJKoZIhvcNAQEBBQADSwAwSAJBAIUMl904p2Ap6I2A067jo/JtxcHAQBMy\n7oveuoUKUcYeEGQCSa89KIFCW2QLB1PAtIzGLTXiOU7HqrIdGXhtHjkCAwEAAQ==\n-----END PUBLIC KEY-----"
    },
    "secrets": {
        "aBx8hjqs6hezEhDuj2TYyg==": "7e2NfaVXK87aaWuR6B60ww==",
        "cx1hxTTo/wahEhT2knK+yQ==": "SRdmkXTDhGzZamiS6x23wA=="
    }
}
```

# Description of Vault Data

It has two secrets. It has one public key (the person who bootstrapped the vault) and a group key encrypted with
this public key. The secrets are themselves encrypted with the original group key.

This vault can list secrets because the keys are encrypted. In order to fetch a secret, one needs to know the
group key. So only a person who has a private key corresponding to the public key can ascertain the encrypted
group key, then decrypt this with their private key to fetch the original group key. With this, they
can decrypt both the secrets and values.

# Inducting a new User to the Vault

First we decrypt the group key with the private key, get the original group key. Next, we add the user's public
key to the public keys list, and we encrypt the group key with this public key, and add it to the encrypted group keys list.

# Disown an existing User from the Data

We simply delete the public key and the group key encrypted with this public key.

# Description of Rotation

All secrets are decrypted first. Then, we re-generate a new group key. We re-encrypt this group key with everyone's
public keys and then fill the vault. Then, we re-encrypt all the secrets with this new group key and then add them
back to the vault.

People who already saw a secret (or had an older version of the Vault) may not be able to unlearn it.
In such a case, please change the secrets of an underlying service itself. Then finally rotate the vault
and then send it out.