[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Tracing drm-cli

Sometimes deep support insights are needed to investigate issues.\
For this reason, the `drm-cli` has tracing extension that provides dipper information of the `drm-cli` execution.

## Content
- [Enable basic tracing](#elable-basic-tracing)
- [Enable specific trace flags](#enable-specific-trace-flags)
- [Examples](#examples)
- [Next steps](#next-steps)


## Enable specific trace flags
In this version, the specific tracing flags feature is not yet developed.
All of the `drm-cli` utilities (`install.py`, `drm_deploy.py`, `drm_crypto.py`, `uninstall.py`) have a built-in optional flag **"--trace"** in them.\
This way, no need to configure anything for basic tracing, just to run the utility with additional **"--trace"** flag option.\
To see all optional parameters, use the `-help` option.


## Download
To download, clone the latest version of the [drm-cli repository](https://github.com/dband-drm/drm-cli/)
```bash
git clone https://github.com/dband-drm/drm-cli.git
```

## Install
To run the installer, run script `install.py`
```bash
python3 ./install.py
```
The installer supports a full interactive mode, guiding you step by step how & where to install it.\
Nevertheless, the installer comes with parameters option, allowing you to avoid interactive mode and run as a single command.\
This provides you the ability to automate the installation, if it's desired.\
For instance, inline options are used in pipeline executions.

### install parameters options
To see all optional parameters, use the `-help` option.
```bash
python3 ./install.py -help
```
* **Installation type** (-d, -install_type)\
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

**Note!!!** The `drm-cli` itself is not encrypted, except sensitive data.\
Hence, if multiple user account can access the `drm-cli` host, it's best advise not to install it in a shared location.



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
- [Uninstall drm-cli](https://github.com/dband-drm/drm-cli/wiki/uninstall)


[Home](https://github.com/dband-drm/drm-cli/wiki/home)
