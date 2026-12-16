# Choco Bits

Choco Bits is a self-hosted microblogging application for personal websites.

This repository provides official release downloads for Choco Bits. It is separate from the development repository and does not contain the application source code.

## Downloads

Download the package for the task you need from the [Releases](https://github.com/chocolabo/choco-bits-releases/releases) page.

| Package | Purpose |
| --- | --- |
| Choco Bits | First-time installation on a supported PHP hosting environment. |
| Update package | Updating an existing Choco Bits installation. |
| Emergency recovery | Emergency access recovery for an existing installation. |

Each release may include a SHA-256 checksum file. Verify the downloaded ZIP against its accompanying `.sha256` file before using it.

## Installation and updates

Read the `README.txt` included with the downloaded package and follow its instructions.

For updates, make a complete backup of your site before replacing application files. Preserve your site's `.env`, `storage/`, and `uploads/` data. Do not upload the update package's local instructions file (`README.txt`) to your web server.

## License

Choco Bits is provided under the license included in each release package. Please read `LICENSE.txt` before using or redistributing the software.

## Development

The application is developed separately:

- [Choco Bits PHP – Development repository](https://github.com/chocolabo/choco-bits-php)

This releases repository is used only to distribute release packages, checksums, and release information.
