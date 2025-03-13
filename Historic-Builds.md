This page documents known commands used to build historic versions of Gleam.

###### Running any gleam version with any rust release.

You can override the inputs of both `gleam` and `rust-manifest` to any version you might need.
Just replace `v1.9.1` with any Gleam commit,branch,release. And `1.85.0` with any stable rust version.

```bash
nix run github:vic/gleam-nix \
   --override-input gleam github:gleam-lang/gleam/v1.9.1 \
   --override-input rust-manifest file+https://static.rust-lang.org/dist/channel-rust-1.85.0.toml \
   -- --version
```


------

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
