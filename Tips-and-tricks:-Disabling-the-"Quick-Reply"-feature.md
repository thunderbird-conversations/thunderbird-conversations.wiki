The "Quick Reply" feature of Thunderbird Conversations is useful but has its limitations. In particular, it doesn't accommodate the use of Rich Text (HTML) coding. Therefore, if you want to reply to a message using Rich Text (HTML), you need to open your reply in a new message window.

Some people who use Rich Text by default for replies may never wish to see the Quick Reply message box. There is a trick you can use to hide Quick Reply and, instead, to view hotlinks at the bottom of the last message in a conversation for "Reply," "Reply to all" (when the incoming message has multiple recipients), "Reply to List (when the incoming message originated from a mailing list), and "Forward."  

Originally this guide used Stylish but that extension is no longer recommended. Therefore the below instructions use the `userChrome.css` functionality within Thunderbird.

Create a file within your Thunderbird profile folder e.g. `$HOME/.thunderbird/<profile>/chrome/userChrome.css` containing the following:

```
@namespace url(http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul);

.message:last-child .messageFooter
  { display: block !important; }

.quickReply
  { display: none !important; }
```
