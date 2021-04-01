### Requires NodeJS (and the included npm)

> https://nodejs.org/en/download/

## Set the « package.json »

### Install _Sass_ and _Clean CSS_ packages
We will compile _SASS_ `.scss` files to `.css` using [_DART Sass_](https://sass-lang.com/blog/libsass-is-deprecated) and _ES Modules_, for including _Babel_ compiler in your project.
```
npm install node-sass clean-css-cli --save-dev
```
### Set _ES Modules_
Edit your `package.json` file to add the following line under the `"name"` declaration to define that we use _**ES Modules**_ in _NodeJS_:
```
	"type": "module",
```

### More packages
Some additional npm packages to carry out the compilation and type checking processes:
```
npm install cross-env @babel/cli @babel/core @babel/preset-env @babel/preset-typescript rimraf typescript --save
```

### Set the TypeScript compiler
At the root of the project, at the same level as your `package.json` file, create a new file named `tsconfig.json`.
```
touch tsconfig.json
```
Copy/Paste the following compiler options in that new file:
##### `tsconfig.json`
```
{
	"compilerOptions": {
		"allowSyntheticDefaultImports": true,
		"isolatedModules": true,
		"strict": true,
		"module": "esnext",
		"lib": ["ES2019"],
		"noEmit": true,
		"moduleResolution": "node",
		"skipLibCheck": true
	},
	"include": ["src/**/*.ts"],
	"exclude": ["node_modules/**/*", "dist/**/*"]
}
```
> To know more available configuration options for the TypeScript go to [typescriptlang.org/tsconfig](https://www.typescriptlang.org/tsconfig)

### Set Babel

```
touch .babelrc.json
```
Copy/Paste the following options for compiling your Sass:
##### `.babelrc.json`
```
{
  "presets": [
    ["@babel/preset-env", { "modules": false, "targets": { "node": true } }],
    ["@babel/preset-typescript"]
  ],
  "ignore": ["node_modules"],
  "comments": false,
  "minified": true
}
```

<p>&nbsp;</p>

## Refer to this set of tutorials : 

1. https://www.devextent.com/import-es-modules-in-nodejs-with-typescript-and-babel/
1. https://www.devextent.com/dart-sass-javascript-implementation-npm-compile-sass/
1. https://www.devextent.com/npm-compile-sass/

