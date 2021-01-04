Any Pokémon-specific graphics details are specified here, such as which graphics are displayed on each layer, palette assignment tables, and so on.

## Battles

### Layers

The majority of graphics in-battle is displayed on the _window_ layer, **not** the background or sprite layers. The notable exceptions are as follows:

1. The **animation that plays when the wild Pokémon or enemy trainer “sprite”** (in quotes here, because they’re not technically sprites if they’re on the background layer, but it’s a convenient way to refer to them as discrete graphical entities) **scrolls across the screen as the player’s rear trainer sprite scrolls across in the opposite direction**. Given these graphics overlap as they pass each other, it’s necessary for the top of the player’s sprite to be displayed on the sprite layer in order for it to exhibit transparent pixels, to properly simulate depth by allowing the enemy’s sprite to be displayed in the gaps. The player’s sprite then returns to being fully displayed on the window layer instead on the completion of the animation.
2. The **Pokémon belt(s) that appear(s) after the enemy entrance animation** are shown on the sprite layer.
3. **Item and attack animations** are shown on the sprite layer so that they appear in front of all other graphics.

These are all illustrated in the screenshots below taken from an emulator running Red in GBC mode, where _window_-layer graphics are displayed in shades of _red_ and _sprite_-layer graphics are displayed in shades of _green_:

| Enemy entrance                             | Battle summary                             | Typical idle scene                             | Attack animation                             |
|:------------------------------------------:|:------------------------------------------:|:----------------------------------------------:|:--------------------------------------------:|
| ![Enemy Entrance](Battle-Screenshot-1.png) | ![Battle Summary](Battle-Screenshot-2.png) | ![Typical Idle Scene](Battle-Screenshot-3.png) | ![Attack Animation](Battle-Screenshot-4.png) |
