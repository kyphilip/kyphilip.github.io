# kyphilip.com

Author website for K Y Philip. It's plain HTML and CSS with no build step: everything that goes online is in `site/`. A GitHub Action publishes that folder to GitHub Pages on every push to `main`.

```
site/
  index.html             the whole site: book, praise, leave a comment, Ghalib interlude, about
  thanks.html            shown after someone sends a comment
  404.html               "Wrong turn" page (GitHub Pages uses it automatically)
  assets/css/style.css
  assets/js/main.js      mobile menu, form sending, scroll fade-ins
  assets/img/            cover.jpg, author.jpg, og-image.jpg (link preview), favicon.svg
.github/workflows/pages.yml   deploys site/ to GitHub Pages
```

## 1. Where it lives

- **Repo:** [kyphilip/kyphilip.github.io](https://github.com/kyphilip/kyphilip.github.io), in the `kyphilip` organization. It's public, as GitHub Pages needs on the free plan.
- **Live now at:** https://kyphilip.github.io/
- **Pages source:** GitHub Actions (*Settings → Pages*). Every push to `main` redeploys `site/`. Watch progress in the *Actions* tab.

## 2. Add the custom domain (once DNS is set up)

Do this after the DNS records below are in place. Once a custom domain is set, kyphilip.github.io redirects to it, so setting it early makes the site unreachable until DNS works.

- In the repo: **Settings → Pages → Custom domain**, enter `www.kyphilip.com`, and save.
- Or from the command line:

```bash
gh api -X PUT repos/kyphilip/kyphilip.github.io/pages -f cname=www.kyphilip.com
```

## 3. Point kyphilip.com at GitHub (Namecheap)

1. Log in to Namecheap → **Domain List**. Check that **kyphilip.com hasn't expired and has auto-renew on**, since it was bought years ago. Then click **Manage**.
2. On the **Domain** tab, under **Nameservers**, make sure it says **Namecheap BasicDNS**. If it shows "Custom DNS", switch it and save.
3. Open the **Advanced DNS** tab. Under **Host Records**, delete Namecheap's defaults: usually a `CNAME Record` for `www` pointing at `parkingpage.namecheap.com`, and a `URL Redirect Record` for `@`.
4. Click **Add New Record** for each of these, leaving TTL on **Automatic**:

| Type          | Host  | Value |
|---------------|-------|-------|
| A Record      | `@`   | `185.199.108.153` |
| A Record      | `@`   | `185.199.109.153` |
| A Record      | `@`   | `185.199.110.153` |
| A Record      | `@`   | `185.199.111.153` |
| CNAME Record  | `www` | `kyphilip.github.io.` |
| AAAA Record   | `@`   | `2606:50c0:8000::153` *(optional, IPv6)* |
| AAAA Record   | `@`   | `2606:50c0:8001::153` *(optional)* |
| AAAA Record   | `@`   | `2606:50c0:8002::153` *(optional)* |
| AAAA Record   | `@`   | `2606:50c0:8003::153` *(optional)* |

5. Click the green tick to save each row. Then set the custom domain (step 2). GitHub sends `kyphilip.com` to `www.kyphilip.com`.

Namecheap changes usually show up within 30 minutes, though they can take longer. To check from a terminal:

```bash
dig +short www.kyphilip.com
```

It should print `kyphilip.github.io.` and the four `185.199.x.153` addresses. Once **Settings → Pages** shows the DNS check passing, tick **Enforce HTTPS**. The certificate can take up to an hour to be issued.

Recommended: verify the domain under the **kyphilip organization's Settings → Pages → Add a domain**. GitHub gives you a TXT record (host like `_github-pages-challenge-kyphilip`) to add the same way in Advanced DNS. It stops anyone else from claiming kyphilip.com on GitHub.

## 4. The comment form (Formspree, free)

GitHub Pages can't receive form submissions, so the "Leave a comment" form sends through [Formspree](https://formspree.io) to the email on that Formspree account. Comments are private: they aren't shown on the site. The free plan allows 50 submissions a month.

- The form's endpoint is `https://formspree.io/f/xnpvzlko` (the form named **Note** in Formspree), set in its `action` in `site/index.html`.
- If the form settings offer a domain restriction, set it to `www.kyphilip.com`, so it only accepts submissions from the site.
- To check it, send a test comment from the live site. If Formspree shows its own captcha or thank-you page instead of the site's, the submission still went through.
- The old **Pre-order** form (`xrpklrwa`) is no longer used by the site. Keep it in Formspree until every pre-order has been delivered, since it holds the buyers' details.

## 5. Updating the site

Edit the files, then:

```bash
git add .
git commit -m "Describe the change"
git push
```

The site redeploys automatically within a minute or two. To preview first:

```bash
python3 -m http.server 8080 --directory site
```

Then open http://localhost:8080. The form only sends from the live site.

## Still to do

- [ ] **Once Amazon lists the book:** add a "Buy on Amazon" button to the hero and the "At a glance" box in `index.html`, and remove "Coming soon" from the hero.
- [ ] **Other writing (hidden for now):** the "Before the book" section is in `index.html` with the `hidden` attribute. To use it, add the old blog's address and a few favourite pieces, remove `hidden`, and add a "Writing" link back to both navs.

## Design notes

- Fonts: Cormorant Garamond (headings), Source Serif 4 (body), Noto Nastaliq Urdu (the Ghalib line only, subset to just those characters so it loads fast). All from Google Fonts.
- Colours are CSS variables at the top of `style.css`: a soft sky-grey background (picked up from the cover's sky), deep ink, a terracotta accent, and a night-blue for the Ghalib band and footer.
- The dashed "road marking" before each section label is a nod to the road running through the bio.
