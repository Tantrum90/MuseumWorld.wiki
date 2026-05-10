# Commands and Permissions

Main command:

```text
/museum
```

## Public command

```text
/museum version
```

Shows plugin version, release channel, target API and author. Available to all players.

## Admin commands

Require:

```text
museumworld.admin
```

Commands:

```text
/museum list
/museum add <world>
/museum remove <world>
/museum reload
/museum status
/museum debug <on|off|status>
/museum lockcurrentworld
/museum unlockcurrentworld
```

## Permissions

```text
museumworld.admin
```

Allows use of administrative `/museum` commands. Default: `op`.

```text
museumworld.bypass
```

Allows bypassing MuseumWorld protection checks. Default: `false`.

## Tab completion

Tab completion is permission-aware.

- Non-admin players only see `/museum version`.
- Admin players see all commands.
