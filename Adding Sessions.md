# Adding Sessions

## Session overview
When you open an experiment you will get to the "Sessions" tab. This page provides an overview of all sessions for the selected experiment.
For each session there are three buttons.
-	The first one "edit" opens a form similar to the form for the creation of sessions, but the fields are filled with the known data. 
-	The second one "participants" opens a page that shows which users are registered for the session.

It is possible to switch between these two options through tabs on the corresponding subpages.

-	The third button "actions" opens a menu with two options:

   -	"Duplicate" creates a new session and fills all data fields with the data from the origin session. Since most sessions of an experiment are similar except their time and date, this is a quicker way than adding each session individually.
   -	"Delete" deletes a session. It is not possible to delete a session with participants.


### Create new sessions
New sessions can be created with the button "create new session" in the sessions tab of each experiment. When creating a session you are asked to provide the necessary settings as in the "General setting for sessions".

## General settings for sessions
There are several settings in the "Options" tab of each session. These settings are used to show the session in the calendar and fill invitation email etc. with the relevant information. It is stated explicitly, when they are displayed to the participants during the sign up process.
At this point it is possible to change data of a session. It is possible to reschedule a session with participants, but there is no automatic mail to the participants.
-	Start date (mandatory field!)
	Date of the session. Shown during sign up.
-	Start time (mandatory field!)
	Start time of the session. Shown during sign up.
-	Duration in minutes (mandatory field!)
	Duration indicates hows how long the session will be for the participants. Up to 240 minutes the time interval is 15 minutes, other durations are 360, 720 and 1440 minutes. The duration is used to calculate the time when the session ends. This end time is shown during sign up.
-	Participants needed (mandatory field!)
	How many participants are needed to conduct the session.
-	Reserve participants (mandatory field!)
	How many additional pool members can register to ensure that there will be enough participants for the sessions, even if not all registered pool members show up. How many reserve participants should be invited is a matter of experience and cannot be answered here.
-	Description
	Description is internal and can hold a description of the session for experimenters. It is shown only in the options page of the session.
-	Information for participants
	Information which is displayed to the participants when they register for the session. It can contain additional criteria, or other information for the participants.
-	Setup time before (mandatory field!)
	Time for preparing the lab in minutes. 5 minute intervals from zero up to 60 minutes. This time is not shown in the calendar, but will be used to check for collisions.
-	Teardown time after (mandatory field!)
	Time for i.e. cleaning the lab in minutes. 5 minute intervals from zero up to 60 minutes. This time is not shown in the calendar, but will be used to check for collisions.
-	Group size
	In the field group size administrators can set the size of groups in which the participants shall be split if this is requested. This size is not applied in the software, it is just an information for whoever conducts the session.
-	Location
	Shows a drop-down list of predefined places in which a session may take place. Administrators are able to modify the list in the options section.

## Grouped sessions
**TO DO**

## Session reminders
From a sessions Options tab is the Session reminders tab available. Usually reminders are managed on an experiment level and configured during creation of the experiment. With this feature you are able to manage the reminders on the session level. But keep in mind: When both experiment level reminders and session level reminders are activated, participants will get two mails per session.
After activating the check box which enables the automatic reminder email, there are three fields to configure the reminder emails.
-	The time in hours before the session begins to send out the email.
-	The subject of the email.
-	The body of the email.
How to use the email features of hroot is described in [Sending out messages]