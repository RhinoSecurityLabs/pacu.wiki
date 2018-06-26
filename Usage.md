# Usage

## Interacting with modules

* `ls` or `list` will list the available modules for the regions that were set in the current session.
* `search x` will search all modules and return modules that include `x` in their name.
* `help module_name` will return the applicable help information for the specified module.
* `run module_name` or `exec module_name` will run the specified module with its default parameters.
* `run module_name --regions eu-west-1,us-west-1` will run the specified module against the eu-west-1 and us-west-1 regions (for modules that support the --regions argument), regardless of what regions are set for the current session.

## Example Attack Paths