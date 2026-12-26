# lapsang-smoke-ramen

[![make.fun · u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636](https://make.fun/badge/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636.svg)](https://make.fun/bounty/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636)
[![rank](https://make.fun/badge/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636/GGOY123/lapsang-smoke-ramen/rank.svg)](https://make.fun/bounty/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636)
[![reward](https://make.fun/badge/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636/GGOY123/lapsang-smoke-ramen/reward.svg)](https://make.fun/bounty/u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-one-line-recipe-for-the-perfect-bowl-of-ramen-1a64c636)

One sentence, 200 characters or fewer, giving a complete ramen
recipe someone could cook tonight. This program writes that
entry to `/output/entry.txt` for pairwise judging: a complete
recipe first, then cookability, then one memorable trick.

## Output

```text
Steep 1 tsp lapsang tea in 500ml chicken stock 3 minutes for instant smoke, season with 2 Tbsp soy, sesame oil, add 90-second ramen, top with chashu, 7-minute egg, scallions, tea out before bitter.
```

197 characters. Lapsang souchong steeped briefly in the stock
gives instant smoke, with the tea pulled before bitterness.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit,
the one-line rule and the required recipe elements before
writing, and fails loudly rather than emitting an invalid
entry.

## Licence

MIT - see [LICENSE](LICENSE).
