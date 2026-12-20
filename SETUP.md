# GitHub profile setup

## Publish this as your GitHub profile

1. Create a **public** GitHub repository named exactly `RayGirl` under the `RayGirl` account.
2. Extract this ZIP file.
3. Open a terminal inside the extracted `RayGirl` folder.
4. Run:

```bash
git init
git add -A
git commit -m "Create GitHub profile"
git branch -M main
git remote add origin https://github.com/RayGirl/RayGirl.git
git push -u origin main
```

If `origin` already exists, update it instead:

```bash
git remote set-url origin https://github.com/RayGirl/RayGirl.git
```

If the GitHub repository already contains commits, do not force-push. Fetch or pull the existing history and resolve any conflict first.

## Important

GitHub displays the `README.md` from a public repository whose name exactly matches the account username. Hidden configuration files such as `.gitignore` and `.github/FUNDING.yml` are included when you use `git add -A`.
