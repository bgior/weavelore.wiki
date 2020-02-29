This page defines the fields available for **spell** objects in the [WLC format](https://github.com/bgior/weavelore/wiki/WLC-Format).

## Example

```json
{
  "name": "Nuke",
  "classes": ["wizard", "sorcerer"],
  "school": "evocation",
  "level": 9,
  "range": "120 feet",
  "duration": "Instantaneous",
  "casting": "1 action",
  "verbal": true,
  "somatic": true,
  "material": 2,
  "materials": "Uranium worth at least 1000 gp",
  "concentration": false,
  "ritual": false,
  "description": "<p>This is one paragraph.</p><p>This is another paragraph.</p>",
  "aoe": {
    "type": "sphere",
    "radius": 80
  }
}
```

## Fields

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

### location
*[String], optional* This is what's shown to the user as the source of the spell. If you don't explicitly define this field, it will display the name of the source that contains it as default. But you might want to give more details about the origin of this spell, like for example which page of a book it's from.