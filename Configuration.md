Configuration for centralized relay can be done using the cli or the config file. The config file is located at `~/.centralized-relay/config.yaml` and is created when the cli is run for the first time. The config file is a yaml file and can be edited using any text editor.

Commands to configure the centralized relay using the cli are as follows:

```bash
centralized-relay config init [flags]

Flags:
  --config string   The path to config file. (default is $HOME/.centralized-relay/config.yaml)
```

Show the current configuration

```bash
centralized-relay config show [flags]

Flags:
  --config string   The path to config file. (default is $HOME/.centralized-relay/config.yaml)
```

This command will create the config file if it does not exist.

The examples config and can be found on the [here](https://github.com/icon-project/centralized-relay/blob/main/docs/config.md) page.

Chain specific files can be located [example](https://github.com/icon-project/centralized-relay/blob/main/example) directory.
