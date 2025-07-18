> 1. _This documentation is based on Google Gemini 2.5 Flash_.
> 1. This is a bilingual website to be hosted as a Github page. The French and English Canadian text are manage within a Json file.
> 1. Technology stack is NodeJS, Yarn, VueJS, Tailwind CSS.



# Setting requirements

## First check your workstation setup

### First [_Node Version Manager_ (nvm)](https://github.com/nvm-sh/nvm) then Node

NodeJS should not be install globally. If so delete it (and _npm_). 
```
sudo rm -rf /usr/local/bin/{node,npm,npx}
sudo rm -rf /usr/local/lib/node_modules
```

1. Now restart from scratch by first installing **nvm**.
1. Install the version LTS of **NodeJS** (including **npm**) via **nvm** : `nvm install --lts`.
1. Make sure that this LTS version is the default every time your launch a Terminal window : `nvm alias default lts`
1. Install **yarn** : `npm install -g yarn`


&nbsp;

## Setup the project

> _« `myProject` » is a placeholder for this documentation. Replace it by your project's directory._

Create the project
```
yarn create vite myProject --template vue
```

Install dependencies
```
yarn
```

## Tailwind CSS

Install Tailwind
```
yarn add -D tailwindcss postcss autoprefixer
```
Initialize it
```
yarn tailwind:init
``

> _If the initializing command line above generates an error in Terminal, try copy/pasting this line `"tailwind:init": "tailwindcss init -p"` within the `scripts` of your **package.json** file._


