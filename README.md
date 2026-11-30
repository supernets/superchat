<div align="center">

<a href="https://webchat.supernets.org"><img src="superchat/include/logo.png" alt="SuperCHAT" width="220"></a>

# SuperCHAT

**A bare minimal WebSocket IRC client that runs entirely in your browser.**

[![Release](https://img.shields.io/github/v/release/supernets/superchat?style=flat-square&color=00ffff&labelColor=111111)](https://github.com/supernets/superchat/releases)
[![Live demo](https://img.shields.io/badge/live_demo-webchat.supernets.org-00ffff?style=flat-square&labelColor=111111)](https://webchat.supernets.org)
[![Dependencies](https://img.shields.io/badge/dependencies-none-00ff00?style=flat-square&labelColor=111111)](#self-hosting)
[![Build step](https://img.shields.io/badge/build_step-none-00ff00?style=flat-square&labelColor=111111)](#self-hosting)
[![IRCv3](https://img.shields.io/badge/IRCv3-server--time%20%7C%20batch%20%7C%20chathistory-ff00ff?style=flat-square&labelColor=111111)](https://ircv3.net)
[![PWA](https://img.shields.io/badge/PWA-installable-ffff00?style=flat-square&labelColor=111111)](#features)

<img src=".screens/preview.png" alt="SuperCHAT preview">

</div>

SuperCHAT is a pure client-side IRC client. There is no backend, no build process and nothing to install. Drop the files on any web server, open the page, and connect to any IRC network with a WebSocket port. It can also act as a front end for your own WeeChat through its relay.

The interface is built around a character-cell font *([Fairfax HD](https://www.kreativekorp.com/software/fonts/fairfaxhd/))*, so mIRC colors, ASCII art and box drawing line up the way they do in a terminal client.

## Features

#### Chat
- Multiple channels and private messages, with unread counts on every buffer
- IRCv3 support *(server-time, batch, message-tags, chathistory)* so you see recent history when you join
- Highlights on your nick as a whole word, with a sound, desktop notifications and a Hilights buffer
- Full mIRC color and formatting support, plus a picker for writing it yourself
- Searchable, sortable channel list *(click a channel to join)*
- A marker where you left off in each buffer, and a jump-to-bottom button when new lines arrive while you are scrolled up
- Tab completion that cycles through matching nicks, most recent speakers first
- Nick menu with Query, Mention and Whois
- Confirmation before a multi-line paste is sent
- Auto-reconnect that rejoins every open channel

#### Layout
- Show or hide timestamps *(12-hour)* and join/part/quit lines from the status bar
- Font size control that scales the whole interface, with a larger default on big screens
- Resizable buffer list, nick list and nick column, all remembered between visits
- Click the topic bar to read the full topic

#### Mobile
- Buffer list and nick list slide over the chat as drawers
- Touch-friendly buffer and nick rows, and a narrower nick column on phones
- Installable as an app on desktop and mobile *(PWA)*

#### WeeChat relay
- Use your own WeeChat as the backend: buffers, history and nick lists all show up in the browser
- WeeChat stays connected when you close the tab
- TOTP support

## Keyboard shortcuts

| Keys                  | Action                                                     |
|-----------------------|------------------------------------------------------------|
| `Tab`                 | Complete a nick *(press again to cycle)* or a `#channel`   |
| `Up` / `Down`         | Input history                                              |
| `Alt+Up` / `Alt+Down` | Previous / next buffer                                     |
| `Alt+A`               | Jump to the next buffer with activity *(highlights first)* |
| `PageUp` / `PageDown` | Scroll the chat without leaving the input                  |
| `Esc`                 | Close an open menu                                         |

## Commands

| Command                      | Description                           |
|------------------------------|---------------------------------------|
| `/join #channel [key]`       | Join a channel                        |
| `/part [#channel] [reason]`  | Leave the current or given channel    |
| `/msg nick text`             | Send a private message                |
| `/query nick`                | Open a private message buffer         |
| `/notice target text`        | Send a notice                         |
| `/me action`                 | Send an action                        |
| `/nick newnick`              | Change your nick                      |
| `/topic [text]`              | Show or set the channel topic         |
| `/list [filter]`             | Open the channel list                 |
| `/close`                     | Leave the channel or close the buffer |
| `/clear`                     | Clear the current buffer              |
| `/raw text` or `/quote text` | Send a raw IRC line                   |
| `/quit [reason]`             | Disconnect                            |

Any other `/command` is sent to the server as is, so `/whois`, `/mode`, `/invite` and friends all work.

## Self-hosting

Copy the `superchat/` folder to any static web server and open `index.html`. That is the whole install.

Browsers only allow secure WebSocket *(wss://)* connections from pages served over HTTPS, so host the client on HTTPS if you want to connect to TLS ports. If you put it behind a reverse proxy *(nginx, caddy, etc.)* that also proxies the WebSocket connection, forward the client's real IP *(`X-Forwarded-For` or `X-Real-IP`)* so the IRC server does not see every user coming from your proxy.

## WebSocket requirement

SuperCHAT needs an IRC network with a WebSocket port. Standard IRC ports *(6667/6697)* will not work. WebSocket ports are usually something like 7000 or 8080.

### UnrealIRCd setup

Create a listen block for WebSocket connections over TLS:

```
listen {
    ip *;
    port 7000;
    options {
        tls;
        websocket { type text; }
    };
    tls-options {
        certificate "tls/irc.crt";
        key "tls/irc.key";
        options { no-client-certificate; }
    };
};
```

The `no-client-certificate` option is required for Chrome based browsers to connect. Firefox does not need it.

Load the required modules:

```
loadmodule "webserver";
loadmodule "websocket";
loadmodule "websocket_common";
```

## WeeChat relay mode

Pick **WeeChat relay** on the login screen to connect to your own WeeChat instead of an IRC server.

Requires WeeChat 4.0+ *(4.1+ for the channel list)* with a `weechat` protocol relay over TLS:

```
/secure set relay YOUR_PASSWORD
/set relay.network.password "${sec.data.relay}"
/relay add tls.weechat 9001
/save
```

The relay needs a valid TLS certificate. Click the **?** button next to the port field on the login screen for a full setup guide, including automatic Let's Encrypt renewal.

## Help build the network list

We are putting together a dropdown of WebSocket-enabled IRC networks for one-click connecting. If your network supports WebSockets, [open an issue](https://github.com/supernets/superchat/issues) with:
- Network name
- WebSocket server address and port
- Whether it uses TLS
- Suggested default channels *(optional)*

## GrapheneOS note

On GrapheneOS with the Vanadium browser, enable JIT for the site or WebSocket connections will not work.

---

###### Mirrors: [SuperNETs](https://git.supernets.org/acidvegas/) • [GitHub](https://github.com/acidvegas/) • [GitLab](https://gitlab.com/acidvegas/) • [Codeberg](https://codeberg.org/acidvegas/)
