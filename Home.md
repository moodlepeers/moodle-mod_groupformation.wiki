Welcome to the moodle-mod_groupformation wiki!


# Installation/Admins


## Before Installation

* To build groups with the plugin you will need the GroupAL algorithm. Go to https://github.com/jkonert/moodle-lib_groupal to download it. Unzip the file and place it in the lib folder of the Moodle directory. Rename it to “groupal” if necessary.

* Make sure the Moodles cron job is running. You need it to run the GroupAL. Further information about the cron can be found on moodle.org

* E-Mail function..


## Installation

Unzip the zip file in the “mod” folder of the Moodle directory and, if necessary, rename the folder to "groupformation". Then visit your Moodle server's Site Administration -> Notifications page and Upgrade Moodles database,  -- OR -- Go to Administration > Site Administration > Install add-ons to install the Groupformation module directly from your Moodle installation.


# How to use the Groupformation Plugin (Admins/Teachers)

In Moodle start the edit mode and create the Groupformation activity.

(pic)

Choose one of the three scenarios and enter the maximum size or number of groups. 

You can include preknowledges which may be important for the activity. Depending on the szenario you have choosen, preknowledges will help to improve the matching of the groups.  

After you done all the settings a questionnaire will be created. 

When the students completed their questionnaire you can end the activity and start the groupformation algorithm.

## Capabilities for the teachers/tutors

In the overview you can observe how many students:
* assigned to the course
* started to fill out the questionnaire
* completed or submitted the questionnaire

You also can see how long the questionnaire is available to the students and end or start it at any time.

In the groupformation tab you can start the algorithm to forming groups.

# How to use the Groupformation Plugin (Developers)

As a developer you might want to **edit the questionnaire** content or **configure the GroupAL implementation**.

For manipulation of the properties and configuration of the questionnaire and GroupAL algorithm, take a look at the _define_file.php_ (https://github.com/jkonert/moodle-mod_groupformation/blob/master/classes/util/define_file.php). You can edit the categories of the questionnaire and the criteria that are used for the GroupAL algorithm. 

For manipulation of the questions of each category, take a look at the directory _xml_question_ (https://github.com/jkonert/moodle-mod_groupformation/tree/master/xml_question). You can edit the xml files and add additional categories and languages.

The Groupformation plugin relies on the custom library **groupal** (https://github.com/jkonert/moodle-lib_groupal) and uses the algorithm in the _job_manager.php_ (https://github.com/jkonert/moodle-mod_groupformation/blob/master/classes/moodle_interface/job_manager.php) file. You can edit the used matcher and implement further algorithm types.