# Encore Life

Conway’s Game of Life for the TI-99/4A. Watch eight starting patterns evolve on a 64 × 48 grid. Cells that leave one edge reappear on the opposite edge.

[Download the RPK](https://github.com/Distortions81/Encore-Life/releases/download/v1.1.0/EncoreLife-6K.rpk) · [Download the raw GROM](https://github.com/Distortions81/Encore-Life/releases/download/v1.1.0/EncoreLifeG.bin)

![Encore Life cycles through eight patterns, from the Gosper glider gun to Diehard, in green on black](EncoreLife.gif)

*All eight patterns running at the speed of an emulated 3 MHz TI-99/4A. Each press of Space starts the next pattern.*

## Performance

Encore Life averaged **18.35 generations per second** across all eight built-in patterns on an emulated 3 MHz TI-99/4A.

### Randomized board comparison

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

The sequence is Gosper glider gun, R-pentomino, line, pulsar, random soup, acorn, glider fleet and Diehard. Diehard goes blank after 130 generations. Press Space to start again with the gun.

## Requirements

The cartridge uses the stock console’s 256-byte scratchpad and 16 KiB of video RAM. No 32 KiB expansion or Encore hardware is required. Both downloads contain the same game. This repository distributes the binaries and documentation only.

## SHA-256

| File | Digest |
| --- | --- |
| EncoreLife-6K.rpk | `d0e312a29588e58791f551988509ec5fb88b274d8b231bffe0e970d6ce993857` |
| EncoreLifeG.bin | `ebce6971800313a4ffcebf8c47c310c7ed1a59b9fa19894eb85dfb41b70ce285` |

## License

[MIT](LICENSE) © 2026 Carl Otto
