# Overview

The bucket builder allows users to build up Aleph2 buckets (and other complex JSON objects) with the following steps:
* "Power users" create templates that define:   
   * A layout of various input elements (text/code fields, dropdowns, checkboxes)
   * JS functions that describe how to build up the JSON object from the values of the forms 
   * What template elements each template can contain (see TODO)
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
   "child_filters": [ string ],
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
* `filters`: A list of paths (* and ** wildcards supported) that is compared against the path derived from the nested cards' keys. It has to exactly match, eg `{ "filters": [ "A/B", "A/C" ] }` will match `"A/B"` and `"A/C"` but not `"A"` or `"A/B/C"` or `"A/C/X"`   
   * Wildcards: `"A/*/C"` will match `"A/x/C"` but not `"A/x/y/C"`; `"A/**/C"` will match any number of paths in the middle
   * (If `filters` is left blank, then it will appear in all contexts unless excluded by `child_filters`, see below)
* `child_filters`: An optional list of strings that determines which child `key` fields are supported (in addition to the `filters` field)
   * eg if there are 3 templates matching the parent's `filters`, with keys `"input"`, `"processing"`, `"output"`, then setting `{ "child_filters": [ "input", "output" ] {` will exclude the `"processing"` elements
* `expandable`: `true` if elements of this type can contain nested elements (according to the `categories`/`filters` rules described above; if `false` then the hierarchy ends at this element. 
* `schema`: A list of "formly" elements that defines the types and layouts of the input. This is the most important and time consuming part of template building and is described below.
* `form_info`: Either a raw string or HTML that is displayed in an "info" block at the bottom of the field. If raw string (doesn't start with "<") then it is inserted into `<p>` blocks. Only pure HTML (no javascript) is supported. In addition, Bootstrap can be used to format the information (eg `<a class="glyphicon/">` can be used to insert icons etc).
* Builder functions (see below for format):
   * `validation_function`: Validates whether the format (of the element but not its children) is valid. Return `true` to continue, `false` to fail out. Add error strings to the `errs` array parameter (see below) to notify the user of the problem.
   * `building_function`: Actually modifies the object as described below. Can return an array or object to let children functions know where to write (see below).
   * `post_validation_function`: This is called after all the element's childrens' validation/building have been called, enables the entire element tree to be validated. The return value is ignored. 
   * `post_building_function`: Can perform final modifications to the object (after all the element's childrens' validation/building have been called)

# Using "formly" to build templates

The Aleph2 bucket builder uses the mature and well regarded AngularJS-based "Formly" framework to define, render, and control the forms that define the behavior of the cards generated from templates.

The "Formly" documentation is [here](http://docs.angular-formly.com/) and probably more usefully a large set of examples is [here](http://angular-formly.com/#/)

The Aleph2 builder has a number of templates added on top of the default/bootstrap ones, mostly taken from the advanced examples linked above:
* `"multiInput"` (multi input): Allows users to repeat individual fields, with the (string) results going into in an array in the formly model, see below. Based on [this example](http://angular-formly.com/#/example/other/multi-input), has an identical format.
* `"repeatSection"` (repeating section): Allows users to repeat entire sections, with the (string) results going into in an array in the formly model, see below. Based on [this example](http://angular-formly.com/#/example/advanced/repeating-section), has an identical format. 
* `"code_input"` (code editor text area): Like the textarea element, but uses the code mirror element (documented [here](https://codemirror.net/)) to format the text as code in one of a number of languages (default, "javascript" (also JSON), "clike" (Scala/Java), "r", "python", "xml", "lua", "yaml", "properties", "htmlembedded", "htmlmixed"). The format is the same as textarea, except that `"templateOptions"` as an additional field, `{ ..., "codemirror": {...} }` which is the Code Mirror config object documented above.
* horizontal elements: a more compact representation of some standard elements, based on the examples [here](http://angular-formly.com/#/example/bootstrap-specific/bootstrap-horizontal) (actually rewritten from scratch for various implementation reasons)
   * `"horizontalInput"` (input): the compact equivalent of the "input" element, identical format to the standard template
   * `"horizontalTextArea"` (textarea): the compact equivalent of the "textarea" element, identical format to the standard template
   * `"horizontalCheckbox"` (checkbox): the compact equivalent of the "checkbox" element, identical format to the standard template
   * `"horizontalSelect"` (select): the compact equivalent of the "select" element, identical format to the standard template

One of the most powerful aspects of "Formly" is its ability to use the standard Bootstrap templates to group and layout elements. This is described [here](http://angular-formly.com/#/example/bootstrap-specific/advanced-layout). Note the use of the `{ "template": html-string }` to insert elements like horizontal lines (`{ "template": "<hr/>" }`) 

Aleph2 inserts 3 elements at the start of every schema: 2 "horizontalInputs" for "short name" (`short_name` in the model, see below) and "summary" (`summary` in the model, see below), which are displayed on the card; and a horizontal line to separate them from the rest of the form. These two elements can be replaced by user elements with `"_short_name"` and `"_summary"` respectively.

# Using the template functions to validate and build JSON out of the forms

All 4 methods have the same set of parameters:
* `errs` (`[ string ]`): A list of errors that are displayed in the main UI. 
   * By default all strings are treated as errors; if they are prefaced with `"INFO":` they are treated instead as informational (just affects the rendering in the main UI); if `"WARN:"` they are treated as warnings.
* `current_card` (`{}`): TODO
* `current_object` (`{}` or `[]`): TODO
* `top_level_card` (`{}`): TODO
* `top_level_object` (`{}` or `[]`): TODO
* `hierarchy` (`[ {} ]`): An array of cards, consisting of: the current one, the parent's, the parent's parent's etc.
* `rows` (`[ {} ]`): TODO
* `cols` (`[ {} ]`): TODO

The format is like:

```
{ "$fn": "function(e, c_card, c_obj, t_card, t_obj, h, r, c) { /* USER CODE HERE */ }" }
```

TODO
