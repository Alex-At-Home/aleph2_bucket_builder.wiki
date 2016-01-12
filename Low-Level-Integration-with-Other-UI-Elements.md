# Overview

There are two potential ways to integrate the Aleph2 bucket builder to other UI elements
* In an iframe
* As an angular module (not currently supported)

# IFrame integration

## HTML integration

Insert the element and an "underlay", eg something like:

```
	<!-- Location of this Div to be moved in order to facilitate user access restrictions -->
	<div id="bucketBuilder_overlay" 
			style="width: 100%; height: 100%; position:absolute; top: 0px; left: 0px; z-index: 999; opacity: .5; background-color: Black; display: none;"
			onclick="hideBucketBuilder()"
			>
	</div>
	<div id="bucketBuilder" style="width: 10px; height: 10px; position:absolute; top: 10px; left: 10px; right: 10px; right: 10px; z-index: -1; ">
		<a class="bucketbuilderIframeClose" id="bucketbuilderIframeClose" onclick="hideBucketBuilder()" style="color:white">Return to Editor</a>
		<iframe id="bucketbuilderInfinitIframe" src="/aleph2_bucket_builder/assets/html/embed_index.html#/home" style="width: 100%; height: 100%;"></iframe> <!-- dev -->
	</div>
```

## JS integration

To open the UI The idea is:
* set up the input global variables in the "parent" window (see below)
* Refresh the iframe, which will make `embed_index.html` reload itself and pull the input global variables
* Change the display parameters to make the UI visible

Then when closing the window, the global output variables (see below) should be read from the "iframe" window, JSON-ified and copied across/over the original source, and the UI made invisible.

This is shown in this real-life example:

```
function showBucketBuilder() 
{
	try {
		// Check overall JSON format is OK first
		if (!checkFormat(false)) {
			return;
		}

		// Convert source JSON text into JSON
		var srcObj = eval('(' + sourceJsonEditor.getValue() + ')');

		// CHECK FOR A COMMON USE CASE - ACCIDENTALLY CLICK ON A NON FLOW SOURCE
		if ((null == srcObj.templateProcessingFlow) && (null != srcObj.processingPipeline) && (srcObj.processingPipeline.length > 0))
		{
			if (!confirm("This source doesn't not appear to be card-based - continuing will delete your existing source logic. To continue, select 'OK'. Select 'CANCEL' to edit the source from the editor or source builder UI.")) {
				return;
			}
		}								

		//only checks if source works as it was before. Does not check the correctness of the 
		//flowbuilder source object.
		var errMsg = checkSourceCompatibleWithSourceBuilder(srcObj);
		if (null != errMsg) {
			alert(errMsg);
			return;
		}

		// Set up parent variables:
		window.aleph2_json_builder__root_element = (srcObj.extractType != "V2DataBucket" ? "Source" : "Bucket");
		window.aleph2_json_builder__generated_input_obj = 
			srcObj.extractType != "V2DataBucket" 
				?
				{ "processingPipeline": [] } 
				:
				{ "processingPipeline": [{ "data_bucket": {} }] } 

		window.aleph2_json_builder__get_input_root_fn = 
			srcObj.extractType != "V2DataBucket" 
				?					
				function(input) { return input.processingPipeline; }
				:
				function(input) { return input.processingPipeline[0].data_bucket; }

		window.aleph2_json_builder__config_input_obj = srcObj.templateProcessingFlow;

		window.aleph2_json_builder__template_url = "/api/social/share/search?type=aleph2-bucket-template";

		window.aleph2_json_builder__template_conversion_fn = function(input) {
			// (ok this is a bit complicated because of the lack of map in JS)
			var output = [];
			if (null != input.data) {
				for (i in input.data) {
					var el = input.data[i];
					if (null != el.share) {
						try {
							var el_obj = JSON.parse(el.share);
							if (Array.isArray(el_obj)) {
								for (j in el_obj) output.push(el_obj[j]);
							}
							else if (el_obj.templates) {
								for (j in el_obj.templates) output.push(el_obj.templates[j]);
							}
							else {
								output.push(el_obj);
							}
						}
						catch (e) {
							console.log(e.message);
						}
					}
				}
			}
			return output;
		}

		window.aleph2_json_builder__config_output_str  = "{}";
		window.aleph2_json_builder__generated_output_str = "{}";

		// Resize

		$(bucketBuilder).css("width", "98%");
		$(bucketBuilder).css("height", "95%");

		// Reload

		document.getElementById('bucketbuilderInfinitIframe').contentWindow.location.reload(true)

		// Show

		$(bucketBuilder).css("z-index", "1000");
		$(bucketBuilder_overlay).show();
		$('#bucketbuilderIframeClose').show();
		$(bucketBuilder).show();

	}
	catch (e) {
		alert(e.message);
	}
}
```

and

```
function hideBucketBuilder()
{
	if (!checkFormat(false)) {
		return;
	}
	try {
		//Grab iframe for flowbuilder
		fbWindow = document.getElementById('bucketbuilderInfinitIframe').contentWindow; 

		/* SHOULD PORT THIS OVER TO BB
				var errors = fbWindow.fbDataFlowObj.graphErrors;
				if(errors !== ""){
					if (!window.confirm("The following errors have been found:\n\n"+errors+"\n\n Do you wish to return to editor anyways? Flow source will not be saved.")) { 
						  return
					}
				}else */
		{
			//alert("No flow errors found");

			var srcObj  = JSON.parse(fbWindow.aleph2_json_builder__generated_output_str);
			var flowObj = JSON.parse(fbWindow.aleph2_json_builder__config_output_str);

			srcObj.templateProcessingFlow = flowObj;

			// Copy fields into original src
			var oldSrcObj = JSON.parse(sourceJsonEditor.getValue());
			oldSrcObj.processingPipeline = []; //(should get overwritten)
			for (x in srcObj) {
				oldSrcObj[x] = srcObj[x]
			}
			sourceJsonEditor.setValue(JSON.stringify(oldSrcObj, null, "    "));
		}
	}
	catch (err) {
		if (!confirm('Error reading GUI config - click OK to continue back to the source editor (WILL LOSE YOUR CHANGES)'))
		{
			return;
		}
	}		


	$('#bucketbuilderIframeClose').hide();
	$(bucketBuilder).css("width", "0%");
	$(bucketBuilder).css("height", "0%");
	$(bucketBuilder).hide();
	$(bucketBuilder_overlay).hide();
}
```

## Reference

See also the [Global Input Output Service](https://github.com/Alex-Ikanow/aleph2_bucket_builder/blob/master/src/main/scala/com/ikanow/aleph2/builder_ui/services/GlobalInputOutputService.scala)

```
	<script>
		// Global input/output parameters
		// Input:		

		// (eg "Bucket" or "Source")
		var aleph2_json_builder__root_element = parent.aleph2_json_builder__root_element

		// (see the showBucketBuilder - this is the input object eg the v1 source, v2 data bucket, v1.5 source-containing-bucket)		
		var aleph2_json_builder__generated_input_obj = parent.aleph2_json_builder__generated_input_obj

		// The location in the object hierarchy where the objects starts being written
		// (eg if generated_input_obj is { "processingPipeline": [{ "data_bucket": {} }] }
		//  then this would be function (input) { return input.processingPipeline[0].data_bucket; })
		var aleph2_json_builder__get_input_root_fn = parent.aleph2_json_builder__get_input_root_fn

		//  The starting value for the template, eg the previously saved value or undefined
		var aleph2_json_builder__config_input_obj = parent.aleph2_json_builder__config_input_obj

		//  The URL that will fetch JSON containing the templates (using $http)	
		var aleph2_json_builder__template_url = parent.aleph2_json_builder__template_url

		//  The transform to apply to the returned content from the above URL to turn it into a list
		//  of valid template elements (see showBucketBuilder for example)
		var aleph2_json_builder__template_conversion_fn = parent.aleph2_json_builder__template_conversion_fn

		// Output
		//  (Note that these get initialized from the parent but the parent versions are left alone, changes
		//   are written to the iframe's version)

		//  A stringified JSON object containing the generated object, but not the template
		var aleph2_json_builder__config_output_str = parent.aleph2_json_builder__config_output_str

		//  A stringified JSON object containing just the template used to generate the output
		var aleph2_json_builder__generated_output_str = parent.aleph2_json_builder__generated_output_str
	</script>
```