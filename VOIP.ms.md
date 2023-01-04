# Get all available numbers from VOIP.ms

API documentation: https://voip.ms/m/apidocs.php

Need API password access.

ONLY scrape area codes you care about.

```sh
seq 201 999 > areacodes.txt
```

Then scrape in parallel:

```sh
APIUSER=...
APIPASS=...
BASE="https://voip.ms/api/v1/rest.php?api_username=$APIUSER&api_password=$APIPASS&method=searchDIDsUSA&type=starts&query="

cat areacodes.txt | xargs -n1 -P10 -I '{}' curl $BASE{} -o {}.json
```

Save output:

```sh
cat *.json | jq '.. | .did?' | sort -u | tr -d '"' > numbers.txt
```

