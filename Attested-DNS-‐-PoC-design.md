To be split into tasks.

**Current state**
* Endpoints
  * `[W]` `/configure`
  * `[R]` `/configuration-receipt`
  * `[R]` `/registration-receipt`
  * `[R]` `/delegation-receipt`
  * `[W]` `/internal/set-parent-delegation-policy`
  * `[W]` `/internal/install-acme-response`
  * `[W]` `/internal/remove-acme-response`
  * `[W]` `/internal/add`
  * `[W]` `/acme_refresh`
  * `[R]` `GET` `/dns-query`
  * `[R]` `POST` `/dns-query`
  * `[W]` /register-service
  * `[W]` /register-delegation
  * `[W]` /internal/set-certificate
  * `[W]` /get-certificate
  * `[W]` /resign
  * `[W]` /dump
  * `[W]` /registration-policy
  * `[W]` /delegation-policy
  * `[W]` /endorsements
  * `[W]` /eat-create-signing-key
  * `[W]` /create-certificate-signing-key
  * `[W]` /common/discovery/v2.0/keys
  * `[R]` /common/v2.0/.well-known/openid-configuration
  * `[W]` /common/oauth2/v2.0/token


**Stage 0**. Preparatory
* Use CCF-based attestation
* Get rid of unnecessary code

**Stage 1**. First e2e test
* Setup an aDNS instance
* `/configure` with some RP policies
* Start service `A`
* Register `A` in the aDNS instance
* Resolve `A`, get TLS key `K`
* Connect to `A` with `K`

TBD
* Delegation (at least two instances, one TLD, one domain)
