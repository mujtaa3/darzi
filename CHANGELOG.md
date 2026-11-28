# Changelog

Each release of `@darzi/core` has an entry here. The entry says what changed for
a host app, and if the host must change its code.

## 0.1.1 (2026-11-28)

Documentation only. The runtime code is the same as in 0.1.0, apart from the
`VERSION` constant.

- The README starts with a 60-second demo video.
- The README has a new section, "Try it". It links to
  [sure-darzi](https://github.com/mujtaa3/sure-darzi), a fork of the finance app
  Sure that embeds darzi.
- This changelog is new.

A host does not need to change its code. Audit events now have
`version: "0.1.1"`.

## 0.1.0 (2026-11-01)

The first release: the runtime, with the jail, the warden, the channel, the
switchboard and the store interface.
