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