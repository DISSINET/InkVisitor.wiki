# I Information
This page summarizes the work and discussions on Semantic Relations from the technological and implementation perspective:


# II Links
- [Miro board](https://static.miro-apps.com/gmeet/#/board?mtt=783dsc4jmniv&meet_origin=&boardId=uXjVPfVqptI%3D&boardAccessToken=udvZPG8dlNxF5ezmrxbo3VuhrWQfNDei)
- [White paper](https://docs.google.com/document/d/1cqr-kIF_W6voea7RHjf1vFv-BRKRdcFIiqDLLfjK7BE/edit#heading=h.5tgjeuq4fllf)
- [Data model diagram](https://app.diagrams.net/#G1bKvqEKr6JzPWryVg-vYudQy_4KvuzHS9)


# III Relation models

## III-1 SuperClass

**rules**
  ```
  allowedEntitiesPattern: [
    [EntityClass.Action, EntityClass.Action],
    [EntityClass.Concept, EntityClass.Concept],
  ],
  allowedSameEntityClassesOnly: true,
  asymmetrical: true,
  multiple: true,
  cloudType: false,
  treeType: true,
  attributes: [],
```

**examples**
```
[
  {type: RelationType.Superclass, entityIds: ["pug", "dog"]},
  {type: RelationType.Superclass, entityIds: ["poodle", "dog"]},
  {type: RelationType.Superclass, entityIds: ["dog", "mammal"]},
  {type: RelationType.Superclass, entityIds: ["dog", "human companion"]},
  {type: RelationType.Superclass, entityIds: ["cat", "mammal"]},
  {type: RelationType.Superclass, entityIds: ["mammal", "animal"]},
  {type: RelationType.Superclass, entityIds: ["animal", "life form"]},
  {type: RelationType.Superclass, entityIds: ["life form", "everything"]},
]
```


## III-2 SuperordinateLocation

**rules**
```
  allowedEntitiesPattern: [[EntityClass.Location, EntityClass.Location]],
  allowedSameEntityClassesOnly: true,
  asymmetrical: true,
  multiple: true,
  cloudType: false,
  treeType: true,
  attributes: [],
```

**example**
```
[
  {type: RelationType.SuperordinateLocation, entityIds: ["Brno", "South Moravia"]},
  {type: RelationType.SuperordinateLocation, entityIds: ["Brno", "Margraviate of Moravia"]},
  {type: RelationType.SuperordinateLocation, entityIds: ["South Moravia", "Czech Republic"]},
  {type: RelationType.SuperordinateLocation, entityIds: ["House of David", "Brno"]},
]
```

## III-3 Synonym

**rules**
```
  allowedEntitiesPattern: [[EntityClass.Action], [EntityClass.Concept]],
  allowedSameEntityClassesOnly: false,
  asymmetrical: false,
  multiple: true,
  cloudType: true,
  treeType: false,
  attributes: [],
```

**example**
```
[
  {type: RelationType.Synonym, entityIds: ["dog", "pes", "doggie", "hafík"]},
]
```

## III-4 Antonym

**rules**
```
  allowedEntitiesPattern: [
    [EntityClass.Action, EntityClass.Action],
    [EntityClass.Concept, EntityClass.Concept],
  ],
  allowedSameEntityClassesOnly: true,
  asymmetrical: false,
  multiple: true,
  cloudType: false,
  treeType: false,
  attributes: [],
```

**example**
```
[
  {type: RelationType.Antonym, entityIds: ["big", "small"]},
  {type: RelationType.Antonym, entityIds: ["to starve", "to eat"]},
]
```

## III-5 Troponym

**rules**
```
  allowedEntitiesPattern: [[EntityClass.Action]],
  allowedSameEntityClassesOnly: true,
  asymmetrical: false,
  multiple: true,
  cloudType: true,
  treeType: false,
  attributes: [],
```

**example**
```
[
  {type: RelationType.Troponym, entityIds: ["talk", "gossip", "scream", "whisper"]},
]
```

## III-6 PropertyReciprocal

**rules**
```
  allowedEntitiesPattern: [[EntityClass.Concept, EntityClass.Concept]],
  allowedSameEntityClassesOnly: true,
  asymmetrical: false,
  multiple: false,
  cloudType: false,
  treeType: false,
  attributes: [],
```

**example**
```
[
  {type: RelationType.PropertyReciprocal, entityIds: []},
]
```

## III-7 SubjectActantReciprocal

**rules**
```
  allowedEntitiesPattern: [[EntityClass.Action, EntityClass.Action]],
  allowedSameEntityClassesOnly: true,
  asymmetrical: false,
  multiple: false,
  cloudType: false,
  treeType: false,
  attributes: [],
```

**example**
```
[
  {type: RelationType.SubjectActantReciprocal, entityIds: ["talk", "listen"]},
]
```

## III-8 ActionEventEquivalent

**rules**
```
  allowedEntitiesPattern: [
    [EntityClass.Action, EntityClass.Concept],
    [EntityClass.Concept, EntityClass.Action],
  ],
  allowedSameEntityClassesOnly: false,
  asymmetrical: false,
  multiple: false,
  cloudType: false,
  treeType: false,
  attributes: [],
```
**example**
```
[
  {type: RelationType.ActionEventEquivalent, entityIds: []},
]
```

## III-9 Related

**rules**
```
  allowedEntitiesPattern: [], // any combination is allowed
  allowedSameEntityClassesOnly: false,
  asymmetrical: false,
  multiple: true,
  cloudType: false,
  treeType: false,
  attributes: [],
```


**example**
```
[
  {type: RelationType.Related, entityIds: ["pen", "paper"]},
  {type: RelationType.Related, entityIds: ["paper", "to write"]},
  {type: RelationType.Related, entityIds: ["paper", "banknote"]},
]
```

## III-10 Classification

**rules**
```
  allowedEntitiesPattern: [
    [EntityClass.Person, EntityClass.Concept],
    [EntityClass.Location, EntityClass.Concept],
    [EntityClass.Object, EntityClass.Concept],
    [EntityClass.Group, EntityClass.Concept],
    [EntityClass.Event, EntityClass.Concept],
    [EntityClass.Statement, EntityClass.Concept],
    [EntityClass.Territory, EntityClass.Concept],
    [EntityClass.Resource, EntityClass.Concept],
  ],
  allowedSameEntityClassesOnly: false,
  asymmetrical: true,
  multiple: true,
  cloudType: false,
  treeType: true,
  attributes: [],
```

**example**
```
[
  {type: RelationType.Classification, entityIds: ["P:David", "C:human"]},
  {type: RelationType.Classification, entityIds: ["O:pen", "C:pen"]},
  {type: RelationType.Classification, entityIds: ["L:David's home", "C:townhouse"]},
]
```

## III-11 Identification

**rules**
```
  allowedEntitiesPattern: [], // any combination is allowed
  allowedSameEntityClassesOnly: false,
  asymmetrical: false,
  multiple: true,
  cloudType: true,
  treeType: false,
  attributes: [Certainty],
```

**example**
```
[
  {type: RelationType.Identification, entityIds: ["David from text 1", "David from text 2"], certainty: [Certainty.Certain]},
  {type: RelationType.Identification, entityIds: ["David from text 1", "David from text 14"], certainty: [Certainty.AlmostCertain]},
  {type: RelationType.Identification, entityIds: ["David from text 2", "Batman"], certainty: [Certainty.Possible]},
  {type: RelationType.Identification, entityIds: ["Batman", "Spiderman"], certainty: [Certainty.False]},
]
```

## III-12 Holonym

> Holonymy is part -> whole relation. It is needed e.g. to study places (real-life example on gates of a religious house in [this article](https://docs.google.com/document/d/1yQl3y9PBqPF9xOhyiwFkxebxPh9eL-4XjiehDy-o6zU/edit#)): e.g. an interrogation happens at the gate of a religious house. Here, of course, it is not enough to know that this happened at a C gate; we also need to maintain the relation to the C "religious house" (i.e. we need to know that this L gate was a gate of a religious house). This relation if of course is not one of superclass: the C "gate of a religious house" is not an instance of a religious house (hypernymy aka superclass), but a part of one (holonymy).
> Solution: this Location "gate of Sant'Eustorgio convent in Milan" has the class C "gate of a religious house", and this C "gate of a religious house" has the holonym C religious house.


**rules**
```
  allowedEntitiesPattern: [[EntityClass.Concept, EntityClass.Concept]],
  allowedSameEntityClassesOnly: true,
  asymmetrical: true,
  multiple: true,
  cloudType: false,
  treeType: true,
  attributes: [],
```


**example**
```
[
  {type: RelationType.Holonym, entityIds: ["gate of a religious house", "religious house"]},
]
```

## III-13 Implication
> Implication (aka entailment, but I take the liberty of choosing a more general-usage word) means that an action implies another. E.g., A "entered" (a space) also implies "was moving", and "was drunk" implies "was (previously) drinking alcohol". It is essentially there to enrich data with implied DDB2 relations (BTW at elvl4).


**rules**
```
  allowedEntitiesPattern: [[EntityClass.Action, EntityClass.Action]],
  allowedSameEntityClassesOnly: true,
  asymmetrical: true,
  multiple: true,
  cloudType: false,
  treeType: true,
  attributes: [],
```


**example**
```
[
  {type: RelationType.Implication, entityIds: ["entered", "moved"]},
  {type: RelationType.Implication, entityIds: ["was drunk", "was drinking (before)"]},
]
```


# IV Roadmap

**"Pure" Entity Relations**
* [x] models in shared/types/relations.ts
* [x] API endpoints
* [x] BE implementation
  - [#1186](https://github.com/DISSINET/InkVisitor/issues/1186)
* [ ] GUI design for relation handling in Detail [1218](https://github.com/DISSINET/InkVisitor/issues/1218)
* [ ] GUI implementation [#1219](https://github.com/DISSINET/InkVisitor/issues/1219)

**In-Statement "Relations"** (actant classifications and identifications)
* [x] Updated IStatement model + BE implementation
* [x] Updated IResponseStatement model (just add entityIds) + BE implementation [#1183](https://github.com/DISSINET/InkVisitor/issues/1183)
* [x] GUI design + implementation [#1184](https://github.com/DISSINET/InkVisitor/issues/1184)


**In-Statement "Relations" for Details**
* [x] Extended IResponseDetail model
* [x] BE implementation
* [ ] GUI design Used in in-statement relations in Detail [#1216](https://github.com/DISSINET/InkVisitor/issues/1216)
* [ ] Implementation [#1215](https://github.com/DISSINET/InkVisitor/issues/1215) 


**EntityTag Tooltip info**
* [x] IResponseTagInfo model
* [x] BE implementation [#1185](https://github.com/DISSINET/InkVisitor/issues/1185)
* [ ] API endpoint
* [ ] GUI design [#1182](https://github.com/DISSINET/InkVisitor/issues/1182)
* [ ] GUI implementation - new query for the component


**Parsing (@tom)**
* [ ] Prepare testing dataset [#](https://github.com/DISSINET/InkVisitor/issues/1217)

**Later**
* [ ] Validate relations based on the RelationRule dictionaries
* [ ] Apply relations to the template system
* [ ] Test relations in GUI

