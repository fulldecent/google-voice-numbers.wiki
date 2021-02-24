Here is how to also get all the numbers from VOIP.ms.

Use API password

Use ONLY area codes you care about

```sh
seq 201 999 | xargs -n1 -P10 bash -c 'i=$0; url="https://voip.ms/api/v1/rest.php?api_username=YOURUSERNAME&api_password=YOURPASSWORD&method=searchDIDsUSA&type=starts&query=${i}"; curl -O -s $url; echo $url'
```

```sh
base="https://voip.ms/api/v1/rest.php?api_username=XXX&api_password=XXX&method=searchDIDsUSA&type=starts&query="
seq 201 999 | xargs -n1 -P10 -I '{}' curl $base{} -o {}.json
```

```sh
cat * | jq '.. | .did?' | sort -u | tr -d '"'
```