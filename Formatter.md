# Formatter

After the parsing process, the raw data is passed into the formatter. The formatter is responsible for converting the raw dictionary codes into more understandable English, as well ad condensing the data into a more parseable format.

## Sanitize (public):
Requires: `string` (any string)
<br>
Returns: `string` (sanitized string)

The `sanitize` method takes the given `string`, converts it to lowercase, removes any number, and other special characters, and additionally removes any duplicate, or trailing spaces. The method then returns the `sanitized` string.

## Format Output (public):
<!--TODO: Add type when implemented-->
Requires: `out` (parser output)
<br>
Returns: `cleanOutput` (formatted output)

<!--TODO: add a links to references-->

The `formatOutput` method takes the parsers output as input, and returns an output in a clean format. First the new format structure is created, for a word, the structure is as follows:

```javascript
{
    orth: [],
    senses: word["w"]["senses"],
    infls: []
}
```
The senses from the parser output cant be changed, so are copied to the new output. The program then process to format the `stems / inflections`. If the word has stems, the method iterates over each stem and collects the unique inflections. The collected inflections are stored in the `collectedInflList` array. Before adding an inflection to the list, the method checks if it is already present to avoid duplicates. If the inflection is not already in the list, it is added with properties for `stem`, `ending`, `pos`, and `form`. Finally, the collected inflections are added to the formatted structures, `infls` property. If the word does not have any `stems`, the `form` property of the `parser output` is assigned to `infls` property. This handles the case when there are no inflections associated with the word. After the new format structure is created, the `dictionary keys` need to be converted to human readable English. The `formatMorph` method is called to further format the morphological data of the word forms into a more useful output. As a result of multiple `word id's` (wid), duplicate inflection data can occur in the output, and must be removed with the `removeDuplicateInfls` method. Additionally, the dictionary contains blank lines, resulting in empty strings, which must be removed with the `removeEmptyStrings` method. Then the `structured output` is returned.

## Format Morph (private):
Requires `cleanOutput` (in formatting process)
<br>
Returns: `cleanOutput` (in formatting process)

Inflections contain dictionary keys, which are hard for humans to read, the `formatMorph` method, converts the keys to human readable English. first each `infls` `form` property is cleaned up with the `formatForm` method. Then with the dictionary key `pos` no longer needed, it can now be converted to English with the `formatPos` method. then the `cleanOutput` is returned.

**Note: to learn about helper function dict code translation see the Dict Code Translation page**

## Format Form (private):
Requires `cleanOutput` (in formatting process)
Requires `pos` (dict key pos)
<br>
Returns: `cleanOutput` (in formatting process)

The `formatForm` method formatting process is dependent on the part of speech of the word.

For `nouns`, `pronouns`, `adjectives`, and `numbers` (POS: N, PRON, ADJ, NUM), the form data is expected to be in the format `DECL NUMBER GENDER`. The method splits the form string by spaces and checks if it has three elements. If it does, the `cleanOutput` object is populated with properties for `declension`, `number`, and `gender`, which are obtained by translating the respective elements of the form array using helper functions. If the form array doesn't have three elements, the `cleanOutput` object simply includes a form property with the original form data.

For `verbs` (POS: V), the form data is expected to be in the format `TENSE VOICE MOOD PERSON NUMBER`. The method checks if the form string has a length of 22 characters. If it does, the `cleanOutput` object is populated with properties for `tense`, `voice`, `mood`, `person`, and `number`, which are obtained by slicing and translating the corresponding sections of the form string. If the form string doesn't have a length of 22 characters, the `cleanOutput` object includes a form property with the original form data.

For `participles` (POS: VPAR), the form data is expected to be in the format `DECL NUMBER GENDER TENSE VOICE`. The method checks if the form string has a length of 24 characters. If it does, the `cleanOutput` object is populated with properties for `declension`, `number`, `gender`, `tense`, and `voice`, which are obtained by slicing and translating the corresponding sections of the form string. If the form string doesn't have a length of 24 characters, the `cleanOutput` object includes a form property with the original form data.

For other parts of speech (POS: ADV, INTERJ, CONJ, PREP, X, P), the `cleanOutput` object includes a form property with the original form data.

If the part of speech is not recognized, the `cleanOutput` object includes a form property with the original form data.

Finally, the method returns the `cleanOutput` object.

**Note: to learn about helper function dict code translation see the Dict Code Translation page**

## Remove Duplicate Infls (private):
Requires `cleanOutput` (in formatting process)
<br>
Returns: `cleanOutput` (in formatting process)

The `removeDuplicateInfls` method iterates over each word and creates a new object with properties for orthography, senses, and inflections. Within the iteration, a `Map` called `inflMap` is used to keep track of unique inflections based on a generated key. The method then populates the `infls` property of the new object with the values from `inflMap`, effectively removing any duplicates. Finally, the new object is added to the `cleanOutput array`. The method returns the `cleanOutput` array, which contains the words with duplicate inflections removed.

## Remove Empty Strings (private):
Requires `cleanOutput` (in formatting proccess)
<br>
Returns: `cleanOutput` (formatted output)

The `removeEmptyStrings` methods, goes through every word in the `cleanOutput`, the orth list is filtered for empty strings. Then the `cleanOutput` is returned.
