#### Sending data to KeenIO

Sending data to KeenIO using the [`Helper Classes`](https://github.com/UberSnip/SocialMusicApp/wiki/Helper-Classes) is extremely simple, and takes only one line of code.

	//PARAMS= PROJECT_ID, "COLLECTION_NAME", "EVENT_NAME", "EVENT_VALUE"
	UberSnip::HELPER::KeenIO::SendData(App::KeenIOProjectID, "SOCIAL.APP", "track_play", "https://ubersnip.com/snippet/" + track->ID);

--

You may also opt to send data using the KeenIO C++ SDK. Here is a quick tutorial

	static void SendData(Platform::String^ proj_id, Platform::String^ collection, Platform::String^ event_name, Platform::String^ event_property) {
		KeenIOAPI::KEENIO_CLIENT * UberSnipAPI = new KeenIOAPI::KEENIO_CLIENT();

Create a new client.

---

		UberSnipAPI->Http->RequestURL = "https://api.keen.io/3.0/projects/" + proj_id + "/events/" + collection;

Set the API URL being requested

		UberSnipAPI->Http->addParam("api_key", App::KeenIOMasterKey);

---

Add our API Key for authentication. If you have not setup your API Keys, view the [KeenIO setup page](https://github.com/UberSnip/SocialMusicApp/wiki/KeenIO-Analytics) as a reference.

		UberSnipAPI->Http->addDataParam("data", event_name, event_property);

---

Add data param base64 and URL encoded.

		UberSnipAPI->Http->request();

	}

Send the request.

View the SDK [here](https://github.com/UberSnip/keenio-cpp-sdk/).