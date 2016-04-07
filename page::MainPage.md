![ss_main](https://github.com/UberSnip/SocialMusicApp/blob/UXBlumIO/UXBlumIO/screen_shots/ss_main.gif?raw=true)
### MainPage 
`MainPage` is a wrapper for the majority of the content and functionality within this app. Most other pages are embedded within frames, grid-views, scroll-views, or list-views. 

The following properties are core properties, and are required for their respective functionality.

	//HANDLE ACCOUNTS
	property UBERSNIP_ACCOUNTS_MANAGER^ AccountManager

	//HANDLE CONTENT FRAME : MOST CONTENT EMBEDDED HERE
	property Windows::UI::Xaml::Controls::Frame^ ContentFrame

	//LIST OF ACCOUNTS LOGGED IN
	property Windows::UI::Xaml::Controls::ComboBox^ AccountAddedUsers

	//DETERMINE WHETHER TO VIEW PUBLIC STREAM, OR LIKES
	//WILL SWITCH BETWEEN FAVORITES AND PUBLIC STREAM
	property bool StreamToggleSwitch

The following are core functions used on this page

	// Load public stream (All public tracks)
	void loadTracks();

	//Load tracks owned by LoggedIn User
	void loadMyTracks();

	//Reload tracks page (Reloads from memory, will not send API Request)
	void restoreTracks();

	//Load tracks that are favorited/liked
	void loadUserFavTracks(Platform::String^ user_id);