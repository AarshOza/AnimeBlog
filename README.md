# AnimeBlog

A landing page for an imagined anime and manga blog. I first built it in 2020 while learning HTML and Bootstrap.

**Live:** https://anime-blog.vercel.app

It is a design only: there is no blog behind it, and subscribe and the links to social sites are placeholders. The contact form is real and uses [EmailJS](https://www.emailjs.com), but it may not be sending at the moment (see the [roadmap](ROADMAP.md)).

![The top of the page](docs/home.png)

| Contact form | Phone |
|---|---|
| ![The contact form](docs/contact.png) | <img src="docs/phone.png" alt="The page on a phone screen" width="260"> |

<details>
<summary>The whole page</summary>

![The whole page](docs/full.jpg)

</details>

## Run

Needs Node 26 (LTS). With nvm, run `nvm install` in this folder.

```sh
npm install
npm start          # http://localhost:5173
npm run build      # into dist/
npx playwright install chromium
npm test           # in a real browser; no email is sent
```

`SCREENSHOTS=1 npm test` refreshes the pictures in `docs/`.

## Built with

Plain HTML, [Bootstrap 5](https://getbootstrap.com), [Font Awesome Free](https://fontawesome.com) and [Vite](https://vite.dev). Vercel builds it using `vercel.json`.

## Artwork

Unofficial fan project, not affiliated with or endorsed by the rights holders. The artwork and character names belong to their owners and are not mine to license; credit does not mean permission was given.

| Image | Owner | Taken from |
|---|---|---|
| `img/naruto.jpg` | Masashi Kishimoto / Shueisha | [Narutopedia](https://naruto.fandom.com/wiki/File:Naruto_Part_I.png) |
| `img/goku.jpg` | Bird Studio / Shueisha | [Dragon Ball Wiki](https://dragonball.fandom.com/wiki/File:Goku_anime_profile.png) |
| `img/asta.jpg` | Yūki Tabata / Shueisha | [Black Clover Wiki](https://blackclover.fandom.com/wiki/File:Asta_profile.png) |
| `img/guts.jpg` | Kentaro Miura (Studio Gaga) / Hakusensha | [Berserk Wiki](https://berserk.fandom.com/wiki/File:Manga_V38_Guts.png) |
| `img/anime_heroes*.webp` (header) | The creators and publishers of each series shown | Collage whose maker and source I have not recorded |

The portraits are cropped. The team members and their biographies are made up.

## Roadmap

What could come next is in [ROADMAP.md](ROADMAP.md).

## Changes in 2026

Modernized with [Claude Code](https://claude.com/claude-code). The original is in the git history.

- Bootstrap 4 and jQuery moved to Bootstrap 5, and libraries installed with npm instead of loaded from other sites.
- The contact form now checks its fields before sending. The logo text is stored here instead of loaded from another site, and the section headers open with the keyboard.
- Team photos of real people replaced by the characters they are named after, and "Gutz" corrected to "Guts".
- Smaller images, labelled form fields and image descriptions.
- Added tests and screenshots, and removed the unused copy of Bootstrap's source.
