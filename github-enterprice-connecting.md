# Using `@octokit/rest` to connect to enterprise github

## Loading certificates
```
let caFiles = ['/ssl/SAPNetCA_G2.crt', '/ssl/SAPGlobalRootCA copy.crt']
const fs = require('fs');

let ca = caFiles.map(function (caFile) {
    return fs.readFileSync(caFile, {encoding: 'utf8'});
});
```


## Setting up octokit
```
const octokit = require('@octokit/rest')({
  timeout: 5000, // 0 means no request timeout
  requestMedia: 'application/vnd.github.v3+json',
  headers: {
    'user-agent': 'octokit/rest.js v1.2.3' // v1.2.3 will be current version
  },

  // change for custom GitHub Enterprise URL
  host: 'github.wdf.sap.corp',
  pathPrefix: '/api/v3',
  protocol: 'https',

  // advanced request options
  // see https://nodejs.org/api/http.html
  proxy: undefined,
  ca: ca,
  rejectUnauthorized: undefined,
  family: undefined
});
```
## Authenticating the Github personal token

```
octokit.authenticate({
  type: 'token',
  token: 'Github personal token'
});
```

## Printing all your issues
```
octokit.issues.getAll({filter: 'assigned'}).then(function (results) {
  console.log(results.data);
}).catch(function (err) {
  console.log(err);
})
```

See (API format notes)[github-api-format-notes]. 
