# pyroscope

Project lead of PyroScope, and admin of this wiki.


## Places

 * [ohloh](https://www.ohloh.net/accounts/pyroscope)
 * [github](https://github.com/pyroscope)
 * [freshmeat](http://freshmeat.net/users/pyroscope)
 * [GitHub](https://github.com/pyroscope/)


## Contact Information

 * pyroscope @ irc://irc.freenode.net/rtorrent


## Focus

 1. RtorrentMigration
 1. RtorrentScripting
 1. XmlRpcReference
 1. ConfigurationCookbook
 1. RtorrentSetup

[[Recipes|ConfigurationCookbook]]:

 * [[Recipe/Show active and incomplete torrents sorted by upload rate]]
 * [[Recipe/Using FlexGet to download .torrent files from RSS feeds]]
 * [[Recipe/Stop torrents with a message indicating permanent problems]]
 * [[Recipe/Mass-changing the announce URL of active download items]]
 * [[Recipe/Interactive searching by keyword or tracker]]
 * [[Recipe/Showing rTorrent's status on a web page]]
 * [[Recipe/Showing rTorrent's status on your desktop using "conky"]]
 * [[Recipe/Changing the built-in views by altering key bindings]]
 * [[Recipe/Sorting views by several fields in a chosen order]]
 * [[Recipe/Sorting views by several fields in a chosen order]]
 * [[Recipe/List files contained in download items]]
 * [[Recipe/Show statistics about data, upload and download sizes]]


## TODO / Ideas

Patches:

 * A way to query for confirmation, which would make it reasonable to bind `cull=` to a key

   * `ui.query=message,keys,key1cmd,key2cmd,...`
   * or `ui.bind_key.confirmed=display,key,message,commands...`: require "double-pressing" keys (like double-clicking, within a given time-frame; emit a log msg the first time); make delay configurable.

----
CategoryHomepage
