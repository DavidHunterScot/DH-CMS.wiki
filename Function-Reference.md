A list of all available functions and what they do can be found on this page.

## Utility Functions

### CONFIG

`config( String $key )`

Retrieves a value from the configuration file `/dh-config.php` based on the provided key.

**Param:** `String $key` The configuration key to retrieve the value for.

**Returns:** `String` The associated value to the provided key. Silently fails to an empty string.



### LANGUAGE ATTRIBUTE

`lang_attr()`

Echos the lang attribute with the language defined in the configuration file as "lang". Commonly used in the HTML tag.



### CHARACTER SET

`charset()`

Echos the character set defined in the configuration file as "charset". Commonly used in the HTML meta tag.



### URL

`url( String $path )`

Generates a full URL based on the "url" defined in the configuration file for the provided path.

**Param:** `String $path` The path to generate a URL for.

**Returns:** `String` The full generated URL.



### IS SSL

`is_ssl()`

Determins if the current connection is secure using SSL or HTTPS or PORT 443.

**Returns:** `boolean` A TRUE or FALSE indication of secure connection state.



### SCHEME

`scheme()`

Returns the scheme for the current connection.

**Returns:** `String` "https://" or "http://".