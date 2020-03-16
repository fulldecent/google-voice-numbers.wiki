Here is how to also get all the numbers from VOIP.ms.

```sh
seq 201 999 | xargs -n1 -P10 bash -c 'i=$0; url="https://voip.ms/api/v1/rest.php?api_username=YOURUSERNAME&api_password=YOURPASSWORD&method=searchDIDsUSA&type=starts&query=${i}"; curl -O -s $url; echo $url'
```