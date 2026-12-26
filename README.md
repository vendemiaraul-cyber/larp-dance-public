# larp

A man dances in your terminal, and next to him runs code that looks very dangerous. Nothing gets hacked: it only prints.

## Run it

```
curl -fsSL https://raw.githubusercontent.com/vendemiaraul-cyber/larp-dance-public/main/larp.sh | sh
```

On FreeBSD, without curl:

```
fetch -qo - https://raw.githubusercontent.com/vendemiaraul-cyber/larp-dance-public/main/larp.sh | sh
```

Any key stops it.

It is one file, made in `sh`, and needs nothing but `sh` and `awk`, which Linux, macOS and the BSDs already have. It opens no connection, changes no file and doesn't need root. Make the window large to see him well.

To keep it, download `larp.sh` and type `sh larp.sh`.

## Credits

- The dance: a TikTok clip by [@mr.peter.edits.hv](https://www.tiktok.com/@mr.peter.edits.hv), made with [viggle.ai](https://viggle.ai), turned into letters. It belongs to its maker, so the licence of this repository doesn't cover it. If it is yours and you want it gone, open an issue
- The idea: vendemiaraul-cyber, who first made it a command of [PiOS](https://huggingface.co/datasets/BelgiumPegman/PiOS)
- The code: written with Claude, MIT licence
