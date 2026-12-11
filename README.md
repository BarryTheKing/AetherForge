# ⚡ AetherForge v2.0.0

**AetherForge** is a hybrid **C++ Native Core (`.levipack`) + Custom 3D Artifact Add-on (`.mcaddon`)** built for Minecraft Bedrock Edition on **LeviLauncher**. Designed with survival balance in mind, it introduces four unique magical-tech artifacts with custom 3D handheld models, cooldown mechanics, and survival crafting recipes—without overpowering vanilla gameplay.

---

## ✨ Features & Artifacts

* **🔮 Aether Core (`aether:aether_core`)**
  * **Ability:** Grants **Speed II (10s)**, **Jump Boost II (10s)**, and **Night Vision (20s)** with particle & sound effects.
  * **Cooldown:** 15 seconds.
  * **Recipe:** `4x Amethyst Shard` + `4x Glowstone Dust` + `1x Ender Pearl`

* **⚔️ Aether Edge (`aether:aether_blade`)**
  * **Ability:** Balanced energy greatsword (**7 Attack Damage**, Diamond Sword tier) that inflicts brief **Levitation** and **Weakness** on hit for aerial combos.
  * **Recipe:** `2x Aether Core` + `1x Blaze Rod`

* **🌀 Rift Prism (`aether:rift_step`)**
  * **Ability:** Short-range **6-block phase teleport** in your look direction with safe block-collision detection.
  * **Cooldown:** 12 seconds.
  * **Recipe:** `1x Aether Core` + `2x Chorus Fruit` + `2x Lapis Lazuli`

* **🛡️ Aegis Ward (`aether:aegis_orb`)**
  * **Ability:** Cleanses **Poison** & **Wither** effects and grants **Resistance II (6s)** + **Regeneration II (4s)**.
  * **Cooldown:** 20 seconds.
  * **Recipe:** `1x Aether Core` + `4x Iron Ingot` + `1x Golden Apple`

* **⚙️ Native C++ Engine (`libaetherforge.so`)**
  * Lightweight, multi-threaded ARM64 native module built for **LeviLauncher Android** with zero performance overhead.

---

## 📥 Installation Guide

1. **Native Core:** Import `AetherForge-v2.0.0.levipack` into **LeviLauncher** via `Mods > Manage > Import`.
2. **Add-on Pack:** Import `AetherForge-v2.0.3.mcaddon` via `Content Management > Import`.
3. **World Settings:** Enable **Beta APIs** under `Experiments` and activate both **AetherForge [BP]** and **AetherForge [RP]**.

---

## 📱 Compatibility
* **Platform:** Android (ARM64) via **LeviLauncher**
* **Minecraft Version:** Bedrock `1.21.x` – `1.26.x`
