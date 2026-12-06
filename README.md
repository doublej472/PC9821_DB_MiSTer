# PC-9821 core: MiSTer update database

The update database for the [PC-9821 z486 core](https://github.com/doublej472/MiSTer_PC9821).
With it, `update` or `update_all` installs and updates the core, and fetches the Xe10 BIOS pack.

## Setup

Add this to `downloader.ini` at the root of the SD card:

```
[doublej472/PC9821_DB_MiSTer]
db_url = https://raw.githubusercontent.com/doublej472/PC9821_DB_MiSTer/db/db.json.zip
```

Or extract the `.ini` from
<https://raw.githubusercontent.com/doublej472/PC9821_DB_MiSTer/db/downloader_doublej472_PC9821_DB_MiSTer.zip>
to the root of the SD card. Then run `update` or `update_all`.

## What it installs

| On the SD card | From |
|---|---|
| `_Computer/PC9821Z486_<date>.rbf` | the core's latest [release](https://github.com/doublej472/MiSTer_PC9821/releases) |
| `games/PC9821/boot0.rom` | the Xe10 BIOS pack at <https://archive.org/details/PC9821-xe-xe10-bios>, downloaded once and never overwritten (a pack you built yourself stays) |

No ROM, BIOS or game file is stored in this repository; [`external_files.csv`](external_files.csv) lists where each file is downloaded from.
You still need a PC-98 hard-disk image with MS-DOS: see the core's README.
