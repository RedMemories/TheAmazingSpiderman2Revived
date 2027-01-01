# Mods

Everything is done on the phone: no PC, no modified APK, no game files to touch. You need **Revived 1.14** or newer.

Tap the **REVIVED** logo on the main menu (or long-press the game icon → **Settings**), then **Open mods**.

- [Add a mod](#add-a-mod)
- [Make your own skin](#make-your-own-skin)
- [Put a skin on the extra suit](#put-a-skin-on-the-extra-suit)
- [Good to know](#good-to-know)
- [For mod makers](#for-mod-makers)
- [Suit files](#suit-files)

## Add a mod

1. Download a mod. There is a big collection on [GameBanana](https://gamebanana.com/games/25678)
2. Tap **Add a mod** and choose the file. It can be a **ZIP** or a **picture** (PNG, JPG, WEBP or TGA)
3. If Revived doesn't know which suit a picture is for, it asks you
4. Tap **Restart game**

In the same window you can turn each mod on or off, or remove it with **✕**. If two mods change the same suit, the one you turn on last wins. Turning everything off brings back the original game.

The mods on GameBanana belong to the people who made them, and most of their licenses don't allow sharing them again or editing them. That's why Revived doesn't include any: download them from the author's page, and thank the author if you like one.

If a mod comes as a RAR or 7z file, extract it first and add the files inside, or zip them again.

## Make your own skin

1. Tap **Save a suit as a picture** and choose a suit: you get its texture as a PNG. It looks like a flattened suit, with each part of the body in its own place
2. Paint over it in any drawing app. Keep every part where it is, and save it as PNG
3. Add it with **Add a mod**. If you kept the file name, Revived already knows which suit it is

## Put a skin on the extra suit

The shop has one more suit, the **Extra suit**. It looks like the classic one until you put a skin on it, so you can have a new look without losing any of the original suits.

- With a picture: when Revived asks which suit it is for, choose **Extra suit**
- With a mod you already added: tap **move it to the extra suit** under its name

Then wear the Extra suit from the shop, like any other.

Skins made for Ends of the Earth and Bag-Man can't go there, because those two suits have a different shape.

## Good to know

- Mods only change files on your phone. They don't touch your saved game
- They stay when you update Revived
- If the game fails to start twice in a row, Revived turns all the mods off

## For mod makers

A mod is a ZIP with the game files to replace, in any folder. Names are the original ones, and upper or lower case doesn't matter.

- **Textures** (`.and`): the original format, or a PNG, JPG or WEBP picture with the same name (`spiderman_d.png` replaces `spiderman_d.and`). Pictures bigger than 2048 pixels per side are resized
- **Anything else** in the game data (models, sounds, text...): the file as the game expects it, with its original name

Files that the game doesn't have are skipped, so you can leave your readme and previews in the ZIP.

## Suit files

Each suit has three textures: `_d` is the color, `_n` the surface detail (normal map) and `_s` the shine. The color alone is enough.

| Suit | Color texture |
|---|---|
| Extra suit | `revived_suit_d.and` |
| Classic | `spiderman_d.and` |
| Ultimate Comics (Miles Morales) | `mc_special_suit_5_d.and` |
| Symbiote | `mc_special_suit_1_d.and` |
| Superior Spider-Man | `mc_special_suit_3_d.and` |
| Scarlet Spider | `mc_special_suit_4_d.and` |
| Iron Spider | `mc_special_suit_2_d.and` |
| Future Foundation | `mc_special_suit_6_d.and` |
| Ends of the Earth | `mc_special_suit_7_d.and` |
| Big Time | `mc_special_suit_8_d.and` |
| Bombastic Bag-Man | `c0200_lighttest.and` |
