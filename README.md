# ✨ lyrics
Lyrics that don't look like shii in your terminal

## DEMO 1
https://github.com/user-attachments/assets/f3558c07-5c9e-4330-84ca-b0b973975671


## DEMO 2
https://github.com/user-attachments/assets/1f8e6910-7c7e-4ceb-b62e-76f72b936405


# ❔ installation
```bash
git clone https://github.com/CheikhNaro/lyrics.git
```
```bash
cd lyrics
```
```bash
chmod +x install.sh
```
```bash
./install.sh
```

## 🎤 Karaoke mode

Press **`k`** (or **`K`**) while it runs, or start with `--karaoke`. The scrolling
lyrics are replaced by a sylla-style karaoke screen:

- the word being sung is drawn in **giant pixel letters** (quadrant blocks),
- the whole line sits underneath, with the current word highlighted,
- words already sung are dimmed out, and the line window follows the voice.

Image mode is automatically paused while karaoke is on (the big letters are drawn
directly in the terminal, so nothing gets cut off); press `i` and you will be
asked to leave karaoke first, or press `k` again to go back to image mode.

It uses the exact per-word timing when the `.lrc` has enhanced `<mm:ss>` tags;
otherwise the words are spread across the line by syllables, so it also works with
ordinary synced lyrics.

Other keys: `?` shows all controls, `t` theme, `a` alignment, `+`/`-` size,
`f` font, `[`/`]` shift the timing, `0` reset it, `q` quit.


