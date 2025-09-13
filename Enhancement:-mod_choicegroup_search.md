# mod_choicegroup_search
**Tested on Moodle versions:** 4.5

**Applied on core Moodle functionality?** No

**Plugin required:** mod_choicegroup 
[https://moodle.org/plugins/mod_choicegroup](https://moodle.org/plugins/mod_choicegroup)

## Description
Provides search functionality for group choice activity, when group choice is set up to allow users to choose one group only.
Group choice activity recommended settings:
 
## Installation instructions
Simply copy the js and css files to an ef4m repository folder.

## Usage instructions
Visit the group choice activity. When the "Group choice" tab is visible, create a text block in the right-hand drawer that contains the following code:
`<script src=”https://yourmoodle-site.domain/pluginfile.php/123456/mod_folder/content/0/mod_choicegroup_search.js”></script>`
where the URL in the src attribute is specific to your installation and points to the js file within the ef4m repository folder. It is recommended that you copy the URL of the js file from the folder directly and paste it inside the src attribute above.


