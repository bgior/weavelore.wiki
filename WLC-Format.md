WeaveLore can load any content, not just the default SRD, but only if it's presented in a format it understands. This page defines this format, which we will call **WLC** (from *WeaveLore Content*).

WLC is simply a JSON file with a particular structure. Here is a simple example of a WLC database with a single spell:

```json
{
  "format": "WLC",
  "formatVersion": "0.3.0",
  "sources": [
    {
      "name": "John Doe's Homebrew",
      "description": "This is homebrew content created by John Doe. Find more at johndoe.com.",
      "version": 1,
      "spells": [
        {
          "name": "Nuke",
          "classes": [
            "wizard",
            "sorcerer"
          ],
          "school": "evocation",
          "level": 9,
          "range": "120 feet",
          "duration": "Instantaneous",
          "casting": "1 action",
          "verbal": true,
          "somatic": true,
          "material": 2,
          "materials": "Uranium worth at least 1000gp",
          "concentration": false,
          "ritual": false,
          "description": "<p>This is one paragraph.</p><p>This is another paragraph.</p>",
          "aoe": {
            "type": "sphere",
            "radius": 80
          }
        }
      ],
      "rules": []
    }
  ]
}
```
You can save the above text as a JSON file and you should be able to import it.

What follows is a detailed description of each field, which will attempt to be precise and unambiguous to ensure your content remains compatible and issue-free in the long term. The application will automatically validate many of these restrictions for you, but not all of them.

## Root level

### format
*[String]* Must always contain the string `WLC`. It is used as a simple and instant way to tell whether a file is valid.

### formatVersion
*[String]* Determines which version of the WLC format the file was created for. You must use the same you see in this guide. It follows semantic versioning.

### sources
*[Array]* An array that represents where each group of spells comes from. For example, a user could have one source for the SRD, another for a fan-made expansion pack, and another for their homebrew content. If you're making custom content to share, you'll normally define a single source. If you're backing up your database, there will normally be many sources.

When WeaveLore imports a file, it imports all the sources within the file into the local database. If a source with a given name already exists, one of two things will happen:
- If the new source has a version number equal or greater, it will overwrite the preexistent source
- If not, this source will be ignored

## Source level

### name
*[String]* The name of the source. It must be short (no more than 32 characters).

### description
*[String]* A brief description about the contents of this source. You should include some information that allows users to know who published this file, in case they want to look for updates.

### version
*[Number]* A version number you yourself assign to your source. The number must be an integer and increment by one every time you publish an updated version of your content.

### spells
*[Array]* The list of spells that this source includes.

### rules
*[Array]* The list of rules that this source includes. Not implemented yet, must be an empty array until then.

## Spell level

### name
*[String]* The name of the spell.

### classes
*[Array]* The array of classes who can normally learn this spell, which must be one of the following strings:
- `bard`
- `cleric`
- `druid`
- `paladin`
- `ranger`
- `sorcerer`
- `warlock`
- `wizard`

### school
*[String]* The name of the school of this spell, which must be one of the following:
- `abjuration`
- `conjuration`
- `divination`
- `enchantment`
- `evocation`
- `illusion`
- `necromancy`
- `transmutation`

### level
*[Number]* The level of this spell, which must be an integer from 0 (cantrip) to 9.

### range
*[String]* The range of the spell, which should be one of the following:
- `x feet`, where `x` is a positive integer. For example, `30 feet`.
- `Self`
- `Touch`

You may optionally add additional information at the end of the string, like *Tiny Hut*'s `Self (10-foot-radius hemisphere)`.
If the range is none of the above you may still use it, but the application might not be able to auto-generate range diagrams or display the most suitable range icon.

### duration
*[String]* The duration of the spell, which should be one of the following:
- `Instantaneous`
- `Until dispelled`
- `Up to`, followed by a duration. Only if `concentration` is true.
- Any period, such as `30 minutes`. Only if `concentration` is false.

If the duration is none of the above you may still use it, but the application might not be able to display the most suitable duration icon. You should never include the string `Concentration`, since there's a separate field that conveys that information.

### casting
*[String]* The casting time of the spell, which should be one of the following:
- `1 action`
- `1 reaction`
- `1 bonus action`
- Any period, such as `10 minutes`.

If the casting time is none of the above you may still use it, but the application might not be able to display the most suitable casting time icon.

### verbal
*[Boolean]* Must be `true` if the spell has a verbal component, `false` otherwise.

### somatic
*[Boolean]* Must be `true` if the spell has a somatic component, `false` otherwise.

### material
*[Number]* Unlike the above two fields, we discriminate between 4 different cases for material components, which are identified with a number:
- `0` if the spell has no material components.
- `1` if the spell has material components without a specified cost.
- `2` if the spell has material components with a specified cost, but it does not consume them.
- `3` if the spell has material components with a specified cost which the spell consumes.

### materials
*[String]* The list of material components for this spell. HTML is allowed. You need not use paragraphs if it's a single line. If the spell has no material components, it must be either be absent or `null`.

### concentration
*[Boolean]* Must be `true` if the spell requires concentration, `false` otherwise.

### ritual
*[Boolean]* Must be `true` if the spell can be cast as a ritual, `false` otherwise.

### description
*[String]* The description of the spell. HTML is allowed.

### aoe
*[Hash], optional.* The area of effect that will be displayed. The hash must contain a **type** *[String]*, which must be `sphere`, `cube` or `cone`, and a size *[Number]*, which has a different key depending on the type and must be a multiple of 5. Here's one example for each type:
```js
{ type: "sphere", radius: 20 } // A 20-feet-radius sphere
{ type: "cube", edge: 10 } // 10-feet cube
{ type: "cone", length: 15 } // A 15-feet cone
```
Additionally, in some very rare cases, you might want to override default behaviors to make the AOE diagram more helpful. Two optional attributes are available for this:
- **range** *[Number], optional*: Must be a number of feet. Overrides the range shown in the `range` field. For example, a spell might have range `Self` but its AOE effect may take place at a distance.
- **center** *[String], optional, only for spheres*: Must be either `cell` or `intersection`. By default spheres are centered on a cell if they are range 0, or on an intersection otherwise. This field allows you to override that if desired. For example, if the sphere is centered on a creature that was hit by the attack, and not an arbitrary point, you may want to use `cell` as center.

You must not use the two aforementioned fields unless you explicitly want to override the default behavior.

### atHigherLevels
*[String]* The effects of the spell when it is cast using a higher level slot. HTML is allowed. If the spell does not scale, the field must be absent or `null`. This field must **not** be used for spells that scale only on *class* level (like *Firebolt*), but instead for spells that scale on *slot* level (like *Burning Hands*).

### source
*[String], optional* This field is what's shown to the user as the source of the spell. If you don't explicitly define this field, it will display the name of the source that contains it as default. But you might want to give more details about the origin of this spell, like for example which page of a book it's from. 

## HTML usage
There are only 3 fields that accept HTML: `description`, `materials`, and `atHigherLevels`. Consider the following restrictions:
* You must not use HTML tags except paragraphs (`<p>`), unordered lists (`<ul> <li>`), tables (`<table> <thead> <tbody> <tr> <th> <td>`), italics (`<i>`) and bold (`<b>`).
* Your HTML must be valid (no unclosed tags, etc).
* You must not add any attributes to the tags.
* References to other spell's names should be surrounded by `<i>`, as a future update will make them clickable.

## Tips for converting formats
If you're looking to convert an existing JSON spell list into WLC, the following tips might help:
- `material` can usually be programatically inferred from the material list. If it contains `consumes`, it's almost certainly a type `3`. If the spell contains `gp`, it's almost certainly a type `2`.
- The only field you will probably have to add manually is `aoe`, but it is optional, so you can first give your source a try without using it.

## Other notes
* You may be able to load content that doesn't follow the restrictions above, but it may cease to work at any time. More stringent automatic validations will be performed in future versions.
* You might notice that the application internally adds some additional attributes to each spell: `downcasedName` and `codename`. Since these are auto-generated when imported, they must not be present in WLC files.
* Due to browser security features (namely CORS), importing from external URLs only works on servers that set the `Access-Control-Allow-Origin` HTTP header.
* If you have any question about this format or would like to propose a change, please contact me.
