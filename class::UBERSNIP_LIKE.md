##### class::UBERSNIP_LIKE
Store information regarding track-likes at https://ubersnip.com/.

	//STORES FAVORITER USERNAME
	property Platform::String^ Owner

	//STORES FAVORITER USER_ID
	property Platform::String^ OwnerID

	//STORES FAVORITER AVATAR
	property Windows::UI::Xaml::Media::ImageSource^ Image

---

	//SET FAVORITER AVATAR: LOCAL IMAGE
	void SetImageURI(Platform::String^ path)

	//SET FAVORITER AVATAR: URI
	void SetImageURI(Platform::String^ path)
