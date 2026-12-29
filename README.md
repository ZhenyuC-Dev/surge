# Surge

This snapshot includes the shared Surge profile template, modules and local Sukka rules. The live iCloud profile is managed separately.

Copy `Surge-Sync.conf.example` to `Surge-Sync.conf` and fill the WireGuard placeholders from your local configuration. Configure the MITM CA in Surge. The template preserves the current `skip-server-cert-verify = true` setting, which disables upstream certificate verification for intercepted traffic.

Keep the modules and `Sukka-Reject-Base.list` beside the profile. Mac-Listeners and WeChat-HTTPS are Mac-only. Enable the desired modules in Surge. With MITM and rewrites enabled, Grab adds `api.grab.com`, Shopee adds `shopee.sg`, and Taobao adds `o.alicdn.com`. Grab excludes `p.grabtaxi.com`. Keep the base hostname list empty.

The Sukka snapshots retain their source and license notices in the files.

## Generate a Proton VPN WireGuard key

1. Sign in to [Proton VPN](https://account.protonvpn.com/) and open **Downloads → WireGuard configuration**. Give the device a unique name, select the platform and VPN options, and choose JP#318 if available. Select **Create**, then **Download**. Store the downloaded file outside the checkout. Proton generates the client key as part of this process.
2. Open the downloaded file and your local `Surge-Sync.conf`. Under `[WireGuard Proton-JP318]`, copy the downloaded `[Interface]` values as follows. Leave the tracked example unchanged.

   | Proton field | Surge field |
   | --- | --- |
   | PrivateKey | private-key |
   | Address | self-ip for IPv4 and self-ip-v6 for IPv6, without prefix lengths |
   | DNS | dns-server, using only address families configured above |

3. Omit `self-ip-v6` if Proton supplies only IPv4. Replace the entire peer line using the downloaded `[Peer]` values. Preserve the CIDR prefixes in AllowedIPs. Add `, keepalive = 25` inside the parentheses only if PersistentKeepalive is 25, adjusting the number to match the file.

   ```ini
   peer = (public-key = <PublicKey>, allowed-ips = "<AllowedIPs>", endpoint = <Endpoint>)
   ```

4. Save the local profile and select it in Surge. Test the Proton policy directly. The template only selects it automatically on the configured Wi-Fi network. If you chose another server, update the policy name and its references together.

See [Proton's generation instructions](https://protonvpn.com/support/wireguard-configurations) and [Surge's WireGuard field reference](https://manual.nssurge.com/policies/wireguard.html).

## Generate and trust a Surge MITM certificate

1. Open the local profile in **Surge Dashboard** on macOS or **Config Editor** on iOS. Open **MITM** and use the certificate generator to create a new CA for a fresh installation. Keep the generated CA private key, PKCS#12 bundle and passphrase out of Git.
2. On macOS, follow Surge's prompts to install and trust the generated CA. On iOS, install the downloaded profile in Settings, then enable full trust for that CA under **Settings → General → About → Certificate Trust Settings**. Trust only the CA you generated.
3. Enable MITM and Rewrite. Keep the profile hostname list empty and enable the desired modules. On macOS, run the following to check the merged list without printing certificate material.

   ```sh
   /Applications/Surge.app/Contents/Applications/surge-cli profile diff | grep '^+hostname'
   ```

   With all three rewrite modules enabled, expect only `api.grab.com`, `shopee.sg`, `o.alicdn.com` and the exclusion `-p.grabtaxi.com`. Order can vary.

See [Surge's MITM guide](https://manual.nssurge.com/http/mitm.html). The upstream certificate verification setting is independent of trusting your local CA. Prefer `skip-server-cert-verify = false` unless you specifically need to accept invalid upstream certificates.
