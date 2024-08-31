[Home](https://github.com/dband-drm/drm-cli/wiki/home)

# Tracing drm-cli

Sometimes deep support insights are needed to investigate issues.\
For this reason, the `drm-cli` has tracing extension that provides dipper information of the `drm-cli` execution.\
The tracing information includes technical info, such as call stuck, for the supported team to get dipper information on what's going on.

**Note!!!** tracing enabling can lead to performance issues on the host & the execution itself.\
Hence, it is best advised to enable it when requested by the support team.


## Content
- [Enable basic tracing](#elable-basic-tracing)
- [Enable specific trace flags](#enable-specific-trace-flags)
- [Examples](#examples)
- [Next steps](#next-steps)

## Enable basic tracing
Enabling basic tracing is very easy to do, since all of the drm-cli utilities (`install.py`, `drm_deploy.py`, `drm_crypto.py` & `uninstall.py`) come with a built-in **"--trace"** option flag.\
To see all optional parameters, use the `-help` option.

When the tracing option flag is used, a trace file is created, in **trace** folder inside the utility's **log** folder.
The trace log file naming convention is:\
**{yyyy}_{MM}_{dd}_{HH}_{mm}_{ss}{utility name}.log**.

## Enable specific trace flags
In this version, the specific tracing flags feature is not yet developed.
To see the full list of version features, See [Features list](https://github.com/dband-drm/drm-cli/wiki/features-list).

Adding trace flag is very easy.\
Each utility's trace flags are configured within its configuration file.

**Note!!!** some entities share the configuration with other utilities.\
Such as `install.py` & `uninstall.py`, which share `install.config`.\
Also, `drm_deploy.py` & `drm_crypto.py` are sharing `drm_deploy.conig`.

To enable specific trace flag, add the following section to the utility trace file:
> "trace_flags": []

## Examples
### Run utility with basic trace turned on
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
