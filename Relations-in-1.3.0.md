# Information
This page summarizes the work and discussions on Semantic Relations from the technological and implementation perspective:


# Links
- [Miro board](https://static.miro-apps.com/gmeet/#/board?mtt=783dsc4jmniv&meet_origin=&boardId=uXjVPfVqptI%3D&boardAccessToken=udvZPG8dlNxF5ezmrxbo3VuhrWQfNDei)
- [White paper](https://docs.google.com/document/d/1cqr-kIF_W6voea7RHjf1vFv-BRKRdcFIiqDLLfjK7BE/edit#heading=h.5tgjeuq4fllf)
- [Data model diagram](https://app.diagrams.net/#G1bKvqEKr6JzPWryVg-vYudQy_4KvuzHS9)


# Roadmap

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


### Examples
