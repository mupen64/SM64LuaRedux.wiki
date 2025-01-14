# Commit Style

Commits should, if possible, be reduced to individual work units and not contain multiple unrelated changes, barring situations where, for example, API changes require updating callsites.

The commits should be formatted as follows:

`[Module]/[Kind]: [Description]`

`Module` describes the module affected by the commit, usually by filename (e.g.: `PianoRoll.lua`)

`Kind` loosely specifies the groups affected by the change. Can be: 

- `Feat` (a new feature or noteworthy change in functionality of an existing feature).
- `Chg` (a change relevant to the user)
- `Fix` (a bugfix)
- `Dev` (internal change with little to no effect on users)

Example commits:

`PianoRoll/Fix: Crash on frame 32`

`RNG/Feat: Allow locking RNG index`

# Dependencies

Code of dependencies, such as `mupen-lua-ugui.lua` or `linq.lua` is not to be edited, unless when copying in upstream changes.