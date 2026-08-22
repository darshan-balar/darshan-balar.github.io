# darshan-balar.github.io

Freelance portfolio site. Single static `index.html`, no build step.

## Deploy to GitHub Pages

GitHub Pages serves a repo named exactly `<username>.github.io` at
`https://<username>.github.io` from the default branch root.

```bash
# 1. Create a PUBLIC repo on github.com named:  darshan-balar.github.io
#    (must match your GitHub username exactly)

# 2. From this folder:
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/darshan-balar/darshan-balar.github.io.git
git push -u origin main
```

Then: repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `/ (root)`.
Live in ~60 seconds at https://darshan-balar.github.io

## Custom domain (do this once you buy one)

1. Buy e.g. `darshanbalar.dev` (Namecheap / Cloudflare / Porkbun, ~₹800–1500/yr)
2. At your DNS provider add:
   - `A` @ → `185.199.108.153`
   - `A` @ → `185.199.109.153`
   - `A` @ → `185.199.110.153`
   - `A` @ → `185.199.111.153`
   - `CNAME` www → `darshan-balar.github.io`
3. Create a file named `CNAME` in this repo containing one line: `darshanbalar.dev`
4. Repo → Settings → Pages → Custom domain → enter it → tick **Enforce HTTPS**

## Things to edit before going live

Search `index.html` for `✏️ EDIT`:

- [ ] Booking link — sign up at cal.com (free), create a 30-min event, paste the URL (2 places)
- [ ] Confirm GitHub handle in the contact section
- [ ] Decide which email to publish

## Updating

Edit `index.html`, then `git add -A && git commit -m "..." && git push`. Live in under a minute.
