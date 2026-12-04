# Living World (Fabric, Minecraft 26.3)

Layer 1: drives + personality, hunting, fleeing, herd alarm, herd cohesion.

## Build
Requires JDK 25.
    ./gradlew build        # jar appears in build/libs/

If your Gradle wrapper is missing, generate a fresh template at https://fabricmc.net/develop
(Minecraft 26.3), then copy `src/` from this project into it.

## Test in game
1. Put the jar and Fabric API in your mods folder (Fabric Loader 0.19.5).
2. Make a creative world, spawn a wolf and 3-4 sheep.
3. Run `/mind starve` and watch: the sheep spot the wolf, run as a herd, the wolf hunts.
4. `/mind` shows hunger and personality of the nearest mob.
5. Hit one cow: the whole herd flees from you.

## Get the jar without installing anything (GitHub Actions)
1. Create a free GitHub account and a new empty repository.
2. Upload all files of this project (keep the `.github` folder).
3. Open the **Actions** tab -> "Build mod jar" runs automatically (or press "Run workflow").
4. When it turns green, open the run -> **Artifacts** -> download `livingworld-jar`.
5. Unzip it: use the jar WITHOUT "-sources" in its name. Put it in `mods/` next to Fabric API.
If the run is red, open it, copy the error text and send it to me.

## Layer 2 (added)
- Mourning: when an animal dies, herd-mates gather at the spot and stand quietly (smoke puffs).
- Play: baby animals chase each other, hop and dart away.

## Layer 3 (added)
- Wolf packs: the boldest wild wolf nearby leads; others follow, join the leader fights and share kills.
- Undead hordes: zombies, husks, skeletons and strays stick together and join each other fights.
- Animals now flee from monsters within ~12 blocks (not just predators). Golems/villagers are excluded.
- `/mind` shows PACK LEADER / pack member for wolves.

## Layer 4 (added)
- Drinking: thirsty animals walk to the shore, look down at the water and splash. `/mind` shows thirst.
- Lightning and primed TNT make every animal nearby scatter in panic.
- Scavenging: hungry predators that did not make the kill come, stand over the body and eat.
