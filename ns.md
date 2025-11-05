# Metadata Application Profile

## Introduction
(**DRAFT**)

The following provides a concise [SKOS-based taxonomy](https://www.w3.org/2004/02/skos/) used for representing the Senzing [_entity resolution_](https://senzing.com/what-is-entity-resolution/) (ER) results in the computable semantics of [RDF](https://www.w3.org/RDF/), based on the [data mappings](https://github.com/Senzing/mapper-ai) defined in the
[_Senzing Entity Specification_](https://www.senzing.com/docs/entity_specification/).

One intention is to align with popular _controlled vocabularies_ used by Senzing partners, such as
[NIEM](https://webb.github.io/NIEM.github.io/tips-and-tricks/domain-modeling-guide/basics/) by [OASIS Open](https://www.oasis-open.org/),
[FollowTheMoney](https://followthemoney.tech/) by [OpenSanctions](https://www.opensanctions.org/docs/), and the
[Beneficial Ownership Data Standard](https://standard.openownership.org/en/latest/index.html) by [Open Ownership](https://www.openownership.org/).

Effectively, this creates as a domain-specific [_thesaurus_](https://senzing.com/library-science-ai-systems-thesaurus/), which may be used:

  * to provide a "backbone" for constructing an
[_Entity Resolved Knowledge Graph_](https://senzing.com/entity-resolved-knowledge-graphs/)
  * within _information exchange_ workflows based on standards such as [NIEM](https://niemopen.org/)
  * as a core component for developing a [_semantic layer_](https://enterprise-knowledge.com/what-is-a-semantic-layer-components-and-enterprise-applications/)
  * to guide [_context engineering_](https://github.com/DerwenAI/strwythura) in AI applications
	
![ ](https://img.shields.io/github/v/tag/senzing-garage/sz-semantics)

_Namespace:_ <https://github.com/senzing-garage/sz-semantics/wiki/ns#>  
_Suggested prefix:_ [`sz:`](https://prefix.cc/sz)  
_Source:_ <https://github.com/senzing-garage/sz-semantics/blob/main/domain.ttl>  
_Updated:_ 2015-11-03  
_Authors:_ [Paco Nathan](https://github.com/ceteri), [Jessica Talisman](https://github.com/503jmt), [Jeff Butcher](https://github.com/jbutcher21)

### Purpose of this document

A _metadata application profile_ (MAP) is a specification which describes how metadata standards should be used within a specific application, project, or community context.
This provides a bridge between general-purpose metadata standards and the real-world practices for a given domain.
Instead of inventing an entirely new metadata schema, a **MAP** serves to:

* _select elements from existing metadata standards_ -- e.g., [SKOS](https://www.w3.org/2009/08/skos-reference/skos.html#), [Dublin Core](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/), [WCO](https://help.oclc.org/Metadata_Services/WorldCat_ontology_guidelines_and_standards/), etc.
* _refine the meaning of the elements used_ -- e.g., require that `dcterms:creator` must be a person, not an organization.
* _constrain usage_ -- e.g., requiring particular fields, limiting values to controlled vocabularies, etc.
* _extend with local elements as needed_.

---

## Classes

<table>
  <tr>
    <th colspan=2 style="text-align:center;"><a name="Entity" style="text-decoration:none;"></a>sz:Entity</th>
  </tr>
  <tr>
    <th style="text-align:left;">URI:</th>
    <td><code>https://github.com/senzing-garage/sz-semantics/wiki/ns#Entity</code></td>
  </tr>
  <tr>
    <th style="text-align:left;">Definition:</th>
    <td><em>Entity</em> is anything that can be considered, discussed, or observed; in this context, generally a <em>Person</em> or <em>Organization</em>;
    see <a target="_blank" href="http://www.wikidata.org/entity/Q35120">wd:Q35120</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Label:</th>
    <td><em>Entity</em></td>
  </tr>
  <tr>
    <th style="text-align:left;">Types:</th>
    <td>
      <a target="_blank" href="https://www.w3.org/2009/08/skos-reference/skos.html#Concept">skos:Concept</a>,
      <a target="_blank" href="https://niem.github.io/model/5.0/nc/EntityType/">nc:EntityType</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Equiv Classes:</th>
    <td>
      <a target="_blank" href="https://followthemoney.tech/explorer/schemata/LegalEntity/">ftm:LegalEntity</a>,
    <a target="_blank" href="https://vocab.openownership.org/pages/1_datamodel.html#types-and-subtypes">bods:Entity</a>,
    <a target="_blank" href="https://help.oclc.org/Metadata_Services/WorldCat_ontology_guidelines_and_standards/WorldCat_Agent/WorldCat_Agent">wco:Agent</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Usage:</th>
    <td>
    Top-level concept in the scheme, not intended to be used directly for instances
    </td>
  </tr>
</table>

<table>
  <tr>
    <th colspan=2 style="text-align:center;"><a name="Organization" style="text-decoration:none;"></a>sz:Organization</th>
  </tr>
  <tr>
    <th style="text-align:left;">URI:</th>
    <td><code>https://github.com/senzing-garage/sz-semantics/wiki/ns#Organization</code></td>
  </tr>
  <tr>
    <th style="text-align:left;">Definition:</th>
    <td>
    <em>Organization</em> is a social entity established to meet needs or pursue goals;
    see <a target="_blank" href="http://www.wikidata.org/entity/Q43229">wd:Q43229</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Label:</th>
    <td><em>Organization</em></td>
  </tr>
  <tr>
    <th style="text-align:left;">Super Class:</th>
    <td><a href="#Entity">sz:Entity</a></td>
  </tr>
  <tr>
    <th style="text-align:left;">Types:</th>
    <td>
      <a target="_blank" href="https://www.w3.org/2009/08/skos-reference/skos.html#Concept">skos:Concept</a>,
      <a target="_blank" href="https://niem.github.io/model/5.0/nc/OrganizationType/">nc:OrganizationType</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Equiv Classes:</th>
    <td>
    <a target="_blank" href="https://followthemoney.tech/explorer/schemata/Organization/">ftm:Organization</a>,
    <a target="_blank" href="https://help.oclc.org/Metadata_Services/WorldCat_ontology_guidelines_and_standards/WorldCat_Agent/WorldCat_Organization">wco:Organization</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Usage:</th>
    <td>
    In <em>entity linking</em> workflows, this can be used as a label for <a target="_blank" href="https://github.com/urchade/GLiNER">zero-shot NER</a>
    </td>
  </tr>
</table>

Example:

```rdf
sz:96 a sz:Organization ;
   skos:prefLabel "Univrsl Export Inc"@en ;
   sz:lemma_phrase "NOUN.univrsl NOUN.export NOUN.inc"@en ;
   prov:wasDerivedFrom sz:ds_customers_2072, sz:ds_reference_2071 .

[] rdf:object sz:96 ;
   rdf:predicate skos:related ;
   rdf:subject sz:97 ;
   sz:match_key "+REL_POINTER(:GLOBAL PARENT)" ;
   sz:match_level 11 .
```

<table>
  <tr>
    <th colspan=2 style="text-align:center;"><a name="Person" style="text-decoration:none;"></a>sz:Person</th>
  </tr>
  <tr>
    <th style="text-align:left;">URI:</th>
    <td><code>https://github.com/senzing-garage/sz-semantics/wiki/ns#Person</code></td>
  </tr>
  <tr>
    <th style="text-align:left;">Definition:</th>
    <td>
    <em>Person</em> is any single member of <em>Homo sapiens</em>, unique extant species of the genus <em>Homo</em>;
    see <a target="_blank" href="http://www.wikidata.org/entity/Q5">wd:Q5</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Label:</th>
    <td><em>Person</em></td>
  </tr>
  <tr>
    <th style="text-align:left;">Super Class:</th>
    <td><a href="#Entity">sz:Entity</a></td>
  </tr>
  <tr>
    <th style="text-align:left;">Types:</th>
    <td>
      <a target="_blank" href="https://www.w3.org/2009/08/skos-reference/skos.html#Concept">skos:Concept</a>,
      <a target="_blank" href="https://niem.github.io/model/5.0/nc/PersonType/">nc:PersonType</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Equiv Classes:</th>
    <td>
    <a target="_blank" href="https://followthemoney.tech/explorer/schemata/Person/">ftm:Person</a>,
    <a target="_blank" href="https://vocab.openownership.org/pages/1_datamodel.html#types-and-subtypes">bods:Person</a>,
    <a target="_blank" href="https://help.oclc.org/Metadata_Services/WorldCat_ontology_guidelines_and_standards/WorldCat_Agent/WorldCat_Person">wco:Person</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Usage:</th>
    <td>
    In <em>entity linking</em> workflows, this can be used as a label for <a target="_blank" href="https://github.com/urchade/GLiNER">zero-shot NER</a>
    </td>
  </tr>
</table>

Example:

```rdf
sz:22 a sz:Person ;
   skos:prefLabel "Daniella Shaw"@en ;
   sz:lemma_phrase "NOUN.daniella NOUN.shaw"@en ;
   prov:wasDerivedFrom sz:ds_customers_1032, sz:ds_customers_1033 .

[] rdf:object sz:ds_customers_1032 ;
   rdf:predicate skos:exactMatch ;
   rdf:subject sz:22 ;
   sz:match_key "INITIAL" ;
   sz:match_level 0 .

[] rdf:object sz:ds_customers_1033 ;
   rdf:predicate skos:exactMatch ;
   rdf:subject sz:22 ;
   sz:match_key "+NAME+DOB+PHONE" ;
   sz:match_level 1 .
```

<table>
  <tr>
    <th colspan=2 style="text-align:center;"><a name="DataRecord" style="text-decoration:none;"></a>sz:DataRecord</th>
  </tr>
  <tr>
    <th style="text-align:left;">URI:</th>
    <td><code>https://github.com/senzing-garage/sz-semantics/wiki/ns#DataRecord</code></td>
  </tr>
  <tr>
    <th style="text-align:left;">Definition:</th>
    <td>
    <em>Data Record</em> is a composite data type; an information block containing specific, identified fields;
    <a target="_blank" href="http://www.wikidata.org/entity/Q2470517">wd:Q2470517</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Label:</th>
    <td><em>Data Record</em></td>
  </tr>
  <tr>
    <th style="text-align:left;">Types:</th>
    <td>
      <a target="_blank" href="https://www.w3.org/2009/08/skos-reference/skos.html#Concept">skos:Concept</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Equiv Classes:</th>
    <td>
    <a target="_blank" href="http://www.w3.org/ns/prov#Entity">prov:Entity</a>,
    <a target="_blank" href="https://help.oclc.org/Metadata_Services/WorldCat_ontology_guidelines_and_standards/WorldCat_Event/WorldCat_Transactional_Event">wco:TransactionalEvent</a>
    </td>
  </tr>
  <tr>
    <th style="text-align:left;">Usage:</th>
    <td>
    In typical usage, an instance will have properties pointing to a <em>named dataset</em> with a unique <em>foreign key</em>
    </td>
  </tr>
</table>

Example:

```rdf
sz:ds_customers_1032 a sz:DataRecord ;
   dc:identifier "1032" ;
   skos:prefLabel "Daniella Shaw"@en ;
   prov:wasQuotedFrom sz:ds_customers .

sz:ds_customers_1033 a sz:DataRecord ;
   dc:identifier "1033" ;
   skos:prefLabel "Shaw Daniella"@en ;
   prov:wasQuotedFrom sz:ds_customers .

sz:ds_customers a dcat:Dataset ;
   dc:identifier "customers" .
```

---

## Predicates

| predicate | domain | range | definition |
| --- | --- | --- | --- |
| <a name="match_key" style="text-decoration:none;"></a>sz:match_key | <a target="_blank" href="#Entity">sz:Entity</a> | <a target="_blank" href="https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#string">xsd:string</a> | indicates which features matched when a record was last processed individually; see [_MATCH-KEY vs. Why_](https://senzing.zendesk.com/hc/en-us/articles/360041332914-MATCH-KEY-vs-Why) |
| <a name="match_level" style="text-decoration:none;"></a>sz:match_level | <a target="_blank" href="#Entity">sz:Entity</a> | <a target="_blank" href="https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#integer">xsd:integer</a> | describes how the source record contributes to this entity; see [_Understanding Match Levels_](https://senzing.zendesk.com/hc/en-us/articles/360002043333-Understanding-Match-Levels) |
| <a name="lemma_phrase" style="text-decoration:none;"></a>sz:lemma_phrase | <a target="_blank" href="https://www.w3.org/2009/08/skos-reference/skos.html#Concept">skos:Concept</a> | <a target="_blank" href="http://www.w3.org/1999/02/22-rdf-syntax-ns#langString">rdf:langString</a> | a parsed, lemmatized noun phrase, used as a unique identifier in <em>entity linking</em> |
| <a name="ner_label" style="text-decoration:none;"></a>sz:ner_label | <a target="_blank" href="https://www.w3.org/2009/08/skos-reference/skos.html#Concept">skos:Concept</a> | <a target="_blank" href="https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#boolean">xsd:boolean</a> | indicates whether the <code>skos:prefLabel</code> value can be used as an NER label |
| <a name="member_of" style="text-decoration:none;"></a>sz:member_of | <a target="_blank" href="#Person">sz:Person</a> | <a target="_blank" href="#Organization">sz:Organization</a> | indicates when a person is known to be a member of an organization; equivalent class <a target="_blank" href="https://id.oclc.org/worldcat/ontology/memberOf">wco:memberOf</a> |