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

### MARKDOWN

`markdown( String $markdown )`

Converts a Markdown formatted string into HTML.

**Param:** `String $markdown` The markdown formatted string to convert.

**Returns:** `String` The converted string as HTML.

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

## Theme Functions

### GET AVAILABLE THEMES

`get_available_themes()`

Intended to be used Internally, it returns all valid themes based on files found within the dh-content themes directory.

**Returns:** `array` An array of theme directory names that are valid and available for use.

### THEME EXISTS

`theme_exists( String $theme )`

Checks if the provided theme directory name exists as a valid theme based on get_available_themes().

**Param:** `String $theme` The theme directory name to check.

**Return:** `boolean` TRUE or FALSE indication of existence.

### THEME INFO

`theme( String $key )`

Fetches info about a theme based on the provided key and matching it against the comment at the top of theme.css file of theme.

**Param:** `String $key` The key as a lowercase hyphen-separated string.

**Param:** `String $theme` `Optional` The directory name for the root of the theme. Defaults to current theme.

**Return:** `String` The value associated with the key if found. Silently fails with empty string.

### LOAD THEME PART

`load_theme_part( String $part )`

Require Once the part of the current theme based on a PHP file with the same name without the extension.

**Param:** `String $part` The PHP filename without the extension to require in from within the theme directory.

### THEME FILE PATH

`theme_file_path( String $part, String $extension = "php" )`

Find the absolute path to any file within the theme root directory.

**Param:** `String $part` The file name without file extension.

**Param:** `String $extension` `Optional` The file extension without the dot related to the $part, defaulting to "php".

**Return:** `String` The absolute path to the requested file. Silently fails to empty string.

### THEME REGISTER STYLE

`theme_register_style( String $id, String $path, String $ver = "" )`

Register a stylesheet for loading later. This will ensure only one of each stylesheet is loaded.

Content-Type of file at path must be text/css.

`TODO:` Add dependency support.

**Param:** `String $id` The unique ID to register the style with, which also appears within the id attribute of the HTML link tag as "$id-css".

**Param:** `String $path` The URL path to the stylesheet file to load.

**Param:** `String $ver` `Optional` A version number to append to the URL as a query string ?ver=12345.

### THEME OUTPUT STYLES

`theme_output_styles()`

Outputs a list of HTML Link tags with URLs to all registered stylesheet files.

This function will echo out the result.

### THEME REGISTER SCRIPT

`theme_register_script( String $id, String $path, String $ver = "" )`

Register a JavaScript file for loading later. This will ensure only one of each JavaScript file is loaded.

Content-Type of file at path must be either text/javascript or application/javascript.

`TODO:` Add dependency support.

**Param:** `String $id` The unique ID to register the script with, which also appears within the id attribute of the script tag as "$id-js".

**Param:** `String $path` The URL path to the JavaScript file to load.

**Param:** `String $ver` `Optional` A version number to append to the URL as a query string ?ver=12345.

### THEME OUTPUT SCRIPTS

`theme_output_scripts()`

Outputs a list of HTML Script tags with URLs to all registered JavaScript files.

This function will echo out the result.

### THEME INITIALISATION

`theme_init()`

Intended to be used Internally, it initialises the current theme.

### THEME META GENERATOR

`theme_meta_generator()`

Outputs a meta generator tag with DH-CMS info.

**Param:** `String $support` A string for the feature to add support for.

### THEME ATTRIBUTION

`theme_attribution()`

A little mention to the content management software the site is powered by.

You can disable it by removing the "theme_attribution" action from "theme_body_close".

`remove_action( 'theme_body_close', 'theme_attribution' );`

### THEME HEAD

`theme_head()`

Perform the "theme_head" action.

### THEME BODY OPEN

`theme_body_open()`

Perform the "theme_body_open" and "theme_body_top" actions in that order.

### THEME BODY TOP

`theme_body_top()`

Alias of `theme_body_open()`.

### THEME BODY CLOSE

`theme_body_close()`

Perform the "theme_body_close" and "theme_body_bottom" actions in that order.

### THEME BODY BOTTOM

`theme_body_bottom()`

Alias of `theme_body_close()`.

### THEME URL

`theme_url( String $path = "" )`

Generate the full URL to the requested file path.

**Param:** `String $path` `Optional` The path relative to the theme root directory.

**Returns:** `String` The full generated URL based on the $path, or the full URL to the theme root directory.

### THEME META

`theme_meta( String $data = "" )`

Outputs HTML meta tags for the requested data.

**Param:** `String $data` `Optional` The data to output a meta tag for. Currently supports "charset" and "viewport". Defaults to outputting both if left blank.

### THEME STYLESHEET URL

`theme_stylesheet_url()`

Generates the full URL to the theme.css file for the theme.

**Returns:** `String` The full URL to theme.css.

### THEME GENERATE PAGE TITLE

`theme_generate_page_title( String $landing_page_title = "", bool $append_config_name = false )`

Generates and returns a page title based on the requested path and optionally append the name in config.

**Param:** `String $landing_page_title` `Optional` A title for the home/landing page of the site/app.

**Param:** `bool $append_config_name` `Optional` Whether to automatically append the name as defined in config.

**Returns:** `String` The generated page title.

### THEME TITLE TAG

`theme_title_tag()`

Echos HTML title tags with the site name as defined in config file as "name".

### THEME ADD SUPPORT

`theme_add_support( String $support )`

Adds support for a theme feature.

**Param:** `String $support` A string for the feature to add support for.

## THEME ADD BODY CLASS

`theme_add_body_class( String $body_class )`

Adds a body class to be loaded into the theme body tag.

**Param** `String $body_class` The class to add. Multiple classes can be provided separated by a space.

## THEME BODY CLASS

`theme_body_class( String $raw_output = "" )`

Performs the theme_body_class action to load in any class names for use in the body tag.

Returns the list of classes as a space separeted string.
An HTML class attribute will also be returned unless the optional string is provided.

An empty string will be provided if class list is empty.

**Param:** `String $raw_outout` `Optional` To be provided only if wishing raw output.
**Returns:** `String` HTML class attribute prefixed by space with space separated class list, or raw space-separated class list, or empty string.

## IS ERROR 404

`is_error_404()`

Is the current request resulting in a 404 Not Found error?

**Returns:** `boolean` TRUE or FALSE indication of 404 error.

## IS NOT FOUND

`is_not_found()`

Is the current request resulting in a 404 Not Found error?

Alias of `is_error_404()`.

**Returns:** `boolean` TRUE or FALSE indication of 404 error.