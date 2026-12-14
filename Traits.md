Every animal and crop Husbandry keeps has traits, and every trait is graded from 1 to 5 stars. **Three stars is
vanilla**: a 3-star cow is just a cow. Players only ever see the stars, never the genes behind them.

## ⭐ The star traits

| Trait            | Who has it        | What it changes                                     |
|------------------|-------------------|-----------------------------------------------------|
| 📏 **Size**      | Animals           | How large it grows                                  |
| 🧺 **Yield**     | Animals and crops | An animal's wool, milk, eggs or meat; a crop's harvest |
| 💞 **Fertility** | Animals           | How soon it can breed again                         |
| 🌱 **Growth**    | Crops             | How fast it grows                                   |

In the [Farmer's Ledger](Farmers-Ledger), an animal's Yield is named after what it gives: **Wool** for sheep, **Milk**
for cows and goats, **Eggs** for chickens and **Meat** for pigs and rabbits.

### What the stars do for animals

|                               | ★                  | ★★                    | ★★★ (vanilla) | ★★★★                  | ★★★★★         |
|-------------------------------|--------------------|-----------------------|---------------|-----------------------|---------------|
| Size                          | 85%                | 92.5%                 | 100%          | 105%                  | 110%          |
| Wool when sheared             | 2 less             | 1 less                | as vanilla    | 1 more                | 2 more        |
| Porkchops and rabbit meat     | 2 less             | 1 less                | as vanilla    | 1 more                | 2 more        |
| Time between a hen's eggs     | 7.5 to 15 min      | 6¼ to 12½ min         | 5 to 10 min   | 4 to 8 min            | 3 to 6 min    |
| Milking gives no milk         | half the time      | a quarter of the time | never         | never                 | never         |
| Milking fills a second bucket | never              | never                 | never         | a quarter of the time | half the time |
| Wait before breeding again    | 10 min             | 7½ min                | 5 min         | 3¾ min                | 2½ min        |

- Wool and meat never drop below 1 when vanilla would drop any.
- The second bucket of milk needs an empty bucket in the player's inventory, and never comes in creative mode.
- Only females give milk and lay eggs. See [Animals](Animals).

> [!TIP]
> Even the biggest cow, sheep or pig still walks through a 1-block gap.

### What the stars do for crops

|                                  | ★            | ★★   | ★★★ (vanilla) | ★★★★ | ★★★★★ |
|----------------------------------|--------------|------|---------------|------|-------|
| **Yield:** harvest of a ripe crop | 60%          | 80%  | 100%          | 125% | 150%  |
| **Growth:** how fast it grows     | 50%          | 75%  | 100%          | 125% | 150%  |

- Yield changes the wheat, carrots, potatoes or beetroots a ripe crop gives. Wheat seeds and beetroot seeds drop as in
  vanilla.
- Yield alone never takes a harvest below 1, but worn soil can. See [Soil](Soil).

## 🧬 The genes behind the stars

Every animal and crop has **two copies of each trait's gene**, one from each parent. Each copy is a grade from 1 to 5,
and the stars players see are the **average of the two copies, rounded up**.

| Copies    | Stars it shows |
|-----------|----------------|
| 3 and 3   | ★★★            |
| 5 and 1   | ★★★            |
| 4 and 5   | ★★★★★          |
| 5 and 5   | ★★★★★          |

So two animals with the same stars can carry very different genes:

- A plain-looking 3-star animal can be hiding a 5-star copy, and pass it on.
- A 5-star animal whose copies are 4 and 5 can still have 4-star young. Only one with two 5-star copies always passes
  on a 5.

### How young inherit

1. **Each parent passes on one of its two copies** of every gene, picked at random.
2. **Now and then a copy shifts a grade**, up or down, about 1 copy in 20. This is how a patient breeder ends up with
   better animals than any they started with.
3. **If the parents are related, copies can drop a grade.** See [breeding relatives](#-breeding-relatives) below.

A copy is never below 1 or above 5. Crops inherit the same way when two strains cross, but crops are never related, so
crossing them never costs a grade. See [Crops](Crops#-crossing-strains).

### 👪 Breeding relatives

The young of related parents come out weaker. For each copy of each gene, there is a chance it drops a grade:

| The parents are                                                                         | Each copy drops a grade |
|-----------------------------------------------------------------------------------------|-------------------------|
| **Close kin:** parent and young, or siblings, half siblings too                          | half the time           |
| **Distant kin:** grandparent and grandchild, aunt or uncle and niece or nephew, cousins  | a quarter of the time   |
| **Not related**                                                                         | never                   |

Husbandry judges kinship from the parents and grandparents it recorded for each animal. Founders have no recorded
family, so two founders are never related, and kin further back than a grandparent don't count.

> [!WARNING]
> Breeding a great animal back to its own young is tempting, and costly. Keep a few unrelated lines going so you
> always have a partner that isn't kin.

### 🎲 Founders

Animals that weren't bred on the farm, and crop strains started from ordinary seeds, are **founders**: they get random
genes. Most are average and a few are great. For each trait, a founder shows:

| ★          | ★★          | ★★★        | ★★★★        | ★★★★★      |
|------------|-------------|------------|-------------|------------|
| about 2%   | about 29%   | about 48%  | about 19%   | about 2%   |

Each copy a founder carries is 5 stars 1 time in 20, so even an average-looking founder can be hiding a great copy.

## 💎 Rare traits

Every species of animal has one rare trait. Crops have none.

| Animal     | Rare trait       | What it does                                                                                                      |
|------------|------------------|-------------------------------------------------------------------------------------------------------------------|
| 🐄 Cow     | 🥛 Rich milk     | Her milk is a **Rich Milk Bucket**: it clears effects like any milk, and also fills 5 hunger and 6 saturation, as much as bread. It can be drunk even when full. |
| 🐑 Sheep   | ✨ Golden fleece | Half the time it is shorn, it drops 1 to 3 gold nuggets as well as its wool. Dispensers count too.               |
| 🐖 Pig     | 🍄 Truffle snout | Once a minute, a grown pig standing on dirt or grass has a 1 in 5 chance of digging something up: a brown or red mushroom, or 1 time in 10 an emerald. |
| 🐔 Chicken | 🥚 Double yolk   | Her eggs are double-yolked, and half the time she lays two at once. A thrown double-yolked egg hatches about a third of the time, rather than 1 time in 8, and hatches at least 2 chicks. |
| 🐐 Goat    | 🪨 Sure foot     | Never takes fall damage. A grown goat regrows a horn it has shed every 10 minutes.                               |
| 🐇 Rabbit  | 🍀 Lucky foot    | Drops a rabbit's foot more than half the time when a player kills a grown one, rather than 1 time in 10.          |

- When a cow with rich milk fills a second bucket, thanks to her Milk stars, that bucket is rich milk too.
- Double-yolked eggs say so on the item, and stack only with each other.
- On Spigot, a double-yolked egg shot from a dispenser hatches like any other egg. One a player throws hatches as it
  should.

### 🧪 Who shows a rare trait

A rare trait sits on the **X chromosome**, or the **Z** for chickens, and only shows when every X or Z an animal has
carries it.

| Animal                             | Two X or Z | One X or Z | Shows the trait from                                      |
|------------------------------------|------------|------------|-----------------------------------------------------------|
| Cows, sheep, pigs, goats, rabbits  | Females    | Males      | **Males:** one copy. **Females:** two copies; with one, she only carries it. |
| Chickens                           | Roosters   | Hens       | **Hens:** one copy. **Roosters:** two copies; with one, he only carries it.  |

About **1 in 10** founder females carries her species' rare trait, hidden (1 in 10 founder roosters, for chickens).
Founders never show it. It takes breeding to bring it out.

The Ledger hints at a carrier with **✦ Carries a hidden trait**, and names the trait once it shows.

### 👶 How a rare trait passes on

For cows, sheep, pigs, goats and rabbits:

| Mother                | Father                | Their sons      | Their daughters                    |
|-----------------------|-----------------------|-----------------|------------------------------------|
| carries it            | doesn't have it       | half show it    | half carry it                      |
| carries it            | shows it              | half show it    | half show it, and the rest carry it |
| shows it              | doesn't have it       | all show it     | all carry it                       |
| shows it              | shows it              | all show it     | all show it                        |
| doesn't have it       | shows it              | none have it    | all carry it                       |

Chickens are the other way round: read the table with **father** and **mother** swapped, and **hens** in place of sons
and **roosters** in place of daughters.

> [!TIP]
> **To bring out a rare trait:** find a female that carries it with the Ledger, and breed her to any male. Half her
> sons show it. Breed one of those sons to another carrier, ideally an unrelated one, and half their daughters show it
> too. A female that shows it passes it to every one of her young.
>
> With chickens, start from a rooster that carries it: half his daughters show it.

## ⚙️ Settings

Every number on this page is the one Husbandry comes with. Server owners can change them all in
`plugins/Husbandry/balance.yml` and restart:

| Section        | What it sets                                                                                 |
|----------------|----------------------------------------------------------------------------------------------|
| `breeding`     | How often genes shift, what breeding relatives costs, and how often founders carry a rare trait |
| `animals`      | What an animal's Size, Yield and Fertility stars do                                           |
| `crops`        | What a crop's Yield and Growth stars do                                                       |
| `rare-traits`  | What each rare trait does                                                                     |
