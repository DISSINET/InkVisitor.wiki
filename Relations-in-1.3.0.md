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

**examples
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
```

**example**

## III-3 Synonym

**rules**
```
```

**example**

## III-4 Antonym

**rules**
```
```

**example**

## III-5 Troponym

**rules**
```
```

**example**

## III-6 PropertyReciprocal

**rules**
```
```

**example**

## III-7 SubjectActantReciprocal

**rules**
```
```

**example**

## III-8 ActionEventEquivalent

**rules**
```
```

**example**

## III-9 Related

**rules**
```
```

**example**

## III-10 Classification

**rules**
```
```

**example**

## III-11 Identification

**rules**
```
```

**example**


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

