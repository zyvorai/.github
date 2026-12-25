# zyvorai organization profile

GitHub shows this content on **[github.com/zyvorai](https://github.com/zyvorai)** when published to the **`zyvorai/.github`** repository as `profile/README.md`.

This is **separate** from **[zyvorai/zyvor-transiva](https://github.com/zyvorai/zyvor-transiva)** `README.md`, which stays technical.

## Publish

```bash
cd zyvor-org-profile   # or your local clone of zyvorai/.github
git add profile/
git commit -m "Update organization profile README"
git push
```

If the repo doesn't exist yet:

```bash
gh repo create zyvorai/.github --public --description "Zyvor AI Labs GitHub organization profile" --source=. --remote=origin --push
```

## License

**Free, with no order** ([Zyvor Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.
