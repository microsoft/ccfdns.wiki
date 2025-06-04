# aDNS PoC documentation attempt
## Endpoints
* `[W]` - `POST` - `/configure`
* `[R]` - `GET ` - `/configuration-receipt`
* `[W]` - `GET ` - `/registration-policy`
* `[W]` - `POST` - `/register-service`
  * tbd
* `[R]` - `GET ` - `/registration-receipt`
* `[R]` - `GET ` - `/dns-query`
* `[R]` - `POST` - `/dns-query`
* To be classified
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

