# Creating Rules

Rules are defined in JSON documents, and are parsed by Rule Templates.

## Rule Templates

The most simple Rule Template is the `Default` template. Everything else is just
an optimization or specialization on top of that template, and behind the
scenes, everything boils down to that `Default` template. So, if there is any
template you study, make it the `Default` template.

### Default Template

This is the simplest template. Objects of this template are an object with the
following keys:

|    Key     |                       Value                       |
| :--------: | :-----------------------------------------------: |
|   `name`   |     The name of the rule (for human readers)      |
|   `note`   |    The description of the rule, like a comment    |
|  `search`  |      The `Search` that reveals faulty files       |
| `disabled` | If a truthy value, then the rule will be disabled |

Example

```json
{
  "name": "Character Without Series",
  "note": "Files with a 'character' tag should also have a 'series' tag.",
  "search": [
    "character:*",
    "-series:*",
    "-character:character request",
    "-meta:character request",
    "-character:original"
  ]
}
```

### Helicopter Parent Template

A "Helicopter Parent" is a tag parent that must always be present with one or
more of its children.

Keys that are marked as `optional` will have a reasonable value automatically
generated for them if they are not specified.

**Note:** Because the Hydrus Client does not support querying the current tag
parent/child relationships (yet), the only way for this rule to work is to
specify all the children manually in the `add_children` field. The future goal
is to make the `add_children` field optional, and to query the tag parents
behind the scenes.

|      Key       |                             Value                              |
| :------------: | :------------------------------------------------------------: |
|     `name`     |                The name of the rule. (Optional)                |
|     `note`     |            The description of the rule. (Optional)             |
| `add_children` | Tags to consider children regardless of whatever Hydrus thinks |
|   `disabled`   |       If a truthy value, then the rule will be disabled        |

Example

```json
{
  "template": "helicopter parent",
  "parent": "dress",
  "add_children": ["red dress", "orange dress", "yellow dress", "and so on..."]
}
```

## Special Notes

### Comments inside of files

C-Style comments are not permitted in any of the `JSON` documents, but the
`$comment` key may be added to any object and is guaranteed to always be ignored
by all versions of this software.

### Multiple definitions per file

If the root element in the `JSON` document is an array, then the array will be
iterated and each object within the array will be treated as its own `JSON`
document.

You may wish to keep closely related rules in one file.

Example:

```json
[{ "name": "My Rule" }, { "name": "Another closely related rule" }]
```

You can also ignore that this feature exists and put each rule in its own
document. Do whatever works for you.
