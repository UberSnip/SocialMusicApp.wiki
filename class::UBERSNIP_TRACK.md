##### class::UBERSNIP_TRACK
Stores mp3/m4a track information.

	//STORES ARRAY OF ACCOUNTS
	property Platform::String^ ID

	//STORES TRACK OWNER UID
	property Platform::String^ UID

	//STORES TRACK OWNER USERNAME
	property Platform::String^ Artist

	//STORES TRACK ALBUM NAME
	property Platform::String^ Album

	//STORES TRACK TITLE
	property Platform::String^ Title

	//STORES TRACK DESCRIPTION
	property Platform::String^ Description

	//STORES TRACK FILENAME
	property Platform::String^ FileName


---

	//SET TRACK COVER: LOCAL IMAGE
	void SetImageURI(Platform::String^ path)

	//SET TRACK COVER: URI
	void SetImageURI(Platform::String^ path)

---

##### Creating a new track variable, set track cover image.
In the default setup, tracks are stored at `MainPage > tracks`.

`this->tracks`

	//NEW TRACK
	UBERSNIP_TRACK^ mytrack = ref new UBERSNIP_TRACK();
	mytrack->Title = "Montray Davi's frist track!";
	mytrack->Description = "My first track!";
	mytrack->UID = "1";
	mytrack->SetImageURI("https://ubersnip.com/ubersnip.jpg");
	mytrack->Artist = "MontrayDavis";
