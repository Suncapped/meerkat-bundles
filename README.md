# Area packs (publish tree)

Written by `Meerkat > Step 3b - Prebake Area Packs`:

    packs/<bundle>/<bakeStamp>/<area>.mpk
    packs/.nojekyll

Publish = copy this tree's CONTENTS (including `.nojekyll`) into the GitHub Pages repo root
and push.  The bake stamp in the path makes every publish immutable: a world fetches exactly
the stamp it was baked with, so republishing never breaks a shipped world (drift + staleness
laws).  Prune a stamp directory only when no live world references it.

The host is `MeerkatSceneBuilder.PackUrlBase`; the full URL per pack is
`<PackUrlBase>/<bundle>/<stamp>/<area>.mpk`.  `*.github.io` is pre-trusted for VRChat string
loads, so visitors need no settings.  docs/STREAMING.md is the long version.

This directory is gitignored -- it is build output, not source.
