You can install the library using the following command:

```bash
npm install itallorian-newrelic
```

## Requirements

Add the following variables to your environment:

- `IRNR_ACCOUNT_ID`: Your New Relic Account ID // >2.0 (ignore it if not)
- `IRNR_USER_KEY`: User key present in New Relic configuration // >2.0 (ignore it if not)
- `IRNR_INGESTION_KEY`: Ingestion key present in New Relic configuration // >2.0 (use only `LICENSE_KEY` it for)
- `IRNR_SERVICE_NAME`: Name of your service // >2.0 (use only `SERVICE_NAME` it for)
- `IRNR_HOST_NAME`: Your host name // >2.0 (use only `HOST_NAME` it for)

## **Usage  Examples:**

```markdown
const  irNewRelic  =  require('itallorian-newrelic');

//  Example  1
irNewRelic.Log("Your Log Message"); 

//  Example  2
irNewRelic.Log("Your Error Log Message",  irNewRelic.LogLevel.ERROR);
``` 