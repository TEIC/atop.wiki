# ATOP Meeting Notes
Note that we _take_ notes on the [scratchpad](https://annuel2.framapad.org/p/tei-atop-2022-9tvr?lang=en), and then transfer them here.

## Meeting 2022-04-20

### Agenda

#### Namespace URI

We pick http://www.tei-c.org/ns/atop as the namespace URI.

### Open PRs

All PRs are accepted, #2 and #4 require a rebase and will be merged by @dmj after this.

### Discuss derived ODD

Issues #6 and #7 lead to a discussion about ```altIdent``` and support for different languages for documentation. These are two different issues: 

1. We need at most one ```altIdent``` to obtain a QName of a specified element or attribute. A preprocessing step might resolve any ambiguity by removing all other ```altIdent``` or annotating the one to use. 

2. We have to check how far support for differernt (documentation) languages can go with RelaxNG. The ODD chaining component should preserve all language information if possible.

### Action Items:

- [x] Syd to create a ticket about a better documentation about usage and constraints of ```altIdent```
- [x] David to rebase PR #2 and #4 and merge them to ```dev```


#  TEI ATOP 2022 notes

## Meeting 2022-04-27

   * We have decided to try out Framapad for our notes.
   * Task: MH will determine which attribute (@docLang or @targetLang) controls the language of the annotations in the RELAX NG output by 2022-05-04.
   * Task: MH will copy the scratchpad into the wiki page after the meeting by 2022-05-04.
   * How to deal with required enhancements in the current ODD?
   * We need to amass a collection of ODDs from TEI users. We should write to TEI-L for that. If we store these in a GitHub repo, we can check them out as part of our own testing and run them all through the process. We should put these ODDs in our own ATOP repo. We could divide them into those we expect to be successfully processed, and those which contain features which we expect to raise an error or a warning for. One person should go through the ODDs that are already on the TEI wiki; someone else should seek out ODDs on GitHub and ask people if we can use them; a third person should post to TEI-L asking for contributions. We need to add metadata to those ODDs with the users' permission.
   * We're OK with not supporting something (e.g. @preserveOrder), especially if we're explicit about it, and we raise a ticket with a particular category that says that we don't support it, asking for input from Council.
   * What should happen with multiple schemaSpecs in one file? The current stylesheets don't handle them; we also don't believe we should handle them in the sense that a derived ODD should only ever have one schemaSpec, and we believe that in the real world, nobody actually has multiple schemaSpecs in the same file, so perhaps we should just make a feature request to TEI to disallow multiple schemaSpecs. We don't have to handle this until we're writing the first stage of the process, though. Create a ticket in the TEI repo to make illegal the presence of more than one schemaSpec?
   * The first part of step 2 (transpiling) should actually be a validation stage where we check the derived ODD against a set of rules which cover things we believe to be wrong and are justified in rejecting, and things we are not yet able to handle, which we can warn about.