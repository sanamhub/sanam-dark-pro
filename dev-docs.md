# Packaging and publishing

Needs Node 24. Raise `version` in `package.json` and add a `CHANGELOG.md` entry first.

```sh
npx @vscode/vsce@4.1.1 package
npx @vscode/vsce@4.1.1 login sanam
npx @vscode/vsce@4.1.1 publish
```
