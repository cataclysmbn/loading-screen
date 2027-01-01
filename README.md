# Loading screens

Loading screen images for [Cataclysm: Bright Nights](https://github.com/cataclysmbn/Cataclysm-BN).

![Collage of all loading screens](https://raw.githubusercontent.com/cataclysmbn/loading-screen/assets/collage.webp)

To submit one, [open an issue](../../issues/new?template=loading-screen.yml) and attach the image. We try to be careful
with copyright issues: send only your own work or art you have the artist's permission to use, and nothing traced,
copied, AI-generated or NSFW.

Images are in Git LFS, laid out like the game's `data/` folder and named `<artist>_<title>.webp`:

- `data/json/loading/` for the base game
- `data/mods/<mod>/loading/` for a mod

Every merge to `main` are updated to [`release`](../../releases/tag/release). To download and apply them in your local Cataclysm-BN repository, run `just loading-screens`.

## License

- code: AGPL 3.0 only
- individual loading screen arts: CC-BY-SA 3.0

