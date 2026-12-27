# Changelog

## 0.3.2

- The mod has no server's address in it any more: which server is the official one, and where it is, comes from Infinity's
  server list. So the official server can move without a new version of the mod.
- A new player gets the nearest official server that answers. (It was any server, when no official one did.) The mod
  remembers it for a start without the list. When there is no list and nothing to remember, the Account page says so, and
  the mod tries again by itself.
- The server you have stays yours. When it doesn't answer as you start the game, and isn't in the list any more, you play on
  the official one for that time, the mod says so, and the next start asks your server first again. Only you change it, on
  the page or by joining a friend. When the official server itself has a new address, the mod saves that.
- A server that you typed yourself, that a launcher set, or that is on your own network is waited for instead: no other one
  stands in for it. (Earlier versions didn't note who chose a server. One that you typed, or a launcher set, before this
  version counts as one from the list until it is typed or set again.)
- When a launcher chooses another server for you, the PIN that you signed in with on the server before is not sent to it. (A
  name and PIN that you wrote into the settings by hand, and never signed in with, count for the server written there.)
- While servers are down, the mod asks for them less and less often, and asks community servers only when you look at the list.
- Joining a friend works also right after the start, while the server list is still on its way. A friend with an
  earlier version, for whom the official server still has its old address, is joined on the official server.
- A gamertag and PIN that you have on the official server are found again when the server moves, and also when you go back
  to an earlier version. When you sign out, they are forgotten under every address the server had. (Not
  while the list has the old address too, as a server of its own. But nobody is signed in with them by the mod itself.)
- When you change your account or server just as the game goes online, the game waits for the new one, instead of an attempt
  that the server turns down.
- Server: unchanged but for its version.

## 0.3.1

- Joining a friend, or taking an invitation, changes your server only to the official one or one that is in Infinity's
  server list, and the game then names it. When the friend plays on another one, nothing changes and the game shows its
  address: if you trust that server, type it on the Account page yourself. The same goes for a server that the game is
  started with.
- The Account page says that signing out and in again may help when Infinity doesn't let an account play.
- The bug report has no IP addresses and no community server's address in it, and only the logs of the version you play.
  It has no separate crash and profile files any more: a crash is in the game's log. The log files themselves do have
  addresses, and so have the reports of 0.3.0 and older: don't post those.
- Server: unchanged but for its version.

## 0.3.0

- Sign in with your Infinity account: through the Infinity Launcher you are signed in already, and without it once with
  Discord on the Account page. It is the same gamertag as before, with its friends, ratings and rankings.
- Invite friends to the server you play on, and join them on theirs, from the Friends page.
- A new player gets the nearest server that answers, and can choose another one at any time.
- Servers that keep gamertags and PINs of their own work as before. A PIN is only ever sent to the server it is for.
- Needs nothing new from a server, and 0.2.2 can still be used: both play together. After going back to 0.2.2, its
  account is where it was.
- The mod's folder has a new file, infinity.dll (Linux: libinfinity.so): Infinity's library.
- If the game doesn't come back by itself after this update from 0.2.2, start it again yourself, this once.
- Server: built on npln-protocol, and it takes an Infinity sign-in only when it was made for this game.

## 0.2.2

- Server: accepts sign-ins from Infinity's identity service under its new address, https://id.infinitymp.dev, as well
  as the old one (`[identity] also_issuer`).
- The mod is the same as 0.2.1's.

## 0.2.1

- Infinity moves to infinitymp.dev: the server list comes from https://beholder.infinitymp.dev by default. A directory
  set by hand, beholder.anarqz.dev too, is kept, and the anarqz.dev names keep working.
- An Infinity account saved under https://id.anarqz.dev is the same account under https://id.infinitymp.dev, so a
  server that names the new address keeps you signed in.
- Server (Docker): an announced server lists itself on https://beholder.infinitymp.dev unless `MTFMP_BEHOLDER` says
  otherwise.
- The license changed to AGPL-3.0-or-later.
- A new About page in the mod's menu: the version, credits and links to the source.
- Server: `--version` names the release first ("MTFRecompMP server 0.2.1").

## 0.2.0

- Ranked Match works: searches in the four modes and with Search All Modes, the rating after a match, Repeat Search,
  Rankings and Past Rankings. The server keeps the ratings and decides every result: who leaves a match loses it.
- Server: ratings and rankings are kept in `ranked.db` in the data directory. Back it up with the rest.
- Server: a ranked search that finds nobody ends, usually within 90 seconds, so that the game can try another mode or ask.
- Tested with singles on Windows. Doubles in Ranked Match is untested.
- The mod itself is the same as 0.1.0's, which also works with a 0.2.0 server.

## 0.1.0

- First release: online play for mtf-recompiled through the game's own menus, with Infinity accounts, friends and the
  server list.
- Online Room works: a room can be created, found in the list and joined, and a match played in it. Rooms hold the
  players of their match type, and private rooms and rooms in a match stay out of the list.
- Needs InfinityMP's mtf-recompiled 1.1.0 or newer, which loads mods.
- Tested with singles on Windows. Doubles, Special Match, Hosted Match, Room ID, invites, Ranked Match and Linux are
  untested.
- Server: the list of live lobbies shows public, friends and private rooms, and which are in a match.
