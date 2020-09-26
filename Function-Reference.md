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

## Action Functions

### ADD ACTION

`add_action( String $name, callable $function )`

Prepares an action to be performed.

**Param:** `String $name` The name of the action to add.

**Param:** `callable $function` A callback for the action to perform.

### DO ACTION

`do_action( String $name )`

Perform an action and call all callback functions.

**Param:** `String $name` The name of the action to perform.

### ACTION EXISTS

`action_exists( String $name, callable $function = "" )`

Determine if an action exists based on the name and the callback function.

**Param:** `String $name` The name of the action to check.

**Param:** `callable $function` `Optional` The callback function to check or blank to check if any exists.

**Returns:** `boolean` A TRUE or FALSE indication of existence.

### REMOVE ACTION

`remove_action( String $name, callable $function = "" )`

Remove an action that has already been registered.

**Param:** `String $name` The name of the action to remove.

**Param:** `callable $function` `Optional` The callback function to remove from the action or blank for all.