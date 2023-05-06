> ---
> # Warning: Work in Progress
> This page is a work in progress! Info may change or be inaccurate, so be ready.
>
> You can easily find important update notes for Clockwork in the #beta-announcements channel of the Redstone Network Discord server.
> ________

# ``class Clockwork``
The class that contains all the functions of Clockwork.

# ``Clockwork.isEmbedded``
Returns true if embedded, and false if not. Currently cannot check if it is embedded in Clockwork.

# ``Clockwork.installApp(string: url)``
`permission: installApp`

Sends a prompt to Clockwork, asking if the user wants to install an app. Similar to installTheme.

# ``Clockwork.installTheme(string: url)``
`permission: installTheme`

Sends a prompt to Clockwork, asking if the user wants to install an theme. Similar to installApp.

# ``Clockwork.sendNotification(string: content)``
`permission: notifications`

Sends a notification to Clockwork, with the title being the title of your app.