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

