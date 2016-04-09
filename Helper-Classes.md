### Helping classes

The `HELPER` is a namespace of classes that make it easier to access core functions such as logging-in, sending KeenIO data, local-storage, etc.


#### Accounts

	//Login UberSnip API
	static UBERSNIP_ACCOUNT^ login(Platform::String^ username, Platform::String^ password) 

Example Usage:

	//Login username=user1 password=pass1
	UBERSNIPACCOUNT^ acc = UberSnip::HELPER::Accounts::login("user1", "user2");

#### KeenIO

	//Send data to KeenIO
	static void SendData(Platform::String^ proj_id, Platform::String^ collection, Platform::String^ event_name, Platform::String^ event_property)

Example Usage:

	//Send to collection 'SOCIAL.APP' event_name= track_play event_property=track_url
	UberSnip::HELPER::KeenIO::SendData(App::KeenIOProjectID, "SOCIAL.APP", "track_play", "https://ubersnip.com/snippet/" + track->ID);

#### Comments

	//Posting a comment
	static Platform::String^ post_comment(Platform::String^ token, Platform::String^ track_id, Platform::String^ message)

Example usage:

	//Post a comment saying 'Hello!'
	//Must provide auth_token
	UberSnip::HELPER::Comments::post_comment("auth_token_xxx", "1", "Hello!");

#### LocalStorage

	//Read from app Local Storage
	Platform::Object^ ReadProperty(Platform::String^ s) 

	///Write to app Local Storage
	static void WriteProperty(Platform::String^ key, Platform::Object^ data)

Example Usage:

	//Reading a value from local-storage
	UberSnip::HELPER::LocalStorage::ReadProperty("property_name");

	//Writing a value to local-storage
	//Consider passing JSON String
	UberSnip::HELPER::LocalStorage::WriteProperty("property_name", "value");