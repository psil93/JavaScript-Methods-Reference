# JavaScript-Methods-Reference
# JavaScript Methods Reference

A practical reference for **String**, **Array**, and **Object** methods in modern JavaScript.

- Top-level sections are collapsible.
- Every method is collapsible.
- Each method includes:
  - brief description
  - arguments
  - how it works
  - example
  - common real-world use cases

---

<details>
<summary><strong>String methods</strong></summary>

## Static methods

<details>
<summary><code>String.fromCharCode(...codes)</code> — Create a string from UTF-16 code units.</summary>

- **Type:** Static
- **Arguments:**
  - `...codes` — required, one or more UTF-16 code unit numbers.
- **How it works:** Converts numeric UTF-16 code units into a string.
- **Example:**
  ```js
  String.fromCharCode(72, 105); // "Hi"
  ```
- **Used for:** Low-level character generation, old encoding utilities.
</details>

<details>
<summary><code>String.fromCodePoint(...codePoints)</code> — Create a string from Unicode code points.</summary>

- **Type:** Static
- **Arguments:**
  - `...codePoints` — required, one or more Unicode code points.
- **How it works:** Similar to `fromCharCode`, but handles full Unicode correctly, including emoji.
- **Example:**
  ```js
  String.fromCodePoint(0x1F600); // "😀"
  ```
- **Used for:** Unicode-safe string generation.
</details>

<details>
<summary><code>String.raw(strings, ...values)</code> — Build a raw string from a template literal-like input.</summary>

- **Type:** Static
- **Arguments:**
  - `strings` — required, usually a template literal raw array.
  - `...values` — optional inserted values.
- **How it works:** Returns the raw, unescaped form of a template string.
- **Example:**
  ```js
  String.raw`line1\nline2`; // "line1\\nline2"
  ```
- **Used for:** Regex building, file paths, raw output.
</details>

## Instance methods

<details>
<summary><code>str.at(index)</code> — Get the character at an index, supports negative indexes.</summary>

- **Arguments:**
  - `index` — required.
- **How it works:** Returns the character at the given position; negative values count from the end.
- **Example:**
  ```js
  "hello".at(1);   // "e"
  "hello".at(-1);  // "o"
  ```
- **Used for:** Cleaner last-character access.
</details>

<details>
<summary><code>str.charAt(index)</code> — Get the character at an index.</summary>

- **Arguments:**
  - `index` — required.
- **How it works:** Returns a one-character string at `index`.
- **Example:**
  ```js
  "hello".charAt(0); // "h"
  ```
- **Used for:** Basic indexed access in older code.
</details>

<details>
<summary><code>str.charCodeAt(index)</code> — Get UTF-16 code unit at an index.</summary>

- **Arguments:**
  - `index` — required.
- **How it works:** Returns the numeric UTF-16 code unit for the character.
- **Example:**
  ```js
  "A".charCodeAt(0); // 65
  ```
- **Used for:** Encoding utilities, sorting tricks, low-level text processing.
</details>

<details>
<summary><code>str.codePointAt(index)</code> — Get Unicode code point at an index.</summary>

- **Arguments:**
  - `index` — required.
- **How it works:** Returns full Unicode code point, useful for emoji and non-BMP characters.
- **Example:**
  ```js
  "😀".codePointAt(0); // 128512
  ```
- **Used for:** Unicode-safe text handling.
</details>

<details>
<summary><code>str.concat(...strings)</code> — Join strings together.</summary>

- **Arguments:**
  - `...strings` — required, one or more strings to append.
- **How it works:** Returns a new combined string.
- **Example:**
  ```js
  "Hello".concat(" ", "world"); // "Hello world"
  ```
- **Used for:** String building, though template literals are often cleaner.
</details>

<details>
<summary><code>str.endsWith(searchString, endPosition?)</code> — Check whether a string ends with a given substring.</summary>

- **Arguments:**
  - `searchString` — required.
  - `endPosition` — optional.
- **How it works:** Returns `true` if the string ends with the target text.
- **Example:**
  ```js
  "report.pdf".endsWith(".pdf"); // true
  ```
- **Used for:** File extension checks, suffix validation.
</details>

<details>
<summary><code>str.includes(searchString, position?)</code> — Check whether a string contains text.</summary>

- **Arguments:**
  - `searchString` — required.
  - `position` — optional start index.
- **How it works:** Returns `true` if the substring is found.
- **Example:**
  ```js
  "hello world".includes("world"); // true
  ```
- **Used for:** Search filters, text checks, validation.
</details>

<details>
<summary><code>str.indexOf(searchValue, fromIndex?)</code> — Find first index of a substring.</summary>

- **Arguments:**
  - `searchValue` — required.
  - `fromIndex` — optional.
- **How it works:** Returns the first matching index or `-1`.
- **Example:**
  ```js
  "abcd@email.com".indexOf("@"); // 4
  ```
- **Used for:** Parsing emails, delimiters, quick substring search.
</details>

<details>
<summary><code>str.lastIndexOf(searchValue, fromIndex?)</code> — Find last index of a substring.</summary>

- **Arguments:**
  - `searchValue` — required.
  - `fromIndex` — optional.
- **How it works:** Searches from the end and returns the last matching index.
- **Example:**
  ```js
  "a-b-c-d".lastIndexOf("-"); // 5
  ```
- **Used for:** File paths, extensions, final separator lookup.
</details>

<details>
<summary><code>str.localeCompare(compareString, locales?, options?)</code> — Compare strings using locale rules.</summary>

- **Arguments:**
  - `compareString` — required.
  - `locales` — optional.
  - `options` — optional.
- **How it works:** Returns a negative, zero, or positive number based on sort order.
- **Example:**
  ```js
  "ä".localeCompare("z", "de"); 
  ```
- **Used for:** User-facing alphabetical sorting.
</details>

<details>
<summary><code>str.match(regexp)</code> — Match a string against a regex.</summary>

- **Arguments:**
  - `regexp` — required, regex or compatible object.
- **How it works:** Returns match data or `null`.
- **Example:**
  ```js
  "abc123".match(/\d+/); // ["123"]
  ```
- **Used for:** Validation, extraction, parsing.
</details>

<details>
<summary><code>str.matchAll(regexp)</code> — Get all regex matches as an iterator.</summary>

- **Arguments:**
  - `regexp` — required, usually with `g` flag.
- **How it works:** Returns an iterator over all matches including capture groups.
- **Example:**
  ```js
  [..."a1 b2".matchAll(/([a-z])(\d)/g)];
  ```
- **Used for:** Advanced parsing and collecting repeated matches.
</details>

<details>
<summary><code>str.normalize(form?)</code> — Normalize Unicode text.</summary>

- **Arguments:**
  - `form` — optional, such as `"NFC"` or `"NFD"`.
- **How it works:** Makes visually identical Unicode strings use a consistent representation.
- **Example:**
  ```js
  "é".normalize("NFC");
  ```
- **Used for:** Search, comparisons, imported text cleanup.
</details>

<details>
<summary><code>str.padEnd(targetLength, padString?)</code> — Pad the end of a string.</summary>

- **Arguments:**
  - `targetLength` — required.
  - `padString` — optional.
- **How it works:** Adds characters until the string reaches the target length.
- **Example:**
  ```js
  "5".padEnd(3, "0"); // "500"
  ```
- **Used for:** Formatting codes, table-like output.
</details>

<details>
<summary><code>str.padStart(targetLength, padString?)</code> — Pad the start of a string.</summary>

- **Arguments:**
  - `targetLength` — required.
  - `padString` — optional.
- **How it works:** Adds characters at the beginning until the string reaches the target length.
- **Example:**
  ```js
  "5".padStart(3, "0"); // "005"
  ```
- **Used for:** IDs, dates, numeric formatting.
</details>

<details>
<summary><code>str.repeat(count)</code> — Repeat a string multiple times.</summary>

- **Arguments:**
  - `count` — required.
- **How it works:** Returns a new string repeated `count` times.
- **Example:**
  ```js
  "ha".repeat(3); // "hahaha"
  ```
- **Used for:** Formatting, separators, quick generation.
</details>

<details>
<summary><code>str.replace(pattern, replacement)</code> — Replace first match.</summary>

- **Arguments:**
  - `pattern` — required, string or regex.
  - `replacement` — required, string or function.
- **How it works:** Replaces the first matching substring.
- **Example:**
  ```js
  "hello world".replace("world", "JS"); // "hello JS"
  ```
- **Used for:** Cleanup, templating, text normalization.
</details>

<details>
<summary><code>str.replaceAll(pattern, replacement)</code> — Replace all matches.</summary>

- **Arguments:**
  - `pattern` — required.
  - `replacement` — required.
- **How it works:** Replaces every match, not just the first.
- **Example:**
  ```js
  "a-b-c".replaceAll("-", "/"); // "a/b/c"
  ```
- **Used for:** Bulk cleanup, slug generation, normalization.
</details>

<details>
<summary><code>str.search(regexp)</code> — Find index of regex match.</summary>

- **Arguments:**
  - `regexp` — required.
- **How it works:** Returns index of first regex match or `-1`.
- **Example:**
  ```js
  "abc123".search(/\d/); // 3
  ```
- **Used for:** Pattern existence checks.
</details>

<details>
<summary><code>str.slice(start, end?)</code> — Extract part of a string.</summary>

- **Arguments:**
  - `start` — required.
  - `end` — optional.
- **How it works:** Returns a substring from `start` to before `end`. Supports negatives.
- **Example:**
  ```js
  "JavaScript".slice(4, 10); // "Script"
  ```
- **Used for:** Parsing prefixes, suffixes, chunks of text.
</details>

<details>
<summary><code>str.split(separator?, limit?)</code> — Split a string into an array.</summary>

- **Arguments:**
  - `separator` — optional.
  - `limit` — optional.
- **How it works:** Breaks the string into pieces based on the separator.
- **Example:**
  ```js
  "a,b,c".split(","); // ["a", "b", "c"]
  ```
- **Used for:** CSV-like parsing, tokens, word extraction.
</details>

<details>
<summary><code>str.startsWith(searchString, position?)</code> — Check whether a string starts with text.</summary>

- **Arguments:**
  - `searchString` — required.
  - `position` — optional.
- **How it works:** Returns `true` if the string starts with the given substring.
- **Example:**
  ```js
  "https://site.com".startsWith("https://"); // true
  ```
- **Used for:** Protocol checks, prefix validation.
</details>

<details>
<summary><code>str.substring(indexStart, indexEnd?)</code> — Get part of a string between indexes.</summary>

- **Arguments:**
  - `indexStart` — required.
  - `indexEnd` — optional.
- **How it works:** Returns the section between two indexes. Does not support negative indexes like `slice`.
- **Example:**
  ```js
  "hello".substring(1, 4); // "ell"
  ```
- **Used for:** Basic substring extraction.
</details>

<details>
<summary><code>str.toLocaleLowerCase(locales?)</code> — Locale-aware lowercase conversion.</summary>

- **Arguments:**
  - `locales` — optional.
- **How it works:** Converts to lowercase using locale-specific rules.
- **Example:**
  ```js
  "İ".toLocaleLowerCase("tr");
  ```
- **Used for:** Internationalized text handling.
</details>

<details>
<summary><code>str.toLocaleUpperCase(locales?)</code> — Locale-aware uppercase conversion.</summary>

- **Arguments:**
  - `locales` — optional.
- **How it works:** Converts to uppercase using locale-specific rules.
- **Example:**
  ```js
  "i".toLocaleUpperCase("tr");
  ```
- **Used for:** Internationalized formatting.
</details>

<details>
<summary><code>str.toLowerCase()</code> — Convert string to lowercase.</summary>

- **Arguments:** None.
- **How it works:** Returns a lowercase copy.
- **Example:**
  ```js
  "HELLO".toLowerCase(); // "hello"
  ```
- **Used for:** Case-insensitive search and normalization.
</details>

<details>
<summary><code>str.toString()</code> — Return string primitive/string value.</summary>

- **Arguments:** None.
- **How it works:** Returns the string representation.
- **Example:**
  ```js
  "hello".toString(); // "hello"
  ```
- **Used for:** Rarely needed directly.
</details>

<details>
<summary><code>str.toUpperCase()</code> — Convert string to uppercase.</summary>

- **Arguments:** None.
- **How it works:** Returns an uppercase copy.
- **Example:**
  ```js
  "hello".toUpperCase(); // "HELLO"
  ```
- **Used for:** Labels, normalization, display formatting.
</details>

<details>
<summary><code>str.trim()</code> — Remove whitespace from both ends.</summary>

- **Arguments:** None.
- **How it works:** Removes surrounding whitespace.
- **Example:**
  ```js
  "  hi  ".trim(); // "hi"
  ```
- **Used for:** Form input cleanup.
</details>

<details>
<summary><code>str.trimStart()</code> — Remove whitespace from the start.</summary>

- **Arguments:** None.
- **How it works:** Removes leading whitespace.
- **Example:**
  ```js
  "  hi".trimStart(); // "hi"
  ```
- **Used for:** Imported text cleanup.
</details>

<details>
<summary><code>str.trimEnd()</code> — Remove whitespace from the end.</summary>

- **Arguments:** None.
- **How it works:** Removes trailing whitespace.
- **Example:**
  ```js
  "hi  ".trimEnd(); // "hi"
  ```
- **Used for:** File/input cleanup, formatting.
</details>

<details>
<summary><code>str.valueOf()</code> — Return primitive string value.</summary>

- **Arguments:** None.
- **How it works:** Returns the primitive string value.
- **Example:**
  ```js
  new String("hi").valueOf(); // "hi"
  ```
- **Used for:** Rare edge cases with `String` objects.
</details>

<details>
<summary><code>str.isWellFormed()</code> — Check if string is well-formed Unicode.</summary>

- **Arguments:** None.
- **How it works:** Returns `true` if the string contains no lone surrogates.
- **Example:**
  ```js
  "abc".isWellFormed(); // true
  ```
- **Used for:** Unicode validation in systems handling external text.
</details>

<details>
<summary><code>str.toWellFormed()</code> — Convert malformed Unicode string to well-formed.</summary>

- **Arguments:** None.
- **How it works:** Replaces lone surrogates with the replacement character.
- **Example:**
  ```js
  "abc".toWellFormed();
  ```
- **Used for:** Sanitizing imported Unicode text.
</details>

## Legacy aliases / deprecated string methods

<details>
<summary><code>str.substr(start, length?)</code> — Legacy substring method.</summary>

- **Arguments:**
  - `start` — required.
  - `length` — optional.
- **How it works:** Returns part of a string from `start` for `length` characters.
- **Example:**
  ```js
  "hello".substr(1, 3); // "ell"
  ```
- **Used for:** Legacy code only; prefer `slice`.
</details>

<details>
<summary><code>str.trimLeft()</code> — Alias of <code>trimStart()</code>.</summary>

- **Used for:** Legacy code. Prefer `trimStart()`.
</details>

<details>
<summary><code>str.trimRight()</code> — Alias of <code>trimEnd()</code>.</summary>

- **Used for:** Legacy code. Prefer `trimEnd()`.
</details>

## Deprecated HTML wrapper methods

<details><summary><code>str.anchor(name)</code> — Deprecated HTML wrapper.</summary>

- **How it works:** Returns a string wrapped in HTML anchor markup.
- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.big()</code> — Deprecated HTML wrapper.</summary>

- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.blink()</code> — Deprecated HTML wrapper.</summary>

- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.bold()</code> — Deprecated HTML wrapper.</summary>

- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.fixed()</code> — Deprecated HTML wrapper.</summary>

- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.fontcolor(color)</code> — Deprecated HTML wrapper.</summary>

- **Arguments:**
  - `color` — required.
- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.fontsize(size)</code> — Deprecated HTML wrapper.</summary>

- **Arguments:**
  - `size` — required.
- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.italics()</code> — Deprecated HTML wrapper.</summary>

- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.link(url)</code> — Deprecated HTML wrapper.</summary>

- **Arguments:**
  - `url` — required.
- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.small()</code> — Deprecated HTML wrapper.</summary>

- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.strike()</code> — Deprecated HTML wrapper.</summary>

- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.sub()</code> — Deprecated HTML wrapper.</summary>

- **Used for:** Old browser-era code only.
</details>

<details><summary><code>str.sup()</code> — Deprecated HTML wrapper.</summary>

- **Used for:** Old browser-era code only.
</details>

</details>

---

<details>
<summary><strong>Array methods</strong></summary>

## Static methods

<details>
<summary><code>Array.from(arrayLike, mapFn?, thisArg?)</code> — Create an array from iterable or array-like input.</summary>

- **Arguments:**
  - `arrayLike` — required.
  - `mapFn` — optional.
  - `thisArg` — optional.
- **How it works:** Converts strings, sets, node lists, and similar inputs into real arrays.
- **Example:**
  ```js
  Array.from("hello"); // ["h", "e", "l", "l", "o"]
  ```
- **Used for:** Converting iterable values to arrays.
</details>

<details>
<summary><code>Array.isArray(value)</code> — Check whether a value is an array.</summary>

- **Arguments:**
  - `value` — required.
- **How it works:** Returns `true` only for real arrays.
- **Example:**
  ```js
  Array.isArray(); // true[1][2][3]
  ```
- **Used for:** Type checks in utilities and validation.
</details>

<details>
<summary><code>Array.of(...elements)</code> — Create an array from arguments.</summary>

- **Arguments:**
  - `...elements` — optional.
- **How it works:** Creates an array from the provided arguments.
- **Example:**
  ```js
  Array.of(3); //[3]
  ```
- **Used for:** Explicit array creation.
</details>

## Instance methods

<details>
<summary><code>arr.at(index)</code> — Get element by index, supports negatives.</summary>

- **Arguments:**
  - `index` — required.
- **How it works:** Returns the element at the given position.
- **Example:**
  ```js
 .at(-1); // 30[4][5][6]
  ```
- **Used for:** Last-item access without `arr[arr.length - 1]`.
</details>

<details>
<summary><code>arr.concat(...values)</code> — Merge arrays/values into a new array.</summary>

- **Arguments:**
  - `...values` — required.
- **How it works:** Returns a new combined array without mutating the original.
- **Example:**
  ```js
 .concat(); //[2][7][1][3]
  ```
- **Used for:** Non-mutating merges.
</details>

<details>
<summary><code>arr.copyWithin(target, start, end?)</code> — Copy part of an array to another location in the same array.</summary>

- **Arguments:**
  - `target` — required.
  - `start` — required.
  - `end` — optional.
- **How it works:** Copies a slice internally, mutating the array.
- **Example:**
  ```js
 .copyWithin(1, 2); //[7][1][2][3]
  ```
- **Used for:** Rare low-level in-place manipulation.
</details>

<details>
<summary><code>arr.entries()</code> — Return iterator of <code>[index, value]</code> pairs.</summary>

- **Arguments:** None.
- **How it works:** Returns an iterator you can loop over.
- **Example:**
  ```js
  for (const [i, v] of ["a", "b"].entries()) {
    console.log(i, v);
  }
  ```
- **Used for:** Indexed iteration with `for...of`.
</details>

<details>
<summary><code>arr.every(callbackFn, thisArg?)</code> — Test whether all elements pass a condition.</summary>

- **Arguments:**
  - `callbackFn(element, index, array)` — required.
  - `thisArg` — optional.
- **How it works:** Returns `true` only if every item passes.
- **Example:**
  ```js
 .every(n => n % 2 === 0); // true[8][2][7]
  ```
- **Used for:** Validation and rules checking.
</details>

<details>
<summary><code>arr.fill(value, start?, end?)</code> — Fill part or all of an array with one value.</summary>

- **Arguments:**
  - `value` — required.
  - `start` — optional.
  - `end` — optional.
- **How it works:** Mutates the array by filling positions with the given value.
- **Example:**
  ```js
  new Array(3).fill(0); // 
  ```
- **Used for:** Initialization.
</details>

<details>
<summary><code>arr.filter(callbackFn, thisArg?)</code> — Keep only matching elements.</summary>

- **Arguments:**
  - `callbackFn(element, index, array)` — required.
  - `thisArg` — optional.
- **How it works:** Returns a new array of elements for which the callback returns truthy.
- **Example:**
  ```js
 .filter(n => n % 2 === 0); //[1][2][3][7]
  ```
- **Used for:** Search results, cleanup, validation.
</details>

<details>
<summary><code>arr.find(callbackFn, thisArg?)</code> — Return first matching element.</summary>

- **Arguments:**
  - `callbackFn` — required.
  - `thisArg` — optional.
- **How it works:** Returns the first matching element or `undefined`.
- **Example:**
  ```js
  users.find(u => u.id === 42);
  ```
- **Used for:** Lookup by ID or condition.
</details>

<details>
<summary><code>arr.findIndex(callbackFn, thisArg?)</code> — Return index of first matching element.</summary>

- **Arguments:**
  - `callbackFn` — required.
  - `thisArg` — optional.
- **How it works:** Returns matching index or `-1`.
- **Example:**
  ```js
 .findIndex(n => n > 9); // 1[9][10][4]
  ```
- **Used for:** Update/remove by rule.
</details>

<details>
<summary><code>arr.findLast(callbackFn, thisArg?)</code> — Return last matching element.</summary>

- **Arguments:**
  - `callbackFn` — required.
  - `thisArg` — optional.
- **How it works:** Searches from the end.
- **Example:**
  ```js
 .findLast(n => n === 2); // 2[2][3][1]
  ```
- **Used for:** Most recent matching event/state.
</details>

<details>
<summary><code>arr.findLastIndex(callbackFn, thisArg?)</code> — Return index of last matching element.</summary>

- **Arguments:**
  - `callbackFn` — required.
  - `thisArg` — optional.
- **How it works:** Searches backward and returns the last matching index.
- **Example:**
  ```js
 .findLastIndex(n => n === 2); // 3[3][1][2]
  ```
- **Used for:** Reverse lookup.
</details>

<details>
<summary><code>arr.flat(depth?)</code> — Flatten nested arrays.</summary>

- **Arguments:**
  - `depth` — optional, default `1`.
- **How it works:** Returns a new flattened array.
- **Example:**
  ```js
  [1, [2, ]].flat(2); //[1][2][3]
  ```
- **Used for:** Nested API data cleanup.
</details>

<details>
<summary><code>arr.flatMap(callbackFn, thisArg?)</code> — Map and flatten one level.</summary>

- **Arguments:**
  - `callbackFn` — required.
  - `thisArg` — optional.
- **How it works:** Equivalent to `map(...).flat(1)` but more efficient and clearer.
- **Example:**
  ```js
  ["a b", "c d"].flatMap(s => s.split(" ")); // ["a", "b", "c", "d"]
  ```
- **Used for:** Expanding items into multiple output items.
</details>

<details>
<summary><code>arr.forEach(callbackFn, thisArg?)</code> — Run a function for each element.</summary>

- **Arguments:**
  - `callbackFn` — required.
  - `thisArg` — optional.
- **How it works:** Executes side effects; returns `undefined`.
- **Example:**
  ```js
 .forEach(n => console.log(n));[2][3][1]
  ```
- **Used for:** Logging, DOM updates, side effects.
</details>

<details>
<summary><code>arr.includes(valueToFind, fromIndex?)</code> — Check whether an array contains a value.</summary>

- **Arguments:**
  - `valueToFind` — required.
  - `fromIndex` — optional.
- **How it works:** Returns `true` if the value exists.
- **Example:**
  ```js
  ["red", "blue"].includes("blue"); // true
  ```
- **Used for:** Simple existence checks.
</details>

<details>
<summary><code>arr.indexOf(searchElement, fromIndex?)</code> — Find first index of a value.</summary>

- **Arguments:**
  - `searchElement` — required.
  - `fromIndex` — optional.
- **How it works:** Returns first matching index or `-1`.
- **Example:**
  ```js
  ["a", "b", "c"].indexOf("b"); // 1
  ```
- **Used for:** Legacy lookup, conditional removal.
</details>

<details>
<summary><code>arr.join(separator?)</code> — Convert array to a string.</summary>

- **Arguments:**
  - `separator` — optional, default comma.
- **How it works:** Combines all elements into one string.
- **Example:**
  ```js
  ["Greens", "Corns", "Beans"].join(", "); // "Greens, Corns, Beans"
  ```
- **Used for:** Menus, CSV-ish output, UI labels.
</details>

<details>
<summary><code>arr.keys()</code> — Return iterator of indexes.</summary>

- **Arguments:** None.
- **How it works:** Returns an iterator over array indexes.
- **Example:**
  ```js
  [...["a", "b"].keys()]; //[1]
  ```
- **Used for:** Indexed loops and custom iterators.
</details>

<details>
<summary><code>arr.lastIndexOf(searchElement, fromIndex?)</code> — Find last index of a value.</summary>

- **Arguments:**
  - `searchElement` — required.
  - `fromIndex` — optional.
- **How it works:** Searches from the end.
- **Example:**
  ```js
 .lastIndexOf(1); // 2[2][1]
  ```
- **Used for:** Final occurrence lookup.
</details>

<details>
<summary><code>arr.map(callbackFn, thisArg?)</code> — Transform each item into a new array.</summary>

- **Arguments:**
  - `callbackFn` — required.
  - `thisArg` — optional.
- **How it works:** Returns a new array of transformed values.
- **Example:**
  ```js
 .map(n => n * 2); //[7][8][3][1][2]
  ```
- **Used for:** Rendering data, shaping API output, conversions.
</details>

<details>
<summary><code>arr.pop()</code> — Remove last element.</summary>

- **Arguments:** None.
- **How it works:** Mutates array and returns removed element.
- **Example:**
  ```js
  const a =;[3][1][2]
  a.pop(); // 3
  ```
- **Used for:** Stack behavior.
</details>

<details>
<summary><code>arr.push(...items)</code> — Add elements to the end.</summary>

- **Arguments:**
  - `...items` — required.
- **How it works:** Mutates array and returns new length.
- **Example:**
  ```js
  const a =;[1][2]
  a.push(3); // 3
  ```
- **Used for:** Queueing, collecting results.
</details>

<details>
<summary><code>arr.reduce(callbackFn, initialValue?)</code> — Reduce array to a single value.</summary>

- **Arguments:**
  - `callbackFn(accumulator, currentValue, index, array)` — required.
  - `initialValue` — optional but strongly recommended.
- **How it works:** Combines items into one final value.
- **Example:**
  ```js
 .reduce((sum, n) => sum + n, 0); // 6[3][2][1]
  ```
- **Used for:** Totals, grouping, object building.
</details>

<details>
<summary><code>arr.reduceRight(callbackFn, initialValue?)</code> — Reduce array from right to left.</summary>

- **Arguments:** Same as `reduce`.
- **How it works:** Like `reduce`, but starts from the end.
- **Example:**
  ```js
  ["a", "b", "c"].reduceRight((acc, ch) => acc + ch, ""); // "cba"
  ```
- **Used for:** Right-associative operations.
</details>

<details>
<summary><code>arr.reverse()</code> — Reverse the array in place.</summary>

- **Arguments:** None.
- **How it works:** Mutates the original array.
- **Example:**
  ```js
  const a =;[2][3][1]
  a.reverse(); //[3][1][2]
  ```
- **Used for:** Order reversal, latest-first display.
</details>

<details>
<summary><code>arr.shift()</code> — Remove first element.</summary>

- **Arguments:** None.
- **How it works:** Mutates array and returns removed element.
- **Example:**
  ```js
  const a =;[1][2][3]
  a.shift(); // 1
  ```
- **Used for:** Queue behavior.
</details>

<details>
<summary><code>arr.slice(start?, end?)</code> — Return a shallow copy of part of an array.</summary>

- **Arguments:**
  - `start` — optional.
  - `end` — optional.
- **How it works:** Returns a new array without mutating the original.
- **Example:**
  ```js
 .slice(1, 3); //[5][6][11][4]
  ```
- **Used for:** Cloning, pagination, extracting ranges.
</details>

<details>
<summary><code>arr.some(callbackFn, thisArg?)</code> — Check whether at least one element matches.</summary>

- **Arguments:**
  - `callbackFn` — required.
  - `thisArg` — optional.
- **How it works:** Returns `true` once any item passes.
- **Example:**
  ```js
 .some(n => n % 2 === 0); // true[7][3][1]
  ```
- **Used for:** Eligibility checks, quick detection.
</details>

<details>
<summary><code>arr.sort(compareFn?)</code> — Sort array in place.</summary>

- **Arguments:**
  - `compareFn(a, b)` — optional but usually needed for numbers/objects.
- **How it works:** Mutates the array and sorts items as strings by default.
- **Example:**
  ```js
 .sort((a, b) => a - b); //[4][9][2]
  ```
- **Used for:** Display ordering, ranking, tables.
</details>

<details>
<summary><code>arr.splice(start, deleteCount?, ...items)</code> — Add/remove elements anywhere in the array.</summary>

- **Arguments:**
  - `start` — required.
  - `deleteCount` — optional.
  - `...items` — optional items to insert.
- **How it works:** Mutates the array and returns removed elements.
- **Example:**
  ```js
  const colors = ["red", "blue"];
  colors.splice(1, 0, "green"); // []
  // colors => ["red", "green", "blue"]
  ```
- **Used for:** In-place insertions and removals.
</details>

<details>
<summary><code>arr.toLocaleString(locales?, options?)</code> — Localized string representation of array elements.</summary>

- **Arguments:**
  - `locales` — optional.
  - `options` — optional.
- **How it works:** Converts elements with locale-aware formatting.
- **Example:**
  ```js
  [123456.78, new Date()].toLocaleString();
  ```
- **Used for:** Display output, localized reports.
</details>

<details>
<summary><code>arr.toReversed()</code> — Return reversed copy without mutating.</summary>

- **Arguments:** None.
- **How it works:** Non-mutating version of `reverse`.
- **Example:**
  ```js
 .toReversed(); //[2][3][1]
  ```
- **Used for:** Immutable state updates.
</details>

<details>
<summary><code>arr.toSorted(compareFn?)</code> — Return sorted copy without mutating.</summary>

- **Arguments:**
  - `compareFn` — optional.
- **How it works:** Non-mutating version of `sort`.
- **Example:**
  ```js
 .toSorted(); //[3][1][2]
  ```
- **Used for:** React/state-safe sorting.
</details>

<details>
<summary><code>arr.toSpliced(start, deleteCount?, ...items)</code> — Return updated copy without mutating.</summary>

- **Arguments:** Same as `splice`.
- **How it works:** Immutable version of `splice`.
- **Example:**
  ```js
 .toSpliced(1, 1, 99); //[12][1][2][3]
  ```
- **Used for:** Immutable updates in UI state.
</details>

<details>
<summary><code>arr.toString()</code> — Return comma-separated string representation.</summary>

- **Arguments:** None.
- **How it works:** Similar to `join(",")`.
- **Example:**
  ```js
 .toString(); // "1,2,3"[1][2][3]
  ```
- **Used for:** Quick debug output.
</details>

<details>
<summary><code>arr.unshift(...items)</code> — Add items to the beginning.</summary>

- **Arguments:**
  - `...items` — required.
- **How it works:** Mutates array and returns new length.
- **Example:**
  ```js
  const a =;[2][3]
  a.unshift(1); // 3
  ```
- **Used for:** Front insertion, queue prep.
</details>

<details>
<summary><code>arr.values()</code> — Return iterator of values.</summary>

- **Arguments:** None.
- **How it works:** Returns an iterator over elements.
- **Example:**
  ```js
  [...["a", "b"].values()]; // ["a", "b"]
  ```
- **Used for:** Iterator-based processing.
</details>

<details>
<summary><code>arr.with(index, value)</code> — Return a copy with one element replaced.</summary>

- **Arguments:**
  - `index` — required.
  - `value` — required.
- **How it works:** Immutable replacement at a given index.
- **Example:**
  ```js
 .with(1, 99); //[6][5][12][4]
  ```
- **Used for:** State updates without mutation.
</details>

</details>

---

<details>
<summary><strong>Object methods</strong></summary>

## Static methods

<details>
<summary><code>Object.assign(target, ...sources)</code> — Copy enumerable properties from sources to target.</summary>

- **Arguments:**
  - `target` — required.
  - `...sources` — required.
- **How it works:** Mutates target by copying source properties onto it.
- **Example:**
  ```js
  Object.assign({ a: 1 }, { b: 2 }); // { a: 1, b: 2 }
  ```
- **Used for:** Shallow merges, defaults, cloning.
</details>

<details>
<summary><code>Object.create(proto, propertiesObject?)</code> — Create an object with a specific prototype.</summary>

- **Arguments:**
  - `proto` — required.
  - `propertiesObject` — optional.
- **How it works:** Creates a new object using the given prototype.
- **Example:**
  ```js
  const animal = { speaks: true };
  const dog = Object.create(animal);
  ```
- **Used for:** Prototype-based design.
</details>

<details>
<summary><code>Object.defineProperty(obj, prop, descriptor)</code> — Define or redefine one property.</summary>

- **Arguments:**
  - `obj` — required.
  - `prop` — required.
  - `descriptor` — required.
- **How it works:** Adds a property with explicit control over `value`, `writable`, `enumerable`, `configurable`, or getter/setter.
- **Example:**
  ```js
  const user = {};
  Object.defineProperty(user, "id", {
    value: 1,
    writable: false,
    enumerable: true
  });
  ```
- **Used for:** Framework internals, controlled properties.
</details>

<details>
<summary><code>Object.defineProperties(obj, props)</code> — Define multiple properties at once.</summary>

- **Arguments:**
  - `obj` — required.
  - `props` — required.
- **How it works:** Same idea as `defineProperty`, but for multiple properties.
- **Example:**
  ```js
  Object.defineProperties({}, {
    a: { value: 1, enumerable: true },
    b: { value: 2, enumerable: true }
  });
  ```
- **Used for:** Library and model setup.
</details>

<details>
<summary><code>Object.entries(obj)</code> — Get an array of <code>[key, value]</code> pairs.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Returns an array of enumerable own string-keyed entries.
- **Example:**
  ```js
  Object.entries({ a: 1, b: 2 }); // [["a", 1], ["b", 2]]
  ```
- **Used for:** Iteration, mapping, rendering key-value data.
</details>

<details>
<summary><code>Object.freeze(obj)</code> — Make an object immutable at the top level.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Prevents adding, removing, or changing properties at the top level.
- **Example:**
  ```js
  const settings = Object.freeze({ dark: true });
  ```
- **Used for:** Constants, config protection.
</details>

<details>
<summary><code>Object.fromEntries(iterable)</code> — Build an object from key-value pairs.</summary>

- **Arguments:**
  - `iterable` — required.
- **How it works:** Opposite of `Object.entries`.
- **Example:**
  ```js
  Object.fromEntries([["a", 1], ["b", 2]]); // { a: 1, b: 2 }
  ```
- **Used for:** Transforming entries back into objects.
</details>

<details>
<summary><code>Object.getOwnPropertyDescriptor(obj, prop)</code> — Get descriptor for one property.</summary>

- **Arguments:**
  - `obj` — required.
  - `prop` — required.
- **How it works:** Returns property metadata such as writability and enumerability.
- **Example:**
  ```js
  Object.getOwnPropertyDescriptor({ a: 1 }, "a");
  ```
- **Used for:** Reflection and debugging property behavior.
</details>

<details>
<summary><code>Object.getOwnPropertyDescriptors(obj)</code> — Get descriptors for all own properties.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Returns all property descriptors in one object.
- **Example:**
  ```js
  Object.getOwnPropertyDescriptors({ a: 1 });
  ```
- **Used for:** Deep cloning with descriptors, library internals.
</details>

<details>
<summary><code>Object.getOwnPropertyNames(obj)</code> — Get all own string property names.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Returns string-keyed own properties, enumerable or not.
- **Example:**
  ```js
  Object.getOwnPropertyNames({ a: 1 });
  ```
- **Used for:** Reflection and meta-programming.
</details>

<details>
<summary><code>Object.getOwnPropertySymbols(obj)</code> — Get own symbol properties.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Returns symbol-keyed own properties.
- **Example:**
  ```js
  const s = Symbol("x");
  const obj = { [s]: 1 };
  Object.getOwnPropertySymbols(obj); // [Symbol(x)]
  ```
- **Used for:** Symbol-based APIs.
</details>

<details>
<summary><code>Object.getPrototypeOf(obj)</code> — Get an object’s prototype.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Returns the prototype of the object.
- **Example:**
  ```js
  Object.getPrototypeOf([]);
  ```
- **Used for:** Inheritance checks, debugging.
</details>

<details>
<summary><code>Object.groupBy(items, callbackFn)</code> — Group iterable items into an object by key.</summary>

- **Arguments:**
  - `items` — required.
  - `callbackFn(item, index)` — required.
- **How it works:** Groups items by the string value returned from the callback.
- **Example:**
  ```js
  Object.groupBy(
    [{ type: "fruit", name: "apple" }, { type: "veg", name: "carrot" }],
    item => item.type
  );
  // { fruit: [...], veg: [...] }
  ```
- **Used for:** Reporting, categorization, dashboards.
</details>

<details>
<summary><code>Object.hasOwn(obj, prop)</code> — Check whether an object has its own property.</summary>

- **Arguments:**
  - `obj` — required.
  - `prop` — required.
- **How it works:** Safer alternative to `obj.hasOwnProperty(...)`.
- **Example:**
  ```js
  Object.hasOwn({ a: 1 }, "a"); // true
  ```
- **Used for:** Safe property checks.
</details>

<details>
<summary><code>Object.is(value1, value2)</code> — Compare two values with special edge-case handling.</summary>

- **Arguments:**
  - `value1` — required.
  - `value2` — required.
- **How it works:** Like strict equality, but treats `NaN` as equal to itself and distinguishes `+0` from `-0`.
- **Example:**
  ```js
  Object.is(NaN, NaN); // true
  ```
- **Used for:** Precise equality checks.
</details>

<details>
<summary><code>Object.isExtensible(obj)</code> — Check whether new properties can be added.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Returns `true` unless extensions were prevented.
- **Example:**
  ```js
  Object.isExtensible({}); // true
  ```
- **Used for:** Validation and internal safeguards.
</details>

<details>
<summary><code>Object.isFrozen(obj)</code> — Check whether an object is frozen.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Returns `true` if object is frozen.
- **Example:**
  ```js
  Object.isFrozen(Object.freeze({})); // true
  ```
- **Used for:** Immutability checks.
</details>

<details>
<summary><code>Object.isSealed(obj)</code> — Check whether an object is sealed.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Returns `true` if object is sealed.
- **Example:**
  ```js
  Object.isSealed(Object.seal({})); // true
  ```
- **Used for:** State protection checks.
</details>

<details>
<summary><code>Object.keys(obj)</code> — Get own enumerable property names.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Returns an array of keys.
- **Example:**
  ```js
  Object.keys({ a: 1, b: 2 }); // ["a", "b"]
  ```
- **Used for:** Loops, table rendering, validation.
</details>

<details>
<summary><code>Object.preventExtensions(obj)</code> — Prevent adding new properties.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Stops future property additions.
- **Example:**
  ```js
  const obj = {};
  Object.preventExtensions(obj);
  ```
- **Used for:** Locking object shape.
</details>

<details>
<summary><code>Object.seal(obj)</code> — Prevent adding/removing properties.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Seals object but existing writable values may still change.
- **Example:**
  ```js
  const obj = { a: 1 };
  Object.seal(obj);
  ```
- **Used for:** Shape stability.
</details>

<details>
<summary><code>Object.setPrototypeOf(obj, proto)</code> — Set an object’s prototype.</summary>

- **Arguments:**
  - `obj` — required.
  - `proto` — required.
- **How it works:** Changes the prototype chain.
- **Example:**
  ```js
  Object.setPrototypeOf(obj, newProto);
  ```
- **Used for:** Rare; mostly framework/meta work.
</details>

<details>
<summary><code>Object.values(obj)</code> — Get own enumerable property values.</summary>

- **Arguments:**
  - `obj` — required.
- **How it works:** Returns an array of values.
- **Example:**
  ```js
  Object.values({ a: 1, b: 2 }); //[1][2]
  ```
- **Used for:** Aggregation, display, totals.
</details>

## Prototype methods

<details>
<summary><code>obj.hasOwnProperty(prop)</code> — Check whether property belongs directly to the object.</summary>

- **Arguments:**
  - `prop` — required.
- **How it works:** Returns `true` for own properties, not inherited ones.
- **Example:**
  ```js
  ({ a: 1 }).hasOwnProperty("a"); // true
  ```
- **Used for:** Legacy own-property checks; prefer `Object.hasOwn`.
</details>

<details>
<summary><code>obj.isPrototypeOf(otherObj)</code> — Check prototype relationship.</summary>

- **Arguments:**
  - `otherObj` — required.
- **How it works:** Returns `true` if object exists in `otherObj`’s prototype chain.
- **Example:**
  ```js
  const animal = {};
  const dog = Object.create(animal);
  animal.isPrototypeOf(dog); // true
  ```
- **Used for:** Inheritance checks.
</details>

<details>
<summary><code>obj.propertyIsEnumerable(prop)</code> — Check if property is own and enumerable.</summary>

- **Arguments:**
  - `prop` — required.
- **How it works:** Returns `true` only if property is enumerable and owned.
- **Example:**
  ```js
  ({ a: 1 }).propertyIsEnumerable("a"); // true
  ```
- **Used for:** Reflection and serialization logic.
</details>

<details>
<summary><code>obj.toLocaleString()</code> — Return locale-sensitive string representation.</summary>

- **Arguments:** None.
- **How it works:** Usually delegates to `toString`, unless overridden.
- **Example:**
  ```js
  ({ a: 1 }).toLocaleString();
  ```
- **Used for:** Rare direct use; more common on Date/Number.
</details>

<details>
<summary><code>obj.toString()</code> — Return string tag/representation.</summary>

- **Arguments:** None.
- **How it works:** Default object string is often `"[object Object]"`.
- **Example:**
  ```js
  ({}).toString(); // "[object Object]"
  ```
- **Used for:** Debugging, type introspection in older patterns.
</details>

<details>
<summary><code>obj.valueOf()</code> — Return primitive value of the object.</summary>

- **Arguments:** None.
- **How it works:** For plain objects, usually returns the object itself.
- **Example:**
  ```js
  ({ a: 1 }).valueOf();
  ```
- **Used for:** Rare direct use.
</details>

## Legacy object methods / properties

<details>
<summary><code>obj.__defineGetter__(prop, fn)</code> — Legacy getter definition.</summary>

- **Used for:** Legacy code only; prefer `Object.defineProperty`.
</details>

<details>
<summary><code>obj.__defineSetter__(prop, fn)</code> — Legacy setter definition.</summary>

- **Used for:** Legacy code only; prefer `Object.defineProperty`.
</details>

<details>
<summary><code>obj.__lookupGetter__(prop)</code> — Legacy getter lookup.</summary>

- **Used for:** Legacy code only.
</details>

<details>
<summary><code>obj.__lookupSetter__(prop)</code> — Legacy setter lookup.</summary>

- **Used for:** Legacy code only.
</details>

<details>
<summary><code>obj.__proto__</code> — Legacy prototype accessor.</summary>

- **How it works:** Gets or sets prototype in many environments.
- **Used for:** Avoid in new code; prefer `Object.getPrototypeOf` / `Object.setPrototypeOf`.
</details>

</details>

---

## Notes

- Many methods return **new values** without mutating the original.
- Others mutate **in place**.
- For arrays, especially in UI frameworks, prefer non-mutating methods when updating state.
- For objects, most commonly used methods in real projects are:
  - `Object.keys`
  - `Object.values`
  - `Object.entries`
  - `Object.fromEntries`
  - `Object.assign`
  - `Object.hasOwn`
- For strings, the most common are:
  - `includes`
  - `slice`
  - `split`
  - `replace`
  - `replaceAll`
  - `trim`
  - `startsWith`
  - `endsWith`
- For arrays, the most common are:
  - `map`
  - `filter`
  - `find`
  - `some`
  - `every`
  - `reduce`
  - `includes`
  - `slice`
  - `splice`
  - `push`
  - `pop`
  - `join`
  - `sort`
