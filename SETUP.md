# Add this to your GitHub profile

This package belongs in the public repository **CasperLukeT/CasperLukeT**. It adds a profile README that GitHub shows at the top of your normal profile page.

Your existing website stays in **CasperLukeT/casperluket.github.io**. Keep the website files there. This package is for the profile itself.

1. On GitHub, create a public repository named **CasperLukeT** under your own account. Turn **Add README** on and click **Create repository**. If this repository already exists, open it instead. Keep any existing profile text you want to retain when merging the new README.
2. Extract this ZIP on your computer.
3. In the **CasperLukeT** repository, select **Add file → Upload files**.
4. Upload `README.md` and the complete `assets` folder from this package. The image must be at `assets/reactor-preview.gif`. Do not upload the ZIP or its outer folder.
5. Commit directly to the default branch. Suggested commit message: `Add profile README with arc reactor preview`.
6. Open [github.com/CasperLukeT](https://github.com/CasperLukeT). The profile README will appear above the pinned repositories. GitHub Pages does not need to be enabled for this repository.

The image is a short GIF preview of the reactor lighting up and the name appearing. It plays once when the image loads and stays on the assembled reactor and name. This is separate from the website's once-per-browser setting; it may play again when the profile is reloaded.

Both the image and **Watch the intro** link open the full animation at `https://casperluket.github.io/?intro=1`. The replay parameter makes an intentional click play the intro even if the visitor has watched it before. The website then redirects back to the GitHub profile as usual.

You can keep this setup file locally; only `README.md` and `assets` are needed on GitHub.

GitHub documentation: [Managing your profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme).
