[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Install/Upgrade drm-cli

The `drm-cli` can be installed via npm (recommended) or by cloning the repository directly.

## Content
- [Prerequisites](#prerequisites)
- [npm install (recommended)](#npm-install-recommended)
- [Download](#download)
- [Install/Upgrade](#installupgrade)
- [Examples](#examples)
- [Videos](#videos)
- [Next steps](#next-steps)


## Prerequisites
The `drm-cli` installer is a python script project.\
Hence, [python](https://www.python.org/) must be installed in advanced on the `drm-cli` installer host.

**For AI features (v1.2+):** Node.js >= 16 is also required.

## npm install (recommended)

Starting from v1.2.0, `drm-cli` is available as an npm package.

```bash
npm install -g @d-band-drm/drm-cli
```

Then run the setup to install DRM:
```bash
drm-cli install -f /path/to/install -d sqlite -p mykey
```

Or with the npm setup script:
```bash
npm run setup -- -f /path/to/install -d sqlite -p mykey
```

**Note:** Python >= 3.10 must be installed on the host before running `drm-cli install`.

Each database deployment includes:
> - **"Database Changes Manager"**: Manages database changes - **Solution type**
> - **"Utility"**: Executes database changes.
>

#### **SQL Server** *[#drm-cli v1.0]*

- **Database Changes Manager**
  - **SqlPackage**
    - To check the version of SqlPackage, run:
      ```bash
      SqlPackage.exe /Version
      dotnet sqlpackage --version
      ```
    - Supported from version: **16.x**
    - 📦 **Download**: Latest version of SqlPackage
      - [Download link](https://learn.microsoft.com/en-us/sql/tools/sqlpackage-download)

- **Utility**
  - **sqlcmd**
    - To check the version of sqlcmd, run:
      ```bash
      sqlcmd -v
      ```
    - Supported from version: **15.x**
    - 📦 **Download**: Latest version of sqlcmd
      - [Download link](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage?view=sql-server-ver16)

##

#### **PostgreSQL**  *[#drm-cli v1.1]*

- **Database Changes Manager**
  - **Liquibase**
    - To check the version of Liquibase, run:
      ```bash
      liquibase --version
      ```
    - Supported from version: **4.13.x**
    - 📦 **Download**: Latest version of Liquibase
      - [Download link](https://www.liquibase.com/download)

  - **Flyway**
    - To check the version of Flyway, run:
      ```bash
      flyway --version
      ```
    - Supported from version: **Flyway Teams Edition 11.x** by Redgate
    - 📦 **Download**: Latest version of Flyway
      - [Download link](https://flywaydb.org/download/teams)

- **Utility**
  - **psql**
    - To check the version of psql, run:
      ```bash
      psql --version
      ```
    - Supported from version: **psql 14.x**
    - 📦 **Download**: Latest version of psql
      - [Download link](https://www.postgresql.org/download/)

##

## Download
To download, clone the latest version of the [drm-cli repository](https://github.com/dband-drm/drm-cli/)
```bash
git clone https://github.com/dband-drm/drm-cli.git
```

## Install/Upgrade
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
* **Installation path** (-f, -install_path)\
The directory, where the `drm-cli` is going to be installed in.\
Left empty in interactive mode will implicitly select the user default home directory.
In interactive mode, a request message is prompted:
> Enter path to install the DRM on:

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

**Note!!!** The `drm-cli` itself is not encrypted, except sensitive data.\
Hence, if multiple user account can access the `drm-cli` host, it's best advise not to install it in a shared location.

* **Installation type (Relevant only to scratch installation)** (-d, -install_type)\
The `drm-cli` supports two types of installation kinds: [JSON]/SQLite (not case sensitive).\
In interactive mode, a request message is prompted:
> Enter DRM installation type([JSON]/SQLite):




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

## Videos
- [drm-cli interactive installation](https://youtu.be/kqQnZqfBvxM)
- [drm-cli inline installation](https://youtu.be/VAnFYnDeVIg)
- [drm-cli interactive upgrade](https://youtu.be/-zBVNB9n5SI)

[All videos](https://github.com/dband-drm/drm-cli/wiki/Videos)

## Next steps
- [drm-cli architecture](https://github.com/dband-drm/drm-cli/wiki/architecture)
- [Configure release](https://github.com/dband-drm/drm-cli/wiki/configure)
- [Deploy release](https://github.com/dband-drm/drm-cli/wiki/deploy)
- [Uninstall drm-cli](https://github.com/dband-drm/drm-cli/wiki/uninstall)

[Home](https://github.com/dband-drm/drm-cli/wiki/home)
