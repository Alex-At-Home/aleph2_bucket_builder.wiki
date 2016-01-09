# Overview

The bucket builder allows users to build up Aleph2 buckets (and other complex JSON objects) with the following steps:
* "Power users" create templates that define:
   * A layout of various input elements (text/code fields, dropdowns, checkboxes)
   * JS functions that describe how to build up the JSON object from the  
* Other users can build actual buckets by creating a tree-like pipeline of these elements 

This section describes the first step, where "power users" create the templates. It assumes that the builder has been configured within an HTML container (See TODO for details)

# Template Format

Each template object has the following format:

```
{
   "display_name": string,
   "categories": [ string ],

   "key": string,
   "filters": [ string ],
   "expandable": boolean,

   "schema": [ {} ],
   "form_info": string,

   "validation_function": { "$fn": string }, //(optional)
   "building_function": { "$fn": string },  
   "post_validation_function": { "$fn": string },  //(optional)
   "post_building_function": { "$fn": string } //(optional)  
}
```

With the following fields:
* `display_name`: The name of the template: displayed in the template list, and the default name given to elements of this type.
* `categories`: TODO
* `key`: Cards can be nested hierarchically within other cards, like folders/directories. The `key` field is the equivalent of the folder name, so for example if you have a `{ key: "B" }` card inside a `{ key: "A" }` card, then the "path" would be `"A/B"`. This is then compared against the `filters` field as described below to decide which templates to show. 
* `filters`: TODO
* `expandable`: TODO
* `schema`: TODO
* `form_info`: TODO
* Builder functions (see below for format):
   * `validation_function`: TODO
   * `building_function`: TODO
   * `post_validation_function`: TODO
   * `post_building_function`: TODO

TODO

