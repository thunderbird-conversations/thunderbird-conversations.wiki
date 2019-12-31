# Background

Thunderbird Conversations has been around since at least Thunderbird 3 times. It was originally a classic add-on and has been updated through a lot of the changes that Thunderbird has seen.

Slightly with Thunderbird 60, but especially with Thunderbird 68, WebExtensions have been introduced which have a smaller, well-defined API surface. At the same time, support for Legacy Extensions is being removed from Thunderbird 72 which will affect the next major version series of Thunderbird.

With all of this change, Thunderbird Conversations must be rewritten and updated to keep up and keep working with the latest versions of Thunderbird.

# The story so far...

Conversations has had a two changes done to it recently, to help support the 68 series and prepare for future work.

The first change was for it to be handled as "legacy" add-on within Thunderbird - a hybrid extension that is driven by WebExtension parts but also retained most of the code base in the style of the legacy add-on. The options UI was also rewritten with WebExtension APIs.

The second change was for the UI to be rewritten from a jQuery based UI, to one based on React. This was for a few reasons: jQuery was seen as insecure to be used in privileged code, React is a newer library that has better performance.

One of the intentional side effects of the rewrite was to start to provide a boundary layer between the back end (modules) and the UI. Previously, the back-end modules would alter the UI whenever they felt like it with no defined structure. Now the back-end modules pass actions to the UI containing the details of the messages to be displayed. Likewise, the UI now makes calls to the back-end only via actions and the reducer (this probably isn't quite true in a small number of cases, but is largely how it is meant to be).

# The future

Going forward we need to make it easier for Conversations to work with Thunderbird and to reduce the maintenance burden on Conversations itself. In the past, Conversations has had quite a few breakages as a result of changes in Thunderbird, and reducing the maintenance effort required would allow more time to develop and improve other aspects of Conversations.

As part of switching to be a complete WebExtension, we need to work out what APIs and facilities we need Thunderbird to supply, and what our WebExtension looks like as a result. Ideally, we need to move as much of the back-end into Thunderbird as we can, or at least change Thunderbird's architecture to better support our back-end.

For example, could the Thunderbird message display be simplified, and re-ordered similarly to Conversations? We could rearrange it so that there's a defined message passing system to a page that displays the messages, but the page could be replaced by a WebExtension, or have WebExtension hooks. This would likely eliminate a lot of the back-end needed for Conversations and just have a message display system.

# The short term

In the shorter term, to prepare for the next major version of Thunderbird, we need to complete switching to a WebExtension. The first version will likely be using a normal WebExtension to drive Conversations, with custom WebExtension API experiments to provide hybrid APIs to allow us to add the full functionality that Conversations need. We will then need to start to examine the Thunderbird WebExtension APIs, proposing new ones and switching where necessary.

Alongside this, we should try and improve the add-on structure by removing unnecessary code, functionality, simplifying the function calls, and improving the react code after the rewrite. This will help towards clarifying what architecture changes and API additions that need to happen in Thunderbird.

Starting to add tests would also be good and useful.

Here is more of a breakdown of what we need to in the shorter term. The order is by priority, but multiple stages could be implemented at the same time, if capacity allows.

1. Remove the legacy part of the WebExtension, to support the next version:
    * The code in `bootstrap.js` needs moving to behind WebExtension experiment APIs. It is likely that we will drive the new code from `background.js` and we can use some existing WebExtension API (e.g. for obtaining windows) combined with experiment APIs.
    * I think with this, `chrome.manifest` goes away, so we'll need to:
        * Find ways of loading locales into the UI
        * Find ways of loading the UI and css files into the UI.
    * This may be possible by moving to WebExtension pages, but we'll need to do some analysis to see if we can get Thunderbird to load them.
2. Simplify the "signal" handling in the backend.
    * Essentially these are handling asynchronous routines in the backend.
    * With the move to React, and the rendering at the front-end, do we still need all of these, can we move to async functions and promise handling?
3. Stop saving preferences directly in Thunderbird, move preference handling entirely to local storage.
    * We are already migrating preferences to local storage, and saving them there, so we should take the next step.
4. Fix quick reply
    * This was dropped in Thunderbird 68 due to having issues and being too complex to initially include in the rewrite. We should try and re-implement this in the new React UI.
    * This could be complex, and we should also try to work with the newer extension APIs from the beginning.
5. Improve the React code
    * Some of the action handling is botched, especially handling async messages (see various `Services.tm.dispatchToMainThread` in the module code and other places).
    * Add tests, make the UI easier to develop.
6. Rewrite back-end code into WebExtension APIs
    * We need to see if we can simplify the back-end code.
    * We need to analyse what's missing from the WebExtension APIs, what we need to replace the code in the backend.