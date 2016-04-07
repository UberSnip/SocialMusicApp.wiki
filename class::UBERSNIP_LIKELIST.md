##### class::UBERSNIP_LIKELIST
The LikesList stores track-likes.

	//ARRAY OF LIKES
	property Windows::UI::Xaml::Interop::IBindableObservableVector^ Likes

---

#### GET all track likes

A snippet for loading track-likes

	UberSnip::UBERSNIP_CLIENT* UberSnipAPI = new UberSnip::UBERSNIP_CLIENT();
	UBERSNIP_LIKELIST^ LikeList = ref new UBERSNIP_LIKELIST();

	UberSnipAPI->Http->RequestURL = "http://api.ubersnip.com/track_likes.php";
	UberSnipAPI->Http->addParam("track_id", "88");
	UberSnipAPI->Http->request();

	int err = UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).find("__api_err");

	if (err < 0) {
		if (UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).length() < 3) {
			return;
		}
	}

	cJSON* tracks = cJSON_Parse(UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).c_str());
	tracks = cJSON_GetObjectItem(tracks, "likes");
	int *track_count = new int(cJSON_GetArraySize(tracks));
	this->likes->Clear();


	UBERSNIP_LIKE^ like[1000];
	cJSON* curr_track = tracks->child;
	for (int i = 0; i < *track_count; i++) {
		like[i] = ref new UBERSNIP_LIKE();

		if (curr_track == nullptr) {
			break;
		}
		//GET THE ID OF COMMENT
		like[i]->ID = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "id")->valuestring);

		//GET TRACK ARTIST/OWNER USERNAME
		like[i]->Owner = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "username")->valuestring);

		//GET TRACK ARTIST/OWNER USER_ID
		like[i]->OwnerID = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "by")->valuestring);

		//GET COMMENTER AVATAR
		Platform::String^ track_cover = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "image")->valuestring);


		//SETS THE IMAGE URL OF COMMENTER AVATAR
		like[i]->SetImageURI("https://ubersnip.com//thumb.php?src=" + track_cover + "&t=a&w=112&h=112");

		//ADD TO COMMENT LIST
		this->likes->Append(like[i]);

		curr_track = curr_track->next;
	}

#### Adding a like to our like-list

	//NEW COMMENT
	UBERSNIP_LIKE^ tracklike = ref new UBERSNIP_TRACK();
	tracklike->OwnerID = "2";
	tracklike->Owner = "MontrayDavis";
	tracklike->ID = "104";
	tracklike->SetImageURI("https://ubersnip.com/ubersnip.jpg");

	this->Likes->Append(tracklike);