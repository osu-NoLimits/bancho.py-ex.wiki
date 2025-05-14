With the new IRC update a change in structure was done, a irc_key was added 

Add this to your `users` table:

```sql
ALTER TABLE `users` ADD `irc_key` CHAR(36) NULL AFTER `irc_key`, ADD INDEX (`irc_key`);
```

And add this to your `.env` you will also find it in the `.env.example` (Only needed when migrating from old version)
```env
# irc
ENABLE_IRC=True
IRC_HOST=irc.osunolimits.dev
IRC_PORT=6667
```

After that you can get your IRCServer running and your schema is up-to-date