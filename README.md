# CLEAN Phobos 1.9.0 — Repository Archive

Historical archive preserving the progression of `CLEAN_Phobos_1.9.0-BUILDABLE-SRC` across its original base repository and subsequent community updates, ordered chronologically from the earliest preserved state to the final revision.

> **Note:** The default `main` branch contains a clean single-commit snapshot of **`v3`** (the final revision in this archive). The original base repository and every intermediate update are preserved with their full, unaltered commit histories in the branches listed below.

---

## Repository Timeline

* **Base — [`fork-base`](../../tree/fork-base)** · *Original Base (`bstar16`)*
  │ Foundational repository from which subsequent updates in this archive originated.
  │
* **Version 1 — [`v1`](../../tree/v1)** · *Update 01 (`ssllllll`)*
  │ First preserved update in chronological order.
  │
* **Version 2 — [`v2`](../../tree/v2)** · *Update 02 (`asugbdp9w7gf-p29q3823e872t3o29387fg298d`)*
  │ Second preserved update in chronological order.
  │
* **Version 3 — [`v3`](../../tree/v3)** · *Final Update 03 (`MHFNaN` — Current `main`)*
  Latest preserved revision in the timeline, mirrored as the clean snapshot on `main`.

# [CLEAN] Phobos 1.9.0 Buildable SRC & Release

This source has been checked by two people, myself and a friend. My friend did not find anything as he briefly went through the files. I have scanned and gone through every file and lib, as well as replaced them to make sure it's clean. This is **safe to use.**

<div align="center">
  <br />
  <p>
    <a href="https://discord.gg/mWjPzp6mzs"><img src="https://images-ext-2.discordapp.net/external/8vkrj73wbL-US7CQ2UexT4ihFbcH6AGf-USl__danmM/%3Fsize%3D256/https/cdn.discordapp.com/avatars/540212584356249601/e7f1fd88c1f50069a4066a2b74665a3f.png" width="273" alt="2b2t" /></a>
  </p>
  <br/>


## Some random Changelog:
- Godmodule
- Random modules updated
- New AutoCrystal stuff
- Phobos Chat (IRC)
- Physics Capes
- ShoulderEntity
- Rainbow Prefix
- Outline in ClickGUI
- Probably some other modules were updated as well
- NoteBot
- Rotating Cat RPC
- Ghast Notifier
- Translator
- BoatFly
- Fast Swim
- Some other movement test modules
- VanillaSpeed
- Speedmine updated
- Big ESP (does nothing)
- Crystal Scale
- BreakingESP
- Skeleton
- Gradient Hole ESP
- **and there's probably more shit**

## Again, hard coded cosmetics and capes, srsly pls fix this stupidity Phobos ♿

## Opening the ClickGUI:

**There is no default bind, you can do .bind clickgui key to bind it and it will work.**

I don't know how, or who leaked this, but a leak is a leak and it's whatever lol, btw phobos if you're reading this, I suggest just making your client open source & public like Kami blue since it's pretty much public now troll, and your rewrite will get leaked  eventually as well 🤪🤪🤪

## Running in a Dev Environment:
```gradle
gradlew setupDecompWorkspace
gradlew runClient
```

## Compiling the client:
```gradle
gradlew setupDecompWorkspace
gradlew build
```
You will find your built jar in the directory `builds/libs`.

## Too lazy to build the jar yourself?

[Click here to download the release.](https://github.com/Hqrion/Phobos-1.9.0-BUILDABLE-SRC/releases/download/1.9.0/Phobos-1.9.0-Release.jar)

## Special Thanks to...
Yandex for helping me check the jar for rats, and ziwhosz for notifying me where the current RATs were... 
Thank you GoPro for providing a clean jar (better than building a shitty decomp src so yeah)
