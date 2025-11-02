# Metadata Application Profile

A metadata application profile (MAP) is a specification that describes how metadata standards are to be used in a specific application, project, or community context.

* Instead of inventing an entirely new metadata schema, a MAP usually:
* Selects elements from existing metadata standards (e.g., Dublin Core, Schema.org, MARC, MODS).
* Refines the meaning of those elements (e.g., requiring that “creator” must be a person, not an organization).
* Constrains usage (e.g., requiring certain fields, limiting values to controlled vocabularies).
* Extends with local elements if needed.

It’s a bridge between general-purpose metadata standards and real-world practice in a given domain.


Element | Source Standard | Obligation | Refinement | Controlled Vocabulary
-- | -- | -- | -- | --
Title | Dublin Core: dc:title | Required | Main title only | Free text
Creator | Dublin Core: dc:creator | Required | Must be Person | ORCID ID recommended