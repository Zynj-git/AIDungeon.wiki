# Whitelist
* `_whitelist` permits [[Objects]] to display their properties in adherence to the whitelist's values.
* `_whitelist` properties are sorted and displayed in accordance with their order in the whitelist.
* `_whitelist` accepts both comma-separated, dot-separated, and [[wildcarded|Wildcard]] values.
    <details><summary>Click for Examples</summary>
    <br>

    | example         	| keys       	| entry                                    	| result                                                                                                                                    	|
    |-----------------	|------------	|------------------------------------------	|-------------------------------------------------------------------------------------------------------------------------------------------	|
    | Comma-separated 	| _whitelist 	| character, type, traits, effects, status 	| Permits Objects the access to these properties if held.                                                                                   	|
    | Dot-separated   	| _whitelist 	| character.type.traits.effects.status     	| Non-wildcarded dot-separated paths function the same as comma-separated values.                                                           	|
    | Wildcarded      	| _whitelist 	| traits.positive/*                        	| Permits Objects access to properties that include **and** derive from `traits.positive` e.g `traits.positive.buffs` and `traits.positive.negative.disease` 	|

    * **Notice!** Only use a single `_whitelist` entry at a time!
    *   Comma-separated, dot-separated, and [[wildcarded|Wildcard]] values *can* be utilized simultaneously within the same entry.
    </details>
* Properties of an [[Object|Objects]] remain invisible unless contained within the whitelist or a [[contextual synonym|Synonyms]]