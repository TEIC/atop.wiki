# ATOP Meeting Notes
Note that we _take_ notes on the [scratchpad](https://annuel2.framapad.org/p/tei-atop-2022-9tvr?lang=en), and then transfer them here.

- [ATOP Meeting Notes](#atop-meeting-notes)
  * [Meeting 2022-05-18](#meeting-2022-05-18)
  * [Meeting 2022-05-04](#meeting-2022-05-04)
  * [Meeting 2022-04-27](#meeting-2022-04-27)
  * [Meeting 2022-04-20](#meeting-2022-04-20)


## Meeting 2022-05-18

### ODD searches
* How many ODDs do we want that just include modules? None (other than those in Exemplars/ already)
* MH to continue at least with Category:Customization, if not project ODDs, too.
* HBS looked at repos with ".odd" files, and created a list of repos to look at later. She skipped those that were forks of TEI-C repos, or were a copy of tei_lite, or named “Old TEI”, etc.
* HBS plans to ask each repo if we can copy their ODD (despite the file, by definition, being open source) to be polite.
* SB wrote a draft to post to TEI-L, to which there were no objections.

### ODD test suite
* In addition to gathering ODDs per above, we also wish to generate a test suite of a whole variety of possible customization ODDs.
* Our plan is to generate a set of tests for the thing we are about to create. E.g., make a whole suite of tests (probably in multiple ODD files) that express the various possible combinations of content of <content> first, as we plan to work on derived ODD to RNG content models first. Then someday later <attList>, etc.
* This is a lot of work.
### Musings on testing output RNG
* Generate RNG, ensure output is valid
* Use XSpec for named templates and functions
* Test that RNG validates what we want?
### From 04-20 meeting
   * Concerning the things to be checked in the derived ODD:
       * `<*Ref>` things that cannot be found?
       * `@preserveOrder`?
       * EOW1: Multiple `<content>` or `<valList>` children of `<macroSpec>` or `<dataSpec>`
       * EOW1: Multiple `<elementSpec>`s with same `@ident`
   * Other questions to be discussed concerning the derived ODD:
       *  Does it have warnings (in which case transpilation continues) or just errors (in which case no further processing)? In other words: “stop at first sign of problem” vs “soldier on if there is even a chance of generating usable output” 
       * What should it be written in?
       *  What directory does the schema file go in?
### Structure for XSLT folder
* XSLT/
  * modules/ (functions_module.xslt, global_vars_module.xslt, params_module.xslt, messages_module.xslt, etc.)
  * derivedODD_to_rng_master.xslt
  * customization_to_derived_rung.xslt (or whatver)


## Meeting 2022-05-04

   * Results of MH tests concerning `@docLang` vs `@targetLang`:
       * `@docLang` changed `<gloss>` (and presumably `<desc>`) and the schema annotations
       * `@targetLang` changed the element name (i.e., used `<altIdent xml:lang=MATCH>`)
       * Description of the attributes is correct and the Stylesheets process them correctly
       * Currently processor does not handle more than one `@docLang` attribute (although it’s allowed)
       * Discussion: Does ATOP handle more than one `@docLang` value? In principle, yes.
       * Thus use of `<xsl:result-document/>` because this allows us to generate multiple schemas from one transformation process, where (for example) `@docLang` has multiple languages.
   * We still want a user to be able to run transform on commandline (although we may drop this later), so for now presume the ant driver sends in wacky parameter to tell the XSLT it is being run from `ant`. (Thus if it does not see that param, it can give the user info.)
   * **Action** on Syd: contact the people working in TEIGarage to ask whether `ant` and `ant-contrib` can be integrated/supported.
   * Assign ODD collection roles:
       * SB will ask on TEI-L.
       * HBS will search on GitHub for likely candidates.
       * MH will examine the ones already on the wiki.
   * Ask ODD providers how they want to be credited; anonymity being an option. A list of anonymous contributors can be kept on Slack if necessary so we can still contact any particular contributor.
   * ODD header: keep provenance (except if anonymous, in which case just use an `<idno>` that corresponds to that list on Slack), license, and modifications implemented by us.
   * We decided last week that step 1 of transpiling a derived ODD into RELAX NG is a validation stage. Preliminary list of things that will be checked (EOW1 means either error, or a warning that only the first will be processed, others will be ignored): 
       * Error: More than 1 `<schemaSpec>` (which does not preclude more than 1 in a customization ODD; we will decide that later)
       * Error: contains `@source` on ODD element(s)
       * Error: contains `<specGrpRef>` or `<xi:include>`
       * Warn: contains `<specGrp>`
           * We are not sure that `<specGrp>` and `<specGrpRef>` should ever appear in the schemaSpec of a derived ODD, because they are essentially a grouping and inclusion mechanism for organizing documentation (the prose). MH to check this understanding by a) generating some derived ODDs, and b) contacting James, who is an expert on this.
       * Something we can’t handle on `@docLang` or `@targetLang` per above conversation (we do not have to worry about multiple values on `@targetLang`, only 1 is allowed; do we care if one of the values of `@docLang` is not a proper BCP 47 language tag? As long as it matches an `@xml:lang`, it will work, ey?
               * Check `@xml:lang` values in pertinent elements and create warning if there is no match
               * EOW1: Multiple `<altIdent>` siblings without `@xml:lang` or the same `@xml:lang`


Elements to discuss in the following meeting:

   * Concerning the things to be checked in the derived ODD:
       * `<*Ref>` things that cannot be found?
       * `@preserveOrder`?
       * EOW1: Multiple `<content>` or `<valList>` children of `<macroSpec>` or `<dataSpec>`
       * EOW1: Multiple `<elementSpec>`s with same `@ident`
   * Other questions to be discussed concerning the derived ODD:
       *  Does it have warnings (in which case transpilation continues) or just errors (in which case no further processing)? In other words: “stop at first sign of problem” vs “soldier on if there is even a chance of generating usable output” 
       * What should it be written in?
       *  What directory does the schema file go in?

## Meeting 2022-04-27

   * We have decided to try out Framapad for our notes.
   * Task: MH will determine which attribute (`@docLang` or `@targetLang`) controls the language of the annotations in the RELAX NG output by 2022-05-04.
   * Task: MH will copy the scratchpad into the wiki page after the meeting by 2022-05-04.
   * How to deal with required enhancements in the current ODD?
   * We need to amass a collection of ODDs from TEI users. We should write to TEI-L for that. If we store these in a GitHub repo, we can check them out as part of our own testing and run them all through the process. We should put these ODDs in our own ATOP repo. We could divide them into those we expect to be successfully processed, and those which contain features which we expect to raise an error or a warning for. One person should go through the ODDs that are already on the TEI wiki; someone else should seek out ODDs on GitHub and ask people if we can use them; a third person should post to TEI-L asking for contributions. We need to add metadata to those ODDs with the users' permission.
   * We're OK with not supporting something (e.g. `@preserveOrder`), especially if we're explicit about it, and we raise a ticket with a particular category that says that we don't support it, asking for input from Council.
   * What should happen with multiple `<schemaSpec>` elements in one file? The current Stylesheets don't handle them; we also don't believe we should handle them in the sense that a derived ODD should only ever have one `<schemaSpec>`, and we believe that in the real world, nobody actually has multiple schemaSpecs in the same file, so perhaps we should just make a feature request to TEI to disallow multiple schemaSpecs. We don't have to handle this until we're writing the first stage of the process, though.
   * The first part of step 2 (transpiling) should actually be a validation stage where we check the derived ODD against a set of rules which cover things we believe to be wrong and are justified in rejecting, and things we are not yet able to handle, which we can warn about.

## Meeting 2022-04-20

### Agenda

#### Namespace URI

We pick `http://www.tei-c.org/ns/atop` as the namespace URI.

### Open PRs

All PRs are accepted, #2 and #4 require a rebase and will be merged by @dmj after this.

### Discuss derived ODD

Issues #6 and #7 lead to a discussion about ```altIdent``` and support for different languages for documentation. These are two different issues: 

1. We need at most one ```altIdent``` to obtain a QName of a specified element or attribute. A preprocessing step might resolve any ambiguity by removing all other ```altIdent``` or annotating the one to use. 

2. We have to check how far support for differernt (documentation) languages can go with RelaxNG. The ODD chaining component should preserve all language information if possible.

### Action Items:

- [x] Syd to create a ticket about a better documentation about usage and constraints of ```altIdent```
- [x] David to rebase PR #2 and #4 and merge them to ```dev```
