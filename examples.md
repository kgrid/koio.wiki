# KnowledgeBase example 

The owl example below express roughly this:

A `KnowledgeBase` is an `rdfs:Container`
It's members must be `KnowledgeObjects`
>>> `rdfs:member` is the generic
It must have a DatatypeProperty, `designPurpose`


```xml
<rdf:RDF
    xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
    xmlns:owl="http://www.w3.org/2002/07/owl#"
    xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"
    xmlns:koio="http://example.com/koio#">

    <owl:Class rdf:about="http://example.com/koio#KnowledgeBase">
        <rdfs:subClassOf rdf:resource="http://www.w3.org/2000/01/rdf-schema#Container"/>
        <rdfs:label>Knowledge Base</rdfs:label>
        <rdfs:comment>A container for Knowledge Objects.</rdfs:comment>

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