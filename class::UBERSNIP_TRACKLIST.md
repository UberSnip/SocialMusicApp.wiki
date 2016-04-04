##### class::UBERSNIP_TRACKLIST
The TrackList stores tracks. -- Acts as a `stream`, not playlist.

	//ARRAY OF TRACKS / USER STREAM
	property Windows::UI::Xaml::Interop::IBindableObservableVector^ Tracks

---

##### Adding a track to the TrackList
In the default setup, TrackList is stored at `MainPage > tracks`.

`AccountManager->tracks`

#### Adding a track to our track-list

	//NEW TRACK
	UBERSNIP_TRACK^ mytrack = ref new UBERSNIP_TRACK();
	mytrack->Title = "Montray Davi's frist track!";
	mytrack->Description = "My first track!";
	mytrack->UID = "1";
	mytrack->SetImageURI("https://ubersnip.com/ubersnip.jpg");
	mytrack->Artist = "MontrayDavis";

	//FINALLY, ADD TO TRACK LIST
	//MainPage.xaml.h
	this->tracks->Append(mytrack);