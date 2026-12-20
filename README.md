# Ramitest
Test
Rami Towers – Sales Management (GitHub version)
Files in this folder:
`index.html` – the dashboard (works offline; also loads `data.json` when hosted).
`data.json` – the flat list (2,872 flats). This is the file the dashboard reads and saves.
`.nojekyll` – tells GitHub Pages to serve the files as they are.
IMPORTANT – customer data
`data.json` and `index.html` contain customer names and phone numbers.
Use a private repository. Do not put these files in a public repository.
GitHub Pages from a private repository needs a paid GitHub plan (Pro, Team or Enterprise).
On a free plan, keep the repository private and open `index.html` from your computer or share
it inside your organization instead of using Pages.
1. Put the files on GitHub
On github.com choose New repository, name it (for example `rami-towers`), select Private, then Create.
Choose Add file → Upload files, drag in `index.html`, `data.json` and `.nojekyll`, then Commit changes.
2. (Optional) Host it as a web page – GitHub Pages
Repository Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.
After about a minute the page is at `https://<owner>.github.io/<repo>/`.
When hosted, the dashboard automatically shows the latest `data.json`.
3. Connect the dashboard to the repository
On github.com open Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
Under Repository access choose Only select repositories and pick this repository.
Under Permissions → Repository permissions set Contents to Read and write. Generate and copy the token.
In the dashboard press GitHub and enter the repository as `owner/name`, the branch (`main`), the file (`data.json`) and the token.
Load from GitHub brings in the list. Save to GitHub writes the current list back to `data.json` as a new commit.
When you import an Excel file, choose Apply and save to GitHub to apply it and save it in one step.
Tips: tick "Remember the token on this device" only on your own device. Revoke the token on GitHub if the device is lost.
Every save is a commit, so GitHub keeps the full history of changes.
