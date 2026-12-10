# RetroRadio index and playlists

Public data for the RetroRadio Android app.

The repository itself only contains documentation and examples. The app reads
two fixed GitHub Releases:

## Recommendation index — release tag `index`

Assets:

- `index.json` — manifest with version, sizes and SHA-256 hashes;
- `beta-radio.bin` — sound-similarity index;
- `mega-catalog.json` — game order for onboarding, must match the binary.

Manifest URL:

```text
https://github.com/DuckWader/retroradio-index/releases/download/index/index.json
```

The app downloads the manifest, checks the version, downloads both files,
verifies SHA-256 and only then switches to the new index.

## Author playlists — release tag `playlists`

Asset:

- `playlists.json`

URL:

```text
https://github.com/DuckWader/retroradio-index/releases/download/playlists/playlists.json
```

Playlist format:

```json
{
  "version": 1,
  "playlists": [
    {
      "id": "mega-drive-best",
      "title": "Лучшее с Mega Drive",
      "description": "Короткое описание подборки",
      "tracks": [
        {
          "id": "12345",
          "title": "Track title",
          "game": "Game name",
          "gameId": "",
          "platform": "gen",
          "artist": "",
          "seconds": 180,
          "audio": "https://www.vizzed.com/videogames/gen/music/Game/Track.mp3",
          "artwork": "https://www.vizzed.com/videogames/gen/screenshot/Game-1.png",
          "rating": ""
        }
      ]
    }
  ]
}
```

A playlist is just a list of ordinary RetroRadio track objects. The file stays
small (tens of kilobytes for a hundred tracks), so the app can cache it locally
and update it without a new APK.

## Publishing

Index:

```text
python tools/track-analyzer/publish-index.py \
  --repo DuckWader/retroradio-index \
  --tag index \
  --version 1 \
  --bin beta-radio.bin \
  --catalog mega-catalog.json
```

Playlists:

```text
python tools/track-analyzer/publish-playlists.py \
  --repo DuckWader/retroradio-index \
  --tag playlists \
  --playlists playlists.json
```
