# Noctalia config export

`noctalia-config.toml` is a snapshot of the merged user config exported with:

```sh
noctalia config export --credentials omit > noctalia/noctalia-config.toml
noctalia config validate noctalia/noctalia-config.toml
```

It reflects the config in use at export time. After changing Noctalia settings
via the GUI, re-run both commands and commit the update.
