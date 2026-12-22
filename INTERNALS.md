# Where the 486 bytes go

The map doubles as a palette, the center ray doubles as a weapon sight, and a single rotating bit sets the pace of the game. You can follow all three in the [annotated machine code](COIL.hex).

| File offsets (hex, inclusive) | Bytes | Job |
| --- | ---: | --- |
| `0000–001D` | 30 | Set the video mode and initial player state |
| `001E–0041` | 36 | Build the arena |
| `0042–008F` | 78 | Compute the view direction and cast rays |
| `0090–00DC` | 77 | Shade the surfaces |
| `00DD–011A` | 62 | Draw the gun, sight and status bars |
| `011B–017B` | 97 | Read the keyboard, fire, turn and move |
| `017C–01C3` | 72 | Move enemies and handle contact |
| `01C4–01D3` | 16 | Display the result and restart |
| `01D4–01E5` | 18 | Look up a map cell |
| **Total** | **486** | **196 x86 instructions** |

## A map made of colors

Each cell is one byte in a 16 × 16 grid. Zero means empty floor. The two solid values, `11` and `04` in hex, are also the VGA palette indices for dark gray and dark red. The renderer can start painting with the value it just read.

```text
################
#...............
#.X.>.X...X...X.
#...............
#...#...#...#...
#...............
#.X...X...X...X.
#...............
#...#...#...#...
#...............
#.X...X...X...X.
#...............
#...#...#...#...
#...............
#.X...X...X...X.
#...............
```

`>` is the starting position and heading. `X` marks the sixteen cubes. `#` marks walls and pillars.

Why are two edges open? Both position coordinates wrap after 16 tiles. Walking past the right edge would take you into column zero, which is solid. Row zero does the same job for the bottom edge. The game builds the entire grid at startup.

## One ray per column

The x87 computes the sine and cosine of the player's heading once per frame. For each of 320 columns, the game steps along a ray until it hits a solid cell. It paints outward from the horizon in mirrored pairs of pixels. The farther the ray traveled, the faster the loop advances through the face of the cube or pillar, so distant objects appear shorter.

The center ray saves the address of the first solid cell it hits. Space checks that address. If the cell is red, the game clears it and decrements the enemy count. There's no separate aiming calculation.

## Eight inputs per enemy turn

The clock starts at `10000000` in binary. Each action rotates it one bit to the right. On the eighth rotation, the set bit passes through the CPU's carry flag and the enemies act. Waiting costs nothing. Walking into a wall costs a turn.

The game scans outward from the player's cell in both directions through map memory. Each cube tries to close the gap between rows first, then between columns. Cubes can block each other. Because updates happen in place, a cube crossing from the first scan into the second can act twice.

## Try a one-byte change

Copy [COIL.hex](COIL.hex) to `hard.hex`. On the row starting at `0018`, replace `6a 80` with `6a 88`. The clock now has two set bits four places apart. Enemies act every **four** inputs.

```sh
xxd -r hard.hex > hard.com
wc -c < hard.com
cmp -l COIL.COM hard.com
```

You should still get 486 bytes. The comparison should report a single difference at byte 26, counting from one. Run `dosbox hard.com` to try it.

## Editing the listing

The left column contains hexadecimal **file offsets**. DOS loads the first byte of a `.COM` program at offset `0100` in its program segment. To see those load addresses in an independent disassembly, use `ndisasm -b 16 -o 0x100 COIL.COM`.

Keep the spaces between the bytes and the comment column. Keep the number of bytes per row unchanged for simple edits. `xxd -r` follows the offsets and can silently skip malformed input. Inserting or removing instructions can require updating later offsets and relative jumps or calls.

Use a fresh output file and compare it with `COIL.COM`. For an unchanged rebuild, the SHA-256 digest must match [SHA256SUMS](SHA256SUMS). For a patch, inspect the differences and play through the changed behavior.
