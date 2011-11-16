The "Quick Reply" feature of Thunderbird Conversations is useful but has its limitations. In particular, it doesn't accommodate the use of Rich Text (HTML) coding. Therefore, if you want to reply to a message using Rich Text (HTML), you need to open your reply in a new message window.

Some people who use Rich Text by default for replies may never wish to see the Quick Reply message box. There is a trick you can use to hide Quick Reply and, instead, to view hotlinks at the bottom of the last message in a conversation for "Reply," "Reply to all" (when the incoming message has multiple recipients), "Reply to List (when the incoming message originated from a mailing list), and "Forward."  The trick makes use of the [Stylish extension for Thunderbird](https://addons.mozilla.org/en-us/thunderbird/addon/stylish/).

With Thunderbird Conversations and Stylish installed, you can create the following Stylish script:

    .message:last-child .messageFooter 
      {display: inline !important;}
    
    .quickReply 
      {display: none !important;}
    

Below are "before" and "after" screenshots to demonstrate what happens when you enable this script:

Before (default behavior of Thunderbird Conversations, showing Quick Reply textarea):

![Quick Reply enabled (default)](http://dl.dropbox.com/u/1433353/QuickReplyEnabled.png)

After (Quick Reply disabled via the Stylish script):

![Quick Reply disabled via the Stylish script](http://dl.dropbox.com/u/1433353/QuickReplyDisabled.png)

(Note: software versions for the screens shown above are Thunderbird 8.0 for OS X and Thunderbird Conversations 2.2.)
 

