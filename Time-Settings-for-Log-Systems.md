# Time Settings for Log Systems

## Introduction
* While traditional timestamps contain the day, month, hour, minute, and seconds an event occurred, it does not include the year. It also uses the system's timezone for the stamp, which makes it difficult to standardize.
* High Precision timestamps use the ISO standard, which account accounts up to fractions of a second on an event and uses the standard UTC time zone format, which makes it easier to standardize.

![ISO Standard Format](https://support.thoughtindustries.com/hc/article_attachments/16108386632727)

## Ubuntu
* To change the timestamp from a traditional timestamp to a high precision timestamp, use the ``sudo nano /etc/rsyslog.conf`` command to comment the following configuration out in the rsyslog configuration file:

![Screenshot 2025-02-02 144827](https://github.com/user-attachments/assets/be3046ce-2fd7-4097-af63-7248b7314703)

* After saving these changes to the file, restart rsyslog using the ``sudo systemctl restart rsyslog`` command

## Rocky Linux
* To change the timestamp from a traditional timestamp to a high precision timestamp, use the ``sudo nano /etc/rsyslog.conf`` command to comment the following configuration out in the rsyslog configuration file:

![Screenshot 2025-02-02 145304](https://github.com/user-attachments/assets/b983a5ba-aad9-48ee-b6e6-9485358faf0c)

* After saving these changes to the file, restart rsyslog using the ``sudo systemctl restart rsyslog`` command

## CentOS
* To change the timestamp from a traditional timestamp to a high precision timestamp, use the ``sudo nano /etc/rsyslog.conf`` command to comment the following configuration out in the rsyslog configuration file:

![Screenshot 2025-02-02 145441](https://github.com/user-attachments/assets/982a717d-63a4-427e-8665-61c1bb3d9e19)

* After saving these changes to the file, restart rsyslog using the ``sudo systemctl restart rsyslog`` command

## Windows
* All of Windows "event" logs are stored in UTC, which is then converted to the machine's local time zone for readability. By changing the time settings on the windows machine, you change the time setting for the event logs when displayed.
## VyOS
* VyOS default time setting for logs is UTC.
# Sources
* https://learn.microsoft.com/en-us/answers/questions/409485/event-viewer-entries-timestamp
* https://en.wikipedia.org/wiki/ISO_8601
* https://support.thoughtindustries.com/hc/article_attachments/16108386632727