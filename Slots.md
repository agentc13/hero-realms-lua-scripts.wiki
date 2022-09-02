### Slots

There are two types of slots in the engine:

- card slots
- player slots

Slots are customizable objects that can be attached to cards and players for various purposes.

All slots have a lifespan, determined by expiration field.

#### Slot Expiry

```lua
startOfOwnerTurnExpiry
endOfOwnerTurnExpiry
endOfTurnExpiry
leavesPlayExpiry
linkedExpiry
neverExpiry
```

### Card slots

Card slots are used to change card properties in various ways.

Available slot types:

**Factions Slot**
When this slot is attached to a card, it’s considered to have factions specified and this effect falls of when expiration event comes.

```lua
createFactionsSlot({ necrosFaction, guildFaction }, { leavesPlayExpiry, endOfTurnExpiry })
```

**Ability Slot**
When this slot attached to a card, it also has the ability in it.

```lua
local ab = createAbility({
    id = "expendio",
    effect = prepareTarget().apply(selectSource()),
    cost = noCost,
    check = selectSource().where(isCardExpended()).count().eq(1),
    trigger = autoTrigger,
    activations = singleActivation,
    tags = { }
})

createAbilitySlot(ab, { endOfTurnExpiry })
```

**Cost change Slot**
Modifies cost of a card it attached to.

```lua
createCostChangeSlot(discount, expiresArray)
```

if discount is negative, card will cost more.

**NoBuy Slot**
When this slot is attached to a card in the market row, a card can’t be acquired even if you have enough gold.

```lua
createNoBuySlot(expires)
```

**Health change Slot**
Modifies defense of a card it attached to.

```lua
createCostChangeSlot(discount, expiresArray)
```

if discount is negative, card will cost more.

### Player slots (coming soon)

Player slots can be attached to players and then can be checked and used to make decisions.

Player slot consists of a key and optional string value.

For example, slots are used to mark a player as one who has a champion stunned this turn, so phoenix helm could activate.

### Examples: TBD
