# cncfkaduna.github.io

The CNCG Kaduna website, served at https://cncfkaduna.github.io.

Everything website-related lives in this repo. Bootcamp labs stay in
[cncfkaduna/ai-infra-bootcamp](https://github.com/cncfkaduna/ai-infra-bootcamp).

## Layout

```
index.html               the AI Infrastructure Bootcamp page (the homepage for now)
404.html                 page shown for broken links
ai-infra-bootcamp/       redirects old /ai-infra-bootcamp/ links to the homepage
assets/                  logos and images, shared by every page
fonts/                   Clarity City (keep LICENSE-ClarityCity.txt with the fonts)
```

A new event gets its own folder, e.g. `kcd-kaduna-2027/index.html`, and is
served at `/kcd-kaduna-2027/`.

## Updating the bootcamp page

Speakers, registration links and recordings come from the `SESSIONS` list at
the bottom of `index.html`. Fill in a field, commit, push:
the site updates in about a minute.

```bash
git commit -am "Add week 1 registration link" && git push
```
