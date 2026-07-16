# Age of Affinities — Website

Static website for Age of Affinities. Hosted via GitHub Pages.

## Repos (HighTeam org)

| Repo | Visibility | Purpose |
|------|------------|---------|
| [rts-game](https://github.com/HighTeam/rts-game) | Private | C++ game source |
| **rts-game-web** | Public | This site + public release download links |

## Local preview

Open `index.html` in a browser, or:

```powershell
npx --yes serve .
```

## Deploy (GitHub Pages)

1. Repo **Settings → Pages**
2. Source: **Deploy from branch** → `main` → `/` (root)
3. Site URL: `https://highteam.github.io/rts-game-web/` (live after first Pages build)

## Releases

Game installers are **not** stored in this repo's source tree. CI from `rts-game` publishes binaries to [GitHub Releases](https://github.com/HighTeam/rts-game-web/releases). The download page links to the latest release asset.

## License

Source code: All Rights Reserved — see [LICENSE](LICENSE).

Playing the game is governed by the EULA shipped with the installer (see `content/eula.md` for the draft text).
