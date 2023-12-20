## Git issue life cycle

* create branches from issues when possible, so everything stays linked
* Squash and merge PR - all changes connected to issue in one commit

## Code style

Readability is one of the most important concepts so we don't have to use comments and it's easier to develop and fix things.

### Handling boolean props in components
I found convenient NOT to use prop={true}
- If the default is positive, use opposite as a prop:\
e.g.: default is enabled then prop will be disabled = false\
then you add prop to component only when you need to disable only as prop name:\
`<Button disabled />`

- If the default is negative (we don't want inverted or leftMargin by default) use the logic as it is\
e.g. leftMargin is disabled by default and we want to add it only sometimes then prop is leftMargin = false\
Usage in component: `<StyledColumn leftMargin />`

so we don't have to use prop={true} (also prop={false} because it's the default) at all. It's the way how to simplify codebase and make it more readable.\
Use only when conditional rendering needed.\
e.g.: prop={state ? true : false}

### Rendering components outside of main render function

- All functions for rendering outside of official render() fn must be wrapped to useCallback with particular [dependencies] 
Otherwise it re-renders on every props from parent change

### Cleaning imports and loggers

Don't forget to clean up imports and loggers after your work!\
To clean up unused imports use shortcut: `alt+shift+o`

### theme inside component

If you want the theme to work properly also with dark mode outside of styled components, use themeContext:\
<code>const themeContext = useContext(ThemeContext)</code>\
<code>themeContext.color.gray</code>\

