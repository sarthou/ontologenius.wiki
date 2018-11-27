[- Edit yours ontologies](https://github.com/sarthou/ontologenius/wiki/Create-ontology#edit-yours-ontologies)  
[- what is supported](https://github.com/sarthou/ontologenius/wiki/Create-ontology#what-is-supported)  
[- What is not supported](https://github.com/sarthou/ontologenius/wiki/Create-ontology#what-is-not-supported)  
[- What is different](https://github.com/sarthou/ontologenius/wiki/Create-ontology#what-is-different)  
[**<- Back home**](https://github.com/sarthou/ontologenius/wiki)  

___

# Edit yours ontologies

The ontologies must be in OWL format.

To edit your ontologies, we offer [protégé](https://protege.stanford.edu/) software.

When editing ontologies, you often refer to others with a prefix or URL. Ontologenius **will not pay attention** to this. It only works with the words that make up your ontologies. Because of this, you will see it later, ontologenius will not automatically load the ontologies you refer to, so keep all the ontologies and URLs you want to use.

In conclusion, when editing a new ontology, do not pay too much attention to prefixes as they will not be used although they are very useful for editing software.

# what is supported

We have chosen not to support all the features of standard ontologies to keep only those that are essential.

> Whenever you find `http://www.semanticweb.org/attribute#` you can put any prefix as long as the `# 'symbol is present before the word you want to describe

### Class

Class and subClassOf are supported in this format : 
```xml
<owl:Class rdf:about="http://www.semanticweb.org/attribute#man">
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/attribute#human"/>
        <rdfs:subClassOf rdf:resource="http://www.semanticweb.org/attribute#male"/>
</owl:Class>
```

### Object property

ObjectProperty and subPropertyOf are supported in this format : 
```xml
<owl:ObjectProperty rdf:about="http://www.semanticweb.org/positionProperty#isAt">
        <rdfs:subPropertyOf rdf:resource="http://www.semanticweb.org/positionProperty#isPositioned"/>
</owl:ObjectProperty>
```

### Data property

DatatypeProperty and subPropertyOf are supported in this format : 
```xml
<owl:DatatypeProperty rdf:about="http://www.semanticweb.org/positionProperty#objectHave3Dposition">
        <rdfs:subPropertyOf rdf:resource="http://www.semanticweb.org/positionProperty#have3Dposition"/>
</owl:DatatypeProperty>
```

### Distjonction

disjointWith is supported in class and property with this format : 
```xml
<owl:Class rdf:about="http://www.semanticweb.org/attribute#animate">
        <owl:disjointWith rdf:resource="http://www.semanticweb.org/attribute#inanimate"/>
</owl:Class>
```
You can also use the following format for group of distjonction:
```xml
 <rdf:Description>
        <rdf:type rdf:resource="http://www.w3.org/2002/07/owl#AllDisjointClasses"/>
        <owl:members rdf:parseType="Collection">
            <rdf:Description rdf:about="http://www.semanticweb.org/attribute#animal"/>
            <rdf:Description rdf:about="http://www.semanticweb.org/attribute#human"/>
            <rdf:Description rdf:about="http://www.semanticweb.org/attribute#robot"/>
        </owl:members>
</rdf:Description>
```
### Label and language

Labels are used for translation or to write a sentence instead of a single word.
```xml
<owl:Class rdf:about="http://www.semanticweb.org/srth/ontologies/toaster/attribute#area">
        <rdfs:label xml:lang="fr">zone</rdfs:label>
</owl:Class>
```
> Warning, labels without language are not taken into account!

### Domain and range

Domain and Range are supported in this format for properties : 
```xml
<owl:ObjectProperty rdf:about="http://www.semanticweb.org/positionProperty#isBehind">
        <rdfs:domain rdf:resource="http://www.semanticweb.org/attribute#entity"/>
        <rdfs:range rdf:resource="http://www.semanticweb.org/attribute#area"/>
</owl:ObjectProperty>
```

### Inverse

inverseOf is supported in objects properties with this format : 
```xml
<owl:ObjectProperty rdf:about="http://www.semanticweb.org/positionProperty#isBehind">
        <owl:inverseOf rdf:resource="http://www.semanticweb.org/positionProperty#isFront"/>
</owl:ObjectProperty>
```

### Properties of properties

Following properties of properties are supported :  
- SymmetricProperty  
- AsymmetricProperty  
- TransitiveProperty  
- FunctionalProperty  
- InverseFunctionalProperty  
- IrreflexiveProperty  
- ReflexiveProperty  

You can write it with this format ; 
```xml
<owl:ObjectProperty rdf:about="http://www.semanticweb.org/positionProperty#isBehind">
        <rdf:type rdf:resource="http://www.w3.org/2002/07/owl#AsymmetricProperty"/>
        <rdf:type rdf:resource="http://www.w3.org/2002/07/owl#TransitiveProperty"/>
</owl:ObjectProperty>
```

### Chain axioms

propertyChainAxiom is supported in objects properties with this format : 
```xml
<owl:ObjectProperty rdf:about="http://www.semanticweb.org/positionProperty#isIn">
     <owl:propertyChainAxiom rdf:parseType="Collection">
         <rdf:Description rdf:about="http://www.semanticweb.org/positionProperty#isOn"/>
         <rdf:Description rdf:about="http://www.semanticweb.org/positionProperty#isIn"/>
     </owl:propertyChainAxiom>
</owl:ObjectProperty>
```

# What is not supported

### Comments and seeAlso

The comments and seeAlso are very good practice for you but they will not be taken into account by ontoloGenius.
```xml
<rdfs:comment>vitality describe if an entity is alive or not</rdfs:comment>
<rdfs:seeAlso>entity</rdfs:seeAlso>
```

# What is different

### Domain and Range

Normally, when you place multiple words as domain or range, a **logical AND** is applied. For ontoloGenius, it is a **logical OR** that is applied. Indeed, if you need a logical and, you can do it by creating a new class.

### Properties on classes

Ontologenius has the particularity to allow the application of properties (properties of data and objects) from a class to another class and from a class to a data. The syntax is the same as when we apply properties to an individual.
```xml
<owl:Class rdf:about="ontologenius#human">
    <ontologenius:hasMother rdf:resource="ontologenius#woman"/>
    <ontologenius:hasFather rdf:resource="ontologenius#man"/>
    <ontologenius:hasLeg rdf:datatype="http://www.w3.org/2001/XMLSchema#integer">2</ontologenius:hasLeg>
</owl:Class>
```
Applying properties to a class will have an effect on the reasoning provided by ontologenius. In the example above, if we define an individual `bob` as a `human`, he will be described as having two legs because the `human` class defines him. However, if we describe that bob is mother to the `alice` individual, this new definition will overwrite the `hasMother` property of` human 'to' bob 'level.

[**<- Back home**](https://github.com/sarthou/ontologenius/wiki)