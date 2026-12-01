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

Press **`K`** while it runs (or start with `--karaoke`). Instead of the scrolling
lyrics, you get one line at a time with the words highlighted as they are sung:

- words already sung take the theme colour,
- the current word is highlighted and underlined,
- the rest of the line stays dimmed, with the next line below it.

It uses the exact per-word timing when the `.lrc` has enhanced `<mm:ss>` tags;
otherwise the words are spread across the line by syllables, so it still works
with ordinary synced lyrics. In image mode the line is drawn with your chosen
font (press `i` to toggle image mode, `K` to toggle karaoke).

Other keys: `?` shows all controls, `t` theme, `a` alignment, `+`/`-` size,
`f` font, `[`/`]` shift the timing, `0` reset it, `q` quit.

