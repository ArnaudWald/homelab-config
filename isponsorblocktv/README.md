# iSponsorBlockTV on smolserver

Status: installed and running, paired with the projector's YouTube application.
The service has successfully connected to the paired device.
Playback detection and automatic sponsor skipping were verified on
11 November 2026; the user confirmed the skip on the projector.

Compose project: `/home/arnaud/docker/isponsorblocktv/`

Private pairing/configuration data: `/data/appdata/isponsorblocktv/` (SSD).
Pairing identifiers remain on the server and are not copied into this workspace.

The deployment uses upstream release v2.11.0, pinned to its pulled image digest.
It runs as arnaud's UID/GID, exposes no listening ports, caps logs at three 5 MB
files, and is excluded from Watchtower's automatic updates during this trial.

Current settings: skip the `sponsor` category, mute native ads, press Skip Ad
when available, and use upstream's enabled autoplay default. SponsorBlock skip
count reporting is disabled. The pairing configuration is mode 0600 inside a
mode 0700 directory and is not stored in the Compose repository.

## Pair or re-pair

Open YouTube on the projector, then Settings → Link with TV code.
Run the upstream configurator on the server:

```sh
cd /home/arnaud/docker/isponsorblocktv
docker compose run --rm isponsorblocktv setup-cli
```

## Operate

```sh
cd /home/arnaud/docker/isponsorblocktv
docker compose up -d
docker compose stop
docker compose start
```

The service can skip known SponsorBlock sponsor segments, mute YouTube ads,
and press Skip Ad when available. It does not remove unskippable ads.
The projector continues to use the official YouTube application.

Upstream installation guide:
https://github.com/dmunozv04/iSponsorBlockTV/wiki/Installation
