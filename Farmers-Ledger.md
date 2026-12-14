The **Farmer's Ledger** is how you see what Husbandry knows. Right-click an animal, a crop or farmland with it to read
its page. There are no commands to learn.

## 📕 Making one

Craft a **book** and **wheat** together, in any order. The recipe is in every player's recipe book from the moment
they join.

- The Ledger is a glinting book, one to a slot.
- Rename it on an anvil if you like. It stays a Ledger.
- It can't be used up as a plain book, in a bookshelf or on an enchanting table.

## 🐄 Reading an animal

Right-click a cow, sheep, pig, chicken, goat or rabbit with the Ledger. Reading takes the place of whatever the click
would have done, such as tying a lead. Other animals aren't kept by Husbandry, and the click does what it always does.

<img src="https://raw.githubusercontent.com/HuskyDreaming/Husbandry/main/docs/screenshots/ledger-sheep.png" alt="A ewe's page: Sheep, female, Generation 1, Size 3 stars, Wool 2 stars, Fertility 4 stars, Mother Sarah, Father Billy" width="300"> <img src="https://raw.githubusercontent.com/HuskyDreaming/Husbandry/main/docs/screenshots/ledger-cow.png" alt="A cow's page: Cow, Generation 1, Size 2 stars, Milk 3 stars, Fertility 3 stars, both parents marked died, and Carries a hidden trait" width="300">

An animal's page reads from top to bottom:

| Line                 | What it says                                                                                    |
|----------------------|-------------------------------------------------------------------------------------------------|
| **Name and sex**     | Its name tag, or its species if it has none, then ♀ or ♂                                        |
| **Generation**       | *Founder* for an animal with no known parents, or which generation it is. A named animal has its species here too, such as *Sheep · Generation 3*. |
| **Traits**           | Its stars for Size, Yield and Fertility. Yield is named after what it gives: Wool, Milk, Eggs or Meat. |
| **Parents**          | *Mother* and *Father* by name, or *unnamed* if they had no name tag, marked *(died)* once they're gone. A founder's say *Parents unknown*. |
| **Rare trait**       | *✦ Carries a hidden trait* if it carries its species' rare trait, or the trait's name once it shows. Nothing if neither. |

For example, a named ewe whose father has died:

```
Bramble ♀
Sheep · Generation 3

Size ★★★★☆
Wool ★★★☆☆
Fertility ★★★★★

Mother Daisy
Father Old Tom (died)

✦ Carries a hidden trait
```

[Traits](Traits) says what each star does, and [Studbook](Studbook) how Husbandry remembers parents after they die.

## 🌾 Reading a crop

Right-click planted wheat, carrots, potatoes or beetroots. The page shows the crop's strain, then the soil it grows in:

```
Wheat Crops

Yield ★★★★☆
Growth ★★☆☆☆

Soil ★★★☆☆
Last crop Carrot
```

A crop with no strain, such as a village's, says *No known strain*: its seeds will be ordinary. *Last crop* is left
out until something has been harvested there. See [Crops](Crops).

> [!TIP]
> You don't need the Ledger to check seeds. Hover over them in your inventory to see their strain's stars.

## 🪱 Reading farmland

Right-click bare farmland to see its soil's stars, the crop last harvested there, and a reminder of how to look after
it.

<img src="https://raw.githubusercontent.com/HuskyDreaming/Husbandry/main/docs/screenshots/ledger-farmland.png" alt="The Farmer's Ledger open on a block of farmland: Soil 5 stars, and a line on how to look after soil" width="300">

See [Soil](Soil).

## 🔍 What the Ledger never shows

Players only ever see stars and names, never the genes behind them. A 3-star animal might be hiding a 5-star copy, and
a rare trait isn't named on a page until the animal shows it. Finding out is part of breeding. See
[Traits](Traits#-the-genes-behind-the-stars).

## 🌍 In every language

Each player reads the Ledger in their own Minecraft language, when the server has a file for it. The species, crop and
block names come from the game itself. Server owners can add languages, and change the Ledger's words and colors, in
`plugins/Husbandry/lang`. See [Languages](https://github.com/HuskyDreaming/Husbandry#-languages) in the README.

> [!NOTE]
> On Spigot, the Ledger's name and description on the item are in the server's language. Its pages are still in each
> player's own.
