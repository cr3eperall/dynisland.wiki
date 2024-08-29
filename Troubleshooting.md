# Troubleshooting

## Get more logs verbosity

`RUST_LOG` can be `trace`, `debug`, `info`, `warn` or `error`, for more information, see [env_logger](https://docs.rs/env_logger/latest/env_logger/#enabling-logging)

```bash
RUST_LOG=debug dynisland daemon -n
```

## dynisland lags or consumes too much RAM

Try changing the `GSK_RENDERER` environment variable, you can use `GSK_RENDERER=help` to show the available options
```base
GSK_RENDERER=opengl dynisland daemon -n
```