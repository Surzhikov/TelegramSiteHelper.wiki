#INSTALLATION AND SETUP MANUAL

1) Create new bot:<br>
	1.1) Install Telegram (<a href="https://telegram.org">https://telegram.org/</a>)<br>
	1.2) Add user <a href="http://telegram.me/botfather">@BotFather</a> and register new Bot<br>
	1.3) Use «<B>/newbot</B>» to create new Bot<br>
	1.4) Use «<B>/setcommands</B>» to setup commands list. Commands list looks like:<br>
<pre>
offline - Go offline
online - Go online
exit - Quit from system
</pre>

1.5) Use «<B>/setuserpic</B>» to set user picture<br>
<br>

2) Edit configuration in «<B>telegramSiteHelper/tbConfig.php</B>»<br>
	2.1) Edit $tbRootDir var, set the path of telegramSiteHelper folder,(something like this «<B>var/www/mysite/telegramSiteHelper</B>»)<br>
	2.2) Create a password <b>$tbManagerPassword</b> — managers will use it to login<br>
	2.3) Edit <B>$tbAPIToken</B> — paste you API key here<br>
	2.4) Edit <B>$dbUse</B> — if you want use SQLite - set it to «sqlite»; if you want use MySQL - set it to «mysql»; <br>
	2.5) If you use MySQL, fill hostname, dbname, login and password vars ($mysqlHost, $mysqlDB, $mysqlLogin, $mysqlPassword)<br>
	<br>
3) Edit your site pages:<br>
	3.1) Insert code below <!--- CHAT START -!--> and <!--- CHAT ENDS -!--> from index.html to your page<br>
	3.2) Insert <script src="http://ajax.googleapis.com/ajax/libs/jquery/2.1.0/jquery.min.js"></script> to your site <head><br>
	3.3) Insert <script type="text/javascript" src="iscroll.js"></script> to your site <head> (check valid path)<br>
	3.4) Insert <script type="text/javascript" src="chat.js"></script> to your site <head> (check valid path)<br>
	3.5) Edit (if you want) and insert <link rel="stylesheet" type="text/css" href="chat.css"> to your site <head> (check valid path)<br>
	3.6) If you need - translate and localize files <br>
	<br>
	
4) Upload everything to your hosting/server/VPS<br>
4.1) «<B>telegramSiteHelper/tbServer.php</B>» should run continuously, because it is a server. Add the cron job with a period of 1 every minute for this script. If the script fails, it will start again for a minute. It will be launched at the same time only one copy of the script.<br>
<br>
5) Try!<br>
<br>
6) Usage:<br>
	6.1) Add your bot to your contact list<br>
	6.2) Enter your manager password<br>
	6.3) Use command «/offline», «/online», «/exit»<br>

7) Localization:<br>
7.1) Copy "en.php" in /telegramSiteHelper/localization and rename it to "myLanguge.php"
7.2) Edit tbConfig.php. Set $tbLanguageFile="myLanguge.php";
7.3) Restart tbServer by creating file "/telegramSiteHelper/stopserver" (check file owner and chmod: php will try to delete it) and wait 1 minute, while crontab start tbServer.php again.