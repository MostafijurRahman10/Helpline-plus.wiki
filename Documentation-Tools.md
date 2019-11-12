# **PhpDox**

We are going to use PhpDox. phpDox is the documentation generator for PHP projects.

## Why?
This plugin allows you to generate valid PHPDoc comments for your PHP code by pressing just one hotkey, automatically resolving most of the required tags.

Current version supports:
### Classes
* **@uses** - If the class extends another class, parent class name will be resolved.

* **@category, @package** - Packaging information.

* **@author** - Author information, such as name and email (resolves from Sublime environment).

* **@link, @license** - Additional information.

### Interfaces
-  same as classes.


### Class's methods and properties:

*  **@var**- Property type. array, string, and int types currently supported.

* **@param** - Method's arguments. Arguments' names and types will be resolved and aligned correctly.

* **@static** - Static modifier resolving.

* **@access** - Access modifier resolving (public, protected, private supported) - defaults to public.

* **@return** - Returned value's type and description (Currently hardcoded to mixed type).

### Enrichers

Enricher is used to add additional information to your documentations.

phpDox is shipped with 7 enrichers:

**Build**

Default and always active enricher. Generate data about the documentation generation (platform info, phpDox information)

**Git**

Display the branch from which the documentation built, also display git history on classes/interfaces/traits

**Checkstyle**

On each class/interface/trait and on methods, display the list of violation from phpcs (from the report)

**PHPCS**

Same as the Checkstyle enricher

**PHPMessDetector**

On each class/interface/trait and on methods, display the list of violation from phpmd (from the report)

**PHPUnit**

On each class it will summarize the methods and lines coverage percentage, on method it will summarize the number of tests and the number of passed tests, and finally, on source code, it will indicate if a line is a cover by unit test and the list of test that executes the code (from the report)

**PHPLoc**

On the overview page, display statistics generated from PHPLoc (from the report)


### Engines

Engine is used to transform the parsed code into a usable documentation

phpDox have 2 engines :

* **HTML**
* **XML**

**Reference:** http://phpdox.de/documentation.html
