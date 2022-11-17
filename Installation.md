# Using [Coursier](https://get-coursier.io)

```
cs install --contrib sclin
```

# Prebuilt Executable

Requires JRE/JDK 11+.

Download the [latest executable JAR from releases](https://github.com/molarmanful/sclin/releases) and place it on your `$PATH`. Verify that it works with `sclin --help`.

# Building from Scratch

Clone this repo, `cd` into it, and run `./mill sclin.assembly` (use `mill.bat` instead of `mill` if on Windows). The built JAR can be found at `out/sclin/assembly.dest/out.jar`. Verify that it works with `sclin --help`.

`mill` will automatically download the necessary JRE/JDK dependencies, but as a guideline more recent JRE/JDK versions are preferred.