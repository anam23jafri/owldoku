# Owldoku website (for GitHub Pages)

This folder is a tiny website for Owldoku. It gives you the **public privacy policy address** that Google Play and the App Store require.

## Put it online for free

1. Sign in at github.com and create a new **public** repository, for example `owldoku`.
2. Upload the files in this folder: `index.html`, `privacy.html`, `icon.svg` and `.nojekyll`. Use "Add file → Upload files" and drag them in.
3. Open the repository's **Settings → Pages**. Set **Source** to "Deploy from a branch", choose the **main** branch and the **/(root)** folder, then save.
4. After a minute or two, the site is live at:
   - Home page: `https://<your-github-username>.github.io/owldoku/`
   - **Privacy policy:** `https://<your-github-username>.github.io/owldoku/privacy.html`. Paste this into Play Console.

## Later: app-ads.txt

When you set up AdMob, it gives you one line for a file called `app-ads.txt`. AdMob only finds that file at the root of a domain (`https://yourdomain.com/app-ads.txt`), not inside a repository folder. So either:
- name the repository `<your-github-username>.github.io`, which makes it the root site, or
- connect your own domain to it.

Then put the same website address in the "Website" field of your Play Console and App Store listings.

If you change `../owl-doku/privacy.html`, copy it here again and upload the new version.
