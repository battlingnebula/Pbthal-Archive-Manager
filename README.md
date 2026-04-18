> **[ARCHIVED]** Legacy music processing tool. Maintained for community use and reference.

# Pbthal Archive Manager

An automated music downloader, extractor, and metadata normalizer tool for Pbthal's lossless audio archive.

## Requirements

Requires an active Real-Debrid API subscription. Configure the OAuth Bearer token via a `.env` file in the project root:

```env
bearer=Bearer <YOUR_OAUTH_TOKEN> 
```

## Workflow

1. Search for albums to download

Executes a strict string-matching query against the upstream archive.

```
po run python3 pbthal_archive_manager/__main__.py s Metallica Master of Puppets
```

2. Download the archives

Initializes the download stream via the Real-Debrid API. Supply target URIs.

```
po run python3 pbthal_archive_manager/__main__.py d
```

3. Extract all the archives

```
po run python3 pbthal_archive_manager/__main__.py e
```

Extracts all compressed archives located in the target directory.

4. Interactive Batch Renaming

POSIX-compliant interactive file renamer.

```
po run python3 pbthal_archive_manager/__main__.py r
```

Iterates through the target directory, providing an interactive CLI prompt.

5. Automatic Album Artwork [DEPRECATED]

```
po run python3 pbthal_archive_manager/__main__.py c
```

This will get every directory's name from music and download a cover under the name Cover.jpg

Manually downloaded covers need to be named Cover.jpg

6. Metadata & Spectrogram Generation

```
po run python3 pbthal_archive_manager/__main__.py a
```

Mutates FLAC metadata tags for album normalization and generates corresponding visual spectrograms for frequency analysis.
