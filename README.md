# addlicense

The program ensures source code files have copyright license headers
by scanning directory patterns recursively.

It modifies all source files in place and avoids adding a license header
to any file that already has one.

addlicense requires go 1.16 or later.

## install

    go install github.com/google/addlicense@latest

## usage

    addlicense [flags] pattern [pattern ...]
    addlicense [flags] -assume-filename name -

    -assume-filename  name used to select the license header for standard input
    -c      copyright holder (default "Google LLC")
    -check  check only mode: verify presence of license headers and exit with non-zero code if missing
    -f      license file
    -ignore file patterns to ignore, for example: -ignore **/*.go -ignore vendor/**
    -l      license type: apache, bsd, mit, mpl (default "apache")
    -s      Include SPDX identifier in license header. Set -s=only to only include SPDX identifier.
    -v      verbose mode: print the name of the files that are modified
    -y      copyright year(s) (default is the current year)

The pattern argument can be provided multiple times, and may also refer
to single files.  Directories are processed recursively.

For example, to run addlicense across everything in the current directory and
all subdirectories:

    addlicense .

The `-ignore` flag can use any pattern [supported by
doublestar](https://github.com/bmatcuk/doublestar#patterns).

To process a single file in a pipeline, pass `-` as the only input and
use `-assume-filename` to choose the comment style and apply ignore patterns.
For example, to format a Python script without creating a temporary file:

    addlicense -assume-filename script.py - < input.py > output.py

The assumed file is never opened. Ignored, unsupported, generated and
already licensed input passes through unchanged. With `-check`, only the
assumed name is printed if the header is missing, and the command exits
with status 1. Use `./-` to refer to a file literally named `-`.

## Running in a Docker Container

The simplest way to get the addlicense docker image is to pull from GitHub
Container Registry:

```bash
docker pull ghcr.io/google/addlicense:latest
```

Alternately, you can build it from source yourself:

```bash
docker build -t ghcr.io/google/addlicense .
```

Once you have the image, you can test that it works by running:

```bash
docker run -it ghcr.io/google/addlicense -h
```

Finally, to run it, mount the directory you want to scan to `/src` and pass the
appropriate addlicense flags:

```bash
docker run -it -v ${PWD}:/src ghcr.io/google/addlicense -c "Google LLC" *.go
```

## Running with pre-commit

This is the official [pre-commit hook](https://pre-commit.com/) for addlicense.

Activate by adding it to your `.pre-commit-config.yaml`:

```bash
repos:
- repo: https://github.com/google/addlicense
  rev: <latest tag>
  hooks:
  - id: addlicense
    args: [ "-c", "Company, Inc", "*.go" ]
```

## license

Apache 2.0

This is not an official Google product.
