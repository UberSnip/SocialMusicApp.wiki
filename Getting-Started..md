## Setting up your own API.

This page is dedicated solely to setting up the project to work from your own server.

# PHP Scripts (SocialMedia API)

The API is extremely basic, but is an API nonetheless -- and will grow substantially as the project matures. The following API's are available.

> /tracks : List of tracks stored in database.
> /categories : List of music categories stored in database.
> /login : Basic authentication.

# Tracks API
`http://api.ubersnip.com/tracks.php?ID=*`

> http://domain.com/tracks.php
>> Parameters

>> ID 
>>>Track ID or *wildcard.

---

# Categories API
`http://api.ubersnip.com/categories.php`

> http://domain.com/categories.php
>> Parameters

>> None

---

## Editing code

* Go to file `KeenIOSDK_CLIENT.h` (A slightly modified version of the KeenIO SDK)
* Go to line #55, and set the API base url. `https://api.ubersnip.com/` for example.
* Go to line #180, and set your servers IP address accordingly.

---

## Finally, MySQL

Simply install the script (`io_socialapp_SQL`) to any database, and set the auth details in each of the .php files.