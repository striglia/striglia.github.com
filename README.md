# Locally Optimal

Technical thoughts from a leadership minded IC.

Built with [Hugo](https://gohugo.io/) and the [hugo-theme-flat](https://github.com/leafee98/hugo-theme-flat) theme. Hosted on GitHub Pages at [locallyoptimal.com](https://locallyoptimal.com).

## Setup

```bash
# Clone this repo (with theme submodule)
git clone --recurse-submodules git@github.com:striglia/striglia.github.com.git
cd striglia.github.com

# Run locally
hugo server --buildDrafts

# Build for production
hugo --minify
```

## Deployment

Pushes to `main` automatically build and deploy via GitHub Actions. See `.github/workflows/hugo.yml`.

## DNS setup for locallyoptimal.com

Point your domain at GitHub Pages:

```
# A records (apex domain)
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153

# CNAME record
www -> striglia.github.io
```

Then in the repo's Settings > Pages, set the custom domain to `locallyoptimal.com` and enable "Enforce HTTPS".
