# Messages and Language

Message files:

```text
plugins/MuseumWorld/messages_en.yml
plugins/MuseumWorld/messages_mk.yml
```

## Language

```yml
language: en
```
default language is English.

Available:

```text
en
mk
```
If more languages are needed, please open ticket.

## Action-specific messages

Examples:

```yml
block-break-message: "§6Museum world: §cYou cannot break blocks here."
inventory-message: "§6Museum world: §eYou can view this container, but you cannot move items."
bucket-use-message: "§6Museum world: §cYou cannot use buckets here."
```

## Fallback

If a specific message is missing, MuseumWorld uses:

```yml
blocked-message: "§6Museum world: §eThis action is not allowed here."
```

## Safe updates

MuseumWorld adds missing message keys without overwriting customized text.

Current format:

```yml
messages-format-version: 2
```
