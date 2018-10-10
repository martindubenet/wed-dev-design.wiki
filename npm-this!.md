This is a simple tutorial to refer as a vanilla set-up guide for a new bootstrap (v.4) project.
Tutorial reference:

* medium.com/afosto/how-to-setup-a-bootstrap-project-like-bootstrap-does-it-3825a726b09aReference

# $ command lines

## Create the folder
    $ cd ~/projects
    $ mkdir project_folder
    $ cd projects_folder

## Generate the package.json for Node

This next command will launch the utility that will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

    $ npm init

1. `package name` : _Leave_default_value_
2. `version` :  _Leave_default_value_
3. `description` : _Describe this project_
4. `entrey point` : _**index.html**_
5. `test command` : _Leave_empty_
6. `git repository` : _Optional_
7. `keywords` : _Leave_empty_
8. `author` : _My name_
9. `licence` : _Leave_empty_

## Add dependencies

1. [autoprefixer](https://www.npmjs.com/package/autoprefixer) to add prefixes where needed.
2. [clean-css](https://www.npmjs.com/package/clean-css) to create minified versions.
3. [node-sass](https://www.npmjs.com/package/node-sass) to compile scss/Sass to css.
4. [postcss](https://www.npmjs.com/package/postcss) to actually use autoprefixer.
5. [stylelint](https://www.npmjs.com/package/stylelint) to check the code for mistakes.

`$ npm install <package_name> -D`.

The trailing `-D` at the end of command lines is to identify it as part of "devDependency"

#### On at a time

    $ npm install autoprefixer -D
    $ npm install clean-css -D
    $ npm install node-sass -D
    $ npm install postcss -D
    $ npm install stylelint -D

#### Or all at once

    npm install node-sass clean-css-cli autoprefixer postcss-cli stylelint stylelint-scss stylelint-order stylelint-config-standard stylelint-config-recommended-scss watch -D && npm install bootstrap@4.1.3