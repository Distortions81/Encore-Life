# Encore Life

Conway’s Game of Life for the TI-99/4A. Let eight starting patterns cycle automatically on a 64 × 48 grid, or press **Space** to skip ahead. Cells that leave one edge reappear on the opposite edge.

[Download the RPK](https://raw.githubusercontent.com/Distortions81/Encore-Life/refs/heads/main/EncoreLife-6K.rpk) · [Download the raw GROM](https://raw.githubusercontent.com/Distortions81/Encore-Life/refs/heads/main/EncoreLifeG.bin)

![Encore Life cycles through eight patterns, from the Gosper glider gun to Diehard, in green on black](EncoreLife.gif)

*All eight patterns running at the speed of an emulated 3 MHz TI-99/4A. Each press of Space starts the next pattern.*

## Performance

The screensaver averaged **17.90 generations per second** over a complete eight-pattern cycle on an emulated 3 MHz TI-99/4A (8,810 generations in 492 seconds).

### Randomized board comparison (v1.1.0, before automatic reseeding)

| Metric | [Mark Wills’s Game of Life](https://tigameshelf.net/edu.htm) | Encore Life |
| --- | ---: | ---: |
| Grid size | 32 × 24 | 64 × 48 |
| Generations per second | 4.33 | 9.95 |
| Effective cells per second | 3,323 | 30,552 |

That's approximately **9.2× the effective cell throughput** on busy, evolving boards.

*Both programs ran in the same emulator on 100 random boards, tiled 2 × 2 for Encore Life. Only matching, nonrepeating generations counted (4,794 total).*

## Play

1. Load **EncoreLife-6K.rpk** in a TI-99/4A emulator that accepts RPK cartridges, or mount **EncoreLifeG.bin** as a 6 KiB GROM in slot 3 at `>6000`.
2. Choose **ENCORE LIFE** on the TI selection screen. The Gosper glider gun starts immediately.
3. Press **Space** to advance to the next pattern. Holding Space keeps the new pattern running. Release it before pressing again.

The sequence is Gosper glider gun, R-pentomino, line, pulsar, random soup, acorn, glider fleet and Diehard. After Diehard, the sequence loops back to the gun.

Each pattern runs for about a minute. The screensaver adds an occasional glider to active boards and small formations to quiet ones. If the board stops changing, it adds a fresh formation within about 1.4 seconds. If it stops again, the next pattern starts early.

## Requirements

The cartridge uses the stock console’s 256-byte scratchpad and 16 KiB of video RAM. No 32 KiB expansion or Encore hardware is required. Both downloads contain the same game. This repository distributes the binaries and documentation only.

## SHA-256

| File | Digest |
| --- | --- |
| EncoreLife-6K.rpk | `7d57b1a63ff3fe6b0fa19bfac3e758bb7275adba142282001144466694b3768f` |
| EncoreLifeG.bin | `7322368b4c9e57a065feca9d33d4dda5b95dbf8dd4c2830d62aa128fb7a892ab` |

## License

[MIT](LICENSE) © 2026 Carl Otto
