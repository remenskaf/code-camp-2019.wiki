// install json server
npm install -g json-server

Start Servers
json-server --watch src/data/beer.json --port 3001
json-server --watch src/data/beers.json --port 3002


http://localhost:3001/beer
http://localhost:3002/beers

