# Private Memo Box Website

Official website, support page, privacy policy, and terms for Private Memo Box.

## Pages

- `index.html`
- `support.html`
- `privacy.html`
- `terms.html`
- `app-ads.txt`

## GitHub Pages

1. Create or update the GitHub Pages repository.
2. Upload all files in this folder.
3. Open repository Settings.
4. Go to Pages.
5. Set Source to `Deploy from a branch`.
6. Select `main` and `/root`.
7. Save.

After publishing, use these URLs in App Store Connect:

- Support URL: `https://iori1116.github.io/private-memo-box-site/support.html`
- Privacy Policy URL: `https://iori1116.github.io/private-memo-box-site/privacy.html`
- Terms of Use URL: `https://iori1116.github.io/private-memo-box-site/terms.html`

If your GitHub Pages username or repository name is different, replace the URL accordingly.

## AdMob app-ads.txt

This folder includes:

```text
app-ads.txt
```

Its content is:

```text
google.com, pub-7638981876372114, DIRECT, f08c47fec0942fa0
```

Important: AdMob crawls `app-ads.txt` from the root of the developer website hostname.

If your App Store marketing URL is:

```text
https://iori1116.github.io/private-memo-box-site/
```

AdMob will usually check:

```text
https://iori1116.github.io/app-ads.txt
```

not:

```text
https://iori1116.github.io/private-memo-box-site/app-ads.txt
```

Production recommendation:

1. Use a custom domain and publish this site at the domain root.
2. Or create a GitHub Pages user site repository named `iori1116.github.io`, and place `app-ads.txt` at its root.

## Before Publishing

Replace `support@example.com` in `support.html` and `privacy.html` with a real support email address.
