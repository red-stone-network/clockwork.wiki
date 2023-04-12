## Creating an App
Apps work by simply embedding a webpage inside Clockwork. Apps are written in JSON and are really easy to make:
```
{
  "name": "Example",
  "desc": "An example app",
  "url": "urlhere.com",
  "encodedUrl": "yes",
  "icon": "https://redstone-nw.netlify.app/assets/icon.png",
  "version": "v1.0.0",
  "permissions": []
}
```

### ``name`` (required)
The name of your app.
### ``desc``
A short description. Will get cut off after 128 characters.
### ``url`` (required)
The url to the app.
### ``encodedUrl`` (required)
If encoded with ClockworkEncode (found in Settings > Developer Tools) set to true/yes, otherwise set to false/no
### ``icon`` (required)
The url to the icon image. Images should be square.
### ``version`` 
The version of your app.
### ``permissions`` 
Add permissions here. If not given, it will give no permissions. Valid permissions are:

**notifications** - allow sendClockworkNotification(), addClockworkPanel(), editClockworkPanel(), deleteClockworkPanel(), getClockworkPanels()

**install-apps** - allow installClockworkApp(), uninstallClockworkApp()

**install-themes** - allow installClockworkTheme(), uninstallClockworkTheme()

**change-settings** - allow changeClockworkSetting()

**unsafe-permissions** - allow clockworkEval(), clockworkFactoryReset(), clockworkInstallPlugin()