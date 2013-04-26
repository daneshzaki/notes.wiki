### Connectivity
To check if a browser has network connectivity, a HTML5 JS object called Navigator can be used as follows:
``navigator.onLine ``will return true/false accordingly

### Application Cache
A manifest file can be created with an extension .appcache to store frequently accessed resources. An application cache file contains the following sections: Cache Manifest, Network, Fallback. Resources listed under cache manifest are cached after they are fetched first time from the server. Typically, these would be CSS, images and other graphics. Resources listed under network are never cached and always fetched from the server. These would typically be server side code such as ASP/JSP etc. Fallback resources are used when the first choice resource is unavailable. For example, if a HTML file is not available due to network issues, a fallback HTML file can be displayed.

### Storage
Storage options available in HTML5 are:
* Local Storage: Data stored will exist until it has been cleared by the user
* Session Storage: Data stored will exist only for that session
* SQLite: Basic SQL statements can be used to create tables and perform CRUD operations using JavaScript 

