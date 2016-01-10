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

The Aleph2 bucket builder uses the mature and well regarded AngularJS-based "Formly" framework to define, render, and control the forms that define the behavior of the cards generated from templates.

The "Formly" documentation is [here](http://docs.angular-formly.com/) and probably more usefully a large set of examples is [here](http://angular-formly.com/#/)

The Aleph2 builder has a number of templates added on top of the default/bootstrap ones, mostly taken from the advanced examples linked above:
* `"multiInput"` (multi input): TODO 
* `"repeatSection"` (repeating section): TODO
* `"code_input"` (code editor text area): TODO
* horizontal elements: a more compact representation of some standard elements
   * `"horizontalInput"` (input): TODO
   * `"horizontalTextArea"` (textarea): TODO
   * `"horizontalCheckbox"` (checkbox): TODO
   * `"horizontalSelect"` (select): TODO

One of the most powerful aspects of "Formly" is its ability to use the standard Bootstrap templates to group and layout elements. This is described [here](http://angular-formly.com/#/example/bootstrap-specific/advanced-layout). Note the use of the `{ "template": html-string }` to insert elements like horizontal lines (`{ "template": "<hr/>"` }) 

Aleph2 inserts 3 elements at the start of every schema: 2 "horizontalInputs" for "short name" (`_name` in the model, see below) and "summary" (`_summary` in the model, see below), which are displayed on the card; and a horizontal line to separate them from the rest of the form.

TODO format of advanced elements.

# Using the template functions to validate and build JSON out of the forms

TODO