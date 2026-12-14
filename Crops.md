Wheat, carrots, potatoes and beetroots come in **strains**. A strain is a line of crops with genes of its own, and its
seeds carry it from one harvest to the next. Seeds show their strain's stars when you hover over them.

<img src="https://raw.githubusercontent.com/HuskyDreaming/Husbandry/main/docs/screenshots/wheat-seeds.png" alt="Wheat seeds in a player's inventory, their tooltip showing Yield 3 stars and Growth 2 stars" width="400">

## 🌾 The crops

| Crop      | Planted from   | Its harvest |
|-----------|----------------|-------------|
| Wheat     | wheat seeds    | wheat       |
| Carrots   | carrots        | carrots     |
| Potatoes  | potatoes       | potatoes    |
| Beetroots | beetroot seeds | beetroots   |

Other crops, such as melons, pumpkins and nether wart, are as in vanilla.

## ⭐ Two traits

| Trait         | What it does                                                         |
|---------------|----------------------------------------------------------------------|
| 🧺 **Yield**  | How much a ripe crop gives: from 60% of vanilla at 1 star to 150% at 5 |
| 🌱 **Growth** | How fast it grows: from half as fast at 1 star to half as fast again at 5 |

Three stars is vanilla. Yield changes the wheat, carrots, potatoes or beetroots a ripe crop gives, never taking it below
1, while wheat seeds and beetroot seeds drop as in vanilla. [Traits](Traits) has the full table.

## 🌱 Starting a strain

**Plant ordinary seeds.** The first crop you plant from a stack of ordinary seeds starts a new strain with random genes,
and the rest of the stack in your hand becomes that strain too. A field planted from one stack is one strain.

- The rest of the stack shows its stars straight away, so you can tell at once whether it is worth planting.
- Each stack of ordinary seeds starts a strain of its own. Most strains are average, and a few are great.
- Seeds of one strain stack together. Seeds of different strains, or ordinary seeds, don't.

> [!TIP]
> Looking for a good strain to start from? Plant one seed from each of several stacks of ordinary seeds, and keep the
> stacks whose stars you like best.

## 🧺 Harvesting

- **A ripe crop** gives seeds of its strain, and planting them grows it again. Its Yield stars, and its
  [soil](Soil), change how much it gives.
- **A crop that isn't ripe** gives its seeds back as they were, and doesn't wear out its soil.
- **Carrots and potatoes** are their own seeds, so all of a carrot or potato harvest carries the strain.

## 🐝 Crossing strains

A ripe crop with a crop of **another strain of the same kind** growing right beside it, to the north, south, east or
west, gives seeds that are a **cross of the two**. Diagonals don't count.

- Like an animal's young, the crossed seeds get one copy of each gene from each plant, and now and then a copy shifts
  a grade. See [Traits](Traits#-the-genes-behind-the-stars).
- With several strains around it, the crop crosses with one of them at random.
- All the seeds from one harvested crop are the same cross. Each crop you harvest makes its own.
- Crops are never related, so crossing them never costs a grade.
- Crops of the same strain side by side don't cross, so a field of one strain stays one strain and its seeds stack.

> [!TIP]
> **To breed a better strain,** plant two good strains in alternating rows, so every crop grows beside the other
> strain:
>
> ```
> A B A B A B
> A B A B A B
> A B A B A B
> ```
>
> Harvest them ripe, and every crop's seeds are a new cross. Crosses don't stack with each other, so you can hover over
> each stack in your inventory and keep the best.

## 🚫 Crops without a strain

Some crops have no strain, and give **ordinary seeds**:

- Crops no player planted, such as a village's.
- Crops planted before Husbandry was installed.
- A crop a villager harvests or plants.
- A crop knocked off trampled farmland, or washed away.

The Ledger says *No known strain* for these. Plant their seeds yourself to start a strain of your own.

## 🪱 Soil

Every ripe crop a player harvests wears out the soil it grew in, faster when the same crop was harvested there last
time, and worn soil gives smaller harvests. See [Soil](Soil).

## 📖 Reading a crop

Right-click a planted crop with the [Farmer's Ledger](Farmers-Ledger) to see its strain's stars, its soil's stars and
the crop last harvested there.

## ⚙️ Settings

Server owners can change what a crop's stars do in `plugins/Husbandry/balance.yml`, under `crops`. How often a gene
shifts a grade, for animals and crops alike, is `breeding.mutation-chance`.
