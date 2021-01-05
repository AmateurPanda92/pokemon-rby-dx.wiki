The information documented here is that which was found as a result of [issue #1](https://www.github.com/AmateurPanda92/pokemon-rby-dx/issues/1). It was necessary before any other major work on this project took place to determine what technical limitations would have to be imposed on any new graphics, so that [our lead artist](https://www.github.com/JackalOfTime) could make a start on the new Pokémon battle sprites.

## GitHub issue

[**Issue #1** – _Determine what palette limitations will be for new Pokémon sprites_](https://www.github.com/AmateurPanda92/pokemon-rby-dx/issues/1)

## Findings

### Modern Vintage Gamer YouTube video

[This MVG video](https://www.youtube.com/watch?v=ZEJVOH6Pxkg) confirms what I, [Andi](https://www.github.com/andidavies92), believed to be the case regarding colour palettes for the background and sprite layers, whereby the following limitations exist:

* Up to **8 four-colour palettes** can be attributed to _background tiles_.
* Up to **8 four-colour palettes** can be attributed to _sprite tiles_ (although in practice this is _more like 3 colours_, as _at least one "colour"_ is always used to indicate _transparent pixels_).
* Each _background tile_ can use one of its 8 four-colour palettes.
* Each _sprite tile_ can use one of its 8 four-colour palettes.

![image](https://user-images.githubusercontent.com/17612522/88446344-1fbdda80-ce21-11ea-83db-9a7291c4ab75.png)

![image](https://user-images.githubusercontent.com/17612522/88446312-e5543d80-ce20-11ea-82b0-bc36f890d6cb.png)

![image](https://user-images.githubusercontent.com/17612522/88446322-f9983a80-ce20-11ea-93a8-00338b877851.png)

### Wikipedia

According to [this Wikipedia article](https://en.wikipedia.org/wiki/List_of_video_game_console_palettes#Game_Boy_Color), the colour space available for the palettes includes a total of 32,768 colours (15-bit RGB, i.e. 5 bits per colour). Of these colours, up to 56 can be displayed on screen at any one time using standard display methods, but colours like black and white are often used in multiple palettes, due to many tiles needing them, so the total number of colours displayed at any one time (without clever coding trickery) is often less than 56 due to the repeated colours. These findings tally with MVG’s video above.

### Pan Docs

All this is also corroborated by this specification document: https://bgb.bircd.org/pandocs.htm#lcdcolorpalettescgbonly

### Graphics layer investigation

I was pretty sure already that this was the case, but I’ve now confirmed through an emulator by disabling each layer in turn, that all battle graphics other than attack and item animations (which are done using sprites) are displayed as background graphics, which makes life much simpler.

![Screenshot](https://user-images.githubusercontent.com/17612522/88447557-6a911f80-ce2c-11ea-9f63-ad198c23be75.png)

## References

**The following sources were used to obtain this information:**

* _“How Graphics worked on the Nintendo Game Boy Color”_ video by **Modern Vintage Gamer** – https://www.youtube.com/watch?v=ZEJVOH6Pxkg
* _“List of video game console palettes”_ article on **Wikipedia** – https://en.wikipedia.org/wiki/List_of_video_game_console_palettes#Game_Boy_Color
* _“Pan Docs”_ documentation by **Pan et al.** – https://bgb.bircd.org/pandocs.htm#lcdcolorpalettescgbonly
