### Documentation

[Like us on Facebook](https://www.facebook.com/UberSnipDev)

[Follow us on Twitter](https://twitter.com/UberSnipDev)

![ss_main](https://raw.githubusercontent.com/UberSnip/SocialMusicApp/UXBlumIO/UXBlumIO/screen_shots/ss-01.gif)

#### What's available now?

	• Accounts 
	• Multi-Account handling
	• PHP API
	• API Integration
	• Token based authentication
	• Track-lists (Load public of likes stream)
	• Track display page
	• Likes
	• Comments
	• Categories (Filter by genre)
	• Media Player (Audio)
	• KeenIO Analytics
	• UI/UX Design

### Classes

**[UBERSNIP_TRACK](https://github.com/UberSnip/SocialMusicApp/wiki/class::UBERSNIP_TRACK)**

Track API - Storing track information.

**[UBERSNIP_TRACKLIST](https://github.com/UberSnip/SocialMusicApp/wiki/class::UBERSNIP_TRACKLIST)**

TrackList's - Creating a `user-stream` or track-list.

**[UBERSNIP_COMMENT](https://github.com/UberSnip/SocialMusicApp/wiki/class::UBERSNIP_COMMENT)**

Comment - Track Comment Class.

**[UBERSNIP_COMMENTLIST](https://github.com/UberSnip/SocialMusicApp/wiki/class::UBERSNIP_COMMENTLIST)**

CommentList - Track CommentList Class, Overview on loading/posting comments.

**[UBERSNIP_LIKE](https://github.com/UberSnip/SocialMusicApp/wiki/class::UBERSNIP_LIKE)**

Like - Track Like Class.

**[UBERSNIP_LIKE](https://github.com/UberSnip/SocialMusicApp/wiki/class::UBERSNIP_LIKE)**

LikeList - Track LikeList Class, Overview on loading likes.

**[UBERSNIP_ACCOUNT](https://github.com/UberSnip/SocialMusicApp/wiki/class::UBERSNIP_ACCOUNT)**

Account Handling - Logging in with the UberSnip API.

**[UBERSNIP_ACCOUNTS_MANAGER](https://github.com/UberSnip/SocialMusicApp/wiki/class::UBERSNIP_ACCOUNTS_MANAGER)**

Account manager - Support for multi-account networks.

---

### Helper Classes

If you're wanting to avoid as much code as possible, you might want to consider the [Helper Namespace](https://github.com/UberSnip/SocialMusicApp/wiki/Helper-Classes). This namespace of classes greatly reduces the number of lines of code required. Additionally, the Helper Namespace makes it easy to take advantage of the core code without learning the API's. We plan to expand in the future! [View Now](https://github.com/UberSnip/SocialMusicApp/wiki/Helper-Classes).

---

### Examples

Available snippets, examples, and tutorials.

#### Loading tracks from public-stream [UberSnip API: api.ubersnip.com/tracks.php](https://github.com/UberSnip/SocialMusicApp/wiki/example::Load-Tracks-from-API)

* Connecting to api.ubersnip.com over `WinSock` (UberSnip C++ SDK)
* Requesting tracks api
* Adding to a track list.

#### Sending data to KeenIO (Analytics)

* Sending via [`Helper Classes`](https://github.com/UberSnip/SocialMusicApp/wiki/Helper-Classes)
* Sending with [KeenIO C++ SDK (Managed)](https://github.com/UberSnip/keenio-cpp-sdk/)