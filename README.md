# Mullvad VPN Shuffle

A small Bash menu utility that rotates the Mullvad VPN WireGuard relay on a timer. It uses the installed Mullvad command-line client; it is an independent community script, not an official Mullvad product.

## Features

- Change to a random relay immediately.
- Choose the shuffle interval in hours and minutes.
- Select relays from the current Mullvad relay list.
- Save the interval and relay selection in plain-text files.

## Requirements

- Bash
- The Mullvad app and its `mullvad` command-line client, signed in and working
- `curl` and `jq` to fetch the current relay list
- `dialog` for the terminal menu

## Setup

The script reads its settings from files in the user's home directory, regardless of the directory containing the script:

```text
~/mullvad_auto_data
~/mullvad_auto_countries
```

To use the settings included in this repository:

```bash
cp mullvad_auto_data "$HOME/mullvad_auto_data"
cp mullvad_auto_countries "$HOME/mullvad_auto_countries"
chmod +x mullvad_auto.sh
./mullvad_auto.sh
```

The interval file contains `SHUFFLE_HOURS` and `SHUFFLE_MINUTES`. The checked-in example is set to 10 minutes. The country file contains Mullvad relay hostnames, one per line.

Run the script from the same user session as the Mullvad client. Review the script before running it, and avoid `sudo` unless your own Mullvad setup requires it.

## Logs and privacy

At startup the script truncates and recreates `~/mullvad_auto_log.txt`, then logs timestamps, selected relay names, and status messages. Back up an existing log before starting the script. Keep personal VPN logs out of public repositories.

The script currently logs a success message after issuing the relay-change commands without checking their exit status. Verify the connection in the Mullvad app or with the Mullvad CLI.

## Limitations

This is a simple interactive script, not a background service. It expects `dialog`, `jq`, `curl`, and the Mullvad CLI to be available on `PATH`. It does not provide a systemd unit or manage Mullvad account credentials.
