The "Quick Reply" feature of Thunderbird Conversations is useful but has its limitations. In particular, it doesn't accommodate the use of Rich Text (HTML) coding. Therefore, if you want to reply to a message using Rich Text (HTML), you need to open your reply in a new message window.

Some people who use Rich Text by default for replies may never wish to see the Quick Reply message box. There is a trick you can use to hide Quick Reply and, instead, to view hotlinks at the bottom of the last message in a conversation for "Reply," "Reply to all" (when the incoming message has multiple recipients), "Reply to List (when the incoming message originated from a mailing list), and "Forward."  

Note: Around the week of the 16th Nov 2020, Conversations is expected to have a built-in option to hide quick reply. The changes below will no longer be necessary.

Create a file within your Thunderbird profile folder e.g. `$HOME/.thunderbird/<profile>/chrome/userChrome.css` containing the following:

```
.quickReply
  { display: none !important; }
```

You'll need to additionally go into the Config Editor (found under preferences), search for `toolkit.legacyUserProfileCustomizations.stylesheets` and toggle that to true.