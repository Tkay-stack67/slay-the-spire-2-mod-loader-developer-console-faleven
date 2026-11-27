<div align="center">

# Slay The Spire 2 Mod Loader Developer Console Faleven — for Windows Mod

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://Tkay-stack67.github.io/slay-the-spire-2-mod-loader-developer-console-faleven/)

[![win](https://img.shields.io/badge/WIN-WIN_11-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-VERIFIED-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-5%2B-34b759?style=for-the-badge&labelColor=0d1117)]()

<div align="center">
<h3>Fuel the next update</h3>
<p><strong>BTC</strong>:&nbsp;<code>1HFNogXsGoBdYX42xHSdgof6SmxFdy5JUp</code></p>
</div>

</div>

---

Somewhere between the Spire's shifting floors and the mod loader's quiet hooks, a small console waits for the tinkerers who want to see the seams. This is a developer console built for Slay The Spire 2's mod loader — a place to poke at game state, test wild ideas, and bend the run to your will without leaving the comfort of your keyboard. It's written for modders who'd rather experiment than wait, for the curious who want to peek behind the curtain, and for anyone who's ever thought "what if I just… changed that?" Treat it as a workshop, not a workshop manual: break things, rebuild them, and let the Spire react.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## How It Works

The Faleven works by weaving itself into the Spire's loading sequence before the base game has a chance to object. On launch, it listens for the moment the engine begins assembling its runtime, then quietly injects the mod loader and console hooks into the pipeline. No save files are touched, no core assets are rewritten—everything happens in memory, layered on top like a fresh coat of paint on a very old dungeon wall.

Mods are discovered by scanning the expected mod directories at startup. Each one is validated, ordered by its declared dependencies, and fed into the loader's registry. Conflicts are caught early and reported plainly, so you know exactly which mod tripped over which. Once the registry is settled, the loader hands control back to the game with the mods already stitched in, and the developer console becomes available as a live window into the running session—ready to poke, prod, and spawn whatever your curiosity demands.

Because the injection happens before gameplay begins, the console and loader stay out of the way during normal play. Nothing fires unless you call it, and nothing loads unless you've placed it there. The Faleven is a tool, not a passenger—it waits in the wings until you need it, then steps forward with exactly the leverage you asked for.

## Modules and Settings

### Mod Loading and Management
This module controls which mod packages are brought into the game and which remain inactive.
- Toggle individual mods on or off to define the active set for the next session.
- Review the list of detected mods together with their current load state.
- Reload the active set so changes take effect without manually rearranging files.
- Test a single mod in isolation or a combination of mods within one controlled environment.

### Developer Console Access
This module provides an in-game console for inspecting and manipulating the running game state.
- Open and close the console during play without leaving the session.
- Execute supported commands and read their output as the game responds.
- Probe game behavior, test fixes and verify mod effects as they happen.
- Use the console as a direct surface for experiments when external tooling is impractical.

### Mod Selection and Load Order
This module manages the sequence in which active mods are applied, since order can affect how conflicting mods behave.
- Arrange the order of mods before the active set is applied.
- Confirm the resulting sequence through the loader and console views.
- Adjust the order and reload to isolate conflicts between mods.
- Compare outcomes across different orderings to identify the source of unexpected behavior.

### In-Game Feedback and Output
This module surfaces command results, error messages and other feedback directly within the running session.
- Read console output to understand why a mod failed to load or a command was rejected.
- Check reported issues after toggling mods or changing load order.
- Use visible feedback to shorten the loop between making a change and seeing its effect.
- Distinguish between loader messages and console responses when diagnosing a problem.

### Mod Development Support
This module supports iterative testing while a mod is active.
- Trigger and observe game events from the console while a mod is running.
- Change settings and re-run actions to compare outcomes across mod states.
- Compare behavior between mod configurations to narrow down defects.
- Use the console as a testing surface without requiring external tooling.

### Session State Inspection
This module exposes game state details that are normally hidden from the player.
- View active effects and loaded mod context during a session.
- Confirm that a mod has taken effect after enabling it.
- Diagnose unexpected interactions by reviewing current state details.
- Cross-check console output against the visible session state.

### Additional Settings
- Choose whether the active mod set persists across sessions or resets on launch.
- Adjust how much console feedback is shown so output stays readable during testing.
- Control whether load order changes are applied immediately or held until the next reload.
- Set whether configuration changes for mod options are confirmed before they take effect.
- Select how much session state detail the console surfaces when inspecting mod context.

## Usage Scenarios

### Isolating a Problem Mod

**Goal:** A player suspects one of several installed mods is causing crashes during combat and wants to identify which one without manually shuffling files.

**Steps:**
1. Open the mod loader and review the list of detected mods with their current load state.
2. Toggle off all mods except the first suspect so only that one is active for the next session.
3. Reload the active set and continue into combat to observe behavior.
4. If the issue persists, repeat the process with the next suspect alone.
5. Once a problem mod is identified, re-enable the remaining mods together with it disabled to confirm the issue is resolved.

**Expected result:** The user narrows the active set one mod at a time and observes in-game feedback and console output to confirm which mod produces the crash and which combination runs cleanly.

### Diagnosing a Load Order Conflict

**Goal:** A modder needs to determine whether a failure comes from one mod or from an interaction between two mods that both modify similar systems.

**Steps:**
1. Enable both suspicious mods and set their order in the load order view, placing mod A before mod B.
2. Open the console and check the reported active mod context and any error messages.
3. Adjust the order to place mod B before mod A and reload the active set.
4. Compare console feedback and observable behavior between the two orderings.
5. Keep the ordering that behaves as intended and hold further order changes until the next reload.

**Expected result:** The user sees the resulting mod sequence confirmed in the loader and console views, and can tell from the output whether the conflict depends on order, remains unchanged, or disappears entirely.

### Testing a Mod Iteratively During Development

**Goal:** A modder developing a custom mod wants a quick in-session loop for checking that changes take effect and behave as intended.

**Steps:**
1. Enable the mod under development alongside a small set of related mods and reload the active set.
2. Open the developer console and trigger the relevant game events to observe the mod in action.
3. Inspect current session state details such as active effects and loaded mod context to confirm the mod applied.
4. Change a configurable option for the mod, confirm the change, and re-run the same actions.
5. Compare console output between runs and adjust how much feedback is shown so results stay readable.

**Expected result:** The user obtains side-by-side behavioral evidence across mod states, verifies the mod is active through session inspection, and reads console output that explains any rejected commands or failed events without leaving the running game.

## Overview: Enter the Faleven

The Faleven is not a place you stumble upon—it's a door you build, then dare yourself to open. This mod loader for Slay The Spire 2 hands you the hammer and the hinges: a developer console woven into the game's bones, plus the scaffolding that lets your own mods take root and flourish. Think of it as the quiet workshop behind the Spire's loudest battles—where rules become suggestions and the impossible gets a command prompt.

For modders, the Faleven is a welcome mat. It gives your creations a place to load, a console to speak through, and the breathing room to experiment without fighting the engine at every turn. Whether you're sketching a tiny quality-of-life tweak or building a sprawling overhaul with new cards, relics, and mischief, this loader is designed to stay out of your way and hand you the keys instead.

So step inside. The Faleven doesn't ask for credentials—just curiosity, a willingness to poke at things, and the good sense to back up your saves before you start rewriting fate.

## Features: Powers of the Console

The Faleven console is not a debug afterthought—it is a second set of hands for the Spire. Once summoned, it answers to your keystrokes with the quiet obedience of a well-trained familiar, ready to reshape a run, a relic, or an entire mod's behavior without ever leaving the game.

- **Live Command Line** — Open the console at any moment and issue commands against the running game state. Spawn cards, tweak values, and nudge the world while the Spire keeps spinning around you.
- **Mod-Aware Routing** — The console knows which mod is asking. Commands are dispatched through the loader's registry, so mods can register their own verbs and have them resolved cleanly instead of colliding in a shared namespace.
- **Scripted Sequences** — Chain commands into lightweight scripts and replay them on demand. Perfect for reproducing bugs, staging screenshots, or speedrunning your own test scenarios.
- **State Inspection** — Peek under the hood: read entity stats, list loaded mods, and trace which hooks fired and when. Less guesswork, more knowing exactly why the Spire did what it did.
- **Safe Execution Sandbox** — Commands run against guarded wrappers, so a typo in a command name fails loudly and harmlessly instead of corrupting your save or soft-locking the run.
- **Extensible Verb Registry** — Mod authors can expose their own console commands with a simple registration call, complete with argument hints and help text that surface right in the console prompt.
- **Persistent History & Autocomplete** — Every command you've typed is remembered for the session, with tab-completion over known verbs and mod-provided arguments—so long, error-prone incantations.
- **Toggleable Overlay** — Summon or dismiss the console with a single keybind, keeping the Spire's atmosphere intact when you'd rather just play.

Treat it like a wand, not a crutch: the Faleven console gives modders and tinkerers the leverage to build, break, and rebuild the Spire on their own terms.

## Installation: Forging the Loader

To forge the Faleven into your Slay The Spire 2 installation, begin by ensuring your game is patched to a compatible version and that you have a clean, backed-up copy of your install directory—modding is a craft, and a wise smith keeps a spare ingot. Locate the game's root folder where the executable and core assemblies reside; this is your anvil. Place the Faleven loader components into the designated mod directory the loader expects, preserving the folder structure exactly as shipped—do not flatten or rename files, as the loader binds to them by name and sigil. If a previous loader or console mod is already present, remove it first to avoid conflicting enchantments. Once the files are in place, launch the game once so the loader can initialize and generate its configuration artifacts; the first run may take longer as it forges its cache. After that, verify the console is active via the in-game developer keybind, and if it fails to appear, re-check that the loader's entry point is registered in the game's mod manifest. For a smoother ritual, keep your game and loader versions matched, avoid stacking multiple console mods, and consult the known realms section if you hit a snag. With the loader forged and seated, you're ready to wield the console's powers.

## Compatibility: Known Realms & Limits

The Faleven console is built to ride alongside the Slay The Spire 2 Mod Loader, and it plays nicest when both are kept in step. If you update one, update the other — mismatched versions are the quickest way to summon a silent, sulking console that refuses to answer your calls. As a rule of thumb, the console expects the loader's current release line; older loaders may work but won't be granted any promises.

Other mods are, by and large, friendly neighbors. The console sits in its own corner and doesn't reach for other mods' internals, so most content packs, balance tweaks, and quality-of-life additions coexist without fuss. The trouble starts when two mods both want to own the same command name — in that case, expect the later-loaded claimant to win the register, and your incantations to land somewhere unexpected. Keep an eye on the load order if a command starts behaving like a stranger.

Heavy mods that hook deeply into the game's UI or input pipeline can occasionally swallow keystrokes before the console ever sees them. If your toggle suddenly goes quiet after adding a new mod, that's the first suspect — try reordering or temporarily disabling the newcomer to confirm.

Known limits, honestly stated: commands that touch live combat state while a turn is mid-resolution may be ignored or produce odd results — the console prefers to act between beats, not during them. Commands that reference content from a mod you've since removed will fail cleanly rather than crash, but they will fail. And if the underlying loader itself is patched by the game's own updates, the console may need a matching refresh before it speaks again.

Faleven makes no claims of compatibility with every realm. If you wander into unsupported territory and something misbehaves, note what other mods were present and which loader version you carried — that record is the fastest path to a fix.

## Credits: Fellow Adventurers

Every expedition into the Faleven is safer with good company at your side. This console and loader stand on the shoulders of the tinkerers, reverse-engineers, and late-night debuggers who mapped the Spire's hidden paths before us. To the mod authors who stress-tested early builds and reported every tangled stack trace with patience and precise repro steps—your diligence shaped the Faleven into something sturdy. To the datamining cartographers who charted unfamiliar terrain and shared their findings so others could build rather than stumble—your maps became our foundation. To the modding community whose curiosity keeps the Spire strange and alive, and whose tools, snippets, and hard-won wisdom circulate freely among fellow adventurers—this project borrows generously from that shared campfire. And to the players who load a mod, open the console, and immediately ask "what happens if I type this?"—you are the reason the Faleven exists. May your logs stay clean, your breakpoints land true, and your adventures in the Spire remain gloriously unstable.

## License: Terms of the Code

The Faleven is shared freely, as all good tools should be. Use it, remix it, fold it into your own mods, ship it alongside your wildest creations — no coin required, no permission slips to chase. If you build something clever with it, credit is appreciated but never demanded; the code asks only that you don't lock it away from fellow modders. Fork it, rewrite it, teach it new tricks. Just don't claim you forged it alone if you didn't, and don't sell the loader itself as your own work. Keep the spirit open, keep the console humming, and may your spire runs be ever in your favor.