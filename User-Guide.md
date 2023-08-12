# The Finder tool
Finder is a tool included with Clockwork that allows you to search for apps and functions. It's really simple to use:

1. Press Shift + / to open the Finder
2. Type something in the text box to search
3. Select an item in the list that shows up.

You can also use Enter to select the first item on the list.

# Use an Ultraviolet proxy with Clockwork apps
As of 2.0.0.0-beta9, Clockwork now supports sending apps through Ultraviolet-based web proxies!

1. Go to Settings > Proxy Settings
2. In the dropdown labeled "Proxy", select "Use an Ultraviolet proxy"
3. If desired, add the /uv/, /service/, or /ultraviolet/ URL for a custom web proxy server. ~~If you don't provide one, we'll use a default one.~~ We've shut down our public proxies, with no plans to return. We apologize for any inconvenience.

**TIP:** To get the URL for a custom server, go to the /uv/uv.config.js file on the website. If it doesn't have one, use /service/, otherwise use the one stated there (it's not /bare/)

If you start getting 404 errors, you need to go to the home page and visit a website first, then close and reopen the app.