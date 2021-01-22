# Electron Security Checklist

The following document is a item by item analysis of how FleXRP address the [Electron Security Checklist](https://www.electronjs.org/docs/tutorial/security#checklist-security-recommendations)

This is a **comprehensive analysis**, the entire application has been written to fully comply with the security recommendations.


## Only load secure content
- The only external resources connected to is the XRPL
- If in offline mode, no external resources are connected to
- If using the mainnet 'wss://s1.ripple.com' is connected to (main.js line #21)
- If using the testnet 'wss://s.altnet.rippletest.net:51233' is connected to (main.js line #20)

## Disable the Node.js integration in all renderers that display remote content
- No renderer in FleXRP displays remote content

## Enable context isolation in all renderers that display remote content
- No renderer in FleXRP displays remote content

## Use ses.setPermissionRequestHandler() in all sessions that load remote content
- No sessions in FleXRP displays remote content
- No additional permissions are needed

## Do not disable webSecurity
- WebSecurity is *not* disabled

## Define a Content-Security-Policy and use restrictive rules (i.e. script-src 'self')
- Each window defines restrictive Content-Security-Policy
- default-src 'self'

## Do not set allowRunningInsecureContent to true
- allowRunningInsecureContent is *not* enabled

## Do not enable experimental features
- Experimental features are *not* enabled

## Do not use enableBlinkFeatures
- Blink features are *not* enabled

## webview: Do not use allowpopups
- webviews are *not* used
- allowpopups are *not* enabled/used

## webview: Verify options and params
- webviews are *not* used

## Disable or limit navigation
- As per the guidelines navigation is disabled at the application level in a 'will-navigate' handler in index.js

## Disable or limit creation of new windows
- Window creation is limited to internal/built-in windows

## Do not use openExternal with untrusted content
- openExternal is *not* called

## Disable the remote module
- Remote module is disabled for all windows

## Filter the remote module
- Remote module is disabled for all windows

## Use a current version of Electron
- The latest stable version of electron as of writing this is used
