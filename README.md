# fgrep

A tiny Rust CLI that recursively searches a directory and prints every path whose name contains a pattern, with the match highlighted in green.

```shell
$ fgrep handler
./src/handler.rs

$ fgrep -i CLI src
src/cli.rs
```

## Install

Requires [Rust & Cargo](https://www.rust-lang.org/tools/install) and Python 3.

```bash
python3 install.py
```

This builds a release binary, copies it to `~/.local/bin`, and adds that directory to your `PATH`. To build manually: `cargo build --release`.

## Usage

```
fgrep <PATTERN> [PATH] [-i]
```

| Argument / Option     | Description                 | Default |
| --------------------- | --------------------------- | ------- |
| `<PATTERN>`           | Text to search for in paths | —       |
| `[PATH]`              | Directory to search         | `.`     |
| `-i`, `--ignore-case` | Case-insensitive matching   | off     |
| `-h`, `--help`        | Print help                  | —       |
