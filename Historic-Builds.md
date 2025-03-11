This page documents known commands used to build historic versions of Gleam.


# v1.4.0 -> v1.9.1

```
nix run --override-input gleam github:gleam-lang/gleam/v1.4.0 github:vic/gleam-nix/rust-1.85.0 -- --version
```

# v1.0.0 -> v1.3.0

```
nix run --override-input gleam github:gleam-lang/gleam/v1.0.0 github:vic/gleam-nix/rust-1.75.0 -- --version
```

# v0.19.0 -> v1.0.0rc2

```
nix run --override-input gleam github:gleam-lang/gleam/v0.19.0 github:vic/gleam-nix/rust-1.75.0 -- --version
```
