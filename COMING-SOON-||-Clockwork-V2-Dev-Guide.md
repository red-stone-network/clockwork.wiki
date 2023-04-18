> ---
> # Warning: Work in Progress
> This page is a work in progress! Info may change or be inaccurate, so be ready.
> ________

## Creating an App
Apps work by simply embedding a webpage inside Clockwork. Apps are written in JSON and are really easy to make:
```json
{
  "name": "Example",
  "desc": "An example app",
  "url": "urlhere.com",
  "encodedUrl": "yes",
  "icon": "https://redstone-nw.netlify.app/assets/icon.png",
  "author": "TestAcc",
  "version": "v1.0.0",
  "permissions": []
}
```

### ``name`` (required)
The name of your app.
### ``desc``
A short description. Required for apps on the Clockwork app store.
### ``url`` (required)
The url to the app.
### ``encodedUrl`` (required)
If encoded with ClockworkEncode (found in Settings > Developer Tools) set to true/yes, otherwise set to false/no
### ``icon`` (required)
The url to the icon image. Images should be square.
### ``author``
The creator of the app. This is required to be your username if uploading to the Clockwork app store.
### ``version`` 
The version of your app.
### ``permissions`` 
Add permissions here. If not given, it will give no permissions. Valid permissions are:

**notifications** - allow sendNotification(), addPanel(), editPanel(), deletePanel(), getPanels()

**installApps** - allow installApp(), uninstallApp()

**install-themes** - allow installTheme(), uninstallTheme()

**change-settings** - allow changeSetting()

**unsafe-permissions** - allow unsafeEval(), factoryReset(), installPlugin()

## Communicating with Clockwork
Clockwork has lots of cool functions for apps to use, but you might be wondering how you're supposed to be able to use them. Well, we've made a JS library which will hopefully make your life way easier. To add it to your app, put this in the `<head>` element.:

```html
<script src="https://cdn.jsdelivr.net/gh/red-stone-network/clockwork@main/clockwork.js"></script>
```

To start, you'll need to create a new Clockwork communicator:
```js
const cw = new Clockwork()
```
Then, you can use all the functions of Clockwork from there (if your app has the permissions for it).

### Example: Install an app if able, otherwise notify user
```js
const cw = new Clockwork();

if (cw.isEmbedded) {
  cw.installApp("https://example.com/app.json");
} else {
  alert("You aren't using Clockwork!");
};
```
**NOTE:** cw.isEmbedded cannot tell if it is embedded in Clockwork or another website.

### Preview example [not functional as of right now]: Send a notification with the contents of a prompt
```js
const cw = new Clockwork();

if (cw.isEmbedded) {
  cw.sendNotification("Hello world!", prompt("Type a message."));
}
```