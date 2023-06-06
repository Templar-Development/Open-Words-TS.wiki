# Parser

`WordsDict`, `LatinAddons`, `Stems`, `Uniques`, `Inflects` and `English`, are all imported here. `Stems` and `Inflects` endings, are both sorted by length, for parsing purposes.

## Parse Line (public):

Requires: `line` (string of text to be translated)
<br>
Requires: `direction` (lte for Latin to English, etl for English to Latin)
<br>
Requires: `formatted` (boolean for whether of not output is formatted)
<br>
Returns: `out` (list of definitions)

First the `parseLine` method creates an `out` object. Then it sanitizes the `line` using the `sanitize` method from the formatter. Then the `line` is split into individual words, and pushed to a new object called `words`. Then for every `word` in `words`, the `parse` method is called, and `word`, `direction`, and `formatted` are passed in. The output is then pushed to `out`. After all the words have been parsed, `out` is returned as the final output.

## Parse (private):

Requires: `inputString` (a single word to be translated)
<br>
Requires: `direction` (lte for Latin to English, etl for English to Latin)
<br>
Requires: `formatted` (boolean for whether of not output is formatted)
<br>
Returns: `out` (list of definitions)

The `parse` method, gets the definition of a word. If the `direction` is `lte`, `latinToEnglish` method from the `LatinToEnglish` class is called, and the `inputString` is passed in. If the `direction` is `etl`, the `englishToLatin` method from the `EnglishToLatin` class is called, and the `inputString` is passed in. The output from those methods is set to `out`. Then if `formatted` is true, the `formatOutput` method from the `Formatter` class is called, and `out` is passed in, and then is overridden by the formatted output. Then an object is returned, with a property `word` set to `inputString`, and `defs`, set to `out`.
