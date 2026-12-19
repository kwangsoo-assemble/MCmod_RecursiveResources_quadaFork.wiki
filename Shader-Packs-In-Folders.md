# Shader packs in folders

Shader packs placed inside folders under `shaderpacks/` also show up in the Iris shader list and can be enabled.

```
shaderpacks/
  BSLClassic/                 ← shaders/ right inside → listed as «BSLClassic» (same name as plain Iris)
  RaD_Shaderpacks/            ← group folder · not listed itself · looked into
    weird_lab/                ← listed as «RaD_Shaderpacks/weird_lab»
    archive/old.zip           ← listed as «RaD_Shaderpacks/archive/old.zip»
```

- A pack is a folder with `shaders/` right inside it, or a `.zip`.
- Any other folder is a group.
  Groups are searched up to 4 levels deep.
- It never descends into a pack.
- Packs directly in `shaderpacks/` keep their name.
  So the pack you have enabled and its settings keep working.
- Iris saves the shader settings of a nested pack next to it (`RaD_Shaderpacks/weird_lab.txt`).
- Folders starting with a dot (`.git` and so on) are skipped.
- Sorting matches Iris, with case and formatting codes ignored.
- Without Iris only this feature is skipped, and the game starts as usual.
