# Installation

## Requirements

- Paper server
- Paper 26.1.2 or newer compatible build
- Java version compatible with your Paper server
- Access to restart the server

## Install

1. Download the latest MuseumWorld `.jar`.
2. Stop your server.
3. Place the `.jar` in:

```text
plugins/
```

4. Start the server.
5. MuseumWorld will create:

```text
plugins/MuseumWorld/
```

Default files:

```text
config.yml
messages_en.yml
messages_mk.yml
config-reference.yml
```

## Updating

Before updating, the plugin will back up:

```text
plugins/MuseumWorld/config.yml
```

Just replace the jar and restart. MuseumWorld will add missing config/message keys automatically without overwriting protected values or customized messages.
