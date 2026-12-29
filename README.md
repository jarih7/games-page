# Games by Jaroslav Hampejs

A small, static portfolio page for my games. The site is plain HTML and CSS, so it can be hosted directly with GitHub Pages—no build step or dependencies required.

## Games listed

- **CraneDrop** — [App Store](https://apps.apple.com/cz/app/cranedrop/id6836410339) · [game info and support](https://jarih7.github.io/cranedrop-page/)
- **NeonGlide** — [App Store](https://apps.apple.com/us/app/neonglide/id6759180396) · [game info and support](https://jarih7.github.io/neonglide-page/)
- **Blocky Bay** — Currently available through TestFlight · [privacy policy](https://jarih7.github.io/games-page/blocky-bay-privacy.html)

Contact: [hampejsjaroslav@gmail.com](mailto:hampejsjaroslav@gmail.com)

## Add another game

In `index.html`, duplicate one of the `<article class="card">` blocks inside `<div class="games">`, then update the title, description, icon, and links. Commit the change to the publishing branch and Pages will publish it.

## Publish with GitHub Pages

1. Open the repository **Settings** tab.
2. In the sidebar, open **Pages** (under **Code and automation**).
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait for the deployment. The site will be available at **https://jarih7.github.io/games-page/**. The Pages settings screen shows the deployment status and published URL.

Since this is a project site, the URL includes the repository name (`games-page`). You can keep updating the page by committing changes to `main`.
