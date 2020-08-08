Creating a performance profile can be useful to determine causes of high CPU or slowness in Thunderbird when using Conversations.

To do this:

* Go to the Three-bar Menu, select `Tools`, `Developer Tools`, then `Developer Toolbox`.
* As it opens, a prompt will be displayed warning about an incoming connection - accept the prompt.
* In the new `Developer Tools` window, select the three-dots at the top-right, followed by `Settings`.
* Under `Default Developer Tools`, ensure `Performance` is checked.
* Now click on the `Performance` tab that has appeared at the top of the toolbox.
* Back in the main Thunderbird window, set it up so that you are ready to record the performance of the part that is slow or causing high CPU.
* In the toolbox, click `Start Recording Performance`.
* Now in the main window trigger the process you want to record.
* Once finished, select `Stop Recording Performance`.
* On the left, there will be a `Recording #1` with a `Save` link. Click the `Save` link and save the file to somewhere on your disk.
* Go to `https://profiler.firefox.com/` (yes, on firefox.com).
* Select `Load a profile from file` and select the file you just saved.
* Near the top-right is a `Publish` button. Select that, then `Publish`.
* Copy the link and paste into the appropriate issue.
* Finally, back in the profiler, you can delete the profile using the trash-icon just above the profile list, and then close the browser toolbox.

