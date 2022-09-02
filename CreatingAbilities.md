## Creating abilities

Abilities link effects with their trigger times.

```lua
createAbility({id, trigger, effect, cost, activations, check})
```

id: unique id of the ability (within a card)

trigger: one of

```lua
startOfTurnTrigger
endOfTurnTrigger
endOfOppTurnTrigger
oppStartOfTurnTrigger
autoTrigger -- automatic trigger, like death cultist's expend ability has auto trigger
onExpendTrigger
onSacrificeTrigger
uiTrigger -- user will need to manually trigger it
onAcquireTrigger -- triggers every time you acquire any card, not just the card with the onAcquire ability
onPlayTrigger -- triggers every time you play any card, not just the card with the onPlay ability
startOfGameTrigger
endOfGameTrigger
deckShuffledTrigger = ActivationTrigger.DeckShuffled
```

effect: an effect to run when triggered

cost: requirements to use the effect, set if required; to give an ability multiple costs, such as expending and also paying gold, use combineCosts(t), passing it a table that contains each of the desired costs, e.g. `combineCosts({ expendCost, goldCost(2) })`.

```lua
expendCost
sacrificeSelfCost
goldCost(value)
sacrificeSelfCost
costAnd({ expendCost, goldCost(value) })

```

activations: set if required

- singleActivation: normally used with auto abilities to indicate that the ability can only be activated once per turn. Default.
- multipleActivations: used with expend abilities to indicate that it can be activated multiple times per turn.

check: bool expression to decide if the ability can be triggered

allyFactions: used for Ally Abilities, which can only activate if a card of the specified
faction(s) is also in play; required for `createUiAllyAbility()` and `createAutoAllyAbility()`

### Creating CardEffectAbilities

Standard Abilities can have the onAcquire trigger, which makes them activate whenever _any_ card is acquired (regardless of destination), which can make it difficult
to have the ability affect the acquired card, as the onAcquire ability does not have a reference to it. If you want to create an ability that will always be able to affect the specific card that was acquired, you need to give the Card Def a CardEffectAbility.
The createDef() function accepts a cardEffectAbilities table in its table parameter, though the abilities table is still required, even if a card has a CardEffectAbility but no Ability:

```lua
card = createDef({
...
        abilities = { },
        cardEffectAbilities = {
        createCardEffectAbility({
        trigger = playedCardTrigger,
        effect = expendTarget().apply(selectTargets().where(isCardChampion()))
    })
},
...
})
```

There are several possible trigger timings for a CardEffectAbility:

```lua
acquiredCardTrigger -- triggers before card is acquired
locationChangedCardTrigger -- triggers when a card is added to the market,created, or moved
postAcquiredCardTrigger -- triggers after card is acquired
postSelfAcquiredCardTrigger -- like postAcquired, but only triggers for the card itself
playedCardTrigger -- triggers after a card is played from hand. The trigger will happen after after played triggers, but before auto triggers happen. This way, if the played card trigger expends a champion, auto triggers will not fire.
```

CardEffectAbilities must use CardEffects, which require specific card targets. The CardEffectAbility will pass the acquired card as the target for the CardEffect
assigned to it if the trigger is onAcquire or postAcquire; it will pass the card whose location changed if the trigger is onLocationChanged. You can also use `selectTargets()` to obtain the targets.

Additionally, for a card that contains a CardEffectAbility with the onLocationChanged trigger, when that card is first created, that ability will trigger, targeting every possible card.

You can pass a Simple Effect to the CardEffectAbility, it will be auto converted to a CardEffect.

### Creating Card Defs

Finally, we put the abilities into a Card Def to allow us to actually create a card.

```lua
createDef({id, name, cardTypeLabel, playLocation, abilities, types,
....})
```

id: a unique id for the card

name: Title of card

abilities: array of abilities that the card will have

cardEffectAbilities: array of card effect abilities

acquireCost: cost to acquire

types: array of strings

health: health/defense for champions

healthType: for champions, its either defenseHealthType (default) or
healthHealthType

buffDetails: for global buffs, this creates the display when its clicked for details:

```lua
    createBuffDetails({
        art = "wizard_spell_components",
        name = "Soak",
        text = "+ 1 cost"
    }),
```

layout: if we want to dynamically generate the card layout, example code:

```lua
    createLayout({
        name = "Little Fire Sacer",
        art = "icons/fighter_knock_back",
        text = "Expend: Sacrifice a card in your hand or d
        iscard pile",
        flavor = "Water cleanses all"
    })
```

See layout text chapter below for more formatting info.

Alternatively, we can load a card texture as layout, e.g. `loadLayoutTexture("Textures/death_touch")`

cardTypeLabel: type of card, used only for display. Normally auto filled in.

playLocation: where the card is played, one of the player loc, e.g. castPloc for action cards. Normally auto filled in.

Helper methods for creating card defs. These generally just fill in the required type, playLocation and cardTypeLabel.

createActionDef()

```lua
function confused_apparition_carddef()
    return createActionDef({
        id="confused_apparition",
        name="Confused Apparition",
        types={noStealType},
        acquireCost=0,
        abilities = {
            createAbility({
                id="confused_apparition_auto",
                trigger= autoTrigger,
                effect = ifEffect(selectLoc(currentInPlayLoc).where(isCardName("weak_skeleton")).count().lte(0), healPlayerEffect(oppPid, 1))
            })
        },
        layout = createLayout({
            name = "Confused Apparition",
            art = "art/T_Confused_Apparition",
            frame = "frames/Coop_Campaign_CardFrame",
            text = "Opponent gains 1 <sprite name=\"health\"> unless you have a Weak Skeleton in play."
        })
})
end
```

createChampionDef()

```lua
function orc_guardian_carddef()
    return createChampionDef({
        id="orc_guardian",
        name="Orc Guardian",
        types={orcType, noStealType},
        acquireCost=0,
        health = 3,
        isGuard = true,
        abilities = {
            createAbility({
                id="feisty_orcling_auto",
                trigger=autoTrigger,
                effect = e.NullEffect()
            })
        },
        layout = createLayout({
        name = "Orc Guardian",
        art = "art/T_Orc_Guardian",
        frame = "frames/Coop_Campaign_CardFrame",
        text = "<i>He's quite defensive.</i>",
        health = 3,
        isGuard = true
        })
    })
end
```

createBuffDef()

```lua
-- no examples yet
```

createSkillDef()

```lua
function piracy_carddef()
    return createSkillDef({
        id="piracy",
        name="Piracy",
        abilities = {
            createAbility({
                id="piracy_auto",
                trigger=autoTrigger,
                effect = showTextTarget("Piracy!").apply(selectSource())
                    showCardEffect(layoutCard({
                        title = "Piracy",
                        art = "art/T_Piracy",
                        frame = "frames/Coop_Campaign_CardFrame",
                        text = "Acquire the cheapest card in the market row for free"
                    ))
                .seq(acquireForFreeTarget().apply(selectLoc(centerRowLoc).where(isCardAcquirable()).order(getCardCost()).take(1)))
                .seq(ifEffect(selectLoc(currentDiscardLoc).reverse().take(1).sum(getCardCost()).gte(6), showTextEffect("Mighty fine plunder, that one.")))
            })
        },
        layout = createLayout({
        name = "Piracy",
        art = "art/T_Piracy",
        frame = "frames/Coop_Campaign_CardFrame",
        text = "Acquire the cheapest card in the market row for free"
    })
})
end
```

createMagicArmorDef()

```lua
function cleric_shining_breastplate2_carddef()
    local cardLayout = createLayout({
        name = "Shining Breastplate 2",
        art = "icons/cleric_shining_breastplate",
        frame = "frames/Cleric_CardFrame",
        text = "Champion get + 1 defense till the end of turn"
    })

    return createMagicArmorDef({
        id = "cleric_shining_breastplate2",
        name = "Shining Breastplate 2",
        types = {clericType, magicArmorType, treasureType, chestType},
        layout = cardLayout,
        layoutPath = "icons/cleric_shining_breastplate",
        abilities = {
            createAbility( {
                id = "cleric_shining_breastplate2",
                trigger = uiTrigger,
                activations = singleActivation,
                layout = cardLayout,
                effect = pushTargetedEffect(
            {
                desc = "Choose a champion to get + 1 defense",
                validTargets = s.CurrentPlayer(CardLocEnum.InPlay),
                min = 1,
                max = 1,
                targetEffect = grantHealthTarget(1, { SlotExpireEnum.LeavesPlay }, nullEffect(), "shield"),
                tags = {toughestTag}
            }
            ),
        cost = AbilityCosts.Expend,
        check = minHealthCurrent(40).And(selectLoc(currentInPlayLoc).where(isCardChampion()).count().gte(1))
    })
}
})
end
```

createHeroAbilityDef()

```lua
-- no examples yet
```
