## Command-line arguments

As of Swiss v0.6r1420, Swiss will pass command-line arguments onto libogc2 applications unconditionally. `argv[0]` points to either the executable name, or a disc image.  
Swiss converts its internal device names to standardized device names understood by libdvm and libfat.

### Supported devices by libogc

| Device                    | Device path |
| ------------------------- | ----------- |
| SD Card - SD2SP2          | `sd:/`      |
| SD Card - Slot A          | `carda:/`   |
| SD Card - Slot B          | `cardb:/`   |

### Supported devices by libogc2

| Device                    | Device path |
| ------------------------- | ----------- |
| GC Loader                 | `dvd:/`     |
| MMCE - Serial Port 2      | `sd:/`      |
| MMCE - Slot A             | `carda:/`   |
| MMCE - Slot B             | `cardb:/`   |
| RAM Disk                  | `ram:/`     |
| SD Card - SD2SP2          | `sd:/`      |
| SD Card - Slot A / SD2SP1 | `carda:/`   |
| SD Card - Slot B          | `cardb:/`   |

### Unsupported devices (informational)

| Device                    | Device path |
| ------------------------- | ----------- |
| DVD                       | `dvd:/`     |
| File Service Protocol     | `fsp:/`     |
| File Transfer Protocol    | `ftp:/`     |
| FlippyDrive               | `dvd:/`     |
| FlippyDrive Flash         | `flash:/`   |
| IDE-EXI - Slot A          | `carda:/`   |
| IDE-EXI - Slot B          | `cardb:/`   |
| KunaiGC                   | `flash:/`   |
| M.2 Loader                | `ata:/`     |
| Memory Card - Slot A      | `carda:/`   |
| Memory Card - Slot B      | `cardb:/`   |
| Qoob Pro                  | `qoob:/`    |
| SMB 1.0/CIFS              | `smb:/`     |
| USB Gecko - Slot B        | `./`        |
| Wiikey / Wasp Fusion      | `dvd:/`     |
| WODE Jukebox              | `wode:/`    |

* If the executable resides within the standard `/apps` scheme, and the directory contains a `data.iso`, `argv[0]` will instead point to the `data.iso`.
* In other cases, if the directory contains a `*.iso` named the same as the executable, `argv[0]` will instead point to the `*.iso`.
* If the executable resides within a disc image, `argv[0]` will point to the disc image.

When calling `fatInitDefault`, libdvm and libfat will change the current working directory to one of the following:
1. The root directory of the first device mounted successfully.
2. The `PWD` environment variable.
3. The directory containing `argv[0]`.

In the future, `fatInitDefault` will also automatically loop mount the disc image given by `argv[0]`.

## Environment variables

As of Swiss v0.6r1867, Swiss can pass environment variables onto libogc2 applications.
