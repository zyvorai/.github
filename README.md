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

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Source-available under the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
