[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Securing sensitive data

The `drm-cli` provides you a built-in sensitive data encryption, such as encrypting connection strings.\
This is usually done by explicitly defining an encryption key at installation time, using [install.py](https://github.com/dband-drm/drm-cli/wiki/Install).

The encryption key is very important factor in the `drm-cli` as it is used as an authenticator.\
This means that without the encryption key, the `drm_deploy.py` will not work.

**Note!!!** The `drm_crypto` is an individual utility, located in the `drm-cli` directory.\
This means that if multiple instances of the `drm-cli` are installed, each will have its own `drm_crypto`.

## Content
- [Prerequisites](#prerequisites)
- [drm_crypto](#drm_crypto)
- [Common usage](#common-usage)
- [Examples](#examples)
- [Videos](#videos)
- [Next steps](#next-steps)


## Prerequisites
The `drm-cli` installer is a python script project.\
Hence, [python](https://www.python.org/) must be installed in advanced on the `drm-cli` installer host.

## drm_crypto
To run the `drm_crypto`, run script `drm_crypto.py` within the installed `drm-cli`.
```bash
python3 ./drm_crypto.py
```
The `drm_crypto` is an inline parameters options utility.\
This provides you the ability to automate your actions, if it's desired.\
For instance, inline options are used in pipeline executions.

### drm_crypto parameters options
To see all optional parameters, use the `-help` option.
```bash
python3 ./drm_crypto.py -help
```
* **Encrypt** (--e, --encrypt)\
This flag is one of the two optional operations of the `drm_crypto`.\
It means we want to encrypt a clear text using the `drm-cli` current encryption key.

Common use case:
- [x] We want to change the connection string to a target, while the `drm-cli` is encrypted.\
This way, we can encrypt a clear texted connection string & overwrite the existing in the `drm-cli` manually.

* **Change encryption key** (--c, --changepassword)\
This flag is one of the two optional operations of the `drm_crypto`.\
It means we want to change the installed `drm-cli` encryption key.

Common use cases:
- [x] We want to change the `drm-cli` encryption key.
- [x] We want to encrypt the not encrypted `drm-cli`.
- [x] We want to decrypt an encrypted `drm-cli`.

* **Text** (--t, -text)\
This parameter is used only when flag `Encrypt` is is turned on.
It will contain the clear text we want to encrypt using the `drm-cli` current encryption key.

* **Encryption key** (-p, -encryption_key)\
This parameter represents the current `drm-cli` encryption key.

* **New encryption key** (-n, -new_encryption_key)\
This parameter is used only if flag `changepassword` is used and represents the new `drm-cli` encryption key.

**Note!!!** The new encryption key must meet with the encryption key policy.

_Encryption policy:_
- [x] Minimum 8 characters.
- [x] The alphabet must be between [a-z].
- [x] At least one alphabet should be of Upper Case [A-Z].
- [x] At least 1 number or digit between [0-9].
- [x] At least 1 special character such as !@#...

<br/><br/>
**drm_crypto verification**
NEED TO ADD!!!

That's it! it's simple as that :)

## Common usage
The `drm_crypto` is the `drm-cli` cryptographic utility that allows you to do the following actions:
- [x] Encrypt not encrypted `drm-cli`.
- [x] Decrypt an encrypted `drm-cli`.
- [x] Change `drm-cli` encryption key.
- [x] Encrypt text using the encryption key (Manually change connection string in an encrypted `drm-cli`).


## Examples
### Encrypt clear text connection string
```bash
python3 ./drm_crypto.py --encrypt -t "Server=.;User Id=drm;Password=drm;Encrypt=False;" -p "my-encryption-key"
```
In the following example, we want to encrypt the following connection string using the current encryption key.\
The returned encrypted value can overwrites the existing connection string within the `drm-cli` manually.

### Encrypt not encrypted `drm-cli`
```bash
python3 ./drm_crypto.py --changepassword -p none -n "my-new-encryption-key"
```
In the following example, we use `none` as the current encryption key, as it was not encrypted and set a new encryption key.

### Decrypt an encrypted `drm-cli`
```bash
python3 ./drm_crypto.py --changepassword -p "my-encryption-key" -n none
```
In the following example, we use `none` as the new encryption key, while providing the current encryption key for decryption.

### Change the `drm-cli` encryption key
```bash
python3 ./drm_crypto.py --changepassword -p "my-old-encryption-key" -n "my-new-encryption-key"
```
In the following example, we use the old encryption key for decryption the `drm-cli`, while using the new one to re-encrypt it.


## Videos
- [drm-crypto change encryption key](https://youtu.be/qOcw6Q-8S0s)
- [drm-crypto encrypt text](https://youtu.be/u98-9EYkLbk)


## Next steps
- [Deploy release](https://github.com/dband-drm/drm-cli/wiki/deploy)

[Home](https://github.com/dband-drm/drm-cli/wiki/home)