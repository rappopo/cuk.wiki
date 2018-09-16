These are task schedulers that only run if you have [CUK Task](https://github.com/rappopo/cuk-task) installed:

## core:clearTmpDir

A built-in [Task Scheduler](https://github.com/rappopo/cuk-task) ([wiki](https://github.com/rappopo/cuk-task/wiki)) that runs periodically to clear your temporary directory from old files.

You can change its settings through the config file in `<data-dir>/config/core.json` as described in [Install & setup](Install-&-Setup).

#### Settings

- `maxAge`: how long is a file considered to be old enough to trash. Enter value in unit of time. Defaults to 24h.
- `exclude`: exclude files or directories related to temp directory. Files/directories will be excluded if they match `<dir/or/file>*` pattern.

