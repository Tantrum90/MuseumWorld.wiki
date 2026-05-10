# Quick Start

## 1. Install

Place the jar in:

```text
plugins/
```

Restart the server.

## 2. Protect a world

Stand in the world and run:

```text
/museum lockcurrentworld
```

Or add it by name:

```text
/museum add <world>
```

## 3. Check status

```text
/museum status
```

## 4. Test protection

Test with a non-OP player if possible. Players with OP, or with this permission bypass protections:

```text
museumworld.bypass
```

## Recommended setup

For museum/showcase worlds:

- Default / Multiverse gamemode: `ADVENTURE`
- MuseumWorld protection: enabled
- WorldGuard global region protection: if needed

Example:

```text
gamemode: ADVENTURE
hunger: false
```
