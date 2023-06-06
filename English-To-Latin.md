# English To Latin

Requires: `english` (list of English word and their keys)
<br>
Requires: `wordsDict` (Latin dictionary)

## English To Latin (public):
Requires: `searchWord` (English word that should be found)
<br>
Returns: `out` (list of possible Latin equivalent words and defs)

First the `englishToLatin` method creates two empty objects, `listOfWords` and `out`. Then the `searchWord` is checked against the `orth` property of every word in the `english` dictionary. If the `orth` matches the `searchWord`, the data of the `orth` word (`orth`, `wid`, `pos`, `frequencyType`, `frequency`, `compound`, `semi`) is added to the `listOfWord`. Then the words are ordered by `true frequency` with the `weighWords` method. Then any duplicate words are removed using the `removeDuplicateWords` method. Addtionaly the `listOfWords` is cut down to the top 6 words, to limit output size. After that, `out` is set to the `listOfWords` returned from the `findEnglishWordDefs` method. Finally, `out` is returned.

## Weight Words (private):

Requires: `listOfWords` (list of discovered words)
<br>
Returns: `listOfWords` (list of discovered words weighed by frequency)

The `weighWords` method, is used to prioritize words in the output list. The `calculateTrueFrequency` method is used to find the `frequency` of the word, words with a higher frequency are placed higher in the list. After all the words are ordered, the list is returned.

## Remove Duplicate Words (private):

Requires: `listOfWords` (list of discovered words)
<br>
Returns: `listOfWords` (list of discovered words without duplicates)

The `removeDuplicateWords` method first creates an empty Map object called `entriesMap`. It then iterates over each entry in the input data array. For each entry, it calculates a unique `key` based on the `wid` property and the `true frequency` from the `calculateTrueFrequency` method. If the `entriesMap` does not already contain an entry with the same `key`, or if the existing entry has a lower `true frequency` value than the current entry, the current entry is added to the `entriesMap` with the `key` as its identifier. Finally, the method returns an array of the values in the `entriesMap`. This results in an array of unique entries with the lowest `true frequency` value for each `wid` value.

## Calculate True Frequency (private):

Requires: `word` (English word data)
<br>
Returns: `number` (true frequency)

The `calculateTrueFrequency` method, is used to determine that the definitions should be ordered in the output. The true frequency is calculated by taking the `frequency` of the word, adding it to its `compound` value, between 0 and 15, increasing the more pure the word is, and subtracting the `semi` value, whether or not, the meaning is set of by a semicolon in the definition. Then the calculated value is returned.

## Find English Word Definition (private):

Requires: `listOfWords` (list of discovered words)
<br>
Returns: `listOfWords` (list of discovered words with definitions)

The `findEnglishWordDefs` method, iterates over every word in `listOfWords`, then finds a word in `wordsDict` that has the same `id` as the `wid` of the current word from `listOfWords`. When a match is found, the Latin definition is added to the `listOfWords` as definition of the word. After all the words have been checked, the `listOfWords` with definitions is returned.
