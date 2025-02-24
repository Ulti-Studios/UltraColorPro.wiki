If you're currently using the free version of UltraColor, you can migrate your player data over to UltraColorPro with one command.

> [!WARNING]
> For security reasons, the command must be ran from console.

If you're using MySQL in UltraColorPro, then you can set for the player data to be added to your newly created database after all player data is migrated. **You will need to create a new database due to the table being changed.**

**To begin with the process, type in /ucolor migrateplayers and supply in true if you also want them migrated to your database or false if you don't.**

You'll then be prompted on how to migrate data over. **Be sure to follow the instructions carefully. You're warned to do this process on a test server to prevent lag on your production server. But if you must do this process on your production server, then do it when there's nothing going on.**

When you've moved to a test server, run the command again to confirm your action and let the migrator do its work. **During the process, please don't shut down your server or you'll need to start the migration over.**

> [!NOTE]
> Depending on the amount of players you have stored, this can take some time, so please be patient. You'll see updated progress in console as the migration occurs.

Once the migration is complete, if you did it on a test server, stop your production server and move the UltraColorPro's player folder on your test server to the one on your production server. Then start the server back up.

> [!WARNING]
> Be sure to test and see if all players were migrated. Some may not make it through if the server crashed, stopped during the process, or some other issue. If there are performance issues, please report them to our support team.