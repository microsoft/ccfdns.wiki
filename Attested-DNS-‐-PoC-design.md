To be split into tasks.

# Current state
## Endpoints
* ADNS configuration
  * `[W]` - `POST` - `/configure`
  * `[R]` - `GET ` - `/configuration-receipt`
* Policies
  * `[W]` - `GET ` - `/registration-policy`
  * `[W]` - `GET ` - `/delegation-policy`
* Service registration
  * `[W]` - `POST` - `/register-service`
  * `[R]` - `GET ` - `/registration-receipt`
* Delegation
  * `[W]` - `POST` - `/register-delegation`
  * `[R]` - `GET ` - `/delegation-receipt`
* Resolver
  * `[R]` - `GET ` - `/dns-query`
  * `[R]` - `POST` - `/dns-query`
* To be classified
  * `[W]` - `POST` - `/internal/set-parent-delegation-policy`
    * Needs explaining
  * `[W]` - `POST` - `/internal/add`
    * Why?
  * `[W]` - `POST` - `/internal/set-certificate`
    * ACME?. To remove?
    * How are DANE certificates set?
  * `[W]` - `POST` - `/get-certificate`
    * Needs to stay? Again, what about certificates?
  * `[W]` - `POST` - `/resign`
    * Force-resign a given zone
    * No KSK/ZSK change?..
    * Why not recursive call?..
  * `[W]` - `GET ` - `/dump`
    * Purely for debug? Can stay?
  * `[W]` - `GET ` - `/endorsements`
    * What for?
  * `[W]` - `POST` - `/create-certificate-signing-key`
    * ?
* To be removed
  * `[W]` - `POST` - `/eat-create-signing-key`
  * `[R]` - `GET ` - `/common/v2.0/.well-known/openid-configuration`
  * `[W]` - `GET ` - `/common/oauth2/v2.0/token`
  * `[W]` - `GET ` - `/common/discovery/v2.0/keys`
  * `[W]` - `POST` - `/internal/install-acme-response`
  * `[W]` - `POST` - `/internal/remove-acme-response`
  * `[W]` - `GET ` - `/acme_refresh`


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
