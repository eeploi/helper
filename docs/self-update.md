# Self-update

```bash
sudo eeploi-helper self-update 1.1.0
```

1. Checks the version is a plain `x.y.z`, and newer than the installed one (compared by number: `1.0.10` is newer than `1.0.9`). The same or an older version is refused.
2. Downloads `eeploi-helper` and `eeploi-helper.minisig` of that release from GitHub.
3. Checks the signature with the key built into the running helper. Only a prehashed signature is accepted (`minisign -V -H`), a legacy one is refused. A bad signature changes nothing.
4. Checks the new file with `bash -n`, and that its `--version` is the one you asked for.
5. Installs it as root, mode `755`, in one move.

Going back, or installing the same version again, is not possible: an older release may still have a bug a newer one fixed. The sudo rule never changes: it names the path, not the content.
