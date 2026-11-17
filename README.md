# Joyful Bits

Landing page for **madewithjoyfulbits.com**, a static site for GitHub Pages. There is no build step.

| File | Purpose |
|---|---|
| `index.html` | The whole page, with its CSS inlined. |
| `favicon.svg` | The 3×3 "bits" mark, which is also a face. |
| `CNAME` | Tells GitHub Pages the custom domain. |
| `.nojekyll` | Serves the files as they are, without Jekyll. |

## Preview locally

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## Going live (not done yet)

1. Create a GitHub repo and push `main` to it.
2. In the repo, go to **Settings → Pages → Deploy from branch `main` / root**.
3. At the DNS registrar, add `A` records for the apex domain pointing to GitHub Pages
   (185.199.108.153, .109.153, .110.153, .111.153) and a `CNAME` record for `www` pointing to `<user>.github.io`.
4. Back in **Settings → Pages**, turn on **Enforce HTTPS** once the certificate has been issued.
5. Set up `hello@madewithjoyfulbits.com` before launch, or change the mailto link. The page already links to that address.
