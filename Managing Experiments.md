# Managing Experiment

## Using the experiment list

The experiment list is accessible over the menu entry "Experiments". It delivers a complete list of all experiments sorted in two groups. The first group are active experiments with a blue title and the second one are the "closed" experiments with a grey title. The active experiments are sorted by the time of their creation, while the closed experiments are grouped behind them and are sorted by the date of their last session.

The Session list gives a set of key informations about the experiments. These informations include the name and description, the tags assigned to the experiment, as well as the assigned experimenters. In the right section are listed the information whether its possible for participants to register for free places in sessions, the total number of sessions, the date of the first and the last session and the number of currently assigned participants.

### Searching experiments

At the top of the page is a search bar to search for specific experiments. The search catches all occurrences of the states term in the name, the description, the tags and the experimenters of an experiment and reduces the list to all these experiments.

Another option is to just click on a tag of an experiment, and the filter will reduce the list to all experiments with the given tag.

### Creating new experiments

In the list overview it is possible to create a new experiment, with the button “New experiment“. First you have to set some general informations about the experiment. 

As soon as an experiment is created, sessions can be crated as well as participants and experimenters can be assigned.

## General settings on Experiments

The general settings of an existing experiment can be found on the experiments Options->General tab. Experimenters need the access right "edit common data" to access this page.

### Information

The general settings of an experiment include information about the experiment for internal usage.

-	Name (mandatory field!)

	An experiment name must be entered here. This name is only used in the backend accessible to the administrators and other experimenters.

-	Description

	An experiment description can be entered here in free text form. This is used to give a short information about the experiments in the list view, accessible for administrators and experimenters.

-	Contact information

	Experimenters contact information can be entered here. This is only visible in the general tab of an experiment.

-	Experiment is closed

	This option is used to seperate active and completed experiments in the experiments list.

-	Include this experiment in statistics

	This option has currently no function.

### Email sender

There are several emails send in connection with an experiment. (For more Info see [Emails]) Usually the default email address is used to fill the "From" address in all emails. This default address is set by the administrator during installation. When another email shall be used to label the emails it can be entered here. If this field is left empty, the default address will be used.

### Tags

Experiments can be tagged here so that they can be categorized precisely. Every experiment can have any number of tags. Existing tags are suggested during typing.

The tagging system is used to identify and group experiments during assignment of participants. Every lab has to build its own tags. It's advisable to use the experiment type for example "public good" as a tag. But the tags are not limited to this. Nevertheless every lab should create its own ruleset for the tags. Otherwise the tags would become blurred and their value greatly reduced.

### Experiment exclusion

This option can be used to exclude participants of other experiments either by name or by tag. 

**Beware: This option will just be checked when the participant tries to register for a session in this experiment. So neither will this prevent the participant to sign up for the excluded experiments afterwards, nor will this exclusion be documented.**

-	Exclude experiments by tags

	Will prevent sign up by all participants which have participated in experiments with any of the tags.

-	Exclude experiments

	Will prevent sign up by all participants which have participated in any of the named experiments.

## Experimenter privileges

The experimenters subsection of options allows assigning experimenters to an experiment. The experimenters conduct the experiment and may need some special rights in hroot. The special rights are explained separately. When clicking "add people", a drop-down menu is presented, where all possible assignable users are listed – these are all experimenters and administrators. Additionally there is a text field to search for the user one wants to assign.

After adding a user there will be a field to select the access rights for the experimenters. Experimenters need the access right "edit privileges" to access these settings. An experimenter can have more than one access right and more than one experimenter can be assigned to one experiment.

The rights for the experimenters are:

-	edit common data

	The access right "edit common data" allows experimenters revisiting and editing the general data of the experiment. The data submitted when creating the experiment. They can also access the experiment reminder tab and edit the time and text for the automatic reminder as well as deactivate it.

-	edit privileges

	The "edit privileges" enables an experimenter to add experimenters and change the privileges for himself and other experimenters in this experiment. 

-	manage sessions

	An Experimenter need the access right "manage sessions" to edit the session options and the session reminders. This right is also necessary for the export of the participants list.

-	manage participants

	Experimenters need the access right "manage participants" in order to assign participants, access the assigned participants tab, (re)move participants from sessions and remove them from the experiments. With this right it is also possible to see the History of assigned participants. 

-	manage showups

	Experimenters need the access right "manage showups" to edit the show up status in the sessions participants list.

-	send session messages

	The access right "send session messages” enables the experimenter to send messages to participants registered in a session.

-	manage invitations

	To edit the email texts for invitations and confirmation mails and to send invitations experimenters need the access right "manage invitations". With this right it is not possible to access the message history and the public link. 

-	receive status mails (This function has been deactivated)

The very flexible right management system allows to give individual rights to ensure that on one hand all needed actions can be performed on the other hand the experimenters have no access to data they do not need to know.

On the [options] page you can set default privileges, which will be set after adding an experimenter to an experiment.

## Reserving locations for an experiment

Often one wishes to reserve time in a location before actually creating the sessions. The "Booking" feature was introduced for this. After creating an experiment in the tab "Booking" bookings can be created which are not available to sign up for and are more flexible in their time and date settings. The reservation is not enforced, but they are displayed in the calendar and included in the check for overlapping sessions.

A booking consists of at least a start date, an end date and a location. If the box for "full day" is checked. Then all days from the start date to the end date are reserved. If the box is left unchecked a start time and end time can be set. In addition a description can be set to provide more information. The description is displayed in the info pop up in the calendar.

The booking tab provides a list with all reservations for this experiment. Stating the time and date for the reservation and the location. There are buttons to edit and delete the bookings.





