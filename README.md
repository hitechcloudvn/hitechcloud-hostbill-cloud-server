<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud Cloud Server for HostBill: Cloud Server from HiTechCloud, sold and managed inside HostBill"></p>

# HiTechCloud Cloud Server for HostBill

**English** · [Tiếng Việt](README.vi.md)

HostBill Hosting module `hitechcloud_cloudserver` with a client area widget, for HiTechCloud resellers. It covers Cloud VPS, Cloud Server, VMs and OpenClaw, and works through the public User API of [my.hitechcloud.vn](https://my.hitechcloud.vn). Credentials, HTTP client, product import and cron sync come from the core plugin [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core), which must be installed first.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-hostbill-cloud-server-en.pptx), [PDF](docs/presentation/hitechcloud-hostbill-cloud-server-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the HostBill module does: Automatic ordering; Power and console; Rebuild and rescue; Renewal; Suspend with power off; Protected actions"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Account activated → Order sent → Credit payment → Server delivered"></p>

## Function mapping

| HostBill function | What happens upstream |
|---|---|
| Create | `POST /order/{product}` (cycle from the account, configured option map), invoice paid from your credit; the upstream service ID is stored in the account detail "HiTechCloud service ID". A retry after a failed payment pays the same invoice, never orders twice |
| Suspend | Suspend can also power the service off upstream (product option "On suspend" = poweroff). |
| Unsuspend | Reverses what suspend did |
| Terminate | `POST /service/{id}/cancel`: a cancellation request (end of period or immediate, product option "On terminate"), reported as a request |
| Renewal | `POST /service/{id}/renew`, paid from credit, when HostBill renews the account |
| ChangePackage | Only if `GET /service/{id}/upgrade` offers the new product; otherwise a clear error |
| testConnection | `GET /details` with the App connection token |
| Client area | Widget "HiTechCloud" on the service page: upstream details (secrets never shown) and the actions below, protected by the HostBill security token |

To link an existing upstream service, type its ID in the account detail "HiTechCloud service ID".

## Service actions

An action is shown only when `GET /service/{id}/methods` lists its route for that service.

| Key | Action | Who | Upstream route |
|---|---|---|---|
| `start` | Start | client | `POST /service/@id/vms/@vmid/start` or `POST /service/@id/htcpve/power` or `POST /service/@id/htcvz/power` or `POST /service/@id/fibacloud/power` |
| `stop` | Stop (force) | client | `POST /service/@id/vms/@vmid/stop` or `POST /service/@id/htcpve/power` or `POST /service/@id/htcvz/power` or `POST /service/@id/fibacloud/power` |
| `shutdown` | Shut down | client | `POST /service/@id/vms/@vmid/shutdown` or `POST /service/@id/htcpve/power` or `POST /service/@id/htcvz/power` or `POST /service/@id/fibacloud/power` |
| `reboot` | Reboot | client | `POST /service/@id/vms/@vmid/reboot` or `POST /service/@id/htcpve/power` or `POST /service/@id/htcvz/power` or `POST /service/@id/fibacloud/power` |
| `reset` | Hard reset | client | `POST /service/@id/vms/@vmid/reset` or `POST /service/@id/htcpve/power` or `POST /service/@id/htcvz/power` or `POST /service/@id/fibacloud/power` |
| `resetpwd` | Reset root password | client | `POST /service/@id/vms/@vmid/resetpwd` |
| `rebuild` | Rebuild OS | client | `POST /service/@id/vms/@vmid/rebuild` |
| `console` | Open console | client | `GET /service/@id/vms/@vmid/console` |
| `rescue` | Rescue mode | client | `POST /service/@id/vms/@vmid/rescue` |
| `unrescue` | Leave rescue | client | `POST /service/@id/vms/@vmid/unrescue` |
| `snapshot` | Create snapshot | client | `POST /service/@id/htcpve/snapshots` |
| `backup` | Create backup | client | `POST /service/@id/htcpve/backups` |
| `restart_app` | Restart application | client | `POST /service/@id/openclawmanagement/restart` |

## Installation

1. Install and configure [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core) first.
2. Unzip `hitechcloud-hostbill-cloud-server-<version>.zip` into the HostBill root (`includes/modules/Hosting/hitechcloud_cloudserver`).
3. Settings → Modules → Hosting Modules → activate **hitechcloud_cloudserver**.
4. Settings → Apps → add a connection of that type: hostname `api.hitechcloud.vn` or
   `ote.hitechcloud.vn`, password = token (empty = token of the core plugin). Test connection.
5. Extras → HiTechCloud Reseller → Import products of this group (matched by: cloud server, cloud vps, vps, vds, openclaw, hermes, cloud instance, vcloudstack, cloud service), or
   create a product with module `hitechcloud_cloudserver` and fill "Upstream product ID".

## Product options

| Option | Meaning |
|---|---|
| Upstream product ID | HiTechCloud product ID |
| Upstream billing cycle | `auto` = account cycle, or a fixed upstream cycle |
| On suspend | `local` or `poweroff` (only where the service supports it) |
| On terminate | `end` or `immediate` |
| Pay upstream invoices from credit | Pay upstream invoices from your credit |
| Client actions | Show the actions to the client |
| Configurable option map | `option variable=upstream custom field ID`, pairs separated by `;` |

## Development

`git clone https://github.com/hitechcloudvn/hitechcloud-hostbill-core core && composer install --working-dir=core`,
then `core/includes/modules/Other/hitechcloud_reseller/vendor/bin/phpunit`.

## License

MIT, see [LICENSE](LICENSE).

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
