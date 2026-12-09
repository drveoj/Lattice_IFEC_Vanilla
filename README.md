# Lattice IFEC: Vanilla Soundtracks

Twelve tracks for the in-flight console of
[Lattice](https://github.com/drveoj/Lattice). This repository is the addon
folder itself: it deploys to `Interface\AddOns\Lattice_IFEC_Vanilla`.

## Building

    python <Lattice>/Tools/content.py .

`pack.json` is the only file written by hand. `Content.lua`, the `.toc` and
`CREDITS.txt` are generated from it, and so is everything under `Media/Audio`.
That needs ffmpeg on PATH and takes about a minute.

`Source/` holds the masters, in git-lfs. `Media/Audio/` is git-ignored: the
cut audio is derived, and ffmpeg stamps a random serial into every piece, so a
rebuild is byte-different from the same masters. A clone needs one build before
the music plays.

## Releasing

With [addon-release](https://github.com/drveoj/addon-release):

    addon-release bump --minor "Changed: ..."
    addon-release release --publish

`bump` writes the version into `pack.json` and the `.toc` together. The
release workflow fetches the masters, builds the audio on GitHub with Lattice's
`content.py`, checks the generated files match what was committed, and uploads
to every site named in `pack.json` (`curseProjectId`, `wagoId`, `wowiId`).
