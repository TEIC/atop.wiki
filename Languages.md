This was the outcome of a discussion between Council members and others relating to multilingual ODD-chaining:

* All transformations prior to the output of RNG or HTML at the end of the chain should preserve all language versions of gloss/desc/remarks, even those which are technically obsolete per their `@versionDate` attributes.

* A final rendering process should use elements in the specified docLang, EVEN THOSE WHICH ARE OUTDATED, in preference to English, but should fall back to English where nothing is available in the target language.

* If the chain originates with P5, then English is special, because it's the canonical language of the base schema. But I like Peter's suggestion that a language could/should be declared as canonical for a schema, and where no element exists in that language, and error could be raised.

Council Discussion:

`@targetLang` (not being useful, XSLT processing isn't supporting what it's supposed to be for: to output tags in another language: XSLT only works on glosses in `@targetLang`). What we use for that is altIdent usually. But should `@targetLang` be supported and worked on? Council discussion: Yes, it should.