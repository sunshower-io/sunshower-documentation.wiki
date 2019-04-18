# Getting Started
1. Install NPM globally if it is not already
1. Install vuepress: `npm install -g vuepress` or `sudo npm install -g vuepress`
1. Install glob: `npm install glob --save`
1. Install front-matter: `npm install front-matter --save`


## Run Dev:
vuepress build

## Run Build:
vuepress build

# Publishing

Run:  
1. git clean -fd
1. vuepress build
1. Ensure a copy of the CNAME file is in the docs directory
1. git add docs
1. git commit -am "message"
1. Submit pull request.  Site will automatically be built upon merging


# How to write a document

1. Determine which existing category the document should be added to (the defaults are "guide" and "management"
1. If neither category is suitable, create a new folder with the appropriate category name under `pages/en/`
1. Add the page (`<name>`.md) to the directory
1. Write the documentation

If you need to rearrange the order of a document in the tree, simply add a `order: <ord>` to the front matter of the page.  Front matter is a YAML-style header on the file.  See `pages/en/guide/introduction.md` for an example.

