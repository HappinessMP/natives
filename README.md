# GTA IV Natives

The native functions of Grand Theft Auto IV, one Markdown file per native, with what the
HappinessMP community found out about them.

**Browse them on [happinessmp.net/natives](https://happinessmp.net/natives)**: search, categories,
and for every native how to call it from HappinessMP scripts in Lua and JavaScript.

## Contributing

Know what a native does, or found a mistake? Every page on the website has an *Edit on GitHub*
link that opens the right file here. Change it and open a pull request. Once it is merged, the
website shows it after its next nightly update.

Please describe what you have tested in the game, not what you guess. Short and plain is best:
what the native does, what the arguments mean, what it returns, and anything surprising
(limits, what other players see, when it has no effect).

## File format

Every file looks like this. Only the text below `## Description` is free form.

````markdown
# SET_CHAR_PROP_INDEX

## Declaration
```cpp
// 0x5FE95249
void SET_CHAR_PROP_INDEX(int charIndex, int position, int newPropIndex);
```

### Arguments
- **int:** charIndex
- **int:** position
- **int:** newPropIndex

### Results

## Description
Puts a prop (an extra model like a hat or glasses) on the char at the given position.
````

- Line 5 is the hash, line 6 the declaration. Both are read by tools, keep their format.
- In the description, write other natives in backticks, like `` `CLEAR_CHAR_PROP` ``: the website
  links them to their page.
- Tables, **bold**, `code` and [links](https://happinessmp.net) work.

## Editor definitions

The website also builds the editor definitions from these files: `hmp-definitions.lua` (Lua
Language Server) and `hmp-definitions.d.ts` (TypeScript / JavaScript), with every native and the
HappinessMP script functions. Download them on [happinessmp.net/natives](https://happinessmp.net/natives),
setup in [Editor Setup](https://happinessmp.net/docs/scripting/editor-setup).

## License

The descriptions are licensed under
[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
You may copy and adapt them, also in other projects, if you:

- name **HappinessMP** as the source and link to <https://happinessmp.net/natives> or this
  repository, and
- share your version under the same license.

Names, hashes and signatures of the natives come from the game and are not covered by the
license. By contributing, you agree that your contribution is published under the same license.
