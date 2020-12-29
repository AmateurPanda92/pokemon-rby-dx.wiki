This page summarises the key specs of the Game Boy Color and its practical hardware capabilities (both officially-supported and documented hacks).

## Graphics

### Colour space

The colour space available[<sup>1, 2</sup>](#References) for the palettes includes a total of _32,768 colours_ (**15-bit RGB**, i.e. 5 bits per colour). Of these colours, up to _56 can be displayed on screen at any one time_ using standard display methods, but colours like black and white are often used in multiple palettes, due to many tiles needing them, so the total number of colours displayed at any one time (without clever coding trickery) is often less than 56 due to the repeated colours.

### Palette

The limitations[<sup>3</sup>](#References) of the graphics unit’s palettes are as follows:

* Up to **8 four-colour palettes** can be attributed to _background tiles_.
* Up to **8 four-colour palettes** can be attributed to _sprite tiles_ (although in practice this is _more like 3 colours_, as _at least one "colour"_ is always used to indicate _transparent pixels_).
* Each _background tile_ can use one of its 8 four-colour palettes.
* Each _sprite tile_ can use one of its 8 four-colour palettes.

## References

1. _“List of video game console palettes”_ article on **Wikipedia** – https://en.wikipedia.org/wiki/List_of_video_game_console_palettes#Game_Boy_Color
2. _“Pan Docs”_ documentation by **Pan et al.** – https://bgb.bircd.org/pandocs.htm#lcdcolorpalettescgbonly
3. _“How Graphics worked on the Nintendo Game Boy Color”_ video by **Modern Vintage Gamer** – https://www.youtube.com/watch?v=ZEJVOH6Pxkg
