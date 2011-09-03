# Incompatible Addons

This page should document problems arising with the usage of Thunderbird Conversations and other Addons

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

## Change Quote
### Description of Change Quote
CHANGE QUOTE AND REPLY FORMAT (ex changequote): it's an extension that changes the format of reply mails.

### Description of incompatibility
Addon works inconsistent using conversation reply/reply all/forward options.

### To reproduce
1) Setup change quote add-on to use custom reply header to smth like this:  

"  
Thanks in advance,  
Alexander  
  
-------- Original Message --------  
From: %%1  
Sent: %%5  
To: %%2{{ Cc: %%3}}
Subject: %%4  
"   
2) From conversation view select reply / reply all button at the bottom of message;  
3) Observe reply header displayed correctly;  
4) Try to reply to another message from another conversation;  

### Link to bug filed at the change quote issue tracker.
No issue tracker for the addon was found. Email with issue description was sent to kaosmos@nic-nac-project.org.

## Enigmail
### Description of addon
It is a addon to encrypt/decrypt emails with Thunderbird
### Description of incompatibility
If I recieve an encrypted message, it is neighter decrypted automatically and I have no other possibility to decrypt it, than switching to normal converstaion view.
### To reproduce
1) Install Enigmail, onfigure keys of other person
2) recieve email of this person
3) nothing happens (instead of enigmail poping up, asking for the key for your pgp-key)
### Link to bug filed at the addon's issue tracker.
couldn't find bugzilla-page for this project.... sorry


## New addon template
### Description of addon
### Description of incompatibility
### To reproduce
1)   
2)   
3)
### Link to bug filed at the addon's issue tracker.