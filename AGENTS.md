# Agent guidance

`tmux-slay` is a command-line tool for managing tmux panes and sessions. The package is defined by the Nix flake.

## Development

- Load the `nix` skill before changing the flake or package definition.
- Keep destructive tmux actions explicit and test them only in a disposable tmux server/session.
- Do not run package installation or live tmux actions as part of validation.

## CI

- Before changing GitHub Actions, inspect the current guidance in `pschmitt/ci-workflows`. Use `@main` in every `uses:` reference to a shared workflow or action.
