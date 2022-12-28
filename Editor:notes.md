# SCExAO wiki contributor info

This will be particularly relevant for contributors working offline in their own IDE.

## Finding resources

This wiki implementation on github is called "Gollum wiki".

https://github.com/gollum/gollum/wiki

## Links

Please prefer relative syntax for links. Example taken from `Home.md`:
```
* [Settings and common commands](./Settings-and-common-commands)
```
rather than:
```
* [Settings and common commands](https://github.com/scexao-org/scexao-wiki/wiki/Settings-and-common-commands)
```

## Delimiter and file organization

Keep files in the root folder. Name files such that `:` can be used as a folder-level delimiter.
This is useful to generate the `_Sidebar.md`.

## _Sidebar

I used a [node package](https://github.com/adriantanasa/github-wiki-sidebar) to generate and maintain [_Sidebar.md](./_Sidebar.md), from my local machine. To install the package:
```bash
npm install -g github-wiki-sidebar
```

And then, within the wiki folder:
```bash
github-wiki-sidebar
```
