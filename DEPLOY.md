# Deploying this portfolio to GitHub Pages

You have two ways to do this. **Option A (web browser, no commands)** is the easiest — start there if you're not comfortable with the terminal. **Option B (git command line)** is for when you want to update the site regularly.

Your final URL will be: **https://shriramkv.github.io**

> This works because the repo is named exactly `shriramkv.github.io` (your username + `.github.io`). GitHub treats that special repo as your personal site at the root domain.

---

## Option A — Upload in the browser (easiest)

1. Go to https://github.com/new
2. **Repository name:** type `shriramkv.github.io` exactly (all lowercase, matching your username).
3. Set it to **Public**. (GitHub Pages needs Public on free accounts.)
4. Do **not** add a README (you already have one). Click **Create repository**.
5. On the new empty repo page, click **uploading an existing file**.
6. Drag in **`index.html`**, the **`assets`** folder, `README.md`, and `.nojekyll`.
7. Scroll down, click **Commit changes**.
8. Go to the repo's **Settings → Pages** (left sidebar).
9. Under **Build and deployment → Source**, choose **Deploy from a branch**.
10. Set branch to **`main`** and folder to **`/ (root)`**, then **Save**.
11. Wait 1–2 minutes, then visit **https://shriramkv.github.io**. Done.

To update later: open the repo, click `index.html`, hit the pencil ✏️ icon, edit, and commit — or re-upload the file.

---

## Option B — Git command line (for regular updates)

Make sure git is installed (`git --version`). Then, inside the folder that contains `index.html`:

```bash
# 1. Start a repo
git init
git branch -M main

# 2. Stage and commit everything
git add .
git commit -m "Launch portfolio"

# 3. Connect to the GitHub repo you created (Option A steps 1-4, but skip the upload)
git remote add origin https://github.com/shriramkv/shriramkv.github.io.git

# 4. Push
git push -u origin main
```

Then do **Settings → Pages** (steps 8–11 above) once. After that, every update is just:

```bash
git add .
git commit -m "Update portfolio"
git push
```

### First push asks for a password?

GitHub no longer accepts your account password on the command line. When prompted for a password, paste a **Personal Access Token** instead:

1. Go to https://github.com/settings/tokens → **Generate new token (classic)**.
2. Give it `repo` scope, generate, and copy it.
3. Use your username and paste the token as the password.

(Or install [GitHub CLI](https://cli.github.com/) and run `gh auth login` once to skip tokens entirely.)

---

## Optional: custom domain (e.g. shriramvasudevan.com)

1. Buy the domain from any registrar.
2. Add a file named `CNAME` (no extension) to the repo containing just your domain, e.g.:
   ```
   shriramvasudevan.com
   ```
3. At your registrar, add DNS records pointing to GitHub Pages:
   - Four `A` records for the apex domain → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - One `CNAME` record for `www` → `shriramkv.github.io`
4. In **Settings → Pages → Custom domain**, enter your domain and enable **Enforce HTTPS**.

---

## Troubleshooting

- **404 after deploy:** wait a few minutes; the first build is slow. Confirm the repo is named exactly `shriramkv.github.io` and is Public.
- **Site loads but looks unstyled:** make sure `.nojekyll` is present (it stops GitHub from trying to process the site with Jekyll).
- **Social preview image missing:** confirm `assets/og-cover.png` uploaded. The link preview may cache for a while; test with https://www.opengraph.xyz/.
- **Old version showing:** hard-refresh (Ctrl/Cmd + Shift + R); browsers cache aggressively.
