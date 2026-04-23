---
name: Imgur CLI
slug: imgur-cli
version: 0.1.0
description: Imgur API CLI — anonymous (Client-ID) or OAuth uploads, image/album management, JSON output. Useful as a media-hosting primitive for agents posting to Instagram, Discord, Reddit, etc.
homepage: https://github.com/ChloePark85/imgur-cli
license: MIT
authors:
  - name: Chloe Park
    url: https://github.com/ChloePark85
repository:
  type: git
  url: https://github.com/ChloePark85/imgur-cli.git
metadata:
  openclaw:
    requires:
      env:
        - IMGUR_CLIENT_ID
    primaryEnv: IMGUR_CLIENT_ID
    tags:
      - latest
categories:
  - Media
  - Data & APIs
---

# Imgur CLI

Wraps the official Imgur v3 API for AI agents. Upload images by file or URL, fetch metadata, delete by delete-hash, and manage albums — all as subcommands that print JSON.

## Install

```bash
pip install -e .
```

## Usage

```bash
export IMGUR_CLIENT_ID="<your client id>"
imgur-cli upload ./photo.jpg --title "cat pic" | jq '.link'
imgur-cli get <image_hash>
imgur-cli delete <delete_hash>
imgur-cli album-create --title "demo" --privacy hidden --image HASH1 --image HASH2
imgur-cli album-add <album_hash> --image HASH3
```

### Auth modes
- `IMGUR_CLIENT_ID` — anonymous uploads (default for agent workflows)
- `IMGUR_ACCESS_TOKEN` — OAuth2 bearer token for user-owned uploads (takes precedence)

## When to use
- An agent produced an image locally (from `nano-banana-pro`, `generate-image`, ffmpeg, etc.) and another step needs a public URL (posting to Instagram, Discord, Telegram).
- Persisting screenshots or render artifacts to a shareable link.
- Archiving URLs into Imgur albums for later retrieval.

## Notes
- Max image size: 10MB; videos not supported by this skill (images only).
- Anonymous `deletehash` values are the only way to remove anonymous uploads — store them.
- Errors are raised as non-zero exit; stderr prints the Imgur `error` payload.
