[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Install drm-cli

The drm-cli is very simple to install by cloning it and run.\
No compilation is required.

## Content
- [Download](#download)
- [Prerequisites](#prerequisites)
- [install](#install)

## Download
To download, clone this [drm-cli repository](https://github.com/dband-drm/drm-cli/)\
`$ git clone https://github.com/dband-drm/drm-cli.git`

## Prerequisites
The drm-cli installer is a python script project.\
Hence, [python](https://www.python.org/) must be installed in advanced on the drm-cli installer host.

## Install
To run the installer, run script _**install.py**_\
The installer supports a full interactive mode, guiding you step by step how & where to install it.\
Nevertheless, the installer comes with parameters option, allowing you to avoid interactive mode and run as a single command.\
This provides you the ability to automate the installation, if it's desired.\
For instance, inline options are used in pipeline executions.

### install parameters options
To see all options, use the _**-help**_ options\
`$ python3 ./install.py -help`
<br/><br/>
* **Installation type** (-d, -install_type)\
The drm-cli supports two types of installation kinds: [JSON]/SQLite (not case sensitive)

* **Encryption key** (-p, -encryption_key)\
Left empty in interactive mode or _"none"_ in parameter option means not encrypted.\
**Encryption policy:**\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Minimum 8 characters.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. The alphabet must be between [a-z].\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. At least one alphabet should be of Upper Case [A-Z].\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. At least 1 number or digit between [0-9].\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 4. Minimum 8 characters.\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 5. At least 1 special character such as !@#...\
<br/><br/>

## Examples
### Full interactive mode installation
`$ python3 ./install.py`\
In the following example, no optional parameter option is provided.

### Inline JSON installation type, not secured, installed in the user default home directory
`$ python3 ./install.py -d json -p none`\
In the following example, a JSON installation type is selected, while "none" encryption key represents not encrypted.\
Since installation directory (-f) is not provided, implicitly the user default home directory is selected.



## Next steps
- [drm-cli architecture](https://github.com/dband-drm/drm-cli/wiki/architecture)
- [Configure release](https://github.com/dband-drm/drm-cli/wiki/configure)
- [Deploy release](https://github.com/dband-drm/drm-cli/wiki/deploy)
- [Uninstall drm-cli](https://github.com/dband-drm/drm-cli/wiki/unstall)

[Home](https://github.com/dband-drm/drm-cli/wiki/home)
