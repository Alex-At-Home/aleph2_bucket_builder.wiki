# Overview

The bucket builder allows users to build up Aleph2 buckets (and other complex JSON objects) with the following steps:
* "Power users" create templates that define:   
   * A layout of various input elements (text/code fields, dropdowns, checkboxes)
   * JS functions that describe how to build up the JSON object from the values of the forms 
   * What template elements each template can contain (see XXX)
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
* `filters`: A list of paths (currently globs/wilcards _not_ supported) that is compared against the path derived from the nested cards' keys. It has to exactly match, eg `{ "filters": [ "A/B", "A/C" ] }` will match `"A/B"` and `"A/C"` but not `"A"` or `"A/B/C"` or `"A/C/X"`   
* `expandable`: `true` if elements of this type can contain nested elements (according to the `categories`/`filters` rules described above; if `false` then the hierarchy ends at this element. 
* `schema`: A list of "formly" elements that defines the types and layouts of the input. This is the most important and time consuming part of template building and is described below.
* `form_info`: Either a raw string or HTML that is displayed in an "info" block at the bottom of the field. If raw string (doesn't start with "<") then it is inserted into `<p>` blocks. Only pure HTML (no javascript) is supported. In addition, Bootstrap can be used to format the information (eg `<a class="glyphicon/">` can be used to insert icons etc).
* Builder functions (see below for format):
   * `validation_function`: TODO
   * `building_function`: TODO
   * `post_validation_function`: TODO
   * `post_building_function`: TODO

# Using "formly" to build templates

TODO

