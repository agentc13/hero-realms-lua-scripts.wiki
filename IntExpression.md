### IntExpression

Most int expressions start with 'get':

```lua
-- From selector:
selector.count()


getCounter(pid, counter)
getPlayerHealth(pid)
getPlayerCombat(pid)
getPlayerGold(pid)
getPlayerDamageReceivedThisTurn(pid)
getTurnsPlayed(pid)
```

constant int:

```lua
const(int)
```

Arithmetic:

```lua
.add(intExpression)
.multiply(intExpression)
negate() -- use negate with add to subtract
```

Conversions:

```lua
.gte(intExpression or int)
.lte(intExpression or int)
.eq(intExpression or int)
```

Used when you need to check for something - returns `BoolExpression`

Conditional:

```lua
ifInt(boolExpression, intExpression1, intExpression2) -- if bool true - returns expression1, otherwise expression 2

```

Operations:

```lua
minInt(intExp, intExp) -- returns min of two values
```

### StringExpression

There are several places where we can show dynamic strings. To create a dynamic string, just use the format function.

```lua
format(“{0}”, { int, intexpressoin etc})
```

### IntCardExpression

These start with 'getCard':

```lua
getCardCost()
getCardHealth()
```

### BoolExpression

```lua
hasClass(playerExpression, heroClass)
hasPlayerSlot(playerExpression, slot)
constBoolExpression(value) - -constant value
```

#### Negate

```lua
.invert() --to negate, e.g. isExpended().invert() returns false if the card is expended (not is a reserved word in lua)
```

#### Combining

```lua
.And(boolExp)
.Or(boolExp)
```

### Extended examples

```lua
--Select all cards in trade row where their cost is greater than the players’ gold
selectTradeRow().where(getCardCost().gt(getPlayerGold(currentPid)))
```

Note that `getCardCost()` is a IntCardExpr, the `gt()` accepts an IntExpr, which should get upgraded to an IntCardExpr, and the entire expression becomes a boolcardexpr
