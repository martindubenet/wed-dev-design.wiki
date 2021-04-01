### Requires NodeJS (and the included npm)

> https://nodejs.org/en/download/

<p>&nbsp;</p>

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
Some additional npm packages to carry out the compilation and type checking processes: [**Babel**](https://babeljs.io/) for generating clean, optimized and compiled JavaScript code, [**cross-env**](https://www.npmjs.com/package/cross-env) to have a single command without worrying about setting or using the environment variable properly for the Windows or Linux/MacOS platforms, [**rimraf**](https://www.npmjs.com/package/rimraf) the UNIX command `rm -rf` for node and [**TypeScript**](https://www.typescriptlang.org/) adds optional types to JavaScript that support tools for large-scale JavaScript applications for any browser, for any host, on any OS.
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
> Pay attention to the line `"include": ["src/**/*.ts"]` above where we set the sources reposity to be used as « `src/` ». To know more available configuration options for the TypeScript go to [typescriptlang.org/tsconfig](https://www.typescriptlang.org/tsconfig)

### Set Babel

```
touch .babelrc.json
```
Copy/Paste the following options for compiling your Sass and JS:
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
> In the above example there are two extra [babel settings](https://babeljs.io/docs/en/options) included that instruct the Babel compiler to remove any **comments** in the source code and **minify** the JavaScript output.

<p>&nbsp;</p>

## The sources

Create the repository where all the originals (_uncompiled_) files for developpers :

```
mkdir src
```

<p>&nbsp;</p>

## Refer to this set of tutorials : 

1. https://www.devextent.com/import-es-modules-in-nodejs-with-typescript-and-babel/
1. https://www.devextent.com/dart-sass-javascript-implementation-npm-compile-sass/
1. https://www.devextent.com/npm-compile-sass/

