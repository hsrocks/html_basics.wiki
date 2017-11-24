This is a good link to get the overview of how internet is working : [Internet Basic](https://www.youtube.com/watch?v=qEdv_pem-JM).

As we have seen the user tries to reach the "world science festival website" , he types its url and hit enter .User makes an HTTP request to fetch the website content .The request reaches the server and now the response will come back to the computer that made the request. 

Let see the step we follow when we go to www.google.com

### 1. Finding the right Address
* Our query gets submitted to our Internet Service Provider(ISP).
* Within the ISP ,we have DNS that converts domain to IP.

Note : To get the IP type nslookup www.google.com
www.google.com -> 172.217.26.164

### 2. Then we make the request to that page
* Request is sent to that page
* The request finds the fastest path to reach the server with specified IP
* Our request goes from one server to other until it reaches the destination

### 3. Now google server responds
*  Server checks what exactly I am asking for https://www.google.com/gmail/.Here I am asking for (/gmail).
* Server builds the right content after fetching the desired info from the database
* Server responds with HTML,CSS and JS
* Our browser on receiving the response having HTML,CSS and JS and convert it into human readable form


The same process happens on everything website.

