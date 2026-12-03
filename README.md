# Idéative Stock Pictures - Unsplash connector
This extension allows backend users to search for images through [Unsplash](https://unsplash.com/), directly from the TYPO3 backend.

It adds a new "Add media from Unsplash" button in Media fields. Images can then be searched using keywords and various filters.

### Installation
```composer require ideative/unsplash-connector```

or download it from the [TYPO3 Extension Repository](https://extensions.typo3.org/) and activate the extension in the Extension Manager of your TYPO3 installation.

### Configuration
Enter your Unsplash access key and secret key in the extension configuration.

Those credentials can be found at https://unsplash.com/oauth/applications once you've created you're logged into [Unsplash Developer platform](https://unsplash.com/developers) and created your app.

### Attribution
The [Unsplash API guidelines](https://help.unsplash.com/en/articles/2511245-unsplash-api-guidelines) require crediting the photographer and Unsplash, with links that carry `utm_source=<your app name>&utm_medium=referral`. Each downloaded image gets a description such as "Photo by Jane Doe (https://unsplash.com/@janedoe?utm_source=...) on Unsplash (https://unsplash.com/?utm_source=...)". With the core extension `filemetadata` installed, the photographer name is also stored in the "Creator" field and the UTM-tagged link to the photo page in the "Source" field. Set "Unsplash application name" in the extension configuration to the name of your Unsplash app; it is used as `utm_source` (default: `typo3_unsplash_connector`).
