# tree-sitter-tmux

[![CI](https://github.com/grammar-grove/tree-sitter-tmux/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-tmux/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for tmux, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [Freed-Wu/tree-sitter-tmux](https://github.com/Freed-Wu/tree-sitter-tmux) and detached from its fork network. Upstream changes are
merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Limitations

- Commands, and the arguments of `if-shell`, menus and popups, are not parsed inside quoted strings: a quoted command is one
  string, so that it can hold any quoting. Query injections can parse `shell` contents.
- A quoted command that is itself split into several quoted parts (`'bind -T copy-mode-vi 'y' send'`) is an error: joining
  parts is supported in arguments, not where a command is expected.
- Only the commands and aliases listed in `grammar.js` are known. tmux also accepts any unambiguous prefix of a command
  name; other prefixes are errors.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.
