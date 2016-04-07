##### class::UBERSNIP_TRACKLIST
The TrackList stores tracks. -- Acts as a `stream`, not playlist.

	//ARRAY OF TRACKS / USER STREAM
	property Windows::UI::Xaml::Interop::IBindableObservableVector^ Tracks

---

##### Adding a track to the TrackList
In the default setup, TrackList is stored at `MainPage > tracks`.

`Tracks->Append()`

#### GET a list of tracks : Public Stream

	UberSnip::UBERSNIP_CLIENT* UberSnipAPI = new UberSnip::UBERSNIP_CLIENT();
	UBERSNIP_TRACKLIST^ TrackList = ref new UBERSNIP_TRACKLIST();

	UberSnipAPI->Http->RequestURL = "http://api.ubersnip.com/tracks.php";
	UberSnipAPI->Http->request();

	int err = UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).find("__api_err");

	if (err < 0) {
		if (UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).length() < 3) {
			return;
		}
	}

	cJSON* tracks = cJSON_Parse(UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).c_str());
	tracks = cJSON_GetObjectItem(tracks, "tracks");
	int *track_count = new int(cJSON_GetArraySize(tracks));

	UBERSNIP_TRACK^ ubersnipTrack [1000];
	cJSON* curr_track = tracks->child;
	for (int i = 0; i < *track_count; i++) {
		ubersnipTrack[i] = ref new UBERSNIP_TRACK();

		//GO TO NEXT JSON TRACK OBJECT
		//for (int m = 0; m < i; m++) {
		//}

			if (curr_track == nullptr) {
				break;
			}
		//GET THE ID OF TRACK
		ubersnipTrack[i]->ID = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "ID")->valuestring);

		//GET TRACK TITLE
		ubersnipTrack[i]->Title = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "title")->valuestring);

		//GET TRACK COVER IMAGE
		Platform::String^ track_cover = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "art")->valuestring);

		//GET TRACK ARTIST/OWNER USERNAME
		ubersnipTrack[i]->Artist = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(cJSON_GetObjectItem(curr_track, "user"), "username")->valuestring);

		//GET TRACK FILENAME
		ubersnipTrack[i]->FileName = "https://ubersnip.com/uploads/tracks/" + UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "name")->valuestring);


		//SETS THE IMAGE URL OF TRACK COVER
		ubersnipTrack[i]->SetImageURI("https://ubersnip.com//thumb.php?src=" + track_cover + "&t=m&w=112&h=112");

		//ADD TO TRACK LIST
		TrackList->Append(ubersnipTrack[i]);

		curr_track = curr_track->next;
	}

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
	this->Tracks->Append(mytrack);