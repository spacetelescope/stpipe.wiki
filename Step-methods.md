# Inventory of methods for creating and running steps

## Creating steps

Column key:

- **Selects subclass**: Does the method attempt to select the correct `Step` subclass based on arguments or config file contents?
- **Runs step**: Does the method run the step before returning?
- **CRDS pars**: Does the method incorporate parameters from CRDS pars files?
- **Config input**: Does the method accept a path to a user config?
- **Override parameters**: Does the method support overriding parameters on an individual basis?
- **Override style**: If parameter overrides are supported, are they passed as standard keyword arguments or CLI-style arguments?

| Method | Selects subclass | Runs step | CRDS pars | Config input | Override parameters | Override style | Notes |
| ------ | ----------------| --------- |---------- |------------- | ------------------- | -------------- | ----- |
| \_\_init\_\_        | ✗ | ✗ | ✗ | ✗ | ✓ | keyword | Accepts a `config_file` argument but does not apply parameters from it. |
| call                | ✗ | ✓ | ✓ | ✓ | ✓ | keyword | User config file passed as keyword argument.  Config file's `class` field ignored. |
| from_cmdline        | ✓ | ✓ | ✓ | ✓ | ✓ | CLI     | Selects Step subclass based on config `class` field or class name argument. |
| from_config_file    | ✓ | ✗ | ✗ | ✓ | ✗ |         | Selects Step subclass based on config `class` field. |
| from_config_section | ✗ | ✗ | ✗ | ✓ | ✗ |         | Probably not intended to be part of the public API. |

## Running steps

Column key:

- **Creates step**: Does the method create the `Step` instance before running it?

| Method | Creates step | Notes |
| ------ | ------------ | ----- |
| \_\_call\_\_ | ✗ | Alias for `run`. |
| call | ✓ | Python API only (not used by CLI code). |
| from_cmdline | ✓ | The `strun` script is a thin wrapper around this method. |
| process | ✗ | Subclass implementation method.  Not intended to be called directly by general users. |
| run | ✗ | Eventually called by any method that needs to run the step. |
