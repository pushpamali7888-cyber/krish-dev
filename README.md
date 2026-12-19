# KRISH DEV — Personal Developer Portfolio

A dark, minimal portfolio for Krish Dev, Frontend Developer & Web Designer.
Built with plain HTML, CSS and JavaScript. No frameworks, no build tools, no paid services.

## What's in this folder

| File | What it does |
|------|--------------|
| `index.html` | The page content and structure |
| `styles.css` | All the colours, fonts, layout and hover effects |
| `script.js` | The mobile menu, scroll effects, copy button and footer year |
| `README.md` | This guide |

Keep all four files **in the same folder**. The page loads `styles.css` and `script.js` by name.

## Open it on your computer (VS Code)

1. Install [VS Code](https://code.visualstudio.com/) if you don't have it.
2. Unzip the download. You get a folder called `krish-dev-portfolio`.
3. In VS Code choose **File → Open Folder…** and select that folder.
4. Open the **Extensions** panel (the four-squares icon on the left) and install **Live Server** by Ritwick Dey.
5. Right-click `index.html` in the file list and choose **Open with Live Server**.
6. Your browser opens the site. When you save a file in VS Code, the page refreshes by itself.

No Live Server? Double-click `index.html` and it opens in your browser too. Everything works that way as well.

## Publish it with GitHub Pages (free)

1. Sign in at [github.com](https://github.com).
2. Click **+ → New repository**. Name it `krish-dev-portfolio`, set it to **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html`, `styles.css`, `script.js` and `README.md`, then click **Commit changes**.
   Upload the files themselves, not the folder, so `index.html` sits at the top level.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick the **main** branch and the **/ (root)** folder, then click **Save**.
6. Wait one or two minutes and refresh. GitHub shows your address:
   `https://YOUR-USERNAME.github.io/krish-dev-portfolio/`

To change the site later, edit a file in GitHub (pencil icon) or upload a new version, then commit. The site updates in a minute or two.

## Making it yours

Open `index.html` and look for the text you want to change. A few useful places:

- **Skill labels**: find the `tag tag-using` and `tag tag-learning` spans in the Skills section. Change the words `Using` and `Learning` as your skills grow.
- **Project technologies**: each project has a `<ul class="tech">` list. Edit the `<li>` items so they match what you really used. I listed HTML5, CSS3 and JavaScript for ClearHome (its footer says so) and HTML5, CSS3 and Responsive layout for Evergreen, so check those against your code.
- **Adding an email later**: in the Contact section, add a new `<a class="btn btn-ghost" href="mailto:you@example.com">Email me</a>` next to the GitHub button. Only add it once you have an address you want to share.
- **Colours**: at the top of `styles.css`, the `:root` block holds every colour. Change `--lime` or `--purple` and the whole site follows.

## Good to know

- The project previews are drawn with CSS, so there are no image files to lose or break.
- The site respects the "reduce motion" setting on phones and computers by switching animations off.
- Keyboard users can press **Tab** to move around, and **Esc** closes the mobile menu.
- The copyright year in the footer updates itself.
