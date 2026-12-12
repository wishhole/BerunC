# Portfolio + CMS (GitHub Pages)

1. Create a GitHub repo, upload all these files, then Settings > Pages > Deploy from branch `main`.
2. Edit `CNAME` to your domain. At your registrar add DNS: `A` records to 185.199.108.153 / .109.153 / .110.153 / .111.153 (or a CNAME `www` to `USERNAME.github.io`). Tick "Enforce HTTPS" in Pages.
3. Edit `admin/config.yml`: set `repo: USERNAME/REPO` and `site_url`.
4. Go to `yourdomain.com/admin`, sign in with GitHub (a Personal Access Token with Contents read/write on this repo), and add works or products. Each save commits to GitHub and the site updates in about a minute.
5. To sell: create the product on Gumroad, Lemon Squeezy, Ko-fi or a Stripe Payment Link, paste its URL in "Buy link".
