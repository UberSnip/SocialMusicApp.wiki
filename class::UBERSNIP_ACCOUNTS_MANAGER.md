##### class::UBERSNIP_ACCOUNTS_MANAGER
The account manager keeps track of all accounts logged in (Supports multiple accounts)

	//STORES ARRAY OF ACCOUNTS
	property Windows::UI::Xaml::Interop::IBindableObservableVector^ Accounts

	//GETS ACTIVE ACCOUNT
	property UBERSNIP_ACCOUNT^ ActiveAccount

---

	//GET LOGGED IN ACCOUNT BY USERNAME
	UBERSNIP_ACCOUNT^ UserByUsername(Platform::String^ uname) 

	//GET LOGGED IN ACCOUNT BY USER_ID
	UBERSNIP_ACCOUNT^ UserByID(int i)

---

##### Adding a loggedin account to the AccountManager
In the default setup, accounts is stored at `MainPage > AccountManager`.

`AccountManager->Accounts`

#### Adding the account

	//Login UberSnip Account
	UBERSNIP_ACCOUNT^ myacc = ref new UBERSNIP_ACCOUNT();
	myacc->Username = "montraydavis";
	myacc->Password = "montraydavis";
	myacc->login();

	//APPEND NEW ACCOUNT TO MANAGER
	this->AccountManager->Accounts->Append(myacc)

#### Getting the active account

	//GET ACCOUNT BY USER_ID
	this->AccountManager->ActiveAccount;

#### Getting an account by USER_ID or USERNAME

	//GET ACCOUNT BY USER_ID
	this->AccountManager->UserByID("3");

	//GET ACCOUNT BY USER_ID
	this->AccountManager->UserByUsername("montraydavis");