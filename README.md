# moxon-os.org

The website for [Moxon](https://github.com/moxonhq/moxon-os). It's one page, `index.html`, with no build step.

- **Edit:** change `index.html` and open it in a browser.
- **Publish:** `deploy/upload` copies it to the server. Put where to in `deploy/target`, which isn't in git: `user@host:/path/`.
- **Redraw the icons and link preview:** `deploy/pictures` (macOS, with Chrome; takes about a minute).

`deploy/moxon-os.org.conf` is the server's nginx configuration.
