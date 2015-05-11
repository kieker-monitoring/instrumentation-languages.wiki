The grammar can be divided in largely five sections header, service and root, data types, literals, and tokens.

## Header

As most Xtext grammars, the IRL grammar imports the terminals grammar for some basic setup. The IRL generates its own meta-model and it incorporates the ecore meta-model.

```antlr
grammar de.cau.cs.se.instrumentation.rl.RecordLang with org.eclipse.xtext.common.Terminals

generate recordLang "http://www.cau.de/cs/se/instrumentation/rl/RecordLang"

import "http://www.eclipse.org/emf/2002/Ecore" as ecore
```

## Document root and service rules

The document root is represented by a model class. The name of the model is a package qualifier which corresponds to a Java package structure in Java projects. The import rule allows to import entity and template types from other packages into the namespace of the present model. The package rule allows to import other meta-models. Their types can then be used in the IRL as property types. However, as it is necessary for monitoring data types to be as small as possible, for such structured meta-model types, each property of such type must be specifically marked to be serialized.

```antlr
Model:
	'package' name = QualifiedName
	(packages += Package)*
	(imports += Import)*
	(types += Type)*
;

Import:
	'import' importedNamespace = QualifiedNameWithWildcard
;

Package:
	'use' name=ID package=[ecore::EPackage|STRING] 
;
```

## Entities and Templates

The IRL has two major structured types called entities and templates. They are realized by the two rules `RecordType' and `TemplateType'.

```antlr
Type:
	RecordType | TemplateType 
;
```

For each type two annotations are supported which define the author name and the revision string for the specified type. Each template type has a name and may have multiple parent templates. 

```antlr
TemplateType:
	('@author' author=STRING)?
	('@since' since=STRING)?
	'template' name=ID (':' parents+=[TemplateType|QualifiedName] (',' parents+=[TemplateType|QualifiedName])*)? 
	('{'
		(properties+=Property | constants+=Constant)*
	'}')?
;
```

The `RecordType` is very similar. However, has two distinctions. First, it can also inherit from record types, but only from one record type, it can be abstract, which results in Java in an abstract type, in C and Perl in no type at all.

```antlr
RecordType:
	('@author' author=STRING)?
	('@since' since=STRING)?
	(abstract?='abstract')? 'entity' name=ID 
	('extends' parent=[RecordType|QualifiedName])?
	(':' parents+=[TemplateType|QualifiedName] (',' parents+=[TemplateType|QualifiedName])*)?  
	('{'
		(properties+=Property | constants+=Constant)*
	'}')?
;
```

In both types, constants can be defined which assign a name to a value.

```antlr
Constant:
	'const' type=Classifier name=ID '=' value=Literal
;
```

Properties are a more complex structure. In general they start with the specification of a type (`Classifier`) followed by a name and an optional value literal. However, for imported ecore types, no literal can be specified. Instead the properties which should be recorded must be specified with `ReferenceProperty` specifications. This feature is not supported by any generator right now.

Instead of a classifier as type for a property, another property (normally an inherited property) can be specified. In that case the new property is an alias to the old property.

```antlr
Property:
	(type=Classifier|'alias' referTo=[Property|ID] 'as') name=ID 
		('{' (properties+=ReferenceProperty)* '}' | 
		'=' value=Literal)?
;
```
A classifier is either a primitive `ecore::EClassifier` or an `ecore::EClassifier` from an imported package. In addition to the element type, a sequence of array types can be specified. They are either defined with a constant value `size` or may have a variable size. This feature is supported by the Java generator for records, however, it is not officially supported by Kieker.

```antlr
Classifier:
	(package=[Package] '.')? class=[ecore::EClassifier|ID] (sizes+=ArraySize)*
;

ArraySize: {ArraySize}
	'[' (size=INT)? ']' 
;
```

A `ReferenceProperty` is referenced by its context and an id string. If the feature is not of a primitive type, its properties can be specified. If no properties are specified, the reference will cause the serialization of the objects id.

```antlr
ReferenceProperty:
	ref=[ecore::EStructuralFeature|ID] '{' (properties+=ReferenceProperty)* '}'
;
```

## Literals 

The IRL supports various literal values, which correspond with the types of the language. However, there is only one integer literal and one float literal.

```antlr
Literal:
	StringLiteral | IntLiteral | FloatLiteral | BooleanLiteral | 
	ConstantLiteral | ArrayLiteral | BuiltInValueLiteral
;
```

```antlr
ArrayLiteral:
	'{' literals+=Literal (',' literals+=Literal)* '}'
;

StringLiteral:
	value=STRING
;

IntLiteral:
	value=INT
;

FloatLiteral:
	value=FLOAT
;

BooleanLiteral: 
	value=BOOLEAN
;

ConstantLiteral:
	value=[Constant|ID]
;

BuiltInValueLiteral: {BuiltInValueLiteral}
	value='KIEKER_VERSION'
;
```

## Terminals and Tokens

```antlr
QualifiedName:
  ID (=>'.' ID)*;

QualifiedNameWithWildcard:
	QualifiedName ('.' '*')?
;

// terminals
terminal fragment NUMBER :
    '0'..'9';
   
// redefine INT terminal to allow negative numbers
terminal INT returns ecore::EInt:
    '-'? NUMBER+;

// make sure the Float rule does not shadow the INT rule
terminal FLOAT returns ecore::EFloatObject :
    '-'? NUMBER+ ('.' NUMBER*) (("e"|"E") ("+"|"-")? NUMBER+)? 'f'? |
    '-'? NUMBER+ 'f';
    
// introduce boolean values
terminal BOOLEAN returns ecore::EBooleanObject :
    'true' | 'false';
```