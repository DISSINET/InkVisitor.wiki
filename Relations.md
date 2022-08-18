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
  attributes: [Logic, Certainty],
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


# IV Roadmap

**"Pure" Entity Relations**
* [x] models in shared/types/relations.ts
* [x] API endpoints
* [ ] BE implementation
  - [#1186](https://github.com/DISSINET/InkVisitor/issues/1186)
* [ ] GUI design and implementation in Detail


**In-Statement "Relations"** (actant classifications and identifications)
* [x] Updated IStatement model + BE implementation
* [ ] Updated IResponseStatement model (just add entityIds) + BE implementation
  - [#1183](https://github.com/DISSINET/InkVisitor/issues/1183)
* [ ] GUI design + implementation
  - [#1184](https://github.com/DISSINET/InkVisitor/issues/1184)


**In-Statement "Relations" for Details**
* [x] Extended IResponseDetail model
* [ ] BE implementation
* [ ] GUI design Used in in-statement relations in Detail
* [ ] Implementation


**EntityTag Tooltip info**
* [x] IResponseTagInfo model
* [ ] BE implementation
  - [#1185](https://github.com/DISSINET/InkVisitor/issues/1185)
* [ ] API endpoint
* [ ] GUI design
  - [#1182](https://github.com/DISSINET/InkVisitor/issues/1182)
* [ ] GUI implementation - new query for the component


**Parsing (@tom)**


**Later**
* [ ] Validate relations based on the RelationRule dictionaries
* [ ] Apply relations to the template system
* [ ] Test relations in GUI

