![COIL cover illustration — a red cube with a glowing yellow slit faces a silver gun in a dark arena](media/cover.webp)

# COIL for DOS

**A turn-based first-person shooter in 486 bytes of hand-encoded x86 machine code.** Sixteen red cubes are closing in. Every eighth keypress, they take a turn. Stand still and the world waits.

[**Download COIL.COM**](https://github.com/gokayfem/coil-dos/releases/download/v1.0/COIL.COM) · [Read the machine code](COIL.hex) · [See where the bytes go](INTERNALS.md) · [MIT license](LICENSE)

## Gameplay

<p align="center">
  <img src="media/play.gif" width="640" alt="DOS gameplay showing a silver gun turning between striped pillars and firing at red cubes">
</p>

The footage shows the game's 320 × 200 VGA output at a 4:3 display ratio. See the [screenshots and cover art notes](media/ART.md).

## Play

Save `COIL.COM` in a folder of its own. With [DOSBox Staging](https://www.dosbox-staging.org/) on your path, open that folder in a terminal and run

```sh
dosbox COIL.COM
```

On a DOS PC, run `COIL.COM` directly. It needs VGA, a 386-class or later CPU, and an x87 FPU with `FSINCOS`. It has no audio or external game files.

| Key | Action |
| --- | --- |
| ↑ / ↓ | Move forward / backward |
| ← / → | Turn left / right |
| Space | Fire at the white dot in the center |
| Esc | Quit during play |

**Look at the two bars in the lower left.** Cyan shows your health, starting at eight. Red shows the cubes left. A hit destroys one cube. An adjacent cube can take one health point on its turn. Shots cost a turn even when they miss.

The whole screen turns **cyan if you win** or **red if you lose**. Press any key to restart. Try firing three times from the starting position, then check behind you.

Stick to the listed keys. To save space, the game reads only part of each movement key's scan code, so other keys can also move or turn you.

## Rebuild it

[`COIL.hex`](COIL.hex) is the editable source. Each row gives the file offset, instruction bytes and an explanation. Use `xxd` to turn the listing back into the exact DOS executable.

```sh
xxd -r COIL.hex > rebuilt.com
cmp COIL.COM rebuilt.com
wc -c < rebuilt.com
```

An unchanged listing gives a silent comparison and a count of `486`. [The byte guide](INTERNALS.md) explains the raycaster, the enemy clock and a one-byte difficulty change.

## The game in a QR code

<p align="center">
  <img src="media/coil-qr.png" width="420" alt="QR code containing the full COIL.COM executable encoded as Base64">
</p>

The [full-size QR code](media/coil-qr.png) holds all 486 bytes as Base64 text. You can recover the executable offline with the [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp) reader.

```sh
ZXingReader -bytes media/coil-qr.png | base64 -d > restored.com
cmp COIL.COM restored.com
```

If you only have the image, check the result against the [release checksum](SHA256SUMS) before running it.

The byte count covers the game executable alone. The documentation, images and DOS environment are separate.

## Citation

If you use this repository in your work, please cite it using the BibTeX below or the [citation metadata](CITATION.cff). Please also cite any third-party work you use.

Repository maintained by [Gökay Aydoğan](https://www.researchgate.net/profile/Goekay-Aydogan-2) at [fal.ai](https://fal.ai) ([ORCID](https://orcid.org/0000-0002-2343-9433) · [gokay@fal.ai](mailto:gokay@fal.ai)).

<details>
<summary>📚 <i>BibTeX</i></summary>

```bibtex
@misc{aydogan2026coildos,
  author       = {Gökay Aydoğan},
  title        = {{COIL for DOS}},
  year         = {2026},
  howpublished = {\url{https://github.com/gokayfem/coil-dos}},
  note         = {GitHub repository, fal.ai},
  url          = {https://github.com/gokayfem/coil-dos}
}
```

</details>
