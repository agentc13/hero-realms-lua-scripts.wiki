### Layout Text formatting

Formatting text in card layout should follow TextMeshPro unity component guidelines.
`voffset` gives the baseline a vertical offset. You can use pixels or font units and it's always relative to the original baseline. The closing tag resets back to the original baseline.

The line height is adjusted to accommodate the displaced text. If you don't want that, you can manually adjust the line height.

---

The `pos` tag gives you direct control over the horizontal caret position. You can put it anywhere on the same line, regardless where it started. You can use either pixels, font units, or percentages.

This tags is best used with left alignment.

---

The `line-height` tag gives you manual control over the line height. Use it to pull lines closer together or push them further apart. As the line-height controls how far
down the next line start, this tag does not change the current line.

---

You can adjust the font size of your text at any time. You can specify the new size in either pixels, font units, or as a percentage. Pixel adjustments can be either absolute or relative, like + 1 and -1. All relative sizes are based on the original fontsize, so they're not cumulative.

The `space` tag inserts a horizontal offset, as if you inserted multiple spaces. You can use pixels or font units.

---

This tag interacts with word wrapping by sticking to the words it touches. If you want them to word-wrap separately, put space characters around this tag.

All other tags that can also be used are detailed in the documentation with
examples:
[http://digitalnativestudios.com/textmeshpro/docs/rich-text/#size](http://digitalnativestudios.com/textmeshpro/docs/rich-text/#size)

![sprites image](https://github.com/agentc13/Hero-Realms-Lua-Scripts/blob/afcdd03490bc413e2f9a26003bb1b863f418876d/images/sprites.jpg?raw=true)

Sprites:
<sprite name="shield">
<sprite name="combat"> <sprite name="combat_1">
<sprite name="expend_1">
<sprite name="expend_2">
<sprite name="expend">
<sprite name="gold"><sprite name="gold_1">
<sprite name="guard">
<sprite name="guild">
<sprite name="health"><sprite name="health_1">
<sprite name="imperial">
<sprite name="necro">
<sprite name="scrap">
<sprite name="separator">
<sprite name="wild">

Examples:

```
"<size= 300 %><line-height= 0 %><voffset=-0.6em> <pos=-75%><sprite name=\"requiresHealth_40\"></size><line-height= 100 %> \n <voffset=1.5em>Target<space= 2 em> \n <space=0.1em> Champion \n gets - 1 <sprite name=\"shield\"> permanently."
```

![Example 1 image](https://github.com/agentc13/Hero-Realms-Lua-Scripts/blob/afcdd03490bc413e2f9a26003bb1b863f418876d/images/example_1.jpg?raw=true)

```
"Gain 2 <sprite name=\"health\"> and 1 <sprite name=\"combat\"> for each time your deck has been shuffled"

```

![Example 2 image](https://github.com/agentc13/Hero-Realms-Lua-Scripts/blob/afcdd03490bc413e2f9a26003bb1b863f418876d/images/example_2.jpg?raw=true)

```
"<size= 200 %><space=-2em><voffset=-4><sprite name=\"expend\"></voffset><space= 1 em><sprite name=\"combat_2\"></size>"
```

![Example 3 image](https://github.com/agentc13/Hero-Realms-Lua-Scripts/blob/afcdd03490bc413e2f9a26003bb1b863f418876d/images/example_3.jpg?raw=true)

```
"Elite<br><voffset= 1 em><space=-3.7em><voffset=0.2em><size= 200%> <sprite name=\"expend\"></size></voffset><pos= 30 %> <voffset= 0.5em><line-height= 40 ><space=-3.7em>Stun a<br>champion</voffset></voffset>"
```

![Example 4 image](https://github.com/agentc13/Hero-Realms-Lua-Scripts/blob/afcdd03490bc413e2f9a26003bb1b863f418876d/images/example_4.jpg?raw=true)

```
"<line-height= 175 ><size= 190 %><voffset=-140><pos= 5 ><sprite name=\"expend\"></pos></voffset></size><size= 70 %><voffset=-125><pos= 70 >Draw 1 then discard 1.</pos></voffset></size><br><voffset= 25 ><pos= 0 >\***\*\*\*\*\***\_\***\*\*\*\*\***</pos></voffset><br><voffset= 140 ><pos=-95><size= 143 %><sprite name=\"wild\"> <sprite name=\"combat_3\"></size></pos></voffset>"
```

![Example 5 image](https://github.com/agentc13/Hero-Realms-Lua-Scripts/blob/afcdd03490bc413e2f9a26003bb1b863f418876d/images/example_5.jpg?raw=true)

![layout 1 image](https://github.com/agentc13/Hero-Realms-Lua-Scripts/blob/afcdd03490bc413e2f9a26003bb1b863f418876d/images/layout_1.jpg?raw=true)
![layout 2 image](https://github.com/agentc13/Hero-Realms-Lua-Scripts/blob/afcdd03490bc413e2f9a26003bb1b863f418876d/images/layout_2.jpg?raw=true)
![layout 3 image](https://github.com/agentc13/Hero-Realms-Lua-Scripts/blob/afcdd03490bc413e2f9a26003bb1b863f418876d/images/layout_3.jpg?raw=true)
