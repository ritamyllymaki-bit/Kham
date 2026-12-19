# Kham · คำ

A small daily word game with Thai words, spelled the way they sound. Once you solve a word, it shows how the word is written in Thai script, with its pronunciation.

Everything is in one file, `index.html`.

## Customise it

Open `index.html` in any text editor and look for the `EDIT HERE` sections near the bottom:

- **CONFIG**: your friend's name, the gift message, and `startDate` (the day "Daily word #1" appears).
- **WORDS**: the word list. Add, remove or reword entries. `alt` holds other spellings that also count as correct; each one needs the same number of letters as `word`.

## Put it on GitHub Pages

1. Sign in at github.com and create a new **public** repository, for example `kham`.
2. Click **Add file → Upload files**, drag in `index.html` (and this README if you like), then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, choose the branch **main** and the folder **/ (root)**, then click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/kham/`.

To change something later, edit `index.html` on GitHub (the pencil icon) and commit. The site updates within a minute or two.
