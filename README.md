# Trusted Hands Appliance Repair: Website

The website for Trusted Hands Appliance Repair. It is plain HTML (no build step, no software to install).

```
index.html                     Home page
services/*.html                One page per service (refrigerator, washer, dryer,
                               dishwasher, oven and range, garbage disposal)
privacy.html, terms.html,
accessibility.html             Legal pages
assets/styles.css              All styling (colors are at the top)
assets/*.jpg, logo.png         Photos and the logo
```

## Put it online with GitHub Pages (free)

1. Create a free account at github.com and click **New repository**. Name it, for example, `trusted-hands-website`.
2. Choose **Public** (GitHub Pages on a free account needs a public repository).
3. On the new repository page, click **uploading an existing file**, drag in everything from this folder (including the `assets` and `services` folders), and click **Commit changes**.
4. Go to **Settings, then Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick the **main** branch and the **/ (root)** folder, and click **Save**.
5. After a minute or two your site is live at `https://YOUR-USERNAME.github.io/trusted-hands-website/`.

### Use your own domain (optional)

In **Settings, then Pages**, enter your domain under **Custom domain**, then add the DNS records GitHub shows you at your domain registrar. Turn on **Enforce HTTPS** once it becomes available.

## How to update the site

**In your browser:** open a file in the repository (for example `index.html`), click the pencil icon (Edit), change the text, and click **Commit changes**. The live site updates within a minute or two.

**On your computer:** install Git, then:

```
git clone https://github.com/YOUR-USERNAME/trusted-hands-website.git
# edit the files, then:
git add .
git commit -m "Update site"
git push
```

To preview before publishing, double-click `index.html` to open it in your browser.

## Before launch

Your phone number (630-945-5139) and email (thappliancerepair@gmail.com) appear on every page. If either changes, use **Replace in All Files** in a code editor such as VS Code (free), or ask Claude to regenerate the site. To connect your review button, replace:

| Find | Replace with |
| --- | --- |
| `href="#" id="rev"` | Your Google review link, for example `href="https://g.page/r/..." id="rev"` |

Also check the footer hours, the "Licensed and insured" and "Repairs backed by a warranty" points near the top of the home page, the service page text (for example, that you repair gas ovens), and the Privacy Policy, Terms of Use, and Accessibility text in `privacy.html`, `terms.html`, and `accessibility.html`. Have an Illinois attorney review the legal text once.

## If you add tracking or a form later

The Privacy Policy states that the site uses no advertising or analytics trackers and collects nothing through forms. If you add Google Analytics, a Facebook pixel, a contact form, or similar, update the policy first.

## Common edits

- **A service page:** edit the matching file in `services/`. The problems list, tip, and questions are plain text near the top of the file.
- **Services list on the home page:** edit the `<ul class="services">` list in `index.html`. To add a service, copy one of the files in `services/`, rename it, change the text, and link to it from the home page and footer.
- **Towns:** edit the `<ul class="towns">` list (and the footer's Service area line, plus the "Where we work" line on each service page).
- **Colors:** the `:root` block at the top of `assets/styles.css` holds the color settings.
- **Photos:** replace a file in `assets/` with a new photo of the same name.
