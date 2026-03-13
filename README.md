# oclweb3
OCL TermBrowser v3 user interface for terminology management using an OCL Terminology Server

### Run Dev
1. docker-compose up -d
2. Visit http://localhost:4002

### Run Dev with KeyCloak (SSO)
1. docker-compose -f docker-compose.yml -f docker-compose.sso.yml up -d
2. Visit http://localhost:4002

### Run Production (do check CORS origin policy with API_URL)
1. docker-compose -f docker-compose.yml up -d
2. Visit http://localhost:4002


### Authenticate via Browser Console (Dev)
When running against a remote API (e.g. `https://api.openconceptlab.org`), you can authenticate by pasting the following into your browser console. Replace `[user_id]` and `[token]` with your OCL username and API token.

```js
fetch('https://api.openconceptlab.org/users/[user_id]/', {headers: {Authorization: 'Token [token]'}})
  .then(r => r.json())
  .then(u => { localStorage.setItem('token', '[token]'); localStorage.setItem('user', JSON.stringify(u)); location.reload(); })
```

### Eslint
docker exec -it <container_name> bash -c "eslint src/ --ext=.js*"


#### Major/minor version increase

In order to increase major/minor version you need to set the new version in [package.json](package.json).
