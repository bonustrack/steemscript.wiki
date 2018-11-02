#### Enable an app  

Application are created by updating an account "json_metadata" profile. It simply require to set the param "type" with "app" value to enable an app. The data being stored on Steem blockchain, it become publicly accessible, this data can be used by anyone to create an app store or app directory.

**Params**
- **type** `app|user` (optional): Define the type of Steem account. It must be set to "app" to enable an application.
- **category** `string` (optional): Set the application category from a [predefined list of possible categories](#TBD).
- **redirect_uris** `array` (optional): Redirection URIs are used by servers broadcasting transactions like SteemConnect posting API to enable OAuth 2 based auth.
- **is_public** `true|false` (optional): Set to "true" to get the application visible on app stores or app directories.
- **asset** `string` (optional): Define a SMT NAI linked to the application, the value must be a valid NAI or empty.

**Example**
```js
{
  type: 'app',
  name: 'Smart Steem',
  category: 'finance',
  about: 'Smartsteem is an investment- and promotion-service for the Steem blockchain, launched in 2017.',
  website: 'https://smartsteem.com',
  profile_image: 'https://cdn.steemitimages.com/DQmSRX6B3M3EDSckeSxtbKNJA72qEf2ANTEJYj2MFxumzmx/logo_smartsteem.png',
  redirect_uris: [
    "https://smartsteem.com/steemconnect/success",
    "https://smartsteem.com/steemconnect/authorize",
    "http://localhost:8080/steemconnect/success",
    "http://localhost:8080/steemconnect/authorize"
  ],
  asset: '@@314159265',
  is_public: true
}
```

#### Apps listing  

The complete list of apps will also be available on the Steem blockchain. The account @steemconnect will act as application attestor by adding in his following all Steem accounts having a "json_metadata" profile with the field "type" as "app".