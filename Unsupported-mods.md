The following performance/cosmetic mods use unsafe logic that tends to cause rendering issues when Embeddium is installed. Until their authors fix or work around these issues, they should be removed, and support will not be provided if they are installed.

# Unsafe thread access

The mods in this category unsafely access the client world on a background thread. This causes extremely subtle issues which Embeddium cannot do anything about. There will likely be other problems encountered even if Embeddium is removed.

Known symptoms include: entities/blocks disappearing, `ConcurrentModificationException` crashes at random times.

There is nothing Embeddium can reasonably do from its end to address these problems. They should be fixed by the mods' authors.

* Sound Physics (Remastered) - see https://github.com/embeddedt/embeddium/issues/97 for an example, and https://github.com/henkelmax/sound-physics-remastered/issues/172 for a technical explanation
* Entity Culling - essentially the same underlying issue as Sound Physics, despite being a different mod

# Miscellaneous

Issues that do not fit into the other categories.

* Chunk Sending, *if* used in combination with a Krypton port (e.g. Krypton Reforged/Pluto) - both mods implement the same optimization and conflict, causing strange behavior when joining the game for the first time, such as blocks not updating correctly when interacting with chunks