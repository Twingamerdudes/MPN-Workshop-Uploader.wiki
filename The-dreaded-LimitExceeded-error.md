# The dreaded LimitExceeded error
## What causes it
The LimitExceeded error is an error message that happens because of 2 reasons.
1. Your preview image is above 1 MB.
2. Your saves are above 1 MB.

1. is a really obvious reason, but 2. is actually a bug within Steam itself. For some ungodly reason, Steam accounts for your save's size when uploading a preview image. Swain (Lead developer of M:PN) also made a bug that created saves for the playground game mode every launch (playground doesn't even use saves). This cluttered everyone's cloud saves, which caused this error.
## How to fix
1. Make sure your preview image is less than 1 MB.
2. Delete all of your playground saves located in AppData/LocalLow/Gibbing Tree/Madness Project Nexus/(your steam ID)/Careers/Playground. Then go into (Steam directory)/userdata/(steam id, or smth similar)/488860/Remote/Careers/Playground and delete those saves too. Make sure you do this while M:PN is open so that your cloud saves don't resync, or else you'll have to display cloud saves in M:PN's properties for this to work.