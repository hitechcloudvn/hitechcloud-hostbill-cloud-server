<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="HiTechCloud Cloud Server cho HostBill: Bán và quản lý Cloud Server của HiTechCloud ngay trong HostBill"></p>

# HiTechCloud Cloud Server cho HostBill

[English](README.md) · **Tiếng Việt**

Module Hosting HostBill `hitechcloud_cloudserver` kèm widget ở trang khách, dành cho đại lý HiTechCloud. Phạm vi gồm Cloud VPS, Cloud Server, VM và OpenClaw, làm việc qua User API công khai của [my.hitechcloud.vn](https://my.hitechcloud.vn). Thông tin đăng nhập, HTTP client, nhập sản phẩm và đồng bộ cron nằm ở plugin lõi [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core), cần cài trước.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-hostbill-cloud-server-vi.pptx), [PDF](docs/presentation/hitechcloud-hostbill-cloud-server-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Module HostBill làm được gì: Đặt đơn tự động; Nguồn và console; Cài lại và cứu hộ; Gia hạn; Tạm ngưng kèm tắt máy; Thao tác được bảo vệ"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Kích hoạt tài khoản → Gửi đơn → Trả bằng số dư → Bàn giao máy chủ"></p>

## Ánh xạ hàm

| Hàm HostBill | Việc xảy ra ở upstream |
|---|---|
| Create | `POST /order/{product}` (chu kỳ theo tài khoản, option map đã cấu hình), trả hoá đơn bằng số dư; mã dịch vụ upstream lưu ở chi tiết tài khoản "HiTechCloud service ID". Chạy lại sau khi thanh toán lỗi chỉ trả đúng hoá đơn cũ, không đặt đơn thứ hai |
| Suspend | Tạm ngưng có thể tắt máy upstream (thiết lập "On suspend" = poweroff). |
| Unsuspend | Đảo lại việc tạm ngưng đã làm |
| Terminate | `POST /service/{id}/cancel`: gửi yêu cầu huỷ (cuối kỳ hoặc ngay, option "On terminate"), báo là đã gửi yêu cầu |
| Renewal | `POST /service/{id}/renew`, trả bằng số dư, khi HostBill gia hạn tài khoản |
| ChangePackage | Chỉ khi `GET /service/{id}/upgrade` có sản phẩm mới; nếu không thì báo lỗi rõ ràng |
| testConnection | `GET /details` bằng token của App connection |
| Trang khách | Widget "HiTechCloud" ở trang dịch vụ: thông tin upstream (không hiển thị bí mật) và các thao tác bên dưới, có kiểm security token của HostBill |

Muốn liên kết dịch vụ upstream có sẵn: gõ mã vào chi tiết tài khoản "HiTechCloud service ID".

## Thao tác dịch vụ

Thao tác chỉ hiện khi `GET /service/{id}/methods` của dịch vụ đó có route tương ứng.

| Khoá | Thao tác | Ai dùng | Route upstream |
|---|---|---|---|
| `start` | Bật máy | khách | `POST /service/@id/vms/@vmid/start` hoặc `POST /service/@id/htcpve/power` hoặc `POST /service/@id/htcvz/power` hoặc `POST /service/@id/fibacloud/power` |
| `stop` | Tắt máy (cưỡng bức) | khách | `POST /service/@id/vms/@vmid/stop` hoặc `POST /service/@id/htcpve/power` hoặc `POST /service/@id/htcvz/power` hoặc `POST /service/@id/fibacloud/power` |
| `shutdown` | Tắt máy an toàn | khách | `POST /service/@id/vms/@vmid/shutdown` hoặc `POST /service/@id/htcpve/power` hoặc `POST /service/@id/htcvz/power` hoặc `POST /service/@id/fibacloud/power` |
| `reboot` | Khởi động lại | khách | `POST /service/@id/vms/@vmid/reboot` hoặc `POST /service/@id/htcpve/power` hoặc `POST /service/@id/htcvz/power` hoặc `POST /service/@id/fibacloud/power` |
| `reset` | Reset cứng | khách | `POST /service/@id/vms/@vmid/reset` hoặc `POST /service/@id/htcpve/power` hoặc `POST /service/@id/htcvz/power` hoặc `POST /service/@id/fibacloud/power` |
| `resetpwd` | Đặt lại mật khẩu root | khách | `POST /service/@id/vms/@vmid/resetpwd` |
| `rebuild` | Cài lại hệ điều hành | khách | `POST /service/@id/vms/@vmid/rebuild` |
| `console` | Mở console | khách | `GET /service/@id/vms/@vmid/console` |
| `rescue` | Chế độ cứu hộ | khách | `POST /service/@id/vms/@vmid/rescue` |
| `unrescue` | Thoát cứu hộ | khách | `POST /service/@id/vms/@vmid/unrescue` |
| `snapshot` | Tạo snapshot | khách | `POST /service/@id/htcpve/snapshots` |
| `backup` | Tạo bản sao lưu | khách | `POST /service/@id/htcpve/backups` |
| `restart_app` | Khởi động lại ứng dụng | khách | `POST /service/@id/openclawmanagement/restart` |

## Cài đặt

1. Cài và cấu hình [hitechcloud-hostbill-core](https://github.com/hitechcloudvn/hitechcloud-hostbill-core) trước.
2. Giải nén `hitechcloud-hostbill-cloud-server-<version>.zip` vào thư mục gốc HostBill (`includes/modules/Hosting/hitechcloud_cloudserver`).
3. Settings → Modules → Hosting Modules → kích hoạt **hitechcloud_cloudserver**.
4. Settings → Apps → thêm kết nối loại đó: hostname `api.hitechcloud.vn` hoặc
   `ote.hitechcloud.vn`, mật khẩu = token (để trống = token của plugin lõi). Bấm Test connection.
5. Extras → HiTechCloud Reseller → Import sản phẩm của nhóm này (nhận theo từ khoá: cloud server, cloud vps, vps, vds, openclaw, hermes, cloud instance, vcloudstack, cloud service),
   hoặc tự tạo sản phẩm với module `hitechcloud_cloudserver` và điền "Upstream product ID".

## Option sản phẩm

| Option | Ý nghĩa |
|---|---|
| Upstream product ID | Mã sản phẩm HiTechCloud |
| Upstream billing cycle | `auto` = theo chu kỳ tài khoản, hoặc cố định chu kỳ upstream |
| On suspend | `local` hoặc `poweroff` (chỉ khi dịch vụ hỗ trợ) |
| On terminate | `end` hoặc `immediate` |
| Pay upstream invoices from credit | Trả hoá đơn upstream bằng số dư |
| Client actions | Hiện thao tác cho khách |
| Configurable option map | `biến option=mã custom field upstream`, các cặp cách nhau bằng `;` |

## Phát triển

`git clone https://github.com/hitechcloudvn/hitechcloud-hostbill-core core && composer install --working-dir=core`,
rồi chạy `core/includes/modules/Other/hitechcloud_reseller/vendor/bin/phpunit`.

## Giấy phép

MIT, xem [LICENSE](LICENSE).

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.md)
