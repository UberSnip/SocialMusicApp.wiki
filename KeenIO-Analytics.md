### Analytics
We have integrated the Community KeenIO C++ SDK for analytics. Measuring application usage, error, and general functionality with BigData is extremely simple using the HELPER class. (You may opt to take advantage of the full-sdk for more control). Measure application usage, and error reporting.

#### Setting KeenIO Keys and ID's for default/base project

There are two variables which need to be set in order to utilize this api.

In `App.xaml.h`

	property Platform::String^ KeenIOMasterKey {
		static Platform::String^ get() {
			return "<master_key>";
		}
	}
	property Platform::String^ KeenIOProjectID {
		static Platform::String^ get() {
			return "<proj_id>";
		}
	}

Set your `Project ID` and `Master Key` accordingly.


#### Using the helper class 

##### Sending event

	// Send KeenIO Event : Parameters = project_id, collection_name, event_name, event_property
	UberSnip::HELPER::KeenIO::SendData(App::KeenIOProjectID, "SOCIAL.APP", "track_play", "https://ubersnip.com/snippet/" + track->ID);

##### Receive Data

	// Request Data via URL : Parameters = project_id, collection_name, event_name, event_property
	UberSnip::HELPER::KeenIO::ReceiveData("https://api.keen.io/3.0/projects/PROJECT_ID?api_key=key");

[https://github.com/UberSnip/keenio-cpp-sdk](View the SDK Documentation here).