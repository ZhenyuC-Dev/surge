# Surge

This snapshot includes the shared Surge profile template, modules and local Sukka rules. The live iCloud profile is managed separately.

Copy `Surge-Sync.conf.example` to `Surge-Sync.conf` and fill the WireGuard placeholders from your local configuration. Configure the MITM CA in Surge. The template preserves the current `skip-server-cert-verify = true` setting, which disables upstream certificate verification for intercepted traffic.

Keep the modules and `Sukka-Reject-Base.list` beside the profile. Mac-Listeners and WeChat-HTTPS are Mac-only. Enable the desired modules in Surge. With MITM and rewrites enabled, Grab adds `api.grab.com`, Shopee adds `shopee.sg`, and Taobao adds `o.alicdn.com`. Grab excludes `p.grabtaxi.com`. Keep the base hostname list empty.

The Sukka snapshots retain their source and license notices in the files.
