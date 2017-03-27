This page is intended to offer observations to help with getting more out of this interview exercise for future interviewees.

# Why Use Github Issues

Outside of what fits in a ticket, here are some suggestions you might consider to enhance the goals you are fulfilling for the faciliation of communication around solving the issue.

* Since this is an interview, I decided to enable Issues in the Github repo and report Issues and Feature requests there. Goals:
  * Show that I know how to branch, merge, pull request
  * Expose some of my process thinking to facilitate a conversation
  *  **Recommendation:** Instruct the interviewee to use Github issues and engage them on the why/how of their usage.
* I thought hard about logically separating the app server from the db server by subnet. This would be a more realistic model than managing individual IP addresses and it would force developers to think more about the networking of the application. 
  * To do this I would need to change the ip of one of the machines in the Vagrantfile
  * Write some documentation about the subnets and their uses.
  * Change the on-board firewall settings
  * I chose not to do this because it was too much time
  * **Recommendation:** Set up for a subnet discussion. This is real weakness for me and it might have been missed. 
 
