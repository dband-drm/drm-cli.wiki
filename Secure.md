[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Securing sensitive data

The `drm-cli` provides you a built-in sensitive data encryption, such as encrypting connection strings.\
This is usually done by explicitly defining an encryption key at installation time, using [install.py](https://github.com/dband-drm/drm-cli/wiki/Install).

The encryption key is very important factor in the `drm-cli` as it is used as an authenticator.\
This means that without the encryption key, the `drm_deploy.py` will not work.

The `drm_crypto` is the `drm-cli` cryptographic utility that allows you to do the following actions:
- [x] Encrypt not encrypted `drm-cli`.
- [x] Decrypt an encrypted `drm-cli`.
- [x] Change `drm-cli` encryption key.
- [x] Encrypt text using the encryption key.

**Note!!!** The `drm_crypto` is an individual utility, located in the `drm-cli` directory.\
This means that if multiple instances of the `drm-cli` are installed, each will have its own `drm_crypto`.

## Content
- [drm_crypto](#drm_crypto)
- [Encrypt not encrypted `drm-cli`](#encrypt-not-encrypted-drm-cli)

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

The `drm-cli` supports two types of installation kinds: [JSON]/SQLite (not case sensitive).\
In interactive mode, a request message is prompted:
> Enter DRM installation type([JSON]/SQLite):

* **Encryption key** (-p, -encryption_key)\
Sensitive data, such as connection strings can be securely encrypted.\
Left empty in interactive mode or `none` in parameter option means not encrypted.\
In interactive mode, a request message is prompted:
> Enter encryption key (Default, empty is not encrypted):

**Note!!!** Not encrypted installation will require verification as it exposes security risks of sensitive data.\
In interactive mode, a request message is prompted:
> Are you sure you want to keep sensitive Data as clear text? Enter [Y]/N to keep unsecured Data:

_Encryption policy:_
- [x] Minimum 8 characters.
- [x] The alphabet must be between [a-z].
- [x] At least one alphabet should be of Upper Case [A-Z].
- [x] At least 1 number or digit between [0-9].
- [x] At least 1 special character such as !@#...

* **Installation path** (-f, -install_path)\
The directory, where the `drm-cli` is going to be installed in.\
Left empty in interactive mode will implicitly select the user default home directory.
In interactive mode, a request message is prompted:
> Enter path to install the DRM on:

<br/><br/>
**Installation verification**
> INFO - ==================================\
> INFO - Installing DRM...\
> INFO - Copying DRM content...\
> INFO - Content copied successfully!!!\
> INFO - Creating DRM database...\
> INFO - DRM database created successfully!!!\
> INFO - Creating drm.config...\
> INFO - drm.config created successfully!!!\
> INFO - DRM installation finished successfully!!!\
> INFO - ==================================

That's it! it's simple as that :)


## Encrypt not encrypted `drm-cli`
In case your installed `drm-cli` is not yet encrypted, no problem!
To encrypt your `drm-cli`, do the following actions:
 Just follow 
The `drm-cli` installer is a python script project.\
Hence, [python](https://www.python.org/) must be installed in advanced on the `drm-cli` installer host.








## Download
To download, clone the latest version of the [drm-cli repository](https://github.com/dband-drm/drm-cli/)
```bash
git clone https://github.com/dband-drm/drm-cli.git
```



## Examples
### Full interactive mode installation
```bash
python3 ./install.py
```
In the following example, no optional parameter option is provided.

### Inline JSON installation type, not secured, installed in the user default home directory
```bash
python3 ./install.py -d json -p none
```
In the following example, a JSON installation type is selected, while "none" encryption key represents not encrypted.\
Since installation directory (-f) is not provided, implicitly the user default home directory is selected.


## Next steps
- [drm-cli architecture](https://github.com/dband-drm/drm-cli/wiki/architecture)
- [Configure release](https://github.com/dband-drm/drm-cli/wiki/configure)
- [Deploy release](https://github.com/dband-drm/drm-cli/wiki/deploy)
- [Uninstall drm-cli](https://github.com/dband-drm/drm-cli/wiki/unstall)
[Home](https://github.com/dband-drm/drm-cli/wiki/home)