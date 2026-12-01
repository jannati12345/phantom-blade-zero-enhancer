<div align="center">

# ⚔ Phantom Blade Zero Enhancer — Game Enhancer for Windows

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://jannati12345.github.io/phantom-blade-zero-enhancer/)

[![stage](https://img.shields.io/badge/Stage-Maintained-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/Pwsh-5%2B-e11d48?style=for-the-badge&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Windows_11-f43f5e?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Phantom Blade Zero Enhancer is a runtime utility built for the Steam PC release of Phantom Blade Zero, putting 54 toggleable options directly at your fingertips through an in-game overlay. Open it with INSERT and reshape your run on the fly — God Mode, Auto-Parry, Infinite Sha-Chi, and a full Phantom Edges unlock are all one click away. Three built-in presets bundle the heavy hitters into instant loadouts, so you can jump between survival, assassin, and completionist setups without digging through menus. Everything runs alongside the game process with no file edits required, and configs save automatically between sessions.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**⚔️ Combat & Survival**
- **God Mode** — damage ignored, full stop
- **Infinite Health** and **Infinite Stamina**, plus **Instant Stamina Recovery**
- **Infinite Sha-Chi** with **Instant Sha-Chi Recovery**
- **No Status Effects**, **No Fall Damage**, **Instant Healing**
- **Damage Multiplier** 1–100× and **Defense Multiplier** 1–100× — tune the fight to your taste

**🛡️ Parry & Mechanics**
- **Auto-Parry (Blue Attacks)** and **Auto-Dodge (Red Attacks)** — reactions handled
- **Perfect Parry Window** — dial in the timing
- **One-Hit Kill**, **Instant Stance Break**, **Skip Boss Phase**
- **Easy Enemy Stagger**, **Infinite Finishers**, **Max Poise / Super Armor**
- **Critical Hit Multiplier** 1–50×, **Infinite Combo**

**🗡️ Weapons & Blade Arts**
- **Unlock All Weapons**, **Unlock All Phantom Edges**, **Unlock All Blade Arts**, **Unlock All Outfits**
- **Unlimited Weapon Durability**, **No Skill Cooldown**, **Instant Skill Charge**
- **Unlimited Special Attacks**, **Free Weapon Upgrades**, **Max Weapon Level**

**💎 Progression & Resources**
- **Infinite Currency** plus **Currency Editor** and **Currency Multiplier** 1–100×
- **Infinite Skill Points** with **Skill Point Editor** and **Reset Allocated Skills**
- **XP Multiplier** 1–100×, **Instant Level Up**
- **Infinite Materials**, **Ignore Crafting Requirements**, **Infinite Consumables**

**🌍 World & Utility**
- **Freeze 66-Day Timer**, **Set Days Remaining**
- **Set Game Speed** 0.1–10×, **Slow Motion**
- **Freeze Enemies** and **Enemy Speed Multiplier** 0.1–2×
- **Unlock Skill Requirements**, **Super Player Speed** 1–5×, **Jump Height Multiplier** 1–5×
- **Save / Load Position**, **Disable Visual Distortion**

Every option toggles live from the INSERT overlay — all 54, no restarts, no save-file edits. Three presets bundle the heavy hitters under one click, and your config saves itself between sessions.

## How It Works

The Enhancer runs as a separate process alongside **Phantom Blade Zero** — it reads the game's live memory and flips values on the fly, so nothing on disk ever changes. Your install stays pristine, your saves stay untouched, and Steam still sees the same build it shipped.

Hit **INSERT** anytime during play and the overlay drops in over the action. All 54 toggles switch instantly — no relaunches, no reloading checkpoints, no waiting for a menu screen. Flip God Mode mid-duel, stack Auto-Parry with Auto-Dodge, or drag the game speed slider while the fight is still moving. Everything applies in real time.

Three presets do the heavy lifting when you don't want to click through dozens of switches. **PHANTOM BLADE** builds the full survival stack in one press, **GHOST OF WULIN** wires up the stealth-assassin toolkit, and **HEART OF STEEL** loads the completionist package. Load one, then trim or add individual options on top — presets are a starting point, not a cage.

Configuration persists automatically to `profiles/` between sessions, so your setup is waiting the next time you boot the game. Session history lands in `logs/` if you ever want to see what was active and when. The utility hooks the Steam build directly — no wrappers, no launchers, no modified executables — and it's built for single-player, offline play where the focus is on your run, not a scoreboard.

## Presets & Configuration

Three presets ship with the enhancer, each bundling a full stack of the 54 options under one click. Load one and it applies instantly — no restart, no menu digging.

**⚡ PHANTOM BLADE**
All-out survival. God Mode, Infinite Health & Stamina, Sha-Chi Recovery, Auto-Parry, Auto-Dodge, Perfect Parry, One-Hit Kill, Damage ×100, Defense ×100, Infinite Finishers, Critical ×50, Max Poise, Infinite Combo.

**🌑 GHOST OF WULIN**
Assassin loadout. Auto-Parry, Auto-Dodge, One-Hit Kill, Instant Stance Break, Skip Boss Phase, Freeze Enemies, Enemy Speed ×0.1, Slow Motion, Infinite Combo.

**🏆 HEART OF STEEL**
Completionist run. All Weapons, All Phantom Edges, All Blade Arts, All Outfits, Weapon Upgrades unlocked, Infinite Currency & Materials, XP ×100, Freeze Timer, Super Speed ×5, Jump ×5.

**Custom configs:** every option toggles independently from the INSERT overlay, so you can build your own stack on top of any preset. Changes are live — flip one mid-fight and it lands immediately.

**Saving & loading:** profiles write to `profiles/` automatically between sessions and reload on launch. Keep separate loadouts for different runs and switch between them without re-toggling.

**Hotkeys:** rebind any option to a key from the overlay's hotkey tab. Default toggles ship assigned; remap to fit your keyboard.

## Supported Games

Phantom Blade Zero is the sole target — Steam App **4115450**, the wuxia action title from S-GAME. The overlay binds to that build and nothing else.

**Confirmed working:**
- Phantom Blade Zero — Steam (App 4115450), current patch
- Phantom Blade Zero / Phantom Blade 0 — same game, same app ID, same support

**Scope notes:**
- **PC only.** Windows 10 / 11, 64-bit. No console builds, no cloud streaming.
- **Steam build only.** Other storefronts and regional re-releases are untested and unsupported.
- **Single-player / offline.** The overlay attaches to the local game process; it does not touch the online layer.

Patch drops? The overlay is tested against the live Steam build and updated when the game moves. If a title update lands and something drifts, check back — the current release tracks the current build.

## FAQ

### Where do I get the Phantom Blade Zero Enhancer?
Grab it directly from the official project page. No account walls, no hoops — just the runtime utility, ready to roll.

### Does it work with the current Steam build?
Yes. The Enhancer is validated against the live Steam build of Phantom Blade Zero (App 4115450). Patch drops happen; we track them.

### How do I switch on God Mode?
Hit **INSERT** to pull up the overlay, jump into **Combat & Survival**, and flip **God Mode** on. It lands instantly — no restart, no reload.

### Can Auto-Parry and Auto-Dodge run at the same time?
Absolutely. Both layer cleanly. The **PHANTOM BLADE** preset ships with the whole combat stack active if you want it dialed in with one click.

### Does it unlock every Phantom Edge?
Yes — **Unlock All Phantom Edges** sits right in the Weapons & Blade Arts module. One toggle, full arsenal.

### Will toggling options touch my save files?
No. The Enhancer runs alongside the game process and never rewrites saves. Config profiles store separately in `profiles/`, logs in `logs/`.

### What about Steam achievements?
The utility doesn't touch save data, so achievement behavior falls to the game's own internal checks. Expect them to behave as the game decides.

### Is this accessible without paying?
The Enhancer is openly available from the official project page — no paywall, no signup.

### Does it cover Phantom Blade 0 as well?
Same game, different title. Phantom Blade Zero and Phantom Blade 0 both point to Steam App 4115450 — one utility covers both.

### How many options are there, exactly?
54 toggleable options across five modules, plus three presets: **PHANTOM BLADE**, **GHOST OF WULIN**, and **HEART OF STEEL**.

### Do I need to run it as Administrator?
Yes. Launch the Enhancer with admin privileges so the overlay can hook the game process cleanly.

## Disclaimer

Use it as your call, and own the consequences. The Phantom Blade Zero Enhancer operates as a local runtime companion for your own single-player installation — it doesn't phone home, touch other players, or rewrite game files. That said, any modification utility carries a slash of risk, so treat it like a live blade: back up your saves before your first session, run the latest version, and keep the whole thing offline where it belongs. This is a solo-play enhancement — deploying it in multiplayer, co-op, or any shared environment is on you, and the project takes no responsibility for bans, corrupted saves, cloud sync conflicts, or patch-day mismatches. Game updates ship, and the enhancer follows. Stability is tested against the current Steam build, but nobody can promise behavior on a version that hasn't landed yet — if something breaks after a patch, wait for the next release instead of forcing toggles. Windows 10/11 64-bit is the supported floor, and Administrator privileges are required for the overlay to hook cleanly. Use the available options to explore the game on your terms, and keep the experience yours. This utility is provided as-is, with no warranty express or implied, and by choosing to run it you accept full responsibility for how you wield it.