# Overlay pack fix

Packs with `overlays` in their `pack.mcmeta` did not show in the folder view.
They only showed in the flat view.

The game wraps such a pack as a list: the overlays in reverse, then the base pack last.
The original used the first entry, which is the last overlay folder, as the pack location.
So it filed the pack under another folder.
The fork now uses the base pack, the last entry.

The change is in `util/ResourcePackUtils.java`.
