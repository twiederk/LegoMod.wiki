# NeoForge
## Create new item
1. Create new class in `item.custom` package which extends `Item`
   - Create construtor
   - Override `useOn` or different method and implement logic in this method

1. In `ModItems` add item as `public static final` and register it.

1. In `ModCreativeModeTabs` add item

1. In `ModModelProvider` add item

1. In `en_us.json` and `de_de.json` add text

1. In `textures/item folder` add texture file (png)

1. Run data gen `runData`

## Create new block
1. Create new class in `block.custom` package which extends `Block`
   - Create construtor
   - Override `useWithoutItem`, `stepOn` or different method and implement logic in this method

1. In `ModBlocks` add item as `public static final` and register it.

1. In `ModCreativeModeTabs` add block

1. In `ModBlockLootTableProvider` in `generate` add `dropSelf`

1. In `ModBlockTagsProvider` in `addTags` add the proper tags

1. In `ModModelProvider` in `registerModels`

1. In `en_us.json` and `de_de.json` add text

1. In `textures/item folder` add texture file (png)

1. Run data gen `runData`


## Create new food
1. Add `FoodProperties` and `Consumable` to `ModFoods`

1. In `ModItems` add food as `public static final` and register it, using `FoodProperties` and `Consumable` as parameters

1. In `ModCreativeModeTabs` add food/item

1. In `ModModelProvider` in `registerModels`

1. In `en_us.json` and `de_de.json` add text

1. In `textures/item folder` add texture file (png)

1. Run data gen `runData`


## Create new fuel
1. In `ModItems`  item/fuel as `public static final` and register it.

1. In `ModDataMapProvider` add fuel int `gather` method.

1. In `ModCreativeModeTabs` add fuel

1. In `ModModelProvider` in `registerModels`

1. In `en_us.json` and `de_de.json` add text

1. In `textures/item folder` add texture file (png)

1. Run data gen `runData`


## Links
* [NeoForge Modding Tutorial](https://www.youtube.com/playlist?list=PLKGarocXCE1FMoAF23TXkprPCuKmAdcTg)
* [GitHub: NeoForge-Tutorial-26.X](https://github.com/Tutorials-By-Kaupenjoe/NeoForge-Tutorial-26.X)
* [Build Real NeoForge Mods. Courses](https://courses.kaupenjoe.net/p/modding-by-kaupenjoe-neoforge-modding-for-minecraft-26-x?coupon_code=SUMMER26)
* [NeoForged Homepage](https://neoforged.net/)
* [NeoForge Mod Generator](https://neoforged.net/mod-generator/)

# Forge
* [Minecraft Forge - Getting Started](https://docs.minecraftforge.net/en/latest/gettingstarted/)

# Commands
`/give @s examplemod:shelter`