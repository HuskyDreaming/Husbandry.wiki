Six farm animals carry genes: **cows, sheep, pigs, chickens, goats and rabbits**. Each is female or male, has three
traits graded from 1 to 5 stars, and has a rare trait of its own. Every other animal behaves as in vanilla.

## 🐄 The animals

| Animal     | Female and male           | Its Yield is | Rare trait       |
|------------|---------------------------|--------------|------------------|
| 🐄 Cow     | cow and bull              | milk         | 🥛 Rich milk     |
| 🐑 Sheep   | ewe and ram               | wool         | ✨ Golden fleece |
| 🐖 Pig     | sow and boar              | porkchops    | 🍄 Truffle snout |
| 🐔 Chicken | hen and rooster           | eggs         | 🥚 Double yolk   |
| 🐐 Goat    | nanny goat and billy goat | milk         | 🪨 Sure foot     |
| 🐇 Rabbit  | doe and buck              | rabbit meat  | 🍀 Lucky foot    |

Every animal has three traits: **Size**, **Yield** and **Fertility**. [Traits](Traits) says what each star does, and how
rare traits work.

## ✨ How an animal gets its genes

An animal gets its sex and genes **the moment it appears**, and keeps them for life. Its size is set at the same time,
so nothing changes in front of a player.

- **Bred on the farm:** it gets one copy of each gene from each parent, and is one generation further on than the
  higher of its parents.
- **Anything else:** an animal that spawned in the wild, came from a spawn egg or hatched from a thrown egg is a
  **founder**, with random genes and no known parents.
- **Already in your world before Husbandry:** it becomes a founder the first time its chunk loads.

> [!NOTE]
> An egg doesn't carry its hen's genes, so chicks hatched from thrown eggs are founders. Only chicks bred by feeding a
> hen and a rooster seeds inherit from their parents.

## ♀️ Females and males

Every animal is female or male, half and half, for life. The [Farmer's Ledger](Farmers-Ledger) shows ♀ or ♂ next to
its name.

- **It takes one of each to breed.** Two females or two males fed together show hearts but have no young. They can
  be fed again straight away, and the player who fed them is told why, such as *Two ewes can't have young.*
- **Only females give milk and lay eggs.** Bulls and billy goats can't be milked, and roosters never lay.

> [!IMPORTANT]
> A male's Milk or Eggs stars still matter. They are the genes he passes on, so a bull with 5 stars for milk can father
> cows that give plenty.

## 💞 Breeding

Feed two animals as you would in vanilla. When they have young:

1. The newborn is female or male at random.
2. It gets one copy of each gene from its mother and one from its father, picked at random. Now and then a copy shifts
   a grade up or down. See [Traits](Traits#-the-genes-behind-the-stars).
3. Each parent waits before it can breed again, as long as its own Fertility says: from 10 minutes at 1 star to 2½
   minutes at 5 stars.
4. The newborn and both its parents are written into the [Studbook](Studbook), so its page in the Ledger can always
   name them.

> [!WARNING]
> **Breeding relatives costs you.** The young of siblings, or of a parent and its own young, often come out a grade
> weaker. Cousins and other distant kin are less risky, but not free. See
> [Traits](Traits#-breeding-relatives).

### Tips for breeders

- **Read before you breed.** The Ledger shows each animal's stars and whether it carries a hidden trait.
- **Breed best to best.** Pair animals strong in the traits you want, and keep the best of their young.
- **Don't trust stars alone.** A 3-star animal can hide a 5-star copy. If an average-looking animal keeps having good
  young, keep it.
- **Keep a few lines.** Two or three unrelated families let you pair your best animals without breeding kin.
- **Name your breeding stock.** A named parent shows by name on its young's pages, even after it dies.

## 🧺 What animals give

| Animal           | What changes                                                                                     |
|------------------|--------------------------------------------------------------------------------------------------|
| 🐑 Sheep         | The wool it drops when sheared, by a player or a dispenser: up to 2 less or 2 more than vanilla, never less than 1. |
| 🐖 Pig           | The porkchops it drops when killed: up to 2 less or 2 more, never less than 1.                   |
| 🐇 Rabbit        | The rabbit meat it drops when killed: up to 2 less or 2 more, never less than 1.                 |
| 🐔 Chicken       | How often a hen lays: from every 7½ to 15 minutes at 1 star, to every 3 to 6 minutes at 5 stars. |
| 🐄 Cow, 🐐 Goat   | Milk: at 1 or 2 stars, milking sometimes gives nothing (*No milk this time.*). At 4 or 5 stars, it sometimes fills a second empty bucket you carry (*An extra bucket of milk!*). |

Other drops, such as leather, beef, mutton and feathers, are as in vanilla.

> [!NOTE]
> On Spigot, a hen lays at vanilla's times, and her Yield changes how many eggs she lays at once instead. She lays as
> many as on Paper on average.

## 📏 Size

An animal's Size stars make it from 85% to 110% of its normal size, babies included. Even the biggest cow, sheep or pig
still walks through a 1-block gap.

## 💎 Rare traits

Each species has a rare trait, carried hidden by about 1 in 10 of the females already in your world (roosters, for
chickens). It takes breeding to bring one out. [Traits](Traits#-rare-traits) has what each one does, and how they pass
from parents to young.

## ⚙️ Settings

Server owners can change what an animal's stars do in `plugins/Husbandry/balance.yml`, under `animals`, and the
chances behind breeding under `breeding`. See [Traits](Traits) for every number they set.
