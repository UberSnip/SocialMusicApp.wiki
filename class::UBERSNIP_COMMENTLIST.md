##### class::UBERSNIP_COMMENTLIST
The CommentList stores track-comments.

	//ARRAY OF COMMENTS
	property Windows::UI::Xaml::Interop::IBindableObservableVector^ Comments

---

#### GET all track comments

A snippet for loading track-comments

	UberSnip::UBERSNIP_CLIENT* UberSnipAPI = new UberSnip::UBERSNIP_CLIENT();
	UBERSNIP_COMMENTLIST^ CommentList = ref new UBERSNIP_COMMENTLIST();

	UberSnipAPI->Http->RequestURL = "http://api.ubersnip.com/comments.php";
	UberSnipAPI->Http->addParam("track_id", "88");
	UberSnipAPI->Http->request();

	int err = UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).find("__api_err");

	if (err < 0) {
		if (UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).length() < 3) {
			return;
		}
	}

	cJSON* tracks = cJSON_Parse(UberSnip::UTILS::STRING::StringToAscIIChars(UberSnipAPI->Client->BodyResponse).c_str());
	tracks = cJSON_GetObjectItem(tracks, "comments");
	int *track_count = new int(cJSON_GetArraySize(tracks));

	UBERSNIP_COMMENT^ comment[1000];
	cJSON* curr_track = tracks->child;
	for (int i = 0; i < *track_count; i++) {
		comment[i] = ref new UBERSNIP_COMMENT();

		//IF NOT A COMMENT, STOP
		if (curr_track == nullptr) {
			break;
		}
		//GET THE ID OF COMMENT
		comment[i]->ID = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "id")->valuestring);

		//GET TRACK ARTIST/OWNER USERNAME
		comment[i]->Owner = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "username")->valuestring);

		//GET TRACK ARTIST/OWNER USER_ID
		comment[i]->OwnerID = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "uid")->valuestring);

		//GET TRACK COMMENT TEXT
		comment[i]->CommentText = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "message")->valuestring);

		//GET COMMENTER AVATAR
		Platform::String^ track_cover = UberSnip::UTILS::STRING::StringFromAscIIChars(cJSON_GetObjectItem(curr_track, "image")->valuestring);

		//SETS THE IMAGE URL OF COMMENTER AVATAR
		comment[i]->SetImageURI("https://ubersnip.com//thumb.php?src=" + track_cover + "&t=a&w=112&h=112");

		//ADD TO COMMENT LIST
		CommentList->Append(comment[i]);

		//GO TO NEXT COMMENT
		curr_track = curr_track->next;
	}


#### Adding a comment to our comment-list

	//NEW COMMENT
	UBERSNIP_COMMENT^ mycomment = ref new UBERSNIP_TRACK();
	mycomment->CommentText = "Comment Text";
	mycomment->OwnerID = "2";
	mycomment->ID = "104";
	mycomment->SetImageURI("https://ubersnip.com/ubersnip.jpg");

	//FINALLY, ADD TO COMMENT LIST
	//MainPage.xaml.h
	this->Comments->Append(mycomment);