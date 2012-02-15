# Summary on Thunderbird Conversations & fonts

This page details the situation with Thunderbird Conversations and how it interacts with the Thunderbird fonts. There is no one-size-fits-all solution, so because of angry users^W^W^W^W due to popular demand, I created two different preferences to accommodate all situations. These prefs are hidden on the 2.0.x series because I don't want to bother the translators. There will be UI for these prefs in Conversations 2.1.

1. `conversations.tweak_bodies` disables all font customizations on message bodies when set to `false`.
2. `conversations.tweak_chrome` disables the scaling down of the conversation chrome.

**These prefs require a restart of Thunderbird, and Conversations 2.0.4.**

Read on for the full explanation.

## Initial hypotheses

Please remember that:

+ the design that I'm working with was made for 12px fonts, and I'm no designer, so I have to live with it: our target size will be 12px (complaining? read [my blog](http://blog.xulforum.org/index.php?post/2011/05/19/Wanna-work-on-Thunderbird-Conversations-We-need-help!))
+ only advanced users customize their fonts, regular users have 16px as a default for variable width, and 12px as a default for fixed width
+ the default solution works *great* for users who haven't customized their fonts.

## What happens when your change your default font in Thunderbird

If you change your default font in Thunderbird, this impacts a lot of areas. All webpages displayed inside Thunderbird are affected: here's what happens when you change the default font size to 12px.

![Google, with 12px](http://jonathan.xulforum.org/files/fonts/1.png)

Here's what it looks like with the default settings:

![Google, with defaults](http://jonathan.xulforum.org/files/fonts/2.png)

The Conversation view is a webpage: *hence, if you scale down your default font, it's not surprise that the conversation view should have smaller fonts*.

## How does the font scaling work in Thunderbird conversations?

Let's assume the user didn't change the default font size.

+ We scale the message bodies at 75%: this makes the message bodies have a 12px font size, and we make sure they have a variable width font.
+ We use a relative font size for the conversation chrome (everything around the message bodies): this makes the conversation chrome have a 12 font size.

Here's the result:

![The result](http://jonathan.xulforum.org/files/fonts/3.png)

Here's what it would look like if we didn't apply any customization:

![Ugly](http://jonathan.xulforum.org/files/fonts/4.png)

I call that pretty ugly.

## I like changing my fonts, and I also want Conversations to work

Users who tweak their fonts will have trouble enjoying the conversation view. If you're running Conversations 2.0.x, open Preferences > Advanced > General > Config Editor (see [MozillaZine KB](http://kb.mozillazine.org/Menu_differences_in_Windows,_Linux,_and_Mac) if you don't know how to access your preferences). If you're running Conversations 2.1.x, open the addon's preferences. Here's what you can do:

+ disable scaling down of message bodies (pref name: `conversations.tweak_bodies`)
+ disable scaling down of conversation chrome (pref name: `conversations.tweak_chrome`).

With these two options most users should be happy. Unhappy users are encouraged to submit a patch and offer constructive solutions.

## Any other questions?

+ **Why don't you change the default font to 12px with the setup assistant?**  
Because users would be even angrier if I tweaked their favourite pref.
+ **Why don't you change the design so that it uses 16px fonts?**  
Be my guest, I'd be more than happy to have someone refresh the design. I'm no designer, so I can't do it. As I said, the design looks ugly with 16px fonts.
+ **Why doesn't it use fixed-width (monospace) fonts like Thunderbird used to?**
Disable all body font tweaks. See [#528](https://github.com/protz/GMail-Conversation-View/issues/528#issuecomment-3280099).

## Font in the quick reply

The quick reply feature does not do HTML composition: this means you cannot control the font your message will appear in. HTML is planned, but it's a huge piece of work. Right now, it will send emails as plain text; this means they will display on the other end using whatever font the recipient has chosen. If you find that the font in the quick reply is too small for your taste because you find it hard to read when composing a message, [#553](https://github.com/protz/GMail-Conversation-View/issues/553) has a trick to make it better suit your tastes.