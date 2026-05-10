# Changelog

## MuseumWorld 1.1.0
MuseumWorld 1.1.0 is the first major stable update after the 1.0.0 release. This version brings the full 1.0.x development cycle into a cleaner, more complete and release-ready museum-world protection system, with stronger read-only protection, safer configuration handling, clearer blocked-action messages, new public version information, bStats metrics and a GitHub-based update checker.

### Highlights

- Added extended config-driven protection options
- Added safe config validation and automatic cleanup
- Added template-based config rewrite with preserved comments and key order
- Added action-specific blocked messages
- Added public `/museum version` command
- Added new and improved `/museum status` diagnostics
- Added vehicle enter and vehicle damage protection
- Added Elytra firework boost support while projectile blocking is enabled
- Added official bStats metrics
- Added GitHub Releases update checker
- Improved Paper 26.1.2 compatibility handling
- Improved README and configuration documentation

### New protection options

MuseumWorld now includes additional protection toggles for common museum, showcase, lobby and read-only world use cases. New protections include item dropping and pickup, bucket use, fire use, TNT ignition, bed use, bone meal, portal creation, natural growth/spread/decay, projectile use, leads, name tags, item frame rotation, armor stand manipulation, hanging entities, vehicle placement/breaking and vehicle entering.

### Strict config-driven protection

Read-only block and entity protection is now fully config-driven. MuseumWorld no longer relies on automatic read-only block/entity detection. Blocks and entities are protected only when they are explicitly listed in config.

## MuseumWorld 1.0.0

Initial stable release.