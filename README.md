# dayz-linux-agent

Thin agent for erapulsar DayZ hosting platform.

## Installation

Get your install command from the [erapulsar admin panel](https://tools.erapulsar.store).

## What this agent does

- Connects to the erapulsar platform via secure WebSocket
- Executes shell commands sent by the platform
- Reports system metrics (CPU, RAM, running instances)

The agent contains no business logic or scripts — it is a remote executor controlled entirely by the platform.
