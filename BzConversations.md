As an avid Bugzilla user, I've baked in some goodness when dealing with bugmail with Thunderbird conversations.

* the sender is the person who did the action on the bug, not bugzilla-deamon@yourbugzilla.org
* the snippets are meaningful; they will show "Changed: CC; Status: NEW => ASSIGNED" for instance
* you can actually reply to a bugmail thread and **this will comment on the bug**. How awesome is that?

The last point relies heavily on [BzAPI, the bugzilla REST API](https://wiki.mozilla.org/index.php?title=Bugzilla:REST_API:HowTo&oldid=281685). In order for this to work, you must:

* be reading bugmail from a know bugzilla setup: I maintain a list of bugzilla setups in my source code, so that I know where the BzAPI is. For instance, I know that the BzAPI for bugmail coming from http://bugzilla.mozilla.org lies at     "https://api-dev.bugzilla.mozilla.org/0.9/". If yours is not included, just send me an email.
* be logged in **within Thunderbird** on the main Bugzilla website (in our example that would be https://bugzilla.mozilla.org). In order to achieve this, please close any Error Console. Then, in the menus, do Tools > Error console. Paste the following snippet where you replaced https://bugzilla.mozilla.org with the address of your bugzilla instance. Hit enter. Log in. Voilà, you're done.

    top.opener.document.getElementById("tabmail").openTab("contentTab", { contentPage: "https://bugzilla.mozilla.org" });

