| Server               | Version  | Works with Version  | tested by | URL pattern |
| -------------------- |:--------:| :------:| ----- | -----------|
| Baikal               | ?        |   V1.7  | ? | http(s)://server/baikal base/cal.php/principals/user_name |
| Baikal               | 0.2.4    |   V1.7  | ? | http(s)://server/baikal base/cal.php/calendars/user_name/calendars_name/ ("/" At the end of the URL is required)|
| caldavd (Calendarserver) | 3.2 | V1.8.1-beta.2 | timoberger | http(s)://server/calendars/users/user_name |
| Citadel (Calendar) | 8.14 | V1.8.1 | Pidder | https://server/groupdav/Calendar (Only one-way:Android->Calendar)) |
| CozyCloud (cozy-sync) | git | V1.8.1 | Fab | https://server/public/sync/principals/me |
| Davical              | 1.1.1-2  |   V1.8  | timoberger | http(s)://server/caldav.php/user_name |
| Egroupware           | 1.4.003  |   V1.8  | ? | http(s)://server/egroupware/groupdav.php |
| iCloud (Apple)       | ?        |   V1.7  | ? | https://pXX-caldav.icloud.com/YY/principal/ (To find `XX` and `YY`, look for `PrincipalURL` key in `~/Library/Calendars/*.caldav/Info.plist`) |
| NAS Synology with DSM | DSM 4.3 |   V1.7  | ? | http(s)://server:5005(6)/caldav_directory/calendar_name/ |
| Owncloud             | 5.0.0    |   V1.8.1  | xatr0z | http(s)://server/owncloud base/remote.php/caldav/principals/user_name |
| Owncloud             | 6.0.2    |   V1.8    | cwittmer | http(s)://server/owncloud base/remote.php/caldav/principals/user_name |
| radicale             | 0.8      |   V1.8  | timoberger | http://server:5232/username |
| SabreDAV             | 1.8.6    |   V1.8  | timoberger | http://server/calendarserver.php/principals/user_name |
| SOGo                 | 2.1    |   V1.8.1  | bug | http(s)://server/SOGo/dav/user_name |
| Zimbra               | 8.0.4    |   V1.8.1-beta.1 | timoberger | http(s)://server/principals/users/username (note: use your email-address as account name) |

### the sync adapter has been tested with the following services with success.
| Service              | Works with Version  | tested by | URL pattern |
| -------------------- |:------:| ----- | -----------|
| [![fruux](http://php-caldavsync.rhcloud.com/images/fruux_logo_small.png)](https://www.fruux.com) | V1.8.1-beta.1 | timoberger | https://dav.fruux.com |
| [Google calendar](http://www.google.com)      | V1.8  | timoberger | https://www.google.com/calendar/dav/my.email.address@google.com/events |
| iCloud (Apple)       | V1.8.1-beta.2 | timoberger | https://pXX-caldav.icloud.com (To find `XX` set your calendar to 'share public'. There will be the number needed [webcal://p06-calendarws.icloud.com/]) |
| [posteo.de](https://www.posteo.de)      | V1.8.1  | ketamin | https://posteo.de:8443/calendars/your_posteo_name_without_@posteo.de/default |
| [fastmail](https://fastmail.com) |V1.8.1| aerosol | https://caldav.messagingengine.com/dav/principals/user/youruser@yourdomain/|
| [Яндекс](https://calendar.yandex.ru) |V1.8| alexeevdv | https://caldav.yandex.ru|
| [zoho](https://zoho.com) |V1.8| pratheekms | https://calendar.zoho.com|
| [Mail.Ru](https://calendar.mail.ru) | V1.8.1 | jn0 | `https://caldav.mail.ru/mail.ru/`_USER_`/` for _USER_`@mail.ru` (calendars are seen and added, but sync of events is still questionable. and it's /slooow/) |

If you are facing problems with ownCloud, please try to access this calendar on the ownCloud demo site:
* user: test
* pass: test
* url: http://demo.owncloud.org/remote.php/caldav/principals/test