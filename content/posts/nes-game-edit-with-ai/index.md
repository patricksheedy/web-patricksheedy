---
title: "Edit NES Games with AI"
date: 2026-12-02
draft: false
tags: ["NES", "Retro Gaming", "AI", "Assembly"]
description: "Disassemble an NES ROM, have an AI coder modify the 6502 assembly, and reassemble it into a playable ROM."
---

In this guide, you will learn how to mod a classic NES game using an AI coder. The idea is simple: take an NES ROM, disassemble it into readable 6502 assembly, ask your AI coder to change the game logic, then reassemble it back into a playable ROM. We'll use Super Mario Bros as the example. No assembly experience required, the AI does the heavy lifting.

## Links

Retrodisasm Tool: https://github.com/retroenv/retrodisasm/releases/<br />
Helper Scripts: https://github.com/patricksheedy/ai-gamemods<br />

## Instructions

1. Download retrodisasm from the releases page above. Extract the executable and put it somewhere in your PATH so you can run it from any folder.
2. Clone the ai-gamemods repo:

   ```
   git clone https://github.com/patricksheedy/ai-gamemods
   ```

3. Copy your Super Mario Bros ROM into the `ai-gamemods` folder and name it `smb.nes`.
4. Disassemble the ROM:

   ```
   disasm.cmd smb.nes
   ```

   This creates `smb.asm` with the full game source.

5. Open your AI coder in the `ai-gamemods` folder and give it the prompt in the Prompt section below. Telling it not to test or compile keeps it focused on just editing the asm file, which is faster and avoids it getting stuck trying to run the game.
6. After it finishes making the changes, reassemble the ROM:

   ```
   asm smb.asm
   ```

7. This creates `smb-edit.nes`. Load it into your emulator and try it out. Mario should start as fiery Mario, jump 3 times as high, and be able to jump again in mid-air by pressing A.

## Prompt

```
smb.asm is a disassembly of Super Mario Bros on the NES. Make the following changes to the code.
Do not test or compile, just make the changes to the asm file.

* Mario will start the game as fiery Mario.
* Mario will jump 3 times as high as normal.
* If A is pressed while Mario is in the air he will jump again.
```

## Tips

- To mod a different game, copy in that ROM instead and change the file names in the commands and the game name in the prompt to match.
- If the AI struggles with a large asm file, ask it to first find the relevant routine (player movement, jump physics, power-up state) and then make the change.
- If the ROM doesn't boot or the game glitches, ask the AI to review its changes, then run `asm` again. Each reassembly overwrites `smb-edit.nes`.
- Only use ROMs you legally own, such as a dump of your own cartridge.
