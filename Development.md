# Development Dependencies

This project makes use of [GoLang](https://golang.org), and [MISE](https://mise.jdx.dev/) for developer dependency management.

If you already have MISE installed on your machine, running `mise install` from the project directory should pull down all the development dependencies.

`mise r` also presents a menu of helpful shortcuts.

## Upgrading Dev Dependencies

All project dependencies can be upgraded using the following:

```
mise run upgrade-deps
```

Note: The sqlite library has a fragile relationship to the libc library and requires separate/manual updating.

# DevContainer

If you are using VSCode and have Docker/DevContainer support.  Getting up and running quickly should be trivial!

# Go Version

This project tracks the latest GoLang release.  If there is ever a need to pin it to a specific version...

* Development environments / DevContainers are defined in `mise.toml`
* Releases are defined by `.github/workflows/release.yml` 

# Testing Upgrades

Testing the in-app upgrade mechanism is fairly easy by forcing specific build numbers with `go build`.

```
go build -ldflags "-X main.version=0.1.10" -o execute-sync ./src && ./execute-sync upgrade
```

# Releases
Releases builds (binaries and docker) automatically trigger when new tags are pushed to main.  Release notes are automatically created based on commit messages.

```
VERSION=0.1.20 mise run release
```
