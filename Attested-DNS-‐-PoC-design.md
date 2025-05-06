To be split into tasks.

**Current state**
* Endpoints
  * ADNS configuration
    * `[W]` - `POST` - `/configure`
    * `[R]` - `GET ` - `/configuration-receipt`
  * Service registration
    * `[W]` - `POST` - `/register-service`
    * `[R]` - `GET ` - `/registration-receipt`
  * Delegation
    * `[W]` - `POST` - `/register-delegation`
    * `[R]` - `GET ` - `/delegation-receipt`
  * `[W]` - `POST` - `/internal/set-parent-delegation-policy`
  * `[W]` - `POST` - `/internal/install-acme-response`
  * `[W]` - `POST` - `/internal/remove-acme-response`
  * `[W]` - `POST` - `/internal/add`
  * `[W]` - `GET ` - `/acme_refresh`
  * `[R]` - `GET ` - `/dns-query`
  * `[R]` - `POST` - `/dns-query`
  * `[W]` - `POST` - `/internal/set-certificate`
  * `[W]` - `POST` - `/get-certificate`
  * `[W]` - `POST` - `/resign`
  * `[W]` - `GET ` - `/dump`
  * `[W]` - `GET ` - `/registration-policy`
  * `[W]` - `GET ` - `/delegation-policy`
  * `[W]` - `GET ` - `/endorsements`
  * `[W]` - `POST` - `/eat-create-signing-key`
    * For EAT. **To be deleted** as not planned for PoC.
  * `[W]` - `POST` - `/create-certificate-signing-key`
  * `[W]` - `GET ` - `/common/discovery/v2.0/keys`
    * For EAT. **To be deleted** as not planned for PoC.
  * `[R]` - `GET ` - `/common/v2.0/.well-known/openid-configuration`
    * For EAT. **To be deleted** as not planned for PoC.
  * `[W]` - `GET ` - `/common/oauth2/v2.0/token`
    * For EAT. **To be deleted** as not planned for PoC.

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
