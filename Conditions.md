Conditions are handled via [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression) and refers to the expression(s) preceding the hash of attributes.
<details><summary>Basics and Important Information</summary>
<br>

| symbol 	        | logical operator 	| use case                                                                                               	        | RegEx                                     	|
|--------	        |------------------	|--------------------------------------------------------------------------------------------------------	        |-------------------------------------------	|
| `,`    	        | `AND`            	| Create conditions that activate if `EVERY`/`AND`/`ALL` of the `,` separated **expressions** match.       	        |                                           	|
| `\|`   	        | `OR`             	| Create conditions that activate if `EITHER`/`OR`/`ANY` of the `\|` separated phrases or sub-expressions match. 	| [RegEx](https://regex101.com/r/augvyZ/1/) 	|
* **Notice!** Comma (`,`) is a custom implementation that can be escaped with `\` (`\,`) to prevent the creation of an `AND` condition.

| syntax            | function          | use case                                                                                                  | RegEx                                         |
|----------         |----------         |----------                                                                                                 |----------
| `/expression/im`  | `Flags`           | Wrap your conditions in forward-slashes `/` to select custom flags instead of the default `gi` behavior.  |                                               |
</details>