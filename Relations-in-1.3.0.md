# Information
This page summarizes the work and discussions on Semantic Relations from the technological and implementation perspective:

# Links
- [Miro board](https://static.miro-apps.com/gmeet/#/board?mtt=783dsc4jmniv&meet_origin=&boardId=uXjVPfVqptI%3D&boardAccessToken=udvZPG8dlNxF5ezmrxbo3VuhrWQfNDei)
- [White paper](https://docs.google.com/document/d/1cqr-kIF_W6voea7RHjf1vFv-BRKRdcFIiqDLLfjK7BE/edit#heading=h.5tgjeuq4fllf)


# Road Map

"Pure" Entity Relations
[ ] models in shared/types/relations.ts
[ ] API endpoints
[ ] BE implementation
[ ] GUI design and implementation

In-Statement "Relations" (actant classifications and identifications)
[ ] Updated IStatement model + BE implementation
[ ] Updated IResponseStatement model (just add entityIds) + BE implementation
[ ] GUI design + implementation

In-Statement "Relations" for Details
[ ] Extended IResponseDetail model + BE implentation
[ ] Used in-statement in relations in detail
[ ] GUI design + implementation

EntityTag Popup info
[ ] IResponseTagInfo model
[ ] API endpoints
[ ] BE implementation
[ ] GUI design
[ ] GUI implementation - new query for the component

Later
[ ] Validate relations based on the RelationRule dictionaries
[ ] Apply relations to the template system
[ ] Test relations in GUI
