Any Pokémon-specific graphics details are specified here, such as which graphics are displayed on each layer, palette assignment tables, and so on.

## Battles

### Layers

The majority of graphics in-battle is displayed on the _window_ layer, **not** the background or sprite layers. The notable exceptions are as follows:

1. The **animation that plays when the wild Pokémon or enemy trainer “sprite”** (in quotes here, because they’re not technically sprites if they’re on the background layer, but it’s a convenient way to refer to them as discrete graphical entities) **scrolls across the screen as the player’s rear trainer sprite scrolls across in the opposite direction**. Given these graphics overlap as they pass each other, it’s necessary for the top of the player’s sprite to be displayed on the sprite layer in order for it to exhibit transparent pixels, to properly simulate depth by allowing the enemy’s sprite to be displayed in the gaps. The player’s sprite then returns to being fully displayed on the window layer instead on the completion of the animation.
2. The **Pokémon belt(s) that appear(s) after the enemy entrance animation** are shown on the sprite layer.
3. **Item and attack animations** are shown on the sprite layer so that they appear in front of all other graphics.

These are all illustrated in the screenshots below taken from an emulator running Red in GBC mode, where _window_-layer graphics are displayed in shades of _red_ and _sprite_-layer graphics are displayed in shades of _green_:

| Enemy entrance                                                             | Battle summary                                                             | Typical idle scene                                                             | Attack animation                                                             |
|:--------------------------------------------------------------------------:|:--------------------------------------------------------------------------:|:------------------------------------------------------------------------------:|:----------------------------------------------------------------------------:|
| ![Enemy Entrance](Specifications/Pokemon-Graphics/Battle-Screenshot-1.png) | ![Battle Summary](Specifications/Pokemon-Graphics/Battle-Screenshot-2.png) | ![Typical Idle Scene](Specifications/Pokemon-Graphics/Battle-Screenshot-3.png) | ![Attack Animation](Specifications/Pokemon-Graphics/Battle-Screenshot-4.png) |

### Palettes

In [issue #1](https://www.github.com/AmateurPanda92/pokemon-rby-dx/issues/1), I decided on a standardised set of palette allocations for battle scenes that maximises utilisation of the GBC hardware while also defining clear requirements that all new Pokémon sprites must adhere to. The following table shows how the [8 background palettes](GBC-Hardware#palette) will be divvied-up for the DX version of the game:

| _#_ | _Purpose_                                                                                 | Colour 1              | Colour 2                   | Colour 3                          | Colour 4                                                                         |
|:---:|-------------------------------------------------------------------------------------------|-----------------------|----------------------------|-----------------------------------|----------------------------------------------------------------------------------|
| _1_ | _Playfield and details (i.e. tufts of grass, sea waves, cave rocks, etc.)_                | Playfield base colour | Playfield highlight colour | Playfield shade colour            | Additional highlight or shade colour                                             |
| _2_ | _Primary menu colours_                                                                    | Black                 | White                      | Red (for Pokéball)                | Grey (for shading)                                                               |
| _3_ | _Health bar colours (smoothly transition from green, through yellow and  orange, to red)_ | Black                 | Playfield base colour      | Enemy Pokémon’s health bar colour | Player’s Pokémon’s health bar colour                                             |
| _4_ | _Used for enemy Pokémon’s outline and HUD_                                                | Black                 | Playfield base colour      | Pokémon colour 1                  | Pokémon colour 2 _or_ playfield shade colour (e.g. for Pokémon’s shadow or glow) |
| _5_ | _Used for player’s Pokémon outline and HUD_                                               | Black                 | Playfield base colour      | Pokémon colour 1                  | Pokémon colour 2 _or_ playfield shade colour (e.g. for Pokémon’s shadow or glow) |
| _6_ | _Enemy Pokémon’s primary palette_                                                         | Anything              | Anything                   | Anything                          | Anything                                                                         |
| _7_ | _Enemy Pokémon’s secondary palette_                                                       | Anything              | Anything                   | Anything                          | Anything                                                                         |
| _8_ | _Player’s Pokémon’s palette_                                                              | Anything              | Anything                   | Anything                          | Anything                                                                         |

The following diagram is an example of how these palettes may be attributed to a typical battle scene:

![Battle Palette Allocation Example](Specifications/Pokemon-Graphics/Battle-Palette-Allocation-Example.png)

The colours in the image pertain to the palette table above’s palette numbers as follows:

* **Palette 1** &ndash; _pink_.
* **Palette 2** &ndash; _red_.
* **Palette 3** &ndash; _orange_.
* **Palette 4** &ndash; _yellow_.
* **Palette 5** &ndash; _green_.
* **Palette 6** &ndash; _blue_.
* **Palette 7** &ndash; _violet_.
* **Palette 8** &ndash; _indigo_.

If it turns-out that this set of palette allocations is too limiting, then one thing we could do would be to abandon the different types of playfield (grass, water, cave, etc.) to free-up colours for the Pokémon themselves, but I think that’d be a unique nicety to keep if possible. I think this plan gives a nice balance of lots of different elements, rather than giving the Pokémon graphics _all_ of the love, and instead enhancing the whole experience to further set it apart from the non-deluxue games.
