+ **Font inconsistencies / small fonts / font issues**  
See [[Fonts]]
+ **Your addon is not compatible with Thunderbird 3.1! How come?**  
I went great lengths to modify Thunderbird so that it offers better support for my extension. Most of the modifications I did were not enabled in Thunderbird 3.1 because it was too risky, so the only Thunderbird versions that have the right features for my extension are Thunderbird 5.0 and up. You can download a compatible Thunderbird version from <a href="http://www.mozillamessaging.com/en-US/thunderbird/">the official Mozilla Messaging website</a>.
+ **Attachments are not displayed.**  
  * UUEncoded attachments are not supported, see [issue #362](https://github.com/protz/GMail-Conversation-View/issues/362)
  * Detached attachments are not handled, see [issue #134](https://github.com/protz/GMail-Conversation-View/issues/134).
  * Make sure you're running version 2.0.8 or later. There used to be two attachment-related bugs in the previous versions.
  * If the problem still persists, close Thunderbird, delete the file `global-messages-db.sqlite` in your [Profile folder](http://kb.mozillazine.org/Profile_folder_-_Thunderbird), and restart Thunderbird.
Any case not covered by the points above should be reported as an issue.
+ **Your add-on doesn't thread my messages correctly! / Unrelated messages in the same conversation**  
See [[What is threading]] + maybe [bug 646225](https://bugzilla.mozilla.org/show_bug.cgi?id=646225).
+ **Some messages came back in my inbox / too many messages in my unified inbox / messages I archived are back in the unified inbox**  
Thunderbird Conversations changes the behavior of the Unified Inbox so that it also displays messages from all of your sent folders. This makes it more consistent with a conversation-oriented Thunderbird. This means if you archived threads, only the messages you received have been archived, and after the customization, those threads (i.e. the messages you sent) are back. The good news is it's easily customizable: right-click on the unified inbox, then Properties > Choose, and uncheck the sent folders.
+ **I don't like the unified inbox**  
In the menus, `View > Folders > All`
+ **I want the reply to be above/below quoted text**  
See [the SuMo page on account preferences](https://support.mozillamessaging.com/en-US/kb/reply-above-or-below-quoted-text)
+ **Your add-on doesn't work with newsgroups. Why?**  
That's [bug 478167](https://bugzilla.mozilla.org/show_bug.cgi?id=478167). Basically, Thunderbird doesn't have a suitable representation of newsgroups messages. So until the bug is fixed, there's really nothing I can do.
+ **Your add-on doesn't work with RSS feed items. Why?**  
Same answer.
+ **There is some delay when unfolding a message / the message takes forever to display / the message seems to resize very fast when I first open it.**  
If [bug 80713](https://bugzilla.mozilla.org/show_bug.cgi?id=80713) was fixed, this would probably be handled much better, but as for now, I have to resort to ugly workarounds. Not much I can do here either.
+ **Extension XXX does not work with Thunderbird Conversations.**  
As conversations is replacing the message reader, extensions that interact with the message reader won't work with Conversations. The good news is, I've taken this case into account and other addons can write "plugins" to interact with conversations if it's installed. <a href="http://blog.xulforum.org/index.php?post/2010/11/27/Thunderbird-Conversations-plugins">I blogged about it</a>. Please send an email to your favorite addon author, and point them to this blog post. Some cool addon authors have written plugins for Conversations: Lightning and Enigmail are compatible with Conversations!
+ **I uninstalled the addon but it keeps working.**  
If you're seeing something that looks like below:  
![Thread summary](http://jonathan.xulforum.org/files/tour11.png)  
Then *this is normal*, this is *standard Thunderbird code*, not my extension. This feature was introduced in Thunderbird 3.x, my extension works on top of it and enhances this thread summary by allowing you to do much more. You might want to hit View > Sort By > Unthreaded to get rid of this.