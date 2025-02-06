# KnowledgeBase modeling example 

The owl example below expresses roughly this:

- **A `koio:KnowledgeBase` is a `koio:KnowledgeObject`**
- **A `koio:KnowledgeBase` is a container** (`rdfs:Container`)
- **`koio:KnowledgeBase` members must be `KnowledgeObject`s** (`rdfs:member` is the generic container membership property with domain and range `rdfs:Resource`)
- **It must have a `koio:designPurpose` property**, which describes some unifying principle, intention, or relationship between the members (currently modeled as a owl:DatatypeProperty)
- **`koio:hasService` and `koio:hasKnowledge` properties _can_ be used at the knowledge base level** as a way to point to relevant `koio:Knowledge` and/or `koio:Service`s that are common to some subsets of the member KOs.


Notes:
- `koio:KnowledgeBase` could subclass a more specific container—`rdfs:Bag`, `rdfs:Seq`, `rdfs:Alt`
- 'koio:designPurpose' might work as an `owl:ObjectProperty` or might be worth reifying as a class, `koio:DesignPurpose`, which can have multiple properties and types. The design purpose property (or class) might also be relevant for KOs
- The container membership could be enriched by specifying an `rdfs:ContainerMembershipProperty` like, say, koio:hasKnowledgeObject. This encodes the domain in the property name, but there could be other useful semantic enhancements. Alternatively, particular knowledge bases are free to create their own `rdfs:ContainerMembershipProperty` which might expressa relevant design relationship.
- `koio:KnowledgeBase` subclasses `rdfs:Container` but could subclass a more specific container—`rdfs:Bag`, `rdfs:Seq`, `rdfs:Alt`
- At the knowledgebase level, `koio:hasService` and `koio:hasKnowledge` properties would presumably be relevant to the koio:designPurpose. This is one way to express the CBK-relevant relationship between the parts and the whole: 

  > This knowledge base brings together 14 cancer risk models (`koio:Knowledge`) accessed by providing a defined patient feature set and returning a 10-year risk probability (`koio:Service`). A _panel_ service (also `koio:Service`) is included with the knowledge base to access and aggregate the results. 


```xml
<rdf:RDF
    xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
    xmlns:owl="http://www.w3.org/2002/07/owl#"
    xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"
    xmlns:koio="http://example.com/koio#">

    <owl:Class rdf:about="http://example.com/koio#KnowledgeBase">
        <rdfs:subClassOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#Container"/>
        <rdfs:subClassOf rdf:resource="http://example.com/koio#KnowledgeObject"/> 
        <rdfs:comment>A container for Knowledge Objects, which is itself also a KnowledgeObject.</rdfs:comment>
        <rdfs:label>Knowledge Base</rdfs:label>

        <owl:equivalentClass>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://www.w3.org/2000/01/rdf-schema#_member"/>
                <owl:allValuesFrom rdf:resource="http://example.com/koio#KnowledgeObject"/>
            </owl:Restriction>
        </owl:equivalentClass>

        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://example.com/koio#designPurpose"/>
                <owl:minCardinality rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">1</owl:minCardinality>
            </owl:Restriction>
        </rdfs:subClassOf>

    </owl:Class>

    <owl:Class rdf:about="http://example.com/koio#KnowledgeObject">
        <rdfs:label>Knowledge Object</rdfs:label>
        <rdfs:comment>A unit of knowledge within the Knowledge Base.</rdfs:comment>
        <rdfs:subClassOf>
            <owl:Restriction>
                <owl:onProperty rdf:resource="http://example.com/koio#hasKnowledge"/>
                <owl:minCardinality rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">1</owl:minCardinality>
            </owl:Restriction>
        </rdfs:subClassOf>
    </owl:Class>

    <owl:Class rdf:about="http://example.com/koio#Service">
        <rdfs:label>Service</rdfs:label>
    </owl:Class>

    <owl:Class rdf:about="http://example.com/koio#Knowledge">
        <rdfs:label>Knowledge</rdfs:label>
    </owl:Class>


    <owl:DatatypeProperty rdf:about="http://example.com/koio#designPurpose">
        <rdfs:label>Design Purpose</rdfs:label>
        <rdfs:domain rdf:resource="http://example.com/koio#KnowledgeBase"/>
        <rdfs:range rdf:resource="http://www.w3.org/2001/XMLSchema#string"/>
    </owl:DatatypeProperty>

    <owl:ObjectProperty rdf:about="http://example.com/koio#hasService">
        <rdfs:label>Has Service</rdfs:label>
        <rdfs:domain rdf:resource="http://example.com/koio#KnowledgeBase"/>
        <rdfs:domain rdf:resource="http://example.com/koio#KnowledgeObject"/>
        <rdfs:range rdf:resource="http://example.com/koio#Service"/>
    </owl:ObjectProperty>

    <owl:ObjectProperty rdf:about="http://example.com/koio#hasKnowledge">
        <rdfs:label>Has Knowledge</rdfs:label>
        <rdfs:domain rdf:resource="http://example.com/koio#KnowledgeBase"/>
        <rdfs:domain rdf:resource="http://example.com/koio#KnowledgeObject"/>
        <rdfs:range rdf:resource="http://example.com/koio#Knowledge"/>
    </owl:ObjectProperty>

</rdf:RDF>
```