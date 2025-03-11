This page documents how to build historic versions of Gleam.



# v1.0.0

```
nix run --override-input gleam "github:gleam-lang/gleam?ref=v0.19.0" "github:vic/gleam-nix?ref=rust-1.75.0" -- --version
```

# v0.19.0 -> v1.0.0rc2

```
nix run --override-input gleam "github:gleam-lang/gleam?ref=v0.19.0" "github:vic/gleam-nix?ref=rust-1.75.0" -- --version
```
