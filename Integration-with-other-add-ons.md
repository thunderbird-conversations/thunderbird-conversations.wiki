Conversations attempts to integrate with other add-ons where possible, however due to the significant change of layout of the message pane, that is not always possible.

We will work with add-on authors where significant changes are not required. Unfortunately we do not have enough time to work on everything and so sometimes we may not be able to support some add-ons.

## For authors of other add-ons

Conversations aims to support all the Thunderbird WebExtension APIs where possible. Conversations has been slowly migrating to use the WebExtension APIs, and so if your add-on provides something that is provided by those APIs, then there should be no work needed.

There are some known issues where we currently have limited support:

* `browser.messageDisplay.onMessagesDisplayed` only notifies the messages selected in the message list, not all the messages in the conversation.
* `browser.messageDisplay.onMessageDisplayed` and `onMessagesDisplayed` are not notified for display of the conversation in a separate tab/standalone window.
* Conversations does not support adding buttons to the message header (#1665) (see also below).
* Content scripts are not loaded for messages (#1609).

For the full up-to-date list, see the [add-on compat label](https://github.com/thunderbird-conversations/thunderbird-conversations/labels/add-on%20compat).

### Determining if the Conversation view is displayed.

If you need to, you can currenty determine if the Conversation view is displayed in `onMessagesDisplayed` using something like this:

```
browser.messageDisplay.onMessagesDisplayed.addListener(async (tab, messages) => {
   if (tab.url?.startsWith("chrome://conversations/")) {
     // Conversation View is displayed.
   }
});
```

Note the URL and/or method of detection is likely to change in future.

### Message Pills

From the yet-to-be-released Conversations 4.0, there is support for displaying 'pills' in messages. An example here is the pill that you see on signed messages or when you add a message tag.

To monitor which messages are being displayed, use `browser.messageDisplay.onMessagesDisplayed`. To send a message to display a pill:

```
port = browser.runtime.connect("gconversation@xulforum.org");
port.postMessage({
  type: "addPill",
  msgId,
  severity,
  icon,
  message,
  tooltip,
});
```

The full pill message is [defined here](https://github.com/thunderbird-conversations/thunderbird-conversations/blob/1feb020ce58bafa301e720eab903e77bb26a78b2/addon/background/window.js#L62-L76).
