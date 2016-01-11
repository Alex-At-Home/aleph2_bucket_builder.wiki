This is straightforward because the V1 source editor is already configured to integrate with the Bucket Builder when present.

Follow these steps:
* Ensure that you have a sufficiently up to date version of v1 (1.5.1294+)
* Copy the current stable WAR file ([here](https://github.com/Alex-Ikanow/aleph2_bucket_builder/tree/master/stable_war)) to the `/opt/tomcat-infinite/interface-engine/webapps/` directory
   * (If grabbing from github, use [this link](https://github.com/Alex-Ikanow/aleph2_bucket_builder/raw/master/stable_war/aleph2_bucket_builder.war))
* From the source editor, there should now be a "CARD UI" button immediately above the source JSON view. 
* Initially this will have no template elements. To load the standard V2 set, go the file uploader and upload (as JSON) the array from [this file](https://github.com/Alex-Ikanow/aleph2_bucket_builder/blob/master/assets/json/generic_bucket_templates.json) with type "aleph2-bucket-template" to the "System Community"
   * (You can select the "Edit" button and paste the JSON in between/including the '[]' directly in)
   * (Refresh the template view to see the newly uploaded files)