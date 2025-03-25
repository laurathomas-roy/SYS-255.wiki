## Apache Logging

Using wks01-laura, I created a few logs to experiment with. First I searched _http://web01-laura/?test=1_:

![?test=1](https://github.com/user-attachments/assets/782b2281-056d-4655-8e0a-bc292e6d098c)

Next, I searched _http://web01-yourname/totallyexist.html_:

![totallyexist.html](https://github.com/user-attachments/assets/54f82401-2313-411b-99d6-434c874ac3bb)

> I got an error here because this URL does not exist!

Now, PuTTYing into web01-laura from wks01-laura, I am able to access these logs by using the command `tail -n 3 /var/log/httpd/access_log`. This will show me the three most recent HTTP requests logged. Since I just made two requests, those should pop up in the logs:

![access log file](https://github.com/user-attachments/assets/28ff2185-44c4-45b3-b6a2-d3639fd89aa1)

From here, I did some research to figure out what exactly these logs meant. I made this chart of the Apache Logging Format:

![image](https://github.com/user-attachments/assets/7381d2e0-1389-4546-be0c-564769da717b)

**Sources Used:** 

[Apache Logging Basics - The Ultimate Guide To Logging](https://www.loggly.com/ultimate-guide/apache-logging-basics/#:~:text=Apache%20uses%20the%20Common%20Log,location%20of%20the%20log%20file)

[Understanding the Apache access log: how to view, locate, and analyze | Sumo Logic](https://www.sumologic.com/blog/apache-access-log/) 

[Log Files - Apache HTTP Server Version 2.4](https://httpd.apache.org/docs/2.4/logs.html)
