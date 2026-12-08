# AI editor style books

Written style books for well-known creators' video editing looks. Hand one file to Claude (or any AI that edits or plans video) and it has the fonts, colours, caption placement, layouts, face framing, graphic cards, motion, pacing and sound habits it needs to edit your footage in that look.

## How to use it

1. **Pick a creator** from the table below and open their folder.
2. **Give `STYLE.md` to your AI** together with your footage or your brief. Paste the "Prompt to give your AI" block from the top of the file as your first message, and attach or paste the whole file.
3. **Review the result against the file.** Check the captions (size, position, colour), the layouts and the pacing numbers. Tell your AI which line it missed; every rule is written so you can point at it.

A `style.json` sits beside some style books with the clean numbers (colours, fonts, caption positions and sizes as fractions of the frame) for tools that want machine-readable values.

## The creators

| Creator | The look in one line | Format | Folder |
|---|---|---|---|
| Alex Hormozi | Plain full-frame talking head, one centred line of white lower-case captions, a red question card to open, yellow italic for another person's words, hard cuts only | 9:16 reels | [alex-hormozi](alex-hormozi/STYLE.md) |
| Kallaway | Dark split with a grid canvas on top and a rounded speaker card below, tiny white captions, typed headlines with a red pill | 9:16 reels (plus notes on long form) | [kallaway](kallaway/STYLE.md) |
| Patrick Dang | Full-bleed dark stack with an orange caption pill on the seam, glowing orange UI cards, serif italic for titles and the call to action | 9:16 reels | [patrick-dang](patrick-dang/STYLE.md) |
| Nick Saraev | Fast three-layout reel on a light paper plate, head cut out over a rounded panel, captions that change with the layout | 9:16 reels | [nick-saraev](nick-saraev/STYLE.md) |
| Dan Koe | Faceless black canvas, small white motion graphics that grow out of each other, tiny lower-case captions | 9:16 reels | [dan-koe](dan-koe/STYLE.md) |

Want your own? Copy [TEMPLATE.md](TEMPLATE.md), keep every heading in the same order, and fill it from your own videos.

## What a style book is

An AI editor works best with three files, each with one job:

1. **The style book** (this repo): how the video should LOOK. Fonts, colours, captions, layouts, graphics, motion, pacing.
2. **The rule book**: how the editing should be DONE. How to cut, what to keep, how to check the work. That is specific to your editor and is not part of this repo.
3. **The taste file**: what YOU like and dislike, learned from your notes on past edits. It sits on top of the style book and wins where they disagree.

A style book does not need the other two to be useful. Give it to your AI on its own and you will get much closer to the look than from a reference video alone.

## How these were made

Each style book was written from frame-by-frame measurements of the creator's publicly posted videos: caption positions and letter heights measured on frames, colours sampled from pixels, layout shares and cut rates counted by code, motion timed frame by frame. Every number says how many videos it came from. Where a source was silent, the file says "not measured" instead of guessing. Positions and sizes are fractions of the frame (y 0.00 is the top edge, 1.00 the bottom), so they work at any resolution.

## Disclaimer

These style books are an independent analysis of publicly posted videos. They are not affiliated with, sponsored by or endorsed by any creator named here. Creator names are used only to identify whose public editing style is described. No video, image, frame, font, logo or music from any creator is included.

Fonts named in these files are the property of their foundries. You must license any font you use. Free look-alikes are suggested where possible; the ones marked "suggestion, not measured" were not compared against the creator's frames.

Use these to learn a look and edit your own footage. Do not use them to pass your work off as a named creator's, or to copy their brand marks.

## License

The written descriptions are released under [CC BY 4.0](LICENSE).
