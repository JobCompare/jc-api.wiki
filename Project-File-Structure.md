# Tree View
```
.
├── .bin/
├── apidoc/
├── config/
├── integrations/
├── managers/
├── models/
├── routes/
├── tests/
├── .editorconfig
├── .eslintrc
├── .gitignore
├── .nvmrc
├── LICENSE
├── package.json
├── README.md
├── logging.js
└── server.jsmd
├── logging.js
└── server.js
```
# Description

* .bin: bash scripts used npm scripts; executions defined in package.json
* apidoc: folder where generated apidoc resides, can be reached with /apidoc
* integrations: 3rd party api integrations for the app (i.e glassdoor)
* managers: main logic for the api, glue between models and integrations
* models: the structure of what information will be stored in the DB
* routes: definition of what endpoints can be called; all files that have a suffix of *Route.js or middleware belong here
* test: unit tests for source code in app; all files that have prefix of test*.js belong here
