This page is intended to offer observations to help with getting more out of this interview exercise for future interviewees.

# Why Use Github Issues

Outside of what fits in a ticket, here are some suggestions you might consider to enhance the goals you are fulfilling for the faciliation of communication around solving the issue.

---

Since this is an interview, I decided to enable Issues in the Github repo and report Issues and Feature requests there. Goals:
  * Show that I know how to branch, merge, pull request
  * Expose some of my process thinking to facilitate a conversation
  *  **Recommendation:** Instruct the interviewee to use Github issues and engage them on the why/how of their usage.

---

I thought hard about logically separating the app server from the db server by subnet. This would be a more realistic model than managing individual IP addresses and it would force developers to think more about the networking of the application. 
  * To do this I would need to change the ip of one of the machines in the Vagrantfile
  * Write some documentation about the subnets and their uses.
  * Change the on-board firewall settings
  * I chose not to do this because it was too much time
  * **Recommendation:** Set up for a subnet discussion. This is real weakness for me and it might have been missed. 
 
---

I didn't dig too deep but the default install of php-fpm is for 5.6. The electronics code base is 5.3 and there appears to be some incompatibility with the way php connects to mysql. An example of the error is:

```
2017/03/31 01:13:02 [error] 11294#0: *1 FastCGI sent in stderr: "PHP message: PHP Fatal error:  Call to undefined function mysql_connect() in /var/www/html/php/admin-auth.php on line 21" while reading response header from upstream, client: 192.168.50.1, server: , request: "GET /view-items.php HTTP/1.1", upstream: "fastcgi://127.0.0.1:8000", host: "192.168.50.4", referrer: "http://192.168.50.4/sidebar.php"
```

Given the difference in version and the deprecation of mysql_connect() I immediately downgraded PHP thinking that was the problem. Instead it turns out I had to install php5-mysql package. 
  * I am not sure if this is the sort of detail you are looking for, but I was relying quite a bit on my PHP background to sort this in a few minutes.  
  * If someone is coming from Python, Ruby or Java they might have a pretty tough time getting to the bottom of it.
  * **Recommendation:** State in the directions the will have to install the php5-mysql package. 

