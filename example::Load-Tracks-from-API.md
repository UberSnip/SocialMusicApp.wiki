#### Loading a list of tracks from public-stream

In this example, we will go through loading the public stream.

	
	//UBERSNIP API 0.4
	UberSnip::UBERSNIP_CLIENT* UberSnipAPI = new UberSnip::UBERSNIP_CLIENT();

	UberSnipAPI->Http->RequestURL = "http://api.ubersnip.com/tracks.php";
	UberSnipAPI->Http->request();
	
First, we need to request the resources from api.ubersnip.com/. Set the request url to `http://api.ubersnip.com/tracks.php` and call `request()`. This will handle the networking for you via WinSock.

---

	cJSON* tracks = cJSON_Parse(UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).c_str());
	
	//GET THE TRACKS JSON OBJECT
	tracks = cJSON_GetObjectItem(tracks, "tracks");

	//GET NUMBER OF JSON PARSED TRACKS
	int *track_count = new int(cJSON_GetArraySize(tracks));

After we have requested our resource, it should be parsed -- and you will need to grab the `tracks` array. Additionally, we should keep reference of the number of tracks found via `track_count`.

---

	//CLEAR TRACK LIST
	this->tracks->Clear();

	//LOOP THROUGH TRACKS PARSED AS JSON
	for (int i = 0; i < *track_count; i++) {

		//GO TO NEXT JSON OBJECT (OR TRACK)
		cJSON* curr_track = tracks->child;
		for (int m = 0; m < i; m++) {
			curr_track = tracks->child->next;
		}

We need to loop through the tracks now. The above goes to the next track in the loop.

---

		//GET TRACK ID
		Platform::String^ track_id = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "ID")->valuestring);

		//GET TRACK TITLE
		Platform::String^ track_title = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "title")->valuestring);

		//GET TRACK COVER
		Platform::String^ track_cover = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "cover")->valuestring);

Grab track properties.

---

		//CREATE NEW TRACK
		UBERSNIP_TRACK^ ubersnipTrack = ref new UBERSNIP_TRACK();
		ubersnipTrack->ID = track_id;
		ubersnipTrack->Title = track_title;
		ubersnipTrack->SetImageURI(track_cover);

		//ADD TRACK TO TRACKLIST
		this->tracks->Append(ubersnipTrack);
	}

Finally, add that track to the track-list we have defined in `MainPage`.


--- 

#### Full Example

	void MainPage::loadMyTracks() {

		//UBERSNIP API 0.4
		UberSnip::UBERSNIP_CLIENT* UberSnipAPI = new UberSnip::UBERSNIP_CLIENT();

		UberSnipAPI->Http->RequestURL = "http://api.ubersnip.com/tracks.php";
		UberSnipAPI->Http->request();
		//UBERSNIP API 0.4


		cJSON* tracks = cJSON_Parse(UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).c_str());
	
		//GET THE TRACKS JSON OBJECT
		tracks = cJSON_GetObjectItem(tracks, "tracks");

		//GET NUMBER OF JSON PARSED TRACKS
		int *track_count = new int(cJSON_GetArraySize(tracks));

		//CLEAR TRACK LIST
		this->tracks->Clear();

		//LOOP THROUGH TRACKS PARSED AS JSON
		for (int i = 0; i < *track_count; i++) {

			//GO TO NEXT JSON OBJECT (OR TRACK)
			cJSON* curr_track = tracks->child;
			for (int m = 0; m < i; m++) {
				curr_track = tracks->child->next;
			}

			//GET TRACK ID
			Platform::String^ track_id = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "ID")->valuestring);

			//GET TRACK TITLE
			Platform::String^ track_title = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "title")->valuestring);

			//GET TRACK COVER
			Platform::String^ track_cover = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "cover")->valuestring);

			//CREATE NEW TRACK
			UBERSNIP_TRACK^ ubersnipTrack = ref new UBERSNIP_TRACK();
			ubersnipTrack->ID = track_id;
			ubersnipTrack->Title = track_title;
			ubersnipTrack->SetImageURI(track_cover);

			//ADD TRACK TO TRACKLIST
			this->tracks->Append(ubersnipTrack);
		}
	}