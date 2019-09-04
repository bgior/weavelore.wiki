This page defines the fields available for **rule** objects in the [WLC format](https://github.com/bgior/weavelore/wiki/WLC-Format).

## Example

```json
{
  "name": "Tired",
  "icon": "stars",
  "category": "Condition",
  "tags": ["energy"],
  "description": "<p>This is one paragraph.</p><p>This is another paragraph.</p>"
}
```

## Fields

### name
*[String]* A short name for the rule.

### icon
*[String]* The name of the icon to display next to this rule. For example, `eye` or `hand`. You can find all available icons [here](https://github.com/bgior/weavelore/tree/master/src/assets/images/icons/rules). More will be added in future versions.

### category
*[String]* A label that identifies this rule as part of a logic group of rules, a section in a book, etc. It has no special effect besides being shown to the user below the name.

### description
*[String]* The whole text that describes this rule. HTML is allowed.

### tags
*[Array], optional.* A list of keywords (strings) closely related to this rule. For example, the default content contains a "Materials" rule that explains each spell component type in detail. Therefore, this rule has `["verbal", "somatic", "material"]` as tags so that users searching for those keywords can easily find it, despite not including them in the rule name.

You should only use tags when users are highly likely to use these different words to look up your rule.

### source
*[String], optional.* This is what's shown to the user as the source of the rule. If you don't explicitly define this field, it will display the name of the source that contains it as default. But you might want to give more details about the origin of this rule, like for example which page of a book it's from.