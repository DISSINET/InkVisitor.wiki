## Git issue life cycle

* name branches by issue title
* Link pull request to issue by: Close #{issue-id}
* Squash and merge PR - all changes connected to issue in one commit

## Code style

**handling boolean props in components**
- If the default is, use opposite as a prop:
e.g.: default is enabled then prop is disabled = false
then you add prop to component only when you need to disable only as prop name:
<Button disabled />

- If the default is negative
e.g. leftMargin is disabled by default and we want to add it only sometimes then prop is leftMargin = false
<StyledColumn leftMargin />

so we don't have to use prop={true} at all
It also simplify codebase.