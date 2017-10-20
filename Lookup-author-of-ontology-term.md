For work up to this project see log from [20.10.17](https://github.com/kaiiam/kblumberg_masters_thesis/wiki/log#201017)

To answer a competancy question such as:

> "Can we find the author of an ontology term and if so give me their contact information"

Using the [ORCID API tutorial](https://members.orcid.org/api/tutorial)

Using a [two-legged OAuth authorization request](https://members.orcid.org/api/oauth/2legged-oauth) to send a token request to be able to query orcid pages:

```
﻿curl "Accept: application/json" -d "client_id=APP-NPXKK6HFN6TJ4YYI" -d "client_secret=060c36f2-cce2-4f74-bde0-a17d8bb30a97" -d "scope=/read-public" -d "grant_type=client_credentials" "https://sandbox.orcid.org/oauth/token"
```

Using the returned token I ran the following email retrieving query to get the email address associated with the example ORCID. 

```
curl -i -H "Accept: application/vnd.orcid+xml" -H 'Authorization: Bearer 2bd6d6b7-9438-4a5a-8f87-7e43d6eaac25' 'https://api.sandbox.orcid.org/v2.0/0000-0002-9227-8514/email'
```
returning ``<email:email>s.garcia@orcid.org</email:email>``