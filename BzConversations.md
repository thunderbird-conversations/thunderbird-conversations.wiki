As an avid Bugzilla user, I've baked in some goodness when dealing with bugmail with Thunderbird conversations.

* the sender is the person who did the action on the bug, not bugzilla-deamon@yourbugzilla.org
* the snippets are meaningful; they will show "Changed: CC; Status: NEW => ASSIGNED" for instance
* you can actually reply to a bugmail thread and **this will comment on the bug**. How awesome is that?

The last point relies heavily on [BzAPI, the bugzilla REST API](https://wiki.mozilla.org/index.php?title=Bugzilla:REST_API:HowTo&oldid=281685). In order for this to work, you must be on a Bugzilla instance that has a BzAPI enabled. We have a list of Bugzilla instances and the corresponding URLs for BzAPIs (at the time of this writing, there's only two, including the Bugzilla test server).

* If you get the "please login to this Bugzilla..." link below the quick reply, this means we're aware of a BzAPI for the Bugzilla instance which generated the bugmail. Just click on it and login on the website.
* If you have no such message, this means we don't know if there's a corresponding BzAPI for this Bugzilla. I maintain a list of Bugzilla setups in my source code, so that I know where the BzAPI is. For instance, I know that the BzAPI for bugmail coming from http://bugzilla.mozilla.org lies at "https://api-dev.bugzilla.mozilla.org/0.9/". You need to find out if the Bugzilla that sent the email has a BzAPI, and what the URL is. You can then email it to me.