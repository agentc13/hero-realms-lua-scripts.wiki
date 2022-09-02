### Selectors

**Selectors** are used to start a chain of selecting cards. All selectors start with 'select':

```lua
selectLoc(loc) -- select cards in a location
selectSource() -- select source card
selectTargets() -- selects target from targeted effect or cardeffect ability trigger.
selectOppStunnable() -- select all opponent’s champions that can be stunned
```

#### Filtering

```lua
selector.where(BoolCardExpression) -- to filter by a property on each card
```

**Example:**

```lua
-- selects cards from opponent's in play, which are not expended and can be stunned
selectLoc(loc(oppPid, inPlayPloc)).where(isCardExpended().invert().And(isCardStunnable()))
```

#### Chaining

```lua
selector1.union(selector2) -- to return the union of both selectors.
-- returns cards from the market and fire gems
selectLoc(centerRowLoc).union(selectLoc(fireGemsLoc)).where(isCardAffordable().And(isCardAcquirable()))

selector.exclude(selectSource()) -- to exclude the source card
```

#### Ordering

```lua
selector.order(intcardexpression) --to order by the provided value

.orderDesc(intcardexpression)

.reverse() -- to reverse the order

selector.take(n) -- to take the first X cards

.take(intExpression)
```

#### Conversions

**To Int:**

```lua
.count()
or
.sum(intcardexpression) --e.g. .sum(getCardCost())
```

You can use `.take(1).sum(getCardCost()` to get the cost of a single card

#### Predefined selectors

We predefine commonly used selectors in lua:

```lua
selectCurrentChampions()
selectNextChampions()
```

**Examples:**

```lua
-- to select all stunned champions
selectCurrentChampions().where(isCardStunned())
-- to count all cards in opponent’s hand
selectLoc(loc(nextPid, handPloc)).count()
-- action cards in trade row
selectLoc(centerRowLoc).where(isCardAction())
```
