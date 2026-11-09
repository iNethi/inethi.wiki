# Prepare DNS for LetsEncrypt
## Introduction
* Most of the services of the iNethi platform can be reached through a FQDN over a secure web interface.
* This is done through the **Traefik** reverse proxy.
* If you deploy the iNethi platform on a public server you will need to issue a wildcard certificate to cover the various FQDNs that the server answers to.
* The steps in this discussion is so that Traefik, which uses LetsEncrypt in turn, can provide secure communications to the FQDNs.
## Scope of the discussion
* Use this document as a reference.
* It shows the steps we took to obtain a wildcard certificate for the **inethi-test.online** domain.
* Let's Encrypt requires you to prove ownership or control of the domain using a **DNS-01** challenge.
* Unlike ordinary certificates, wildcard certificates cannot be validated using the **HTTP-01** challenge (placing a file on your web server).
* The steps can be grouped into the following primary actions.
   * Ensure the domain you want to obtain is available and affordable. 
   * Use a provider that allows you to manage the domain / Zone using an API.
   * Purchase a domain.
   * Get the API key for LetsEncrypt to do the **DNS-01** challenge to your provider.

## Find if the domain is available (porkbun)
* Go to [porkbun](https://porkbun.com/) to determine if the domain you want to register is available.
* The price range of domain names vary greatly depending on the suffix so you might want to opt for a cheaper option by changing from a **.com** to a **.online** for instance.  

## Manage DNS for domain (Hetzner)
### Background on DNS domain management
* This might seem the wrong order but it is actually correct.
* Hetzner's DNS service allows you to define a DNS Zone that can be managed using an API.
* LetsEncrypt will use the API key to write entries to the DNS Zone in order to proof you are the owner of the DNS Zone.
* We will create the Zone so it is **already in place** when we purchase the domain.
* The place where we purchase the domain from allows us to specify the Hetzner DNS servers as the authoritative servers for the domain.

### Add Domain / Zone
* On the Hetzner dashbord is a DNS section with a **Add DNS Zone** button to add an new zone you want to manage.
<img width="1917" height="634" alt="dns-zone" src="https://github.com/user-attachments/assets/686bc51c-368a-49a0-88cb-736fb0126afa" />

* Add those A records that you want to and also include the wildcard entry which serves as a catch all and can be used by LetsEncrypt.
* The public server where we plan to deploy the iNethi plotform on has an IP Address of **2.29.106.78**.
* We used that as the target for out wildcard (*) entry.

<img width="1545" height="733" alt="wildcard" src="https://github.com/user-attachments/assets/b077bdde-6f56-4412-9afe-eb50252a0abb" />

* Finally click on the **Name servers** tab so we can record the name servers for Hetzner.

<img width="1571" height="469" alt="name_servers" src="https://github.com/user-attachments/assets/543c2367-3f56-4244-88c2-e221fd8ec351" />

* The Hetzner name servers are as follows: 
   * hydrogen.ns.hetzner.com.
   * oxygen.ns.hetzner.com.
   * helium.ns.hetzner.de.
* These will be used after we purchase the domain.

> [!NOTE]
> Although we use Hetzner to **manage** the domain, we still have to **register** it at a domain registration company like Porkbun.

## Purchase a domain (porkbun)
* We purchased a domain from [porkbun](https://porkbun.com/)
* The domain's DNS servers can be modified to point to the Hetzner DNS servers.
* In the screenshot below we updated it to those three names we recorded aerlied in the Hetzner dashboard.
<img width="1290" height="239" alt="porkbun_dns" src="https://github.com/user-attachments/assets/b808a870-272b-45ac-aa9b-9cd3c8d37629" />

## Get an API Key for LetsEncrypt to use (Hetzner)
* Hetzner provides the option to declare and manage **API tokens** under the **Security** menu.
* Click on the **Generate API token** link to create one.
* Make sure it has **read and write** permissions.
* Give it a meaningful description so you know what it will be used for. e.g. **DNS Write**.
* Copy this token to a text file since we will be using it in the prep of the iNethi installer.

## Test DNS and Token API
* You can test this directly from your Ubuntu (e.g. the server where you want to install iNethi on) terminal using ``curl``.
* On a terminal, export the token you generated in the previous step:
```bash
export HETZNER_API_TOKEN="your_actual_token"
```
* Test authentication and find your DNS zone
```bash
curl -s \
  -H "Authorization: Bearer $HETZNER_API_TOKEN" \
  "https://api.hetzner.cloud/v1/zones?name=inethi-test.online" | jq
```
* You should receive a JSON response containing your zone.
```json
{
  "zones": [
    {
      "id": 123456,
      "name": "inethi-test.online"
    }
  ]
}
```
* If you get an empty zones array, check that:
  1. The domain has been added to Hetzner DNS.
  1. You are using a token from the correct project.
  1. The zone is accessible through that project.

* Create a test TXT record
```bash
TEST_NAME="_api-write-test-$(date +%s)"
```
* Add it

```bash
curl -sS -X POST \
  -H "Authorization: Bearer $HETZNER_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg name "$TEST_NAME" '{
    name: $name,
    type: "TXT",
    ttl: 300,
    records: [
      {
        value: "\"Hetzner API write test\""
      }
    ]
  }')" \
  "https://api.hetzner.cloud/v1/zones/inethi-test.online/rrsets" | jq
```

* This creates a TXT record similar to:

```
_api-write-test-1794210000.inethi-test.online

TXT "Hetzner API write test"
```
* The API should return a successful response containing the newly created RRSet.
* This tests actual write permissions, not just authentication.
* Verify that the record exists
```bash
curl -sS \
  -H "Authorization: Bearer $HETZNER_API_TOKEN" \
  "https://api.hetzner.cloud/v1/zones/inethi-test.online/rrsets" | jq
```
* You can also test DNS propagation:
```bash
dig TXT ${TEST_NAME}.inethi-test.online +short
```
* Remove the test record
```bash
curl -sS -X DELETE \
  -H "Authorization: Bearer $HETZNER_API_TOKEN" \
  "https://api.hetzner.cloud/v1/zones/inethi-test.online/rrsets/${TEST_NAME}/TXT" | jq
```

* If you reached this point everything is now confirmed in place and working for LetsEncrypt to use for generating wildcard certificates.