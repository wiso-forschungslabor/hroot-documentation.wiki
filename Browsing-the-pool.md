### User display, paging and sorting

When you are logged in with the role 'admin', you can browse all users of the system (poolmembers, experimenters and other admins) using the user management page (4th link "Users" in the main menu).

In a typical installation you will see the following columns of the user list:

- Full name
- role (user=pool member, experimenter, admin)
- email address
- date of creation
- number of times the user didn't show up to a session
- number of successful participations. 

However, depending on your installation, you might have additional columns. The list of users is displayed in groups of 50 users, and you can navigate to previous or following pages using the typical paging navigation on top of the list.

To sort by a specific column, click on the column header. Click twice to reverse the sort order. Default sort order is by last name.

### Filters

However, most of the time you will search for a specific set of users which can be selected using the search filters on top. Click on one of the blue links to aktivate a specific filter. Here is a list of filter options. Note that all custom fields you create will flexibly be available to use for filtering:

- _Full text_: Allows you to search full text in first name, last name or email address
- _Role_: Allows you to select only users of a specific role (poolmember, experimenter, admin)
- _No show count_: Select users with a No-Show-count larger (or smaller) than a given value
-  _Participation count_: Select users with a participation count larger or smaller than a given value.
-  _Deleted users_: Show or hide users marked as deleted (see [[Deleting users]] for more information about deleting users). Deleted users are hidden by default.
-  _Tags_: Find users, who have participated in experiments with a given tag (example: find all users who have participated in a public good game in the past)
-  _Experiments_: You can find users based on their association with some specific experiments.
-  _Import_: This filter applies only to installations where the user data was imported from an orsee system - in this case you can find users, who were imported but didn't finish the activation step, which is necessary after importing users.
- _Confirmation_: Find users who signed up, but never confirmed their email address. This can be used to clean up the pool. Users without confirmation have not completed the signup and cannot participate in sessions.
- _Gender_: Find male or female users.
- _Date of birth_: Find users born between specific dates
- _Nationality_: Find users by nationality
- _Experiment preference_: Find users prefering online/lab based experiments.
- _Begin of studies_: Find users by date of their first semester.
- _Experience_: When signing up, users are asked if they have previous experience with economic experiments. You can use this filter to select users who ansered yes/no to this question. This filter does not take into account any experiment participation data stored in hroot (so even if the user answered _No_ on signup, he now might have gained experiment experience).
- _Languages_: Select users by language experience.
- _Course of studies_: Select user by course of studies
- _Degree_: Select users by targeted degree

You will find many of these filters again on the "Assign participants" page, where you can select users for an experiment. When you change the filter settings, make sure you click on the blue button "Search and update result" to apply the new filter settings.
Next to the button you can see the size of the subset of users selected by your filter settings. To disable a filter, click on the little cross on the upper left of a filter box and update the result.

Note that the default filter settings will not show you all users in the database - the users marked as deleted are hidden by default.


