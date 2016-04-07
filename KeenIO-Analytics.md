### Analytics
We have integrated the Community KeenIO C++ SDK for analytics. Measuring application usage, error, and general functionality with BigData is extremely simple using the HELPER class. (You may opt to take advantage of the full-sdk for more control).

#### Using the helper class : Sending event

	// Event Parameter event_name, event_property
	string dataParam[2] = { "app_event", ".LAUNCH" };

	// Send to KeenIO
	UberSnip::HELPER::KeenIO::SendData("56f3b1df96773d6273dbdb9f", dataParam);

[https://github.com/UberSnip/keenio-cpp-sdk](View the SDK Documentation here).