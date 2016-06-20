`dnsapi.ini` record template:
```
# CloudFlare    Global API key                          Email address
cloudflare      xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx   user@domain.com
```
`domains.ini` record template:
```
# CloudFlare                                Zone ID                             TTL
example4.com    example4        cloudflare  xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx    1
```

CloudFlare uses a RESTful JSON-based API for creating records. It requires your global API key and associated e-mail address from your CloudFlare account and the zone ID for the domain you want to update. Copy your global API key and e-mail address into the `cloudflare` line in `dnsapi.ini` replacing the x's and "user@domain.com" in the template record. The zone ID goes in the `domains.ini` file on the line for the domain you want to update, replacing the string of x's in the template record. You may omit the time-to-live (TTL) field, in which case it will default to a value of 1 which CloudFlare interprets as automatic determination of the TTL. If you want to specify a TTL, it's expressed in seconds and a good value would be 3600 (1 hour) since DKIM records don't change often.

To find your global API key, go into "My Settings" and scroll down to the "API Key" section. You'll find a button there to view the API key and copy it to the clipboard for pasting into `dnsapi.ini`.

To find the zone ID for a zone the only way is to use the API to list your zones. You can do this manually with:
```
curl -X GET "https://api.cloudflare.com/client/v4/zones?name=example.com&status=active&page=1&per_page=20&order=status&direction=desc&match=all" \
  -H "X-Auth-Email: user@example.com" \
  -H "X-Auth-Key: c2547eb745079dac9320b638f5e225cf483cc5cfdda41" \
  -H "Content-Type: application/json"
```
Replace the email address and API key value in the `X-Auth-Email` and `X-Auth-Key` header values with your own. The output is unformatted JSON. If you have more than 20 domains this will only list the first 20, increment the value of the `page` query-string variable and run the command again to get the next 20. Find the item with the domain name you're looking for in the `name` attribute, it's zone ID is the value of the `id` attribute.