# VoidAirDrop 1.0.0

Target: Paper 1.21.11, Java 21.

The GitHub Actions workflow builds the plugin and uploads `VoidAirDrop-1.0.0.jar` as an artifact. The Java source is stored as a gzip-compressed Base64 text file and unpacked by the workflow before Maven runs.

Build locally: Java 21 + Maven 3.9+, then `mvn clean package`.

Install the resulting JAR into `plugins/`. Configure `plugins/VoidAirDrop/config.yml` after first start.

Commands: `/airdrop`, `/airdrop tp`, `/airdrop info`, `/airdrop start <x> <y> <z> [silent|notify] [rarity 0-4]`, `/airdrop trader <x> <y> <z> [silent]`, `/airdrop stop`, `/airdrop reload`.

Permission: `voidairdrop.admin` (default OP).
