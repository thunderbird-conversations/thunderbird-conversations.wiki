# Incompatible Addons

This page should document problems arising with the usage of Thunderbird Conversations and other Addons

***
## Virtual Identity
### Description of Virtual Identity
Virtual Identity allows users to use a catchall email address at his own domain, and assign a custom email address to each contact. Among the extension's features is that when replying to a message the From field of the reply will be set to the value of the To field of the original message.

### Description of incompatibility
Thunderbird Conversations does not support the use of Virtual Identity for replies, in either the quickreply interface or when opening the reply in a Compose window. In both cases, the To address of the original message is put in a CC field of the reply. Please integrate support for Virtual Identity in Conversation View.

### To reproduce
1) Install both Virtual Identity and Thunderbird Conversations.  
2) Receive and email addressed to an address for which you do not have an Identity configured.  
3) Click Reply

It can be seen that the original To address is now in the CC field, and the To field is set to a configured identity.

### Link to Virtual Identity bug
https://www.absorb.it/virtual-id/ticket/333

***
## Quicktext
### Description of Quicktext
The extension Quicktext has a feature that lets users enter "canned responses" on a keyboard shortcut. 

### Description of incompatibility
Currently, the Quicktext shortcuts do not work in the quickreply view. Please add support for this. Thank you!

### To reproduce
1) In Quicktext assign a canned response to a keyboard shortcut  
2) In quickreply view, press the keyboard shortcut
The canned response in not inserted into the reply.

### Link to Quicktext bug
http://extensions.hesslow.se/forum/thread/501/

***
## Muttator / Teledactyl
### Description of Muttator and Teledactyl
Muttator (and it's fork Teledactyl) is an addon for Thunderbird which adds keyboard control to most Thunderbird interface items in a manner similar to the VIM text editor. Especially useful is the ability to select messages and scroll from the home row of the keyboard.

### Description of incompatibility
In Muttator and Teledactyl with Conversations the "scroll message pane" and "open links" features do not work.

### To reproduce
1) Select a message.  
2) Press "i" or "m" to switch focus to the message pane.  
3) Press "j" to scroll down, and "f" to open a link.
Notice that neither "j" nor "f" work.

### Link to bug filed at the Muttator issue tracker.
http://code.google.com/p/vimperator-labs/issues/detail?id=617
### Link to bug filed at the Teledactyl issue tracker.
http://code.google.com/p/dactyl/issues/detail?id=608

***
## Change Quote
**Alternative**: [SmartTemplate4](https://addons.mozilla.org/en-US/thunderbird/addon/smarttemplate4/)
### Description of Change Quote
CHANGE QUOTE AND REPLY FORMAT (ex changequote): it's an extension that changes the format of reply mails.

### Description of incompatibility
Addon works inconsistent using conversation reply/reply all/forward options.

### To reproduce
1) Setup change quote add-on to use custom reply header to something like this:

	-------- Original Message --------
	From: %%1
	Sent: %%5
	To: %%2{{ Cc: %%3}}
	Subject: %%4

2) From conversation view select reply / reply all button at the bottom of message;  
3) Observe reply header displayed correctly;  
4) Try to reply to another message from another conversation;  

### Link to bug filed at the change quote issue tracker.
No issue tracker for the addon was found. Email with issue description was sent to kaosmos@nic-nac-project.org.

***
## Message Notes Plus
### Description of addon
Allows to add notes to messages.
### Description of incompatibility
Cannot be used because the Conversations add-on replaces standard Thunderbird's message reader area.
### To reproduce
1) Just doesn't work.
### Link to bug filed at the addon's issue tracker.
http://mnpforum.alehro00.com/Message-Notes-Plus-for-Thunderbird-1-2-2-9-td4337293.html

***
## Todoist
### Description of addon
Official Thunderbird add-on that integrates Todoist.com with your email.
### Description of incompatibility
With Conversations enabled, the "Add Email as Task" functionality doesn't work, and clicking existing email tasks does not open the email for reference
### To reproduce
First issue:  
1) Identify email you want to convert to a task  
2) Click the "Add Task" button (+) in the Todoist menubar  
3) Click "Add Email as Task"  
4) Observe lack of new task creation  

Second issue:  
1) Within Todoist side-panel, identify a previously-added email task and click it  
2) Observe that nothing happens - email is not opened for reference  
### Link to bug filed at the addon's issue tracker.
https://todoist.com/Support/showQuestion/3168/

***

## Smiley Fixer
### Description of addon
Fixes Wingding Smileys in Outlook-generated emails.
### Description of incompatibility
With conversations enabled the smileys aren't fixed.
### To reproduce
1)   Find an email generated by Outlook and containing smileys (or generate one if you never received one)
2)   Look at the text: smileys are not visible because they're represented by normal letters (i.e. they are not converted)
### Link to bug filed at the addon's issue tracker.
https://github.com/richq/smileyfixer/issues/8

***

## New addon template
### Description of addon
### Description of incompatibility
### To reproduce
1)   
2)   
3)
### Link to bug filed at the addon's issue tracker.
