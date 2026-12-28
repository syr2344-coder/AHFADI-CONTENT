# AHFADI content library schema

The app reads `catalog.json` first, then downloads each library listed in its
`libraries` array. Library paths are relative to the catalog URL.

## Catalog manifest

Each library entry has:
- `id`: stable, unique short identifier.
- `title`: section title shown to editors.
- `type`: one of `anime`, `cartoon`, `series`, `movie`, `quran`, or `channel`.
- `path`: relative path to the library JSON file.

## Video items

A library uses an `items` array. Each item should have a stable `id`, a
`title`, and at least one playable `streamUrl` or an `episodes` array.
Optional fields include `poster`, `backdrop`, `description`, `year`,
`genres`, `rating`, and `featured`.

Example structure (replace the placeholder URL with a real, tested media URL):

```json
{
  "schemaVersion": 1,
  "id": "conan",
  "title": "المحقق كونان",
  "type": "anime",
  "items": [
    {
      "id": "conan-episode-1",
      "title": "الحلقة الأولى",
      "type": "anime",
      "poster": "https://example.invalid/poster.jpg",
      "episodes": [
        {
          "id": "conan-episode-1-stream",
          "number": 1,
          "title": "الحلقة الأولى",
          "url": "https://example.invalid/video.m3u8"
        }
      ]
    }
  ]
}
```

## Quran audio

Quran libraries may group audio tracks by reciter. The app combines the
reciter's name with each track title and treats each track as an audio item.

```json
{
  "schemaVersion": 1,
  "id": "quran",
  "title": "القرآن الكريم",
  "type": "quran",
  "reciters": [
    {
      "id": "abdul-basit",
      "name": "عبد الباسط عبد الصمد",
      "items": [
        {
          "id": "al-fatiha",
          "title": "سورة الفاتحة",
          "url": "https://example.invalid/audio.mp3"
        }
      ]
    }
  ]
}
```

## Live channels

Use direct stream URLs for each channel. HLS (`.m3u8`) and MP4 URLs can be
used when the provider permits playback in the app. Do not add M3U/M3U8 playlist
imports; each channel is an individual item.

```json
{
  "schemaVersion": 1,
  "id": "channels",
  "title": "القنوات الفضائية",
  "type": "channels",
  "items": [
    {
      "id": "channel-id",
      "title": "اسم القناة",
      "type": "channel",
      "streamUrl": "https://example.invalid/live.m3u8"
    }
  ]
}
```

## Adding a new section

Add a new library JSON file, then add one entry to `catalog.json`. Keep IDs
stable and unique. The app's content loader reads libraries from the manifest;
a new media type may still require an app update if it needs a different
playback or presentation behavior.
