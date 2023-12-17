The following performance/cosmetic mods are buggy, and tend to cause rendering issues when Embeddium is installed. Until their authors fix or work around these issues, they should be removed, and support will not be provided if they are installed.

* Sound Physics (Remastered) - see https://github.com/embeddedt/embeddium/issues/97 for an example, and https://github.com/henkelmax/sound-physics-remastered/issues/172 for a technical explanation
* Entity Culling - essentially the same underlying issue as Sound Physics, despite being a different mod
* Chunk Sending, *if* used in combination with a Krypton port (e.g. Krypton Reforged/Pluto) - both mods implement the same optimization and conflict, causing strange behavior when joining the game for the first time