# 0003 — Treat an absent `status_display` as upstream's widget default

**Status**: Accepted — 2026-12-03

## Context

The package mirrors `pi-x-ide`'s statusline text, and `pi-x-ide` writes that text only when its
`status_display` is `statusline`. Upstream's default is `widget`, where it renders an above-editor
widget and calls `setStatus("pi-x-ide", undefined)` to clear a statusline. Nothing on the public
bus carries the widget's text.

The resolver read the owner's project and global configuration and returned nothing when neither
named a recognised value. A separate branch warned only for an explicit `"widget"`, with the
reasoning that the package should stay silent about a setting the user never made. The result was
the worst of both: a user who never set the option was in upstream's `widget` mode and got no chip
and no explanation.

A real session demonstrated it: `pi-x-ide` published `undefined` on every update, Zentui answered
this package's probe with `active: true`, and the Vim chip rendered beside an empty IDE slot. The
package was functioning exactly as designed while being invisible.

## Decision

`resolveStatusDisplay` returns `StatusDisplay`, never `undefined`: the project value, then the
global value, then upstream's own default, `widget`. The startup warning fires for that effective
value. An unreadable, malformed, unrecognised or absent configuration all resolve to `widget`,
matching what upstream will do in the same session.

## Consequences

- The failure mode that produced no chip is now named once per session, with the setting and the
  `/ide settings` fix in the message.
- A user who genuinely wants the widget is warned at every session start. That is acceptable: they
  installed a package whose only job is the statusline chip, and the sink at the other end is
  theirs to configure.
- The resolver now has one answer for every input, so callers cannot forget the `undefined` case.
- No configuration is written on the user's behalf. Upstream's setting stays upstream's.

## Alternatives considered

**Write `status_display: "statusline"` from this package.** It edits another package's
configuration, silently changes the widget the user may be using, and fights the owner's choice.

**Mirror the widget itself.** The widget is a render function handed to
`ctx.ui.setWidget("pi-x-ide", …)`; its text is only produced inside a TUI render, with theme
colour, and is not a stable surface. Teeing that is a different, larger compatibility bet than the
statusline tee in ADR 0001.

**Stay silent and document the prerequisite.** Tried. The README names the setting, but a user
whose configuration predates the package, or whose update rewrote it, still cannot see why their
chip is missing.
