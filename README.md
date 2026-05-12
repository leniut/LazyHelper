# LazyHelper

LazyHelper is a small test mod for Conan Exiles Enhanced.

Current test behavior:

- Loads through `BP_LazyHelper_ModController`.
- Enables input for player 0.
- Pressing `Num 9` shows a Conan-style HUD FIFO message: `Lazy Helper Working`.

This repository is an early learning/test project for the Conan Exiles Enhanced Dev Kit.

## Build

1. Open the Conan Exiles Enhanced Dev Kit.
2. Select the `LazyHelper` mod.
3. Compile and save `BP_LazyHelper_ModController`.
4. Use `Build mod` from the mod kit window.
5. The built `.pak` is generated under `UE4/Saved/Mods/LazyHelper/Output/`.

## Local Client Test

Copy the built `LazyHelper.pak` into the game `ConanSandbox/Mods` folder and add it to `modlist.txt`.

Example:

```text
*J:\SteamLibrary\steamapps\common\Conan Exiles\ConanSandbox\Mods\LazyHelper.pak
```

## License

MIT for original LazyHelper project files. Conan Exiles, Conan Exiles Enhanced, Unreal Engine, and related game/dev kit assets remain property of their respective owners.
