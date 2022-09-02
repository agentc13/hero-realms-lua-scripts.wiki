# Lua Effect Documentation

**This is a modified Markdown version of the pdf provided by WWG, this is not my creation, just my edits/and formatting**

Everything included in this wiki is © 2022 Wise Wizard Games, LLC.

### Goal

To standardize naming of all lua effects to make it clear what kind of effect it is.

At a high level

- all lua functions will start with a lowercase
- card definitions should only call other lua functions, which will delegate to c# as required

Other goals

- as few top level functions as possible
- try to use methods to free the user from having to remember how to deal with similar related types, e.g. intexpression, intcardexpression etc

## Overview

The rule engine is built using a few concepts that are combined together to form the
full effect system that is used to implement all the cards and effects in the game

_Selectors_ are used to select cards, e.g. cards in the market row, cards in hand,
champions with 3 or more defense etc.

_Effects_ are used to change the game state, e.g. sacrifice, add combat etc.

We combine _selectors_ and _effects_ to implement most things in the game, e.g.
sacrifice a card in hand.

_Abilities_ are used to hold effects and their trigger times (i.e. when the effect
happens). For example:

Gold card ability:

- Trigger: when played
- Effect: Gain 1 gold

Effects can be combined by sequenced them into longer chains of effects.
For example:

Command card ability:

- Trigger: when played
- Effect: Sequence of (gain 2 gold, gain 3 combat, gain 4 health, draw a card)

Some abilities can automatically be triggered when a condition happens. For Example:

Arkus’ Ally Ability:

- Trigger: automatic
- Trigger condition: When Imperial ally ability is met
- Effect: Gain 6 health
