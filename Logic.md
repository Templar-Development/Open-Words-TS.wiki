# Translation

The `parseLine` method takes a string of space-separated words, and a direction paramiter, `lte` for latin to english, or `etl` for english to latin. Then it splits the words list into individual words, and calls the `parse` method for each word. The `parse` method takes a single word and direction as input, then calls the respective function for each direction, `latinToEnglish` or `englishToLatin`. The result is returned from the translation functions. The `parse` method then determines if the the result should be formated, and then returns an object containing the original word and its translation.

## Latin to English

The `latinToEnglish` method is called by the `parse` method and is responsible for finding the English translation of a given Latin word. It first splits the input text into a stem and any enclitics (small words attached to the end of a word). Then checks if the word is in the list of unique words (i.e., words that don't follow standard inflectional patterns), and returns the English definition if it is. If the word is not in the list of unique words, it calls the `findForms` method to find the inflected forms of the word and look them up in the `WordsDict`. If no match is found, and the word starts with `i`, it will be replaced with `j` and searched again. After all word lookups are complete, the `onlyRomanDigits` method, from tricks is used, if true, the word is converted to a number with the `evaluateRomanNumeral` method, from tricks, the result is formatted and pushed to `out`.

The `findForms` method takes a Latin word as input and attempts to find all of its inflected forms by appending various Latin endings to the word. It first looks up the Latin endings that match the end of the input word in the `Inflects` data structure. It then searches for Latin stems in the `Stems` data structure that match the remaining part of the word after removing the matched ending. It generates all possible combinations of stems and endings and looks them up in the `WordsDict`. If no matches are found, it calls the `reduce` method to remove suffixes from the input word and try again.

The `reduce` method attempts to remove Latin suffixes from the input word and recursively call the `findForms` method until it finds a match or cannot reduce the word any further.

Finally, the `parse` method formats the output (`out`) object by calling the `Formatter` class's `formatOutput` method if the `formatted` parameter is true, and returns an object containing the original Latin word and its English definition.

## English to Latin

The `englishToLatin` method is called by the `parse` method and is responsible for finding the Latin translation of a given English word. It first checks if the word is in the `senses` from the list of `unique` words (i.e., words that don't follow standard inflectional patterns), and returns the Latin word and definition as the translation if it is. If the word is not in the list of unique words, it calls the `lookupWord` method.

The `lookupWord` method takes an English word as input and attempts to find the Latin translation of the word by looking up the word in the `senses` of `WordsDict`. When a deffinition with the word is found, it along with the Latin word are added to the output object.

**NOTE:** Formating this is not yet supported

# Formatting

After the `parse` method has found the information on the requested word, it calls the `Formatter` class's `formatOutput` method to format the output. The `formatOutput` method takes the output object from the `parse` method and formats it to make it more readable.

## Format Output

The `formatOutput` method takes two parameters: `out`, which represents the array of words to format, and `type`, which is an optional string parameter that defaults to "condensed". The method iterates over each word in the `out` array, creates a new object representing the word in the new format, and pushes it into a new array called `newOut`. The new object has three properties: `orth`, `senses`, and `infls`.

The `orth` property is an array of strings representing the different parts of the word (e.g. root, prefix, suffix). The `senses` property is an array of objects that represent the different meanings of the word. Finally, the `infls` property is an array of objects representing the different inflected forms of the word (e.g. plural, past tense, present participle).

If the input word has inflected forms associated with it, the function formats the inflected forms and pushes them into the `infls` property of the new object. Otherwise, it creates a default inflected form based on the part of speech of the word.

## Format Morph

The `formatMorph` function takes an object representing a word in the new format and formats the `infls` property to be more useful and relevant. For each inflected form in the `infls` array, the function translates the `form` property into a more human-readable format and sets the `pos` property to the part of speech of the word. It also translates the `pos` property from a two-letter code to a more human-readable string.

## Format Form

The `formatForm` function takes two parameters: `form`, which represents the inflected form of the word, and `pos`, which represents the part of speech of the word. The function returns an object representing the inflected form of the word in a more useful and relevant format. The format of the returned object depends on the part of speech of the word. If the word is a noun, pronoun, adjective, or number, the function returns an object with properties `declension`, `number`, and `gender`. If the word is a verb, the function returns an object with properties `person`, `number`, `mood`, `voice`, and `tense`. If the word is a participle, the function returns an object with properties `declension`, `number`, `gender`, `tense`, and `voice`. If the word is not a noun, pronoun, adjective, number, verb, or participle, the function returns an object with a single `form` property that contains the inflected form of the word as a string. The function uses helper functions `transDeclensions`, `transNumber`, `transGender`, `transTense`, and `transVoice` to translate the two-letter codes used in the inflected forms into more human-readable strings.

## Remove Duplicate Infls

Different `word id's` (wid) can have the same infls, after being formatted, infls no longer contain wid's, so the duplicate infls serve no purpose. `removeDuplicateInfls` goes through the output and removes duplicate infls.

# Tricks

Tricks is a collection of functions that are used to help with the translation process. All methods convert inputs to lowercase before processing.

## Is A Vowel

The `isAVowel` method checks if the input character (only takes 1), is a vowel. It returns true if it is, and false if it is not.

## Is A Roman Digit

The `isARomanDigit` method checks if the input character (only takes 1), is a roman digit. It returns true if it is, and false if it is not.

## Roman Digit To Number

The `romanDigitToNumber` method takes a roman digit as input and returns the corresponding number. Possibl inputs are: `I`, `V`, `X`, `L`, `C`, `D`, `M`. If the input is not a roman digit, the method returns 0.

## Only Roman Digits

The `onlyRomanDigits` method takes a string as input and returns true if the string only contains roman digits, and false if it contains any other characters.

## Evaluate Roman Numerals

The `evaluateRomanNumerals` method evaluates a Roman numeral string and returns its equivalent decimal value as a number. The method takes a single parameter, `text`, which is the Roman numeral string to be evaluated.

The method starts by initializing a `total` variable to 0 and converts the `text` parameter to uppercase to ensure that all characters in the string are in uppercase for consistent processing. It also initializes a `currentNumeral` variable with the length of the Roman numeral string minus 1.

The method checks if the Roman numeral string contains only valid Roman numerals by calling the `onlyRomanDigits` method. If any invalid characters are found, the method returns 0.

The method then enters a while loop that evaluates each Roman numeral character in the string from right to left. It follows the standard rules of converting Roman numerals to decimal, adding the value of each numeral to the `total` variable.

The method checks each numeral character's position and applies the appropriate rules for converting that numeral to decimal. For example, if the character is `I`, it checks if it is legal in the ones position, and if so, it adds 1 to the `total` variable. If the character is `V`, it checks if it is legal in the ones position, and if so, it adds 5 to the `total` variable.

If a numeral character is invalid for its position, the method returns 0. If a numeral character is legal but has already been counted too many times, the method returns 0.

After each numeral character is evaluated, the `currentNumeral` variable is decremented to move to the next character in the string. If the `currentNumeral` variable becomes less than 0, the loop exits, and the method returns the final `total` value.

<details>
<summary>Roman numeral conversion rules</summary>

## Roman numeral conversion rules

Numerals in a string are added: CC = 200 ; CCX = 210.
One numeral to the left of a larger numeral is subtracted: IX = 9 ; XL = 40.

Subtract only a single letter from a single numeral.
VIII for 8, not IIX; 19 is XIX, not IXX.

Subtract only powers of ten (I, X, or C, but not V or L or D).
Not VL for 45, but XLV; not LD for 450, but CDL.

Don't subtract a number from one more than 10 times greater.
Only subtract I from V or X; only X from L or C
Not IL for 49, but XLIX; MIM is illegal.

Only if any numeral preceding is at least 10 times greater.
Not VIX for 14, but XIV
Not IIX, but VIII
Only if any numeral following is smaller
Not XCL for 140, but CXL

### Legal in Ones Position

I
II
III
IIII 
IV
V
VI
VII
VIII
VIII 
IX


### Legal in Tens Position

X
XX
XXX
XXXX 
XL
L
LX
LXX
LXXX
LXXXX 
XC

</details>