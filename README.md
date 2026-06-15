# Aurora Partner Web Service (Sandbox)

MuleSoft application exposing Aurora's Partner API (`/api/packages`, `/api/service`)
on CloudHub 2.0 (region `aus-s1`), backed by Salesforce via the
`salesforce:invoke-apex-rest-method` connector. Secured at the API Manager layer by
an automated **OAuth 2.0 Access Token Enforcement** policy (apiId `20542205`).

This is the source-of-truth project. Build it with Maven; do **not** hand-edit the
packaged JAR.

---

## Project structure

```
aurora-partner-app-sandbox/
├── pom.xml                                       # build + (add) deploy config
├── mule-artifact.json
├── src/main/mule/Aurora-Partner-Web-Service.xml  # the flows + Salesforce config
├── src/main/resources/log4j2.xml
└── src/test/resources/log4j2-test.xml
```

Runtime: Mule **4.9.9** · mule-maven-plugin **4.3.0**

---

## Salesforce credentials — externalised (IMPORTANT)

The Salesforce connected-app credentials are **no longer hardcoded**. The config uses
placeholders:

```xml
<salesforce:oauth-client-credentials
    clientId="${salesforce.clientId}"
    clientSecret="${salesforce.clientSecret}"
    tokenUrl="https://aurora-expeditions--aex.sandbox.my.salesforce.com/services/oauth2/token" />
```

The actual values live **only in Runtime Manager**, set as **secured (masked)
properties** — they are never committed and never baked into the artifact.

In Runtime Manager → app → **Settings → Properties**, add (click the padlock for each):

| Property name             | Value                                  |
| ------------------------- | -------------------------------------- |
| `salesforce.clientId`     | current connected-app **Consumer Key**    |
| `salesforce.clientSecret` | current connected-app **Consumer Secret** |

Get the current values in the `aex` sandbox: **Setup → App Manager → [connected app]
→ View → Manage Consumer Details**. Confirm the app is still enabled for the
**client-credentials** OAuth flow and has a **Run As** user assigned.

> A Salesforce sandbox refresh regenerates these keys. When that happens, just update
> the two Runtime Manager properties and restart — **no rebuild required.**

---

## Prerequisites for building / deploying

1. **Anypoint Exchange Maven auth.** The RAML API spec is an Exchange dependency
   (groupId `9e0689a4-bf40-4968-9c23-84271a29099e`). Maven must authenticate to
   Exchange to resolve it. Add a matching `<server>` to your Maven `settings.xml`:

   ```xml
   <server>
     <id>anypoint-exchange-v3</id>
     <username>~~~Client~~~</username>
     <password>YOUR_CONNECTED_APP_CLIENT_ID~?~YOUR_CONNECTED_APP_CLIENT_SECRET</password>
   </server>
   ```

   (Use an Anypoint Platform connected app with Exchange Viewer scope. The `id` MUST
   equal the repository id in `pom.xml`: `anypoint-exchange-v3`.)
   Do **not** commit `settings.xml` — it's already in `.gitignore`.

2. **Anypoint Code Builder** — clone this repo into ACB and open the project folder.

---

## Add the CloudHub 2.0 deployment block

The `pom.xml` is build-only. To deploy, add a `<configuration>` to the
`mule-maven-plugin` (fill in the values marked `<< >>`):

```xml
<plugin>
    <groupId>org.mule.tools.maven</groupId>
    <artifactId>mule-maven-plugin</artifactId>
    <version>${mule.maven.plugin.version}</version>
    <extensions>true</extensions>
    <configuration>
        <classifier>mule-application</classifier>
        <cloudhub2Deployment>
            <uri>https://anypoint.mulesoft.com</uri>
            <provider>MC</provider>
            <environment>Sandbox</environment>
            <target><< your CloudHub 2.0 target / private space name >></target>
            <muleVersion>4.9.9</muleVersion>
            <applicationName>aurora-sanbox-partner-app</applicationName>
            <replicas>1</replicas>
            <vCores>0.1</vCores>
            <connectedAppClientId>${anypoint.clientId}</connectedAppClientId>
            <connectedAppClientSecret>${anypoint.clientSecret}</connectedAppClientSecret>
            <connectedAppGrantType>client_credentials</connectedAppGrantType>
            <properties>
                <!-- non-secret runtime props can go here; secrets go in RM secured props -->
            </properties>
        </cloudhub2Deployment>
    </configuration>
</plugin>
```

> ⚠️ **`applicationName` must match the EXISTING deployed app so you redeploy in place,
> not spin up a parallel app.** The live URL is
> `aurora-sanbox-partner-app-224cic.e8y9ie.aus-s1.cloudhub.io`, so the deployed app
> name appears to be **`aurora-sanbox-partner-app`** (note the "sanbox" typo) — which
> is NOT the same as the Maven `artifactId` (`aurora-partner-app-sandbox`). Confirm the
> exact name in Runtime Manager before deploying. A mismatch creates a second app that
> will contend for the apiId `20542205` autodiscovery binding.

Verify the `target`, `vCores`, and `replicas` against the current deployment's
Settings so you don't downsize it on redeploy.

---

## Build & deploy

```bash
# build only (regenerates artifact.ast correctly from the XML)
mvn clean package

# deploy to CloudHub 2.0
mvn clean deploy -DmuleDeploy \
  -Danypoint.clientId=YOUR_ANYPOINT_CONNECTED_APP_ID \
  -Danypoint.clientSecret=YOUR_ANYPOINT_CONNECTED_APP_SECRET
```

From ACB you can also use the built-in **Deploy to CloudHub 2.0** action, which wraps
the same plugin.

### Post-deploy check
With a fresh OAuth token, call:

```
GET https://aurora-sanbox-partner-app-224cic.e8y9ie.aus-s1.cloudhub.io/api/service?voyage=SVL072S&currency=AUD
Authorization: Bearer <token>
```

Success = a real JSON payload. A `500` with `{"error":"invalid_client_id"}` means the
two secured properties aren't set (or are wrong). Also smoke-test `/api/packages` — it
uses the same Salesforce config, so both recover together.

---

## First-time git setup

```bash
cd aurora-partner-app-sandbox
git init
git add .
git commit -m "Initial commit: externalise Salesforce credentials to secured properties"
git branch -M main
git remote add origin <<your repo URL>>
git push -u origin main
```

---

## Notes / follow-ups

- **Rotate the old secret.** The previously hardcoded Consumer Secret should be
  treated as exposed — regenerate it in the connected app, and use the new value in the
  Runtime Manager secured property.
- **`/service` has no error handler.** Only `/packages` does. Consider adding an
  `on-error-propagate` for `SALESFORCE:*` (and a catch-all `ANY`) to the `/service`
  flow so connector/credential failures return clean JSON instead of a serialized Java
  map / opaque 500.
- **Optional:** externalise `tokenUrl` as `${salesforce.tokenUrl}` too if you ever want
  the same artifact portable across sandbox/prod without a code change.
