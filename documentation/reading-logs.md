# How to read Aloha POS logs and logs of products closely tied to Aloha

...and logs of products closely tied to Aloha

What I teach agents who are in mentorship or who come to me for help is that it is important to learn how the product works when everything is perfect, what each log shows, and why a certain error may or may not be a false positive.

If you know how the system works flawlessly, it won't be hard for you to determine where the error is.

Another very important aspect of reading logs is the **timestamp**. If we don't know when the error happened, we can't precisely determine what the problem is.

Logs in the Aloha environment most often have **false positive** messages, for example during the **End of Day** process, which, if we don't filter them out, can lead us down the wrong path.

In this document I won't go into the details of any single log. I will only show which lines to look for in which log.

**Example:** Terminals bootloop when they try to load the POS, RAL goes through without problems.
**What to look for in the log:** the `[FATAL]` tag in `Debout.yyyymmdd.xy` (terminal number), which will tell us why the terminal crashed and give us a `.dmp` file from which we can extract important information about the crash.

**Example:** Terminal bootloops on RAL.
**What to look for in the log:** the `EXITING` line in `Debout.AlhAdmin.yyyymmdd.xy` (terminal number).

**Example:** The restaurant is not receiving online orders.
**What to look for in the log:** `"ATO cannot communicate with Aloha"` in `Debout.AlohaToGoServiceHost`.

The examples could go on endlessly, but the point is, if the situation allows it, to take the time and slowly read every line to gain an understanding of the situation.

Countless times, because I understand how and in what order the POS loads data, I have been able to determine exactly which part of the process fails and fix the error.

With this method I have saved hours of troubleshooting time and trained junior agents.
