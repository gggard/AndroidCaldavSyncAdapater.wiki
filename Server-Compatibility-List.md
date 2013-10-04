| Server               | Version  | Works with Version  | tested by | URL pattern |
| -------------------- |:--------:| :------:| ----- | -----------|
| Baikal               | ?        |   V1.7  | ? | http(s)://server/baikal base/cal.php/principals/user_name |
| Baikal               | 0.2.4    |   V1.7  | ? | http(s)://server/baikal base/cal.php/calendars/user_name/calendars_name/ ("/" At the end of the URL is required)|
| Davical              | 1.1.1    |   V1.7  | ? | http(s)://xxx.xxx.xxx/caldav.php/user_name |
| Davical              | 1.1.1-2  |   V1.8  | timoberger | http(s)://server/caldav.php/user_name |
| Google calendar      | current  |   V1.8  | timoberger | https://www.google.com/calendar/dav/my.email.address@google.com/events |
| NAS Synology with DSM | DSM 4.3 |   V1.7  | ? | http(s)://server:5005(6)/caldav_directory/calendar_name/ |
| Owncloud             | 5.0.0    |   V1.7  | ? | http(s)://server/owncloud base/remote.php/caldav/principals/user_name |
| radicale             | 0.8      |   V1.8  | timoberger | http://server/username |
| SabreDAV             | 1.8.6    |   V1.8  | timoberger | http://server/calendarserver.php/principals/user_name |
| SOGo                 | 2.0.7    |   V1.7  | ? | http(s)://server/SOGo/dav/user_name |
| Zimbra               | ?        |   V1.7  | ? | http(s)://server/ |
| Zimbra               | 8.0.4    |   V1.8.1 (unreleased) | timoberger | http(s)://server/principals/users/username (note: use your email-address as account name) |

If you are facing problems with ownCloud, please try to access this calendar on the ownCloud demo site:
* user: test
* pass: test
* url: http://demo.owncloud.org/remote.php/caldav/principals/test