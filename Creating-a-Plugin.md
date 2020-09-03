Defining a plugin
=================

Plugins are defined in `plugins.yaml`. Each entry in the YaML file
defines a plugin except for the reserved `default` behavior. Each plugin
requires a `description` field which is displayed in the vProfiler
`-–help` message. Optional fields include `params`, `cmds`,
`supported_distros`, and `also_run`.

The `params` field must be set to a list of keyword parameters to be
used in the `cmds` commands defined. Using all capital letters to define
these parameters is recommended to make it clear when they are used. All
parameters are required. Any mention of the parameters in the commands
will be replaced in a single pass with the arguments supplied by the
user.

The `cmds` field must be set to a list of bash commands to run. These
should be simple commands that run another script file (bash, python,
etc.) located in the `plugins` directory.

The `supported_distros` field defines a list of distributions
that the plugin should be run on. Any distribution not in the list of
supported distributions will not run the plugin. If the field is not
present, the plugin runs on all distributions by default. The Linux
distribution of the machine running is determined using (1)
`distro.linux_distribution()` or (2) `platform.linux_distribution()`
since different linux distributions support different packages.
Currently for a plugin to work, the distribution name must be a perfect
match. For the most common distributions on Azure the names are: Ubuntu,
Red Hat Enterprise Linux, Debian GNU/Linux, CentOS Linux, SLES.

The `also_run` field is used to create \"meta-plugins\", or plugins that
run other plugins. The field must be set to a dictionary of other
plugins that will be activated when the meta-plugin is activated. The
plugin values in the dictionary must either be `True` or a list of
associated parameters. A meta-plugin can also function as a regular
plugin if both the `also_run` and `cmds` fields are set. `also_run` 
should only list plugins that have already been defined earlier in the 
plugin list to ensure that the full dependency tree is activated.

The `default` behavior plugin must be set to a dictionary of plugins
that will run if no flags are set by the user. Each plugin in the
dictionary must be set to either \"True\" or a list of associated
parameters (Exactly as required by the `also_run` field).

Plugins are run in the order that they are defined if using Python 3.6+.
Order is not guaranteed at this time if using an older version of
python.


## Example

``` YAML
plugin-name:
    description: "this message will be displayed in --help menu"
    message: "this message will be displayed when the plugin starts running"
    supported_distros:
        - Ubuntu
        - Red Hat Enterprise Linux
        - Debian GNU/Linux
        - CentOS Linux
        - SLES
    also_run:
        plugin-without-params: True
        plugin-with-params:
            - param1
            - param2
    params:
        - NUM
        - URL
    cmds:
        - bash script.sh NUM
        - python3 script.py NUM URL

default:
    plugin-without-params: True
    plugin-name:
        - 7
        - "https://github.com"
```

Plugin Design Principles
========================
1. Do not modify the system.
2. Ask for user consent before collecting sensitive information.
3. Minimize dependencies on other plugins and maintain modularity.
4. Do error checking. Handle errors gracefully. Help the user understand what went wrong.