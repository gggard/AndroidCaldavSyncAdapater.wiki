| Server               | Version  | Works ? | URL pattern |             
| -------------------- |:--------:| :------:| -----------|
| Davical              | 1.1.1    |   Y     | http(s)://xxx.xxx.xxx/caldav.php/user_name | 
| Owncloud             | 5.0.0        |   Y     |  http(s)://server/owncloud base/remote.php/caldav/principals/user_name |
| Baikal               | ?        |   Y     |  http(s)://server/baikal base/cal.php/principals/user_name |
| Baikal               | 0.2.4    |   Y     |  http(s)://server/baikal base/cal.php/calendars/user_name/calendars_name/ ("/" At the end of the URL is required)|
| Zimbra               | ?    |   Y     |  http(s)://server/ |
| SOGo                 | 2.0.7    |   Y     | http(s)://server/SOGo/dav/user_name |
| NAS Synology with DSM | DSM 4.3  | Y | http(s)://server:5005(6)/caldav_directory/calendar_name/ |

If you are facing problems with ownCloud, please try to access this calendar on the ownCloud demo site:
* user: test
* pass: test
* url: http://demo.owncloud.org/remote.php/caldav/principals/test