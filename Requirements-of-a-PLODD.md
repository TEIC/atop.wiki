A PLODD (pruned and localized ODD) is an ODD that readily transpiles to a RelaxNG schema without resolving external specifications. A Schematron schema checks if an ODD satisfies these requirements before it is fed to the transpiler.

## References

An ```attRef``` with only a ```@class``` attribute must reference an existing ```classSpec``` with a ```@type``` of ```atts```.

An ```attRef``` with only a ```@name``` attribute must reference an existing ```attDef``` within a containing ```attList```.

An ```attRef``` with both a ```@class``` and a ```@name``` attribute must reference an existing ```attDef``` inside an existing ```classSpec``` with a ```@type``` of ```atts```

## See also

Error Codes