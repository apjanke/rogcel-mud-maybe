# Repo Organization


## Repo Organization

### By Files

* `index.html`, `*.html`    - frontend code and main frontend SPA
* `src/`                    - code for the frontend/client
* `style/`, `images/`       - frontend stuff
* `server/`                 - backend code
  * `src/`                  - backend supporting code
    * `<foo>/`              - AFA function definition
      * `function.json`, `index.ts`
    * `endpoints/`          - code corresponding to AFA endpoints
      * `<foo>.ts`          - AFA "foo" endpoint definition
    * `<foo>.ts`            - Implementation for the `endpoints/<foo>/` AFA endpoint
    * `rooms/`
      * `data/`
        * `roomData.jsnon`  - Dungeon definition for this particular dungeon
  * `*/`                    - AFA endpoint definitions
  * `dist/`                 - compiled JS (from TS) for backend
  * `host.json`             - ???
  * `package[-lock].json`   - NPM stuff for server package
  * `template.json`         - ARM template for deploying infrastructure
* `.github/`
  * `workflows/`            - GH Actions workflow definitions


### By Component

* Frontend
  * `*.html`
  * `*.png`
  * `src/`
  * `style/`
  * `images/`
  * `fonts/`
* Backend
  * `server/`
* Other (Common, Infra, etc.)
  * `.github/`
    * `workflows/`            - GH Actions workflow definitions
  * `server/`                 - A couple common infra things are under `server/`
    * `template.json`         - Azure ARM template for infra deployment
