# rt
rust template

[![rust pipeline](https://github.com/hrls/rt/actions/workflows/rust.yml/badge.svg)](https://github.com/hrls/rt/actions/workflows/rust.yml)

```shell
printf 'package name: ' && head -n 1 | read package \
    && git clone -- git@github.com:hrls/rt.git $package \
    && cd $package \
    && cargo init --name $(basename $PWD) --bin -- $PWD \
    && cargo test \
    && cargo run
```
