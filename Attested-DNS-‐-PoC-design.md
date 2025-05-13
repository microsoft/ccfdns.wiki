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
  * `[W]` - `POST` - `/resign`
    * Force-resign a given zone
    * No KSK/ZSK change?..
    * Why not recursive call?..
  * `[W]` - `GET ` - `/dump`
    * Purely for debug? Can stay?
  * `[W]` - `GET ` - `/endorsements`
    * What for?
* To be removed
  * EAT
    * `[W]` - `POST` - `/eat-create-signing-key` (removed in [#16](https://github.com/microsoft/ccfdns/pull/20))
    * `[R]` - `GET ` - `/common/v2.0/.well-known/openid-configuration`
    * `[W]` - `GET ` - `/common/oauth2/v2.0/token`
    * `[W]` - `GET ` - `/common/discovery/v2.0/keys`
  * Certs, ACME - out of scope, only pure TLS keys based on DANE (removed in [#16](https://github.com/microsoft/ccfdns/pull/16))
    * `[W]` - `POST` - `/internal/install-acme-response`
    * `[W]` - `POST` - `/internal/remove-acme-response`
    * `[W]` - `GET ` - `/acme_refresh`
    * `[W]` - `POST` - `/internal/set-certificate`
    * `[W]` - `POST` - `/get-certificate`
    * `[W]` - `POST` - `/create-certificate-signing-key`

**Stage 0**. Preparatory
* Use CCF-based attestation
* Get rid of unnecessary code
* Unit and e2e tests in CI

**Stage 1**. First e2e test
* Setup an aDNS instance
* `/configure` with some RP policies
* Start service `A`
* Register `A` in the aDNS instance
* Resolve `A`, get TLS key `K`
* Connect to `A` with `K`

TBD
* Delegation (at least two instances, one TLD, one domain)
