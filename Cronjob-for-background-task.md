Emails for experiments are sent out via a background job called [cron job](http://en.wikipedia.org/wiki/Cron). Its configuration is fairly simple, you just have to add a line to the crontab on your server.

You can view the current cron jobs with

    crontab -l

For the cron task we use a gem called [whenever](https://github.com/javan/whenever), which generates the code for the cron table. Run the command

    whenever

in the hroot directory. You will get an output like

    0,5,10,15,20,25,30,35,40,45,50,55 * * * * /bin/bash -l -c 'cd /path/to/hroot && script/rails runner -e production '\''Task.run_tasks'\'''

    0 0 * * * /bin/bash -l -c 'cd /path/to/hroot && script/rails runner -e production '\''LoginCode.cleanup'\'''

Add this lines to your crontab (using `crontab -e` for editing). Alternatively, you can use the command `whenever -w` to write to the cron table.

The first line instructs hroot to send out emails every 5 minutes - that includes experiment invitation, session reminders and messages to users. The second line is a daily cleanup routine to delete login codes (sent out with experiment invitations) which have expired.
