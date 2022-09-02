## Effects

### Simple Effect

All simple effects end with the word 'Effect'. These require no input from user.

```lua
endGameEffect()
showMessageEffect(message)

-- We can chain simple effects together with
effect1.seq(effect2).seq(effect3)

-- We can repeat simple effect execution with
effect1.doRepeat(intExpression)
```

Predefined simple effects:

Game state effects:

```lua
gainCombatEffect(int(expression))
gainGoldEffect(int(expression))
gainHealthEffect(int(expression))
drawCardsEffect(int(expression))
drawToLocationEffect(intExpression, locExpression) -- draws count cards to location
hitOpponentEffect(int(expression)) -- deals damage to opponent
hitSelfEffect(int(expression)) -- deals damage to self
oppDiscardEffect(int(expression)) -- makes opponent discard cards when their turn starts
createCardEffect(cardId, location) -- creates a card at location
endGameEffect(winnerId, endReason) -- ends game with a winner and given reason
setMarketLengthEffect(int) -- sets length of market row to the value
incrementCounterEffect(string counterId, int(Expression)) -- increments given counter by the incoming integer value
shuffleEffect(locExr) -- shuffles all cards contained in the passed location
```

Conditionals (conditions are bool expressions):

```lua
ifEffect(condition, simpleEffect)  -- if condition is true, executes the effect
ifElseEffect(condition, yesSimpleEffect, noSimpleEffect) -- if condition is true executes yes effect, otherwise no effect
```

Specials:

```lua
noUndoEffect() -- prevents user from undoing their actions from this point
nullEffect() -- does nothing - can be used to do nothing in certain cases
```

Fatigue counter:

```lua
fatigueCount(startingTurn, delta, name) -- fatigue counter

local oneSwitch = equalSwitchEffect(
    s.GetCounter(name),
    -- default effect if counter value doesn't match 0 or 1 = 2 in power of counter - 1
    -- in case of 2 - which is first default value hit after starting turn - 2 ^(2-1) = 2
    getFatigueEffect(s.Power(s.Const(2), s.Minus(s.GetCounter(name), s.Const(1)))),
    e.ValueItem(0, e.NullEffect()),
    e.ValueItem(1, getFatigueEffect(s.Const(1)))
    )
```

Random selection:

```lua
randomEffect({valueItem1, valueItem2, ...}) --Value item is an integer/simple effect pair. Integers represent weight of the given item. Say we have 5, 2, 1 items in the list. Item with 5 has the most chances to be selected.

valueItem(int, effect) -- creates value item for RandomEffect, where determines probability of an effect to be randomly selected.
```

```lua
return randomEffect({
    valueItem(5, effect1),
    valueItem(5, effect2),
    valueItem(5, effect3)
})

```

```lua
randomChoice(choicesArray1, choicesArray2)
```

```lua
return randomChoiceEffect({
    choices = {
        {
            effect = effect,
            layout = createLayout()
        },
        {
            effect = effect,
            layout = createLayout()
        }
    },{
    choices_2 = {
        {
            effect = e.CreateFromString("fire_gem", currentHandLoc),
            layout = createLayout()
        },
        {
            effect = e.CreateFromString("fire_gem", currentHandLoc),
            layout = createLayout()
        }
    }
})
```

Control flow:

```lua
equalSwitchEffect(intExpression, defaultSimpleEffect, valueItems[]) -- value item is an integer/simple effect pair. Integers represent value of incoming integer to be compared to. Effect from value item with matching integer will be executed. If none of the items match, default effect is executed.
```

Animations / text:

```lua
animateShuffleEffect(player) -- plays deck shuffle animation
showOpponentTextEffect(text) -- shows text to the opponent
hideOpponentTextEffect(text) -- hides previously shown opponent text
showCardEffect(layout) -- you may build a layout to be shown to player for several seconds or until clicked.
-- createLayout("avatars/troll", "Injured Troll I", "{combat}", "The troll gets angry")
showTextEffect(text) --shows text on the screen
waitForClickEffect(playerText, oppText)-- shows text to corresponding player and waits for click
customAnimationEffect({id, player}) --- plays a custom animation with “id” for “player”
cardAbilityAnimationEffect({ id, layout }) -- plays card animation with “id” style and “layout” card face
```

### Card Effects

Card effects require a list of cards to be supplied, normally via a selector. They end with -Target

Game state card effects:

```lua
sacrificeTarget() -- sacrifices targets
acquireForFreeTarget(loc) -- acquires targets for free to location
acquireTarget(int discount, loc) -- acquires targets to location with a discount
addSlotToTarget(slot) -- adds a slot to targets
damageTarget(intExpression) -- deals damage to targets
discardTarget() -- discards targets
expendTarget() -- expends targets
grantHealthToTarget(intExpression) -- grants +X defense to target champions
moveTarget(locExr) -- moves targets to location
moveToTopDeckTarget() -- moves targets to top of current player’s deck
nullTarget() -- does nothing
playTarget() -- plays targets
prepareTarget() --prepares targets
stunTarget() -- stuns target
transformTarget(cardStringId) -- transforms target to a card with the given id
modifyCardDefTarget(healthDelta, ability) --- gives an existing card a modified health value and/or a new ability
```

Random card effects:

```lua
probabilityTarget({ chance, onSuccessTarget, onFailureTarget}) -- executes onSuccess target effect with chance probability, otherwise executes onFailureTarget effect.
randomTarget(cardEffect, intExpression) --
```

Animation card effects:

```lua
showTextTarget(text) -- show the provided text above the target card

```

Control flow card effects:

```lua
ifElseTarget(boolCardExpression, yesCardEffect, noCardEffect) - same as ifElseEffect

```

Card Effect can be converted into Simple Effect by applying a selector.

**Examples:**

```lua
--Sacrifice all cards in the current player’s hand:
sacrificeTarget().apply(selectLoc(loc(currentPid, handPloc)))

--We can also convert a simple effect into a card effect by ignoring the target:
ignoreTarget(simpleeffect)
```

### Targeted Effects

Targeted effects can be pushed into the effect queue with `pushTargetedEffect()`. They will prompt the player to select a target, and then execute the provided card effect on the targets.

Note that `pushTargetedEffect()` will return a Simple Effect.

If you call pushTargetedEffect in the middle of a sequence of effects, the pushed effect will not happen until everything else in the sequence has already happened. This means if you want another effect to not happen until after the targeted effect has executed, that other effect must be included in the “targetEffect” field of the
table passed to `pushTargetedEffect()`, e.g. `targetEffect=sacrificeTarget().seq(drawCardsEffect(1))`.

Also, note that you can use `selectTargets(`)` to return the targets while processing a targeted/card effect.

**Example to prompt the user to sacrifice a card in hand:**

```lua

pushTargetedEffect({
    desc=“Sacrifice a card in hand”,
    min=0,
    max=1,
    validTargets=selectLoc(loc(currentPid, handPloc)),
    targetEffect=sacrificeTarget(),
    tags = { "cheapest" }
})

```

### Choice Effects

The user will make a choice, then a SimpleEffect will be executed for the chosen
item.

```lua
pushChoiceEffect({
    choices={
        {
            id="choicelayoutid",
            effect=gainCombatEffect(5)
        },
        {
            effect = healPlayerEffect(currentPid, v),
            layout = layoutCard({
            title = "Heal Myself",
            art = "icons/cleric_lesser_resurrect",
            text = format("{{{0} health}}", { v }),
            flavor = format("Health: {0}", { getPlayerHealth(currentPid) })
        }
    }
})

```

If you are using the field "text" in layoutCard ({ }) and 
want to display the gold/combat/health icon in the description
use `{X gold} ; {X combat} ; {X health}` where X - count of points

**Example:**

```lua
    layout = layoutCard({
        title = "Hunter's Cloak",
        art = "icons/ranger_hunters_cloak",
        text = ("{2 health}")
}),
```

Note that choice effects can be dynamically generated using the `layoutCard()` function, which returns a dynamic layout for the art. All the fields of layoutCard accept StringExpression.

### Target Player effects (not implemented yet)

In coop, we might need to target players.

```lua
pushTargetPlayerEffect({
mode = targetPlayers,
effect = playerGainHealthEffect(targetPid, 5)
})

```

targetPid will be defined within the context of a target player effect.

Mode can only be targetPlayers for now.
