Fixed skills showed in class specific window can be configured via xml file located in `{TCC folder}/resources/config/{class}-skills.xml`.

If this file doesen't exist, TCC will create a default one.

This file will look like this:
```XML
<?xml version="1.0" encoding="utf-8"?>
<Skills>
  <Skill id="181100" row="0" />
  <Skill id="41100" row="1" />
  <Skill id="110800" row="2" />
</Skills>
```

A list of all skills IDs can be found on [Moongourd](http://www.moongourd.com/info).

The `row` attribute is used to choose where the skill will appear:
- `row="1"`: the skill will be placed in the main black bar and it will be always visible;
- `row="2"`: the skill will be placed under the main bar and it will be always visible;
- `row="0"`: the skill will not be normally visibile, but if it is used, it will be placed next to the skills with `row="2"` and it will disappear when cooldown expires (same way as TCC standard cooldown window)  

If you want to add more skills you can add an entry like this:
```XML
<Skill id="your_skill_id" row="preferred_row" />
```

The order of the skills in the xml files defines the order those skills will appear in the window.
All the unlisted skills will be considered as having `row="0"`, so you can just set your always-visible skills and ignore all the rest.

The default warrior-skills.xml produces the following skills setup:

![Imgur](http://i.imgur.com/5wAK2Kf.png)

All the `row="0"` or missing skills will appear to the right of Backstab.


***

Currently supported classes:
- Warrior
- Valkyrie
- Archer