### BoolCardExpressions

They all start with 'isCard':

```lua
isCardExpended()
isCardStunned()
isCardStunnable()
isCardChampion()
isCardAction()
isCardFaction(Faction.Wild)
isCardType(“Knife”) -- checks type and subtype
isCardName(“thief_throwing_knife”) -- checks card id
isCardAtLoc(ploc) -- true if target is in the passed CardLocEnum
```

#### Operators

```lua
.And(isCardXX())
.Or(isCardXX())
.invert()
```

Note that these are uppercase, as and/or are keywords in lua

```lua
constBoolExpression(value)
--returns a BoolExpression that always returns the value it was initially passed.
```

#### Usage

Bool card expressions are mostly used to filter out data from selectors (see below)

**Examples:**

```lua
-- selects cards from opponent's in play, which are not expended and can be stunned
selectLoc(loc(oppPid, inPlayPloc)).where(isCardExpended().invert().And(isCardStunnable()))
```
