## Requirements
* PHP 5 >= 5.5.0
 * with gettext extension
 * older PHP will work with https://github.com/ircmaxell/password_compat
* MySQL
* Web server
* most features currently require a Linux machine (ping, traceroute)
 * basic features work on Windows

## Installation on Apache
1. Have some *AMPP installation ready (I used AMPPS on Windows)
2. Set up database with INSTALL.sql
3. Modify db.php to have your server and user details.
4. Enable php_gettext if not already enabled.
5. Set timezone in PHP with date.timezone if not already set.
7. Set up a cron schedule for cron.php
8. You can modify how fast the re-checks happen in cron.php
9. Verify your SMTP or mail() settings for alerts.
6. It's done.