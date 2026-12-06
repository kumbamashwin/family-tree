# Telugu Family Tree — కుటుంబ వృక్షం

A family tree that names every relation in Telugu and English (Amma, Nanna, Attamma, Mamayya, Bava, Vadina…).
Relatives open it in any browser — no account, no sign-in, nothing to install.

## One-time setup (about 5 minutes)

1. **Create a repository** on GitHub, for example `family-tree`.
   GitHub Pages is free only for **public** repositories, so anyone who has the link can open the tree.
   The page asks search engines not to list it, but share the link only with family.
2. **Upload `index.html`** (this folder's file): repository → **Add file → Upload files** → commit.
3. **Turn on Pages**: repository → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → **Save**.
   After a minute your link is `https://<your-user-name>.github.io/family-tree/`.
4. **Make a publishing token** (so the app can save the tree for you):
   GitHub → your photo → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
   - Repository access: **Only select repositories** → `family-tree`
   - Permissions → Repository permissions → **Contents: Read and write**
   - Copy the token (starts with `github_pat_`).
5. Open your link, then **Family file → Publish to GitHub**: your user name and repository are filled in; paste the token and press **Save GitHub details**.
   The token stays only in that browser.

## Everyday use

- **Build the tree**: Family file → *Start a new family*, then tap any card and fill in Father, Mother, Brothers, Sisters, Wife/Husband, Sons, Daughters. Type a name — people already in the tree pop up first.
- **Publish**: when you change something, the yellow **Publish** button appears. Press it; relatives see the update within a minute or two. (It saves the tree as `family.json` in your repository.)
- **Share**: press **Share with family** → *Open in WhatsApp* sends a ready message with the link in English and Telugu.
- **Relatives**: open the link, tap their own card → **This is me**, and the whole tree is labelled the way they call everyone.
- **When a relative adds people**: they press **Send my changes** and WhatsApp you the copied text. You paste it in **Family file → Restore from pasted text**, check it, and press **Publish**.

## No token? Upload by hand

Press **Family file → Download family.json**, then upload that file to the repository (Add file → Upload files), replacing the old one.

## Backups

Every change is a commit to `family.json`, so GitHub keeps the full history. You can also use **Family file → Copy backup text** at any time.
