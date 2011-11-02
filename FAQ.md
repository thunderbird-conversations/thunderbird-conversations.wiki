+ **Font inconsistencies / small fonts / font issues**  
See [[Fonts]]
+ **Your addon is not compatible with Thunderbird [N-1]! How come?**  
I went great lengths to modify Thunderbird so that it offers better support for my extension. Most of the modifications I did were not enabled in Thunderbird [N-1] because it is the policy not to land new features on a stable branch, so the only Thunderbird versions that have the right features for my extension are Thunderbird [N] and up. You can download a compatible Thunderbird version from <a href="http://www.mozillamessaging.com/en-US/thunderbird/">the official Mozilla Messaging website</a>.
+ **Attachments are not displayed.**  
  * UUEncoded attachments are not supported, see [issue #362](https://github.com/protz/GMail-Conversation-View/issues/362)
  * Detached attachments are not handled, see [issue #134](https://github.com/protz/GMail-Conversation-View/issues/134).
  * Make sure you're running version 2.0.8 or later. There used to be two attachment-related bugs in the previous versions.
  * We currently have an issue with empty attachments [issue #375](https://github.com/protz/GMail-Conversation-View/issues/375)
  * If the problem still persists, close Thunderbird, delete the file `global-messages-db.sqlite` in your [Profile folder](http://kb.mozillazine.org/Profile_folder_-_Thunderbird), and restart Thunderbird.
Any case not covered by the points above should be reported as an issue.
+ **Quick reply**  
The quick reply feature only works for the latest message in the conversation. Also, it doesn't support HTML or adding attachments. This is planned, but it's a big piece of work.
+ **Enigmail, encoding**
  * Sometimes only the encrypted part in an email will be shown. We're investigating that ([issue 360](https://github.com/protz/GMail-Conversation-View/issues/360)).
  * PGP/MIME is barely supported: [issue 172](https://github.com/protz/GMail-Conversation-View/issues/172), [issue 337](https://github.com/protz/GMail-Conversation-View/issues/337) + you need Conversations 2.1 for Enigmail to be initialized properly in the presence of a PGP/MIME email,
  * Encoding issues have been fixed in 2.0.7 [issue 256](https://github.com/protz/GMail-Conversation-View/issues/256),
  * S/MIME is not supported [issue 176](https://github.com/protz/GMail-Conversation-View/issues/176), might be fixed when the core fix for issue #337 lands.
+ **Feature X from Thunderbird doesn't work in Thunderbird Conversations**  
Usually, if a feature doesn't work, it's just that Thunderbird has no provisions to interact with the Conversation view, which means I have to fix both Thunderbird and Thunderbird Conversations. Frequently mentioned features:
  * autoscroll doesn't work [issue 291](https://github.com/protz/GMail-Conversation-View/issues/291)
  * return receipts are not sent [issue 129](https://github.com/protz/GMail-Conversation-View/issues/129)
  * quoting only selected text doesn't work [issue 174](https://github.com/protz/GMail-Conversation-View/issues/174)
  * place replies in the folder of the message being replied to doesn't work [issue 301](https://github.com/protz/GMail-Conversation-View/issues/301)
  * open message in a new window doesn't work, and I don't plan on implementing it.
+ **Your add-on doesn't thread my messages correctly! / Unrelated messages in the same conversation**  
See [[What is threading]] + maybe [bug 646225](https://bugzilla.mozilla.org/show_bug.cgi?id=646225).
+ **I have a dark theme, the conversation view is horrible**  
[issue 189](https://github.com/protz/GMail-Conversation-View/issues/189) has all the details; if you want to help, please do. Otherwise, you can either change to a light-colored theme, or uninstall Conversations.
+ **Recipients all share the same name**  
Thunderbird Conversations considers that, in a given conversation, all contacts who use the same email address should share the same name. This is also the Gmail behavior. The automated system that's sending threaded emails using the same email address should use a unique hash in the email address to prevent this behavior. __Edit__ as of Conversations 2.2, this is only true for contacts that are in one of your address books.
+ **Some messages came back in my inbox / too many messages in my unified inbox / messages I archived are back in the unified inbox**  
Thunderbird Conversations changes the behavior of the Unified Inbox so that it also displays messages from all of your sent folders. This makes it more consistent with a conversation-oriented Thunderbird. This means if you archived threads, only the messages you received have been archived, and after the customization, those threads (i.e. the messages you sent) are back. The good news is it's easily customizable: right-click on the unified inbox, then Properties > Choose, and uncheck the sent folders.
+ **I don't like the unified inbox / the folder structure is different**  
In the menus, `View > Folders > All`. This entry also covers symptoms usually described as "do a backup before you try this piece of $*§$%#", or "Really sucks!!!!".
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