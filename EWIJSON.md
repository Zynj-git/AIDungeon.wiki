**EWIJSON** stands for 'Extended World Information w/ JavaScript Object Notation' and aims to facilitate fine-tuned manipulation of the context in AI Dungeon.
<br>
There are two separate, but supplementary, methods of utilizing EWIJSON: 
1. Via the usage of in-line [[attributes|Attributes]] within the World Entries' keys field.
    * Attributes change the behavior of World Entries.
    * Attributes support [RegEx](https://en.wikipedia.org/wiki/Regular_expression) for fine-tuned conditions.
2. The creation of [[Objects]] that are represented as '[[JSON-lines|Objects#JSON-line]]'.
    * Objects are constructed by consuming entries containing `.` (dot) in its keys field then assembles the shared root into a data Object.
