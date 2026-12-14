Every block of farmland has **soil**, graded from 1 to 5 stars. Fresh farmland has 5, as rich as it gets. Harvests
wear soil out, faster when the same crop is grown again, and rest and bone meal bring it back. Worn soil gives smaller
harvests.

<img src="https://raw.githubusercontent.com/HuskyDreaming/Husbandry/main/docs/screenshots/ledger-farmland.png" alt="The Farmer's Ledger open on a block of farmland: Soil 5 stars, and a line on how to look after soil" width="300">

## ⭐ Fertility and stars

Soil has from 0 to 100 **fertility**. Players only see its stars, each of which stands for 20 fertility:

| Fertility | Stars | How much of a ripe crop's harvest it gives |
|-----------|-------|--------------------------------------------|
| 80 to 100 | ★★★★★ | 100%                                       |
| 60 to 79  | ★★★★  | 90%                                        |
| 40 to 59  | ★★★   | 80%                                        |
| 20 to 39  | ★★    | 65%                                        |
| 0 to 19   | ★     | 50%                                        |

## ⛏️ What wears soil out

Only **a ripe crop that a player harvests** wears out its soil:

| The crop harvested is…                                 | Fertility |
|--------------------------------------------------------|-----------|
| the same crop as the last one harvested there          | −20       |
| a different crop from last time, or the first one there | −4        |

It is the soil a crop grew in that counts, as it was before the harvest wore it. Breaking a crop before it is ripe,
a villager's harvest, trampling and water leave soil as it is.

## 🌧️ How soil recovers

| What                               | Fertility |
|------------------------------------|-----------|
| Every Minecraft day (20 minutes)   | +5        |
| Bone meal on bare farmland         | +10       |

- **Rest.** Soil regains 1 fertility every 4 minutes, with or without a crop growing in it. It goes by the world's own
  clock, so it recovers while nobody is near it, but only while the world is running. Sleeping and `/time set` don't
  speed it up.
- **Bone meal.** Right-click bare farmland with bone meal, with nothing planted in it, for green sparkles and 10
  fertility. Soil that is already as rich as it gets uses none. In vanilla bone meal does nothing on farmland, so
  nothing is lost.

From 1 star back to 5 takes about 5 hours of rest, or at most 8 bone meal.

## 🔁 Crop rotation

A crop ripens in one to two and a half Minecraft days, and its soil regains 5 to 12 fertility while it grows.

| How you farm                      | What happens                                                       |
|-----------------------------------|--------------------------------------------------------------------|
| The same crop, again and again    | Each harvest takes more than the soil regains, so it wears out over a few hours of play |
| A different crop each time        | Each harvest takes about what the soil regains, so it stays rich   |
| Nothing for a while               | Worn soil recovers a star about every 80 minutes                   |

> [!TIP]
> Take turns: wheat, then carrots, then wheat again. Leave worn soil empty for a while, or spread bone meal on it.

## 🌾 Soil and strains

Soil changes the wheat, carrots, potatoes or beetroots a ripe crop gives, **on top of its strain's Yield**. A 5-star
wheat strain gives 150% of vanilla, and in 2-star soil 65% of that: about what plain wheat gives in fresh soil.

- A strain's Yield alone never takes a harvest below 1, but poor soil can. A wheat or beetroot crop in poor soil
  sometimes gives no wheat or beetroot at all.
- Carrots and potatoes always leave at least one to plant again.
- Wheat seeds and beetroot seeds drop as in vanilla, however worn the soil.
- Every ripe crop a player harvests counts, whether it has a [strain](Crops) or not.

## 📍 Soil stays with its place

Each block of farmland keeps its own soil, and the crop last harvested there. Farmland that dries out or is trampled
into dirt, then tilled again, keeps the soil it had.

## 📖 Reading soil

Right-click farmland with the [Farmer's Ledger](Farmers-Ledger) to see its soil's stars and the crop last harvested
there. A crop's page ends with the soil it grows in.

## ⚙️ Settings

Server owners can change how soil wears out and recovers, and what its stars do, in `plugins/Husbandry/balance.yml`:

```yaml
soil:
  same-crop-wear: 20       # fertility taken by harvesting the same crop as last time
  other-crop-wear: 4       # fertility taken by harvesting a different crop, or the first
  recovery-per-day: 5      # fertility regained every Minecraft day, from 1 to 24000
  bone-meal: 10            # fertility bone meal on bare farmland adds
  harvests: [0.5, 0.65, 0.8, 0.9, 1.0]   # share of the harvest, ★ to ★★★★★
```
