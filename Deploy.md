[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Deploy release

This page guides you how to deploy a release.
The `drm-cli` deployment has two types of deployment logs styles, decided when running the `install.py`:
* JSON style
* SQLite style

**Note!!!** for SQLite UI experience, you can install & use any client you wish.

## Content
- [Storing encryption key in memory](#storing-encryption-key-in-memory)
- [Deploy a release](#deploy-a-releasee)
- [View deployment logs](#view-deployment-logs)
- [Exception handling](#exception-handling)
- [Next steps](#next-steps)

## Storing encryption key in memory
In case the `drm-cli` was installed using encryption key, the `drm_deploy.py` utility can be executed only if the exact encryption key is provided.\
The Encryption key can be inline provided, but can also be stored in the user account environment variables.\
This way, only the user can executed the `drm_deploy.py` without the need to explicitly provide it inline.

To store the encryption key in a user account memory run the following command:
<details>
<summary>PowerShell</summary>

```PowerShell
[System.Environment]::SetEnvironmentVariable("DRM_SECRET", "{enter the encryption key}", "User")
```

Example:
> [System.Environment]::SetEnvironmentVariable("DRM_SECRET", "MySecret123!", "User")

</details>

<details>
<summary>bash</summary>

```bash
export DRM_SECRET={enter the encryption key}
```

Example:
> export DRM_SECRET=MySecret123!

</details>


## Deploy a release
To run the deploy, run script `drm_deploy.py`
```bash
python3 ./drm_deploy.py
```
The `drm_deploy.py` does not supports an interactive mode.\
This means that all of the deployment parameters are declared inline as parameters options.
This provides you the ability to automate deployments.\
For instance, inline options are used in pipeline executions.

### drm_deploy parameters options
To see all optional parameters, use the `-help` option.
```bash
python3 ./drm_deploy.py -help
```
* **Connection** (-c, -connection)\
Specifies the connection name that directs to the target instance.

* **Release ID** (-r, -release)\
Specifies the Release ID you want to deploy.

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

## Next steps
- [drm-cli architecture](https://github.com/dband-drm/drm-cli/wiki/architecture)
- [Deploy release](https://github.com/dband-drm/drm-cli/wiki/deploy)
- [Uninstall drm-cli](https://github.com/dband-drm/drm-cli/wiki/uninstall)

[Home](https://github.com/dband-drm/drm-cli/wiki/home)
