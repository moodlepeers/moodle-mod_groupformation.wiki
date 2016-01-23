# How to use the Groupformation Plugin (Developers)

As a developer you might want to **edit the questionnaire** content or **configure the GroupAL implementation**.

For manipulation of the properties and configuration of the questionnaire and GroupAL algorithm, take a look at the _define_file.php_ (https://github.com/jkonert/moodle-mod_groupformation/blob/master/classes/util/define_file.php). You can edit the categories of the questionnaire and the criteria that are used for the GroupAL algorithm. 

For manipulation of the questions of each category, take a look at the directory _xml_question_ (https://github.com/jkonert/moodle-mod_groupformation/tree/master/xml_question). You can edit the xml files and add additional categories and languages.

The Groupformation plugin relies on the custom library **groupal** (https://github.com/jkonert/moodle-lib_groupal) and uses the algorithm in the _job_manager.php_ (https://github.com/jkonert/moodle-mod_groupformation/blob/master/classes/moodle_interface/job_manager.php) file. You can edit the used matcher and implement further algorithm types.