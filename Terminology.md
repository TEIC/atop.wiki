We need to establish basic terminology for products and stages in the processing; the original ODD processing is rendered more confusing by the multiplicity of undefined and overlapping terms. These are some things we need terms for. Add more as necessary, and add suggestions.

# Types of ODD

## Original base ODD
* The _original base ODD_, which is normally p5subset.xml. This kind of ODD may be distinguished by several factors which include the absence of `<moduleRef>/@key`, and possibly the absence of `<schemaSpec>`, although this cannot be relied on.

## Customization ODD
* A _customization ODD_, which is compiled/expanded/processed against a base ODD.

## Assembled ODD
* An _assembled ODD_ is any ODD which has all external references resolved (except for references to a base ODD). In other words, all externals such as links using `<moduleRef>/@url` have been processed and the target content included.

## Derived ODD
* The _derived ODD_ is the result of a derivation process by which an assembled ODD is processed against a base ODD. A derived ODD should not have any references to any base ODDs via `@source` on `<*Spec>` elements. It may be used as the base ODD for a subsequent chained derivation step.

## Pruned and localized ODD (PLODD)
* A _PLODD_ is a derived ODD from which unnecessary components have been removed, some or all references have been resolved, and localization has been done (based on the selected language, other language content has been removed). The PLODD is the final stage, from which the RELAX NG output is generated.

## Self-contained ODD
* A _self-contained ODD_ is a transpile-ready standalone ODD file, describing a language which does not derive from TEI. Such an ODD can be directly transpiled to RELAX NG.

# Processing stages

## Assembling
* _Assembling_ is the process by which references to external components are merged into an ODD. Both base ODDs and customization ODDs may need assembly. Our current thinking is that this includes both resolving `<moduleRef>/@url` by including the entirety of the external schema [component]. This is in addition to XInclude processing and resolving `<specGrpRef>` elements.

## Derivation
* _Derivation_ is the process by which a customization ODD is compiled/expanded against a base ODD, _or_ a base ODD has all its internal modifications realized, so that all `@mode` attributes are gone.
* A _derivation statement_ is a `<*Spec>` element in the customization with a `@mode` attribute which proposes a change to the base schema.
* The result of that derivation process (expanded ODD, or compiled ODD, in original terminology) is a _derived ODD_.

## Pruning and localizing
* The last _derived ODD_ in the chain is then pruned (unnecessary components removed) and localized (based on selected language) to create a _PLODD_.

## Transpiling
* _Transpiling_ is the creation of a RELAX NG file from a PLODD or a self-contained ODD. 

# Original TEI Stylesheets
* The original TEI Stylesheets use the terms _expanded ODD_ and/or _compiled ODD_. These are roughly equivalent to a **derived ODD** in ATOP terminology, although ATOP does not retain prose documentation.