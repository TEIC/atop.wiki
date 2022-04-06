Not ''necessarily'' in this order, but it is a reasonable one.

# Create Schematron to police our XSLT.
# Create an Oxygen project to associate the Schematron with XSLT files.
# Create a testing infrastructure (location(s) for XSpec files; Ant driver for XSpec; location(s) for other tests if we have any).
# Nail down the rules for PureODD tagdocs elements so that we know what we need to process.
# Start with the processing of end-of-chain ODD content (what was processed_odd) into RELAXNG.
# Move on to ODD chaining.
# Nail down the subset of TEI that we plan to process (by tangling into RELAX NG and weaving into XHTML 5) by creating a new ODD, or by modifying p5odds.odd.
# Work on the documentation rendering component.