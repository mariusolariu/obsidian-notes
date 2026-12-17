## Fibre-admin-portal

Start it with this bash script:  ~/.local/bin/fibre-admin-api. -> see what this script does and then adjust your environment so you can just start it easier next time

Use alias:

 ```bash
 sadmin
 ```
 <br/> 



## Fibre-tenant-portal
Backend: (you might have to pass some env variables or make sure they are set)

 ```bash
 npm run start --workspace=apps/backend 
 ```

Start OpenSearch and Wiremock (go to packages/fullstack-test)
```bash
npm run stack:up
```

  

This does this:
   `docker compose -f docker-compose.fullstack.yml up -d`
  
So now you need to run this script to make **cognito work** locally with the mocks from wire mock:
```bash
npx tsx -e "import('./setup/global-setup.ts').then(m => (m.default.default ?? m.default)())"
```


What is PK, SK in context of dynamo db tables / no sql ?

#### Login code snippet

1. In terminal in the repo folder:
```sh
T=packages/fullstack-tests/.artifacts/tokens.json; K=tenantB; U=tenantb-user; P=CognitoIdentityServiceProvider.fullstack-client-b; printf "localStorage.clear();localStorage.setItem('devTenantId','TENANTB');localStorage.setItem('$P.LastAuthUser','$U');localStorage.setItem('$P.$U.idToken','%s');localStorage.setItem('$P.$U.accessToken','%s');localStorage.setItem('$P.$U.refreshToken','unused');localStorage.setItem('$P.$U.clockDrift','0');location.reload();" "$(jq -r .$K.idToken $T)" "$(jq -r .$K.accessToken $T)" | pbcopy && echo copied
```

2. Then in console just paste the JS code from your clipboard