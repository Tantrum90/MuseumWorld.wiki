# Debugging

Debug mode helps identify why actions are blocked or allowed.

## Enable

```text
/museum debug on
```

## Disable

```text
/museum debug off
```

## Status

```text
/museum debug status
```

## Example denied output in console

```text
[MuseumWorld] [DEBUG] DENIED block-break | player=PlayerName | world=WorldName | locked=true | bypass=false | reason=locked world protection
```

## Example allowed output in console

```text
[MuseumWorld] [DEBUG] ALLOWED block-break | player=PlayerName | world=WorldName | locked=true | bypass=true | reason=player has bypass/admin permission
```

## Useful checks

If something is not blocked, check:

1. Is the world in `locked-worlds`?
2. Does the player have `museumworld.bypass`?
3. Is the player OP?
4. Is the toggle enabled?
5. Is the block/entity listed correctly?
6. Did you run `/museum reload`?
7. Is the YAML valid?

## Status command

```text
/museum status
```

Use it to check world protection, permissions, gamemode and important toggles.
