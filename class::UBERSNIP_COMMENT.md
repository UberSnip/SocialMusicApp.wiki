##### class::UBERSNIP_COMMENT
Store information regarding comments at https://ubersnip.com/. This class also handles the logging in of UberSnip.

	//STORES COMMENTER USERNAME
	property Platform::String^ Owner

	//STORES COMMENTER USER_ID
	property Platform::String^ OwnerID

	//STORES COMMENT TEXT
	property Platform::String^ CommentText

	//STORES COMMENTER AVATAR
	property Windows::UI::Xaml::Media::ImageSource^ Image

---

	//SET COMMENTER AVATAR: LOCAL IMAGE
	void SetImageURI(Platform::String^ path)

	//SET COMMENTER AVATAR: URI
	void SetImageURI(Platform::String^ path)

---

#### Send a comment request
Posting a comment -- There are two ways to achieve this.

##### Posting a comment (Quick and easy using the Helper class)
	
	//Using HELPER class, Post Comment
	UberSnip::HELPER::Comments::post_comment("auth_token", "88", "This is a comment!");

##### Posting a comment ( The long way, with more flexibility )

	//Create new UBERSNIP_CLIENT (UberSnip API)
	UberSnip::UBERSNIP_CLIENT* UberSnipAPI = new UberSnip::UBERSNIP_CLIENT();

	//Request URL
	UberSnipAPI->Http->RequestURL = "http://api.ubersnip.com/request/add_comment.php";

	//Set Minimal Required HTTP Headers
	UberSnipAPI->Http->addDefHeaders();

	//Add Auth Parameter: http://api.ubersnip.com/request/add_comment.php?token=xxx
	UberSnipAPI->Http->addParam("token", this->rootPage->AccountManager->ActiveAccount->AuthToken);

	//Add Track ID Parameter: http://api.ubersnip.com/request/add_comment.php?token=xxx&track_id=88
	UberSnipAPI->Http->addParam("track_id", "88");
	Platform::String^ message = "This is a comment!";

	//Add CommentText Parameter: http://api.ubersnip.com/request/add_comment.php?token=xxx&track_id=88&message=This+is+a+comment
	//Message parameter should always be URLEncoded `UberSnip::UTILS::STRING::URLEncode(const std::string &value)`
	UberSnipAPI->Http->addParam("message", UberSnip::UTILS::STRING::URLEncode(UberSnip::UTILS::STRING::StringToAscIIChars(message)));

	//Send Request
	UberSnipAPI->Http->request();

If a `WinSock` error occurs, `UberSnipAPI->Client->APIError` will be set to `true`.