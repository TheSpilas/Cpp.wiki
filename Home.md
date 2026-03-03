# Policy Engine Configuration

## Description

The RobinHood Policy Engine is a component of RBH4 whose purpose is to perform actions on storage based on policies previously defined by administrators.

Policies describe selection criteria that target specific storage elements using metadata attributes. When a policy is executed, the engine evaluates these criteria and applies the corresponding action to the matching entries.

This enables administrators to automate storage management tasks such as cleanup, archiving, data movement, logging, or custom processing within the RobinHood4 environment.

## Requirements

To use the RobinHood Policy Engine, the following components must be available and properly configured:

- A working RobinHood4 installation with its required dependencies.
- A supported storage backend by RBH4.
- Access to the target filesystem on which policies will operate.

The Policy Engine operates on metadata indexed by RBH4. Therefore, the filesystem must be properly synchronized before policies can be evaluated and executed reliably.

## Policy Engine Configuration File Structure

### Overview

A Policy Engine configuration file is a Python file that defines policies and file classes for the RobinHood Policy Engine. It must be loaded by the `rbh-policy` command or by the engine itself.

The configuration file contains three main elements:

1. **API import**: required to access the Policy Engine interface.
2. **Global configuration block**: defines engine-wide parameters.
3. **Policy and file class declarations**: specify rules, targets, and actions.

Users may also define additional Python functions, variables, or classes as needed, as long as they do not override elements provided by the Policy Engine (see [API Elements](#api-elements-do-not-redefine)).

### API Import

At the top of every configuration file, include the following line:

```python
from rbhpolicy.config.core import *
```

This import provides access to the Policy Engine API. It is mandatory; without it, the configuration cannot use the provided functions and classes.

### Global Configuration Block

The `config()` function defines the global configuration for the Policy Engine.
There can only be **one** global configuration block per file.

Example:

```python
config(
    filesystem = "rbh:posix:/mnt/data",
    database = "rbh:mongo:test",
    evaluation_interval = "5s"
)
```

Parameters:

- `filesystem`: URI of the **filesystem** to manage.
- `database`: URI of the **storage backend** where metadata is indexed.
- `evaluation_interval`: how often policies are evaluated.

### Fileclasses Declaration

A fileclass defines a set of files based on a combination of filters.
These file classes can be reused across multiple policies to avoid redundancy.

**Syntax:**

```python
declare_fileclass(
    name = "<class_name>",
    target = <filter_condition>
)
```

**Example:**

Define a file class for large, old files:

```python
declare_fileclass(
    name = "exemple_fileclass",
    target = (Size >= "10GB") & (LastAccess > "180d")
)
```

This file class matches all files that are larger than 10GB and were not accessed in the last 180 days.

### Policy Declaration

A policy defines a set of rules that determine how RobinHood should manage specific files. Each policy consists of mandatory fields and optional customization blocks.

**Syntax:**

```python
declare_policy(
    name = "<policy_name>",
    target = <fileclass_condition | expression>,
    action = <function_reference>,
    trigger = <trigger_condition>,
    parameters = {
        <optional_action_parameters>
    },
    rules = [
        Rule(
            name = "<rule_name>",
            condition = <fileclass_condition | expression>,
            action = <optional_override_action>,
            parameters = {
                <optional_override_parameters>
            }
        ),
        ...
    ]
)
```

#### Components of a Policy

Each policy declaration includes several key components.

##### `name` (mandatory)

A unique string identifier for the policy. Used to reference and manage the policy within the configuration and the CLI.

Example: `archive_large_files`

##### `target` (mandatory)

Defines the set of files to which the policy applies. This can be expressed as:

- A **fileclass reference**: `recent_files`
- A **combination of fileclasses** using logical operators:
  - Intersection: `recent_files & large_files`
  - Union: `temp_files | backup_files`
  - Negation: `~excluded_files`
- **File attribute conditions**: `(Size >= "10MB") & (LastAccess > "180d")`
- **Mixed expressions** combining both: `(Size >= "10MB") & (LastAccess > "180d") & recent_files`

##### `action` (mandatory)

Specifies the function or command to execute when the policy applies.

Choose from:

- **Predefined RobinHood API function**: `action = archive_files`
- **Custom Python function**: `action = my_custom_function`
- **Shell command** (with file path placeholder): `action = cmd("rbh_cleanup {}")`

The `{}` placeholder in command actions is replaced with the file path.

##### `trigger` (mandatory)

Condition under which the policy is automatically executed.

Common trigger types:

- **User-based**: `UserFileCount("user42") > 1_000_000`
- **System metrics**: `GlobalSizePercent > "90%"`
- **Scheduling**:
  - `Periodic("daily")` (run daily)
  - `Scheduled("2025-06-01 03:00")` (run at a specific time)

Advanced trigger options:

- **Multiple triggers**: provide as a list; the policy runs if **any** trigger is met.
- **Combined conditions**: combine trigger conditions with `&`.
- **Controlled execution**: use `ControlledTrigger(start=<expr>, stop=<expr>)` to gradually start and stop a policy based on thresholds.

##### `parameters` (optional)

A dictionary of key-value pairs passed to the action function. Specific parameters depend on the action being used.

Example:

```python
parameters = {
    "nb_threads": 5,
    "suspend_error_pct": "50%",
    "suspend_error_min": 1000,
    "rate_limit": {
        "max_count": 50,
        "period_ms": 1000
    }
}
```

##### `rules` (optional)

Apply different actions or parameters to specific subsets of the target.
Rules are evaluated in order, and the first matching rule is applied.

Each rule can contain:

- **`name`**: unique identifier for the rule.
- **`condition`**: subset filter using file attributes or fileclasses.
- **`action`** (optional): overrides the default policy action.
- **`parameters`** (optional): overrides the policy parameters.

#### Example: Cleanup Policy

```python
declare_policy(
    name = "cleanup",
    target = (Type == "file"),
    action = cmd("/usr/sbin/rbh_cleanup_trash.sh /tmp/scratch {}"),
    parameters = {
        "nb_threads": 5,
        "suspend_error_pct": "50%",
        "suspend_error_min": 1000,
        "rate_limit": {
            "max_count": 50,
            "period_ms": 1000
        }
    },
    trigger = Periodic("10m"),
    rules = [
        Rule(
            condition = User == "root" | User == "nfsnobody" | work | somegroup,
            action = None
        ),
        Rule(
            condition = (LastAccess > "60d"),
            action = None
        )
    ]
)
```

This policy defines file cleanup in the scratch filesystem by:

- Targeting all files.
- Executing `/usr/sbin/rbh_cleanup_trash.sh` with `{}` as the file path placeholder.
- Configuring parameters such as thread count, error suspension, and rate limiting.
- Automatically triggering every 10 minutes.
- Ignoring files owned by `root` or `nfsnobody`, as well as files in `work` or `somegroup` fileclasses.
- Cleaning up files older than 60 days based on last access.

## API Elements (Do Not Redefine)

The following elements are provided by `rbhpolicy.config.core` and should **never** be redefined in your configuration:

- `config()`: define global engine parameters.
- `declare_policy()`: declare new policies.
- `Rule`: define rules for policies.
- `declare_fileclass()`: declare reusable file classes.
- `cmd()`: define command actions.
- Entities (all names from `rbhpolicy.config.entities`):
  - `CreationDate`: condition on file creation date.
  - `DirCount`: condition on the number of entries in a directory.
  - `GID`: condition on group ID.
  - `Group`: condition on group name.
  - `IName`: condition on internal name.
  - `LastAccess`: condition on last access time.
  - `LastChange`: condition on last status change time.
  - `LastModification`: condition on last modification time.
  - `Name`: condition on the file/directory name.
  - `Path`: condition on the file path.
  - `Pool`: condition on storage pool.
  - `Size`: condition on file size.
  - `Type`: condition on file type (file, directory, symlink, etc.).
  - `UID`: condition on user ID.
  - `User`: condition on user name.
