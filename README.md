# Red Team ChatOps

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg) ![Status: alpha](https://img.shields.io/badge/status-alpha-blueviolet.svg)

> **Note**: This bot is under active development. Use at your own risk.

## Overview

**Red Team ChatOps** is a ChatOps bot built for penetration testers and offensive security teams. It integrates with Slack and Discord to automate routine tasks, track test activities, and keep the whole team in sync.

## Features

- **Task automation**: Trigger common red team commands (recon, enumeration, payload delivery) via chat.
- **Collaboration**: Share output and logs directly in the channel so everyone stays informed.
- **Access controls**: Restrict sensitive actions to authorized users.
- **Audit trail**: Logs all commands and responses with timestamps for easy reporting.
- **Extensible plugins**: Develop your own plugins to integrate with custom tools or APIs.
- **Multi-platform**: Works with Slack and Discord; server can run on Linux, macOS or Windows.

## Installation

### Using Docker

```sh
docker pull ghcr.io/rashidaalexander/red-team-chatops:latest
docker run -it --rm -e CHATOPS_PLATFORM=slack -e CHATOPS_TOKEN=<your_token> ghcr.io/rashidaalexander/red-team-chatops:latest
```

### From source (Python)

```sh
git clone https://github.com/rashidaalexander/red-team-chatops.git
cd red-team-chatops
python3 -m venv venv
source venv/bin/activate  # On Windows use venv\\Scripts\\activate
pip install -r requirements.txt
cp .env.example .env  # Add your platform token and configuration
python bot.py
```

## Usage

Configure your `.env` file with your Slack or Discord tokens and channel IDs. Then run the bot; you'll be able to issue commands like:

```sh
!recon example.com
!nmap 192.168.1.0/24
!phish --template spear
```

Check `docs/COMMANDS.md` for a full list of commands.

## Try it online

Test the bot in our public sandbox workspace: [Try it online](https://example.com/red-team-chatops). Join the workspace and interact with the bot in `#demo-channel`.

## Contributing

Contributions are welcome! Please open an issue to discuss new features or bug fixes.

## License

This project is licensed under the MIT License.

## Contact

- Email: alexanderent1@outlook.fr
- LinkedIn: [Rashida Alexander](https://linkedin.com/in/rashida-alexander-16127719b)
