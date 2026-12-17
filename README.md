# kyphilip.com

Author website for K Y Philip. It's plain HTML and CSS with no build step: everything that goes online is in `site/`. A GitHub Action publishes that folder to GitHub Pages on every push to `main`.

```
site/
  index.html             the whole site: book, pre-order, Ghalib interlude, about, leave a note
  thanks.html            shown after someone sends a note
  preorder-thanks.html   shown after someone confirms a pre-order payment
  404.html               "Wrong turn" page (GitHub Pages uses it automatically)
  assets/css/style.css
  assets/js/main.js      mobile menu, form sending, Copy buttons, scroll fade-ins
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

## 4. Connect the two forms (Formspree, free)

GitHub Pages can't receive form submissions, so the "Leave a note" and pre-order forms send through [Formspree](https://formspree.io). Its free plan covers both forms, with 50 submissions a month in total.

1. Sign up at formspree.io with **Dad's email**, since submissions go to the account's email, and confirm the address from the email Formspree sends. Or use your own account and add his as a linked email.
2. Create two forms, **Note** and **Pre-order**. Each shows an endpoint like `https://formspree.io/f/abcdwxyz`.
3. Put the endpoints in the two forms' `action` in `site/index.html`. Done: pre-order is `https://formspree.io/f/xrpklrwa` and note is `https://formspree.io/f/xnpvzlko`.
4. If the form settings offer a domain restriction on Dad's plan, set it to `www.kyphilip.com`, so the forms only accept submissions from the site.
5. Send a test note and a test pre-order from the live site, then check they arrive. If Formspree shows its own captcha or thank-you page instead of the site's, the submission still went through: the site falls back to Formspree's page whenever Formspree asks for an extra step.

Notes on the free plan: no file uploads, so the pre-order form asks for the transaction ID, and people who prefer to send a screenshot are pointed to Dad's email. The site sends the forms in the background and shows its own thank-you pages, which avoids Formspree's paid redirect feature.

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

Then open http://localhost:8080. The forms only send from the live site.

## Still to do

- [ ] **After 25 December:** change the pre-order section to the regular price and how to buy. Search `index.html` for `US$2`, `₹199`, `Pre-order`, `25 December` and `Paperback`.
- [ ] **Other writing (hidden for now):** the "Before the book" section is in `index.html` with the `hidden` attribute. To use it, add the old blog's address and a few favourite pieces, remove `hidden`, and add a "Writing" link back to both navs.
- [ ] **Optional:** a UPI QR code from Dad's payments app (most apps have "My QR"). Save it as `site/assets/img/upi-qr.png`, and it can go beside the UPI ID for people paying from a laptop.

## Design notes

- Fonts: Cormorant Garamond (headings), Source Serif 4 (body), Noto Nastaliq Urdu (the Ghalib line only, subset to just those characters so it loads fast). All from Google Fonts.
- Colours are CSS variables at the top of `style.css`: a soft sky-grey background (picked up from the cover's sky), deep ink, a terracotta accent, and a night-blue for the Ghalib band and footer.
- The dashed "road marking" before each section label is a nod to the road running through the bio.
