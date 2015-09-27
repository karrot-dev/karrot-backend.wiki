# Technical Requirements
## Build Tools
* apt-get install build-essential

## NodeJS
* Add Repo: `sudo add-apt-repository ppa:chris-lea/node.js`
* Update package list: `sudo apt-get update`
* Install: `sudo apt-get install nodejs`

## Typescript
* `sudo npm install -g typescript` npm = node package manager, -g = global
* `echo 'export PATH="$PATH:$HOME/.npm-global/bin"' >> ~/.bashrc` to make it available via `tsc`
* Compile with `tsc helloworld.ts`

## JSON-Server
* `sudo npm install -g json-server`
* Run: `json-server json_test_data/food_baskets.json`
* Access in Angular Controller: `$http.get('http://localhost:3000/db').then(function(response) {...});`

## SASS
* `sudo apt-get install ruby`
* `sudo gem install sass`
* Usage: `sass --scss frontend/assets/sass/main.sass frontend/assets/css/main.css`