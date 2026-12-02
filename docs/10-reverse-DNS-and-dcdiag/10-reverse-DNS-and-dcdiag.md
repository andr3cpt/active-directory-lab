# Module 10: Create a Reverse Lookup Zone and test with `dcdiag`
Reverse lookups map an IP address (e.g. `192.168.50.10`) through a pointer (PTR) record back to a hostname (e.g. `DC-01.lab.local`). <br />
Creating a DNS reverse lookup zone is useful for diagnostics/logging.

## Overview

**1. Create a reverse lookup zone on `DC-01`:**
- Open `Windows Administrative Tools` → `DNS`
- Expand and right-click `DC-01.lab.local` → `New Zone`
- On the `Zone Type` page, select `Primary zone` → select `Store the zone in Active Directory`
- On the `Active Directory Zone Replication Scope` page, choose `All DNS servers running on AD DS domain controllers in the forest` - that is appropriate for the scope of this lab since there's only one domain and one DC
- On the `Forward or Reverse Lookup Zone` page, select `Reverse lookup zone` and choose the `IPv4` version
- On the `Network ID` page, enter the network ID (`192.168.50`); the `in-addr.arpa` portion will be automatically appended
- On the `Dynamic Update` page, choose `Allow only secure dynamic updates (recommended for Active Directory)`

<details>
<summary>View Screenshot</summary>
<br />
<p align="center">
  <img src="assets/01-add-reverse-lookup-zone.png" alt="add reverse lookup zone" width="600" />
</p>
</details>

___


**2. Update `PTR` records:**
> Creating a reverse lookup zone does not automatically create PTR records for every existing host.
- On the `DNS Manager`, Expand `Forward lookup zones` → `lab.local` → right-click `dc-01` and select `Properties`
- Check `Update associated pointer (PTR) record`. This way it is possible to run reverse lookups, which check PTR records
- Optional: run `ipconfig /registerdns` on the server machine to trigger an immediate dynamic DNS update

<details>
<summary>View Screenshot</summary>
<br />
<p align="center">
  <img src="assets/02-update-PTR-record.png" alt="update PTR record" width="600" />
</p>
</details>

___


**3. Run a reverse lookup:**
- Run `nslookup 192.168.50.10` from client machines and verify it resolves to `DC-01.lab.local`
- On `DC-01`, if `nslookup` defaults to `::1` and reports `Server: UnKnown`, query `DC-01` explicitly with `nslookup 192.168.50.10 192.168.50.10`

<details>
<summary>View Screenshots</summary>
<br />
<p align="center">
  <img src="assets/03a-windows-client-nslookup.png" alt="windows client lookup" width="600" />
</p>
<p align="center">
  <img src="assets/03b-linux-client-nslookup.png" alt="linux client lookup" width="600" />
</p>
</details>

___


**4. Perform a DNS health test:**
- On `DC-01`, run `dcdiag /test:dns`
> `dcdiag` checks Domain Controller health across connectivity, shares (`SYSVOL`/`NETLOGON`), and directory services.

<details>
<summary>View Screenshot</summary>
<br />
<p align="center">
  <img src="assets/04-dcdiag-DNS-test.png" alt="dcdiag DNS test" width="600" />
</p>
</details>

