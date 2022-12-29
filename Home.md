# Introduction to Nostr Console

The simplest way to start nostr console is

`./nostr_console_exe -k <private key in hex>`
or
`./nostr_console_exe --prikey=<private key in hex>`

Once it starts, the basic flow of the Nostr Console application is the following: Once you invoke the application with a --prikey option, it allows you to use this app as a Nostr client, where you can send events, message etc, as well as read them.

After you exit the app for the first time ( at end of its first invocation) the app will store all the events it has received in a file in pwd which by default is named "all_nostr_events.txt". The name does not imply that it has ALL nostr events, but only it has all the events that have been received by this client till now.

On next invocations, the app will read events from the file, and also fetch new events from the relays. And if it gets new events, it will show them as notifications.

The name of file is controlled by --file flag. Which will prove useful when you want to use the client with multiple accounts.

## Notifications and Updates

whenever the user moves from one menu to other, or even press enter when in a 'room', then a 300 mili-second delay is taken to process all the events received since last such refresh, and notifications are printed/updated.

So if you want to see updates, or new events, you should press some menu to give the control back to the app, when it will show/print any notifications if applicable. 

## Public channels

Right now, there are three types of public rooms found in the 'public channels' section: 

1. public channel of kind 4x, which is what the 'nostr' and 'nostr_console' rooms are
2. #t tags like #work etc, which are actually kind 1 messages with that particular tags, shown as 'rooms'
3. #location tags with values such as usa, india, which are also given their own rooms.

Any of these can be entered by writing their id or name, or portions/prefixes thereofs.
