# Diagram

Currently, __flow_diag.js__ uses classes defined in __flow_style.css__. These two files can be merged, but are currently not. To import them, use

```html
<link rel="stylesheet" type="text/css" href="flow_style.css">
<script type="text/javascript" src="flow_diag.js"></script>
```

In the future, the workflow may be streamlined to automatically compile these two together.

To specify an element to hold the diagram, pass the element into the constructor. In the __index.html__ example provided, the following was used:

```javascript
document.getElementById("editor")
diagram = new Diagram(element);
```

in which the json is interacted with using the following functions:

```javascript
diagram.exportJSON() // gets the diagram in a JSON string
diagram.loadJSON(json_str) // sets the diagram according to the given JSON string
```

## Constructor

Creates a Diagram object by passing in a div that will hold the diagram. The div will have its class overwritten. The arguments are as below:

- _**div**_ (`HTMLElement`) -- The div that will hold the diagram
- **_allow_user_templates_** (`Boolean`, optional: _default = true_) -- Whether or not to allow users to create templates. When false, the user is only able to create nodes that have a premade template, which can be passed in through the `loadJSON()` method.
- _**darkmode**_ (`Boolean`, optional: _default = false_) -- Currently a joke feature that sets the background to be darker. This will likely be changed with UI improvements, where the user, or developer, can set custom colors.

## Method: setDarkMode()

Sets the dark-mode state of the diagram. This is only handled by setting the `background_color` CSS attribute to `rgb(67,69,74)` or removing it.

- _**enabled**_ (`Boolean`) - true if dark mode should be enabled, false if it should be disabled

## Method: loadJSON()

Loads the nodes and templates from a given json file. If a top level entry does not exist, ignores it, otherwise overwrites/uses them. The passed in JSON should be an object with one or both of the following keys:

- `templates` - stores an object containing template formats, keyed by template name. This format is described on the README.md.
- `nodes` - a list of nodes in the diagram, where each entry is the JSON associated with a node. This format is described on the README.md. The index that the node appears in is the index that the inputs and outputs refer to.

If `json` does not have a `templates` field, the templates will remain unmodified, even if the user sets `should_overwrite` to true. This is the same for the node list with `nodes`.
An example JSON string is:

```json
{
    "templates":{
        "justify":{
            "dimensions": [180, 90],
            "inputs": [
                ["a", "stream"], ["len", "stream"], null],
            "outputs": [["result","stream"]],
            "parameters": [null, null,
                {
                    "name": "side",
                    "type": "dropdown",
                    "tooltip": "Side to add or remove from",
                    "options": ["Left", "Right"]
                }
            ]
        }
    },
    "nodes":[
        {
            "coordinates":[1040,144],
            "template":"justify",
            "is_template":0,
            "state":{
                "parameters":[null,null,"Left"],
                "inputs":[null,null],
                "outputs":[[]]
            }
        }
    ]
}
```

If a node has invalid coordinates or template name, it is thrown out. When handling node edges, only looks at inputs in the node state.

The arguments are as follows:

- _**json**_ (`string`) -- The div that will hold the diagram
- **_should_overwrite_** (`Boolean`, optional: _default = true_) -- Whether or not this import appends or overwrites. When *should_overwrite* is false, the nodes have their indices offset so that they can be appended to the diagram's nodes without issue. The templates are combined with the diagram's template table using `Object.assign()`. When *should_overwrite* is true, the node list and template table are replaced instead.

## Method: exportJSON()

Returns the state of this diagram as a JSON string. The format is the same as is expected in the input of `loadJSON()`.

## Property: compatibility_table

Allows interaction with the diagram's compatibility table.
The table of type compatibilities. An output of type `A`
is considered with an input of type `B` if `A` is in the array
keyed by `B`. That is,

```javascript
compatible = (A in compatibility_table[B])
```

However, if `B` is not in the table, then an output is compatible only when it is of the same type. Checking type compatiblities can be done with

```javascript
areTypesCompatible(output_type, input_type)
```

A deep copy is made each time this property is gotten, so
modification must be done by using the setter. The setter
creates a copy, so modification of the passed value does not
do anything to the diagram. Typing is checked, and any non-string
values are ignored.
