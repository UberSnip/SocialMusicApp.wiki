##### class::UBERSNIP_ACCOUNT
Store information regarding accounts registered at https://ubersnip.com/. This class also handles the logging in of UberSnip.

	//STORES ACCOUNT USERNAME
	property Platform::String^ Username

	//STORES ACCOUNT UID
	property Platform::String^ UID

	//STORES ACCOUNT AVATAR
	property Windows::UI::Xaml::Media::ImageSource^ Image

	//STORES ACCOUNT COVER IMAGE
	property Windows::UI::Xaml::Media::ImageSource^ CoverImage

	//STORES ACCOUNT PASSWORD
	property Platform::String^ Password

	//IS USER LOGGEDIN?
	property bool LoggedIn

	//READ ONLY
	//STORES AUTH TOKEN
	property Platform::String^ AuthToken

---

	//Processes the logging in
	void login()

---

#### Adding an account
In the default setup, accounts is stored at `MainPage > AccountManager`.

##### Creating a new account variable, and logging in

	//Create UberSnip account reference
	UBERSNIP_ACCOUNT^ myacc = ref new UBERSNIP_ACCOUNT();

	//SET Account username
	myacc->Username = "montraydavis";

	//SET Account password
	myacc->Password = "montraydavis";

	//Login the account in
	myacc->login();

If an error occurs, or the credentials are invalid, `myacc->err` will be greater than or equal to `1` (Depending on the error code. In the future, we will add more error handling)

If the request succeeds, `myacc->UID` will be set -- as well as a generated `token` (`myacc->Token`). In the future, this token will be used for logging back in without a username/password.