# Development and testing

#### Start dockerized environment for testing

At first, is required to start a dockerized environment for testing. To do this, run:
```bash
git clone https://github.com/davidemiceli/chainode.git
cd chainode/
DB=couchbase npm run start-dev-env
docker exec -it nodejs npm install
npm run create-dev-topics
npm run init-db
```
To close the dockerized environment:
```bash
npm run stop-dev-env
```

#### Run unit tests
After dockerized environment is started, run unit tests:
```bash
docker exec -it nodejs npm test
```

#### Manual testing
```bash
docker exec -it nodejs /bin/bash -c "CONFIGS=/app/test/configs/generic.json npm start"
```

#### Web Console
The first time, install all required packages:
```bash
docker exec -it nodejs /bin/bash -c "cd web-console/frontend && npm install"
```
Then, to build the frontend type:

*for development mode*
```bash
docker exec -it nodejs build-webconsole-dev
```
*for production*
```bash
docker exec -it nodejs build-webconsole-prod
```