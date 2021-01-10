# Commands
All commands are executed via the input field in either of the [input types](https://wiki.aidiscord.cc/wiki/Input_Type) and are prefixed by `/`.
## List of Commands
* `/set`
    * Sets the value of the supplied [[Object|Objects]] path.
    * `/set <root>.<path> <value>`
    * `/set john.abilities.magic.alteration Transmutation, Etherealness`

* `/get`
    * Gets and displays the supplied [[Object|Objects]] path in `state.message`.
    * `/get <root>.<path>`
    * `/get _whitelist`

* `/delete`
    * Deletes the entire Object supplied.
        * `/delete` does not support Object pathing.
    * `/delete john`
* `/show`
    * Builds and displays the supplied [[Object|Objects]] path as entries in World Information.
    * `/show <root>.<path>`
    * `/show john.abilities.magic`
* `/hide`
    * Consumes and hides the supplied [[Object|Objects]] path from the entries in World Information.
    * `/hide <root>.<path>`

* `/from`
    * `/from` allows the assignment of an Object from a [[JSON-line|Objects#JSON-line]].
    * `/from <root> <Object>`
    * `/from john [{"abilities": {"magic": {"alteration": "Transmutation, Etherealness"}}, "traits": "Wizard, Sage, Alchemist"}]`
* `/filter`
    * `/filter` toggles the filtering of the following symbols when presenting the [[JSON-lines|Objects#JSON-line]] in context: `"`, `{`, and `}`
* `/parity`
    * `/parity` toggles the parity mode to rebuild all Objects in World Information after consumption.
* `/cross`
    * `/cross` toggles the cross-referencing of normal and [[attribute|Attributes]] assigned entries from the inserted [[JSON-lines|Objects#JSON-line]]
* `/whitelist`
    * `/whitelist` toggles the whitelisting of the supplied argument to the internal `_whitelist.` Object.
