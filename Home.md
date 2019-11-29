# documentation.js with markdown theme support

- This fork adds markdown theming support to documentation.js (`--markdown-theme`)
- The default markdown output looks a bit dull, hence this effort

Examples of the custom style:

* https://github.com/berstend/puppeteer-extra/tree/master/packages/puppeteer-extra#api
* https://github.com/berstend/puppeteer-extra/tree/master/packages/puppeteer-extra-plugin#api


## Usage

```bash
# Install
yarn add --dev documentation-markdown-themes

# Update readme with documentation
yarn documentation readme --quiet --shallow --github --markdown-theme transitivebs --readme-file README.md --section API src/index.ts
```

Currently `transitivebs` is the only additional markdown theme.

It's inspired by the customization from [transitive-bullshit](https://github.com/transitive-bullshit/update-markdown-jsdoc) and the puppeteer docs.



## Goal

Since this is using the latest documentation.js it natively supports TypeScript as well.

When I find the time I try to lobby for such a markdown theming support to be added to documentation.js :)