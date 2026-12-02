# Wiki sources

These Markdown files are the source of the GitHub Wiki. 

**Publishing:** clone the wiki repo (`git clone https://github.com/JCGCosta/PlatformBuilder.wiki.git`), copy the `*.md` files and the `images/` folder into it, commit and push. `Home.md` is the landing page and `_Sidebar.md` the navigation.

**Adding your screenshots:** every `📷 IMAGE PLACEHOLDER` block names the file to create under `images/` (e.g. `images/project-new.png`). Save the screenshot with that name and the `![...](images/...)` line next to it will display it; then delete the placeholder text. To list all pending images: `grep -rho "images/[a-z0-9-]*\.png" . | sort -u`
