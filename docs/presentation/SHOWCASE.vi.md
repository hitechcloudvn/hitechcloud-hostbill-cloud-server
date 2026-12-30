<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Cloud Server cho HostBill"></p>

# Showcase: HiTechCloud Cloud Server cho HostBill

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Bán và quản lý Cloud Server của HiTechCloud ngay trong HostBill.

Tải về: [PowerPoint](hitechcloud-hostbill-cloud-server-vi.pptx) · [PDF](hitechcloud-hostbill-cloud-server-vi.pdf)

## Bán máy chủ đám mây ngay trên bảng đang dùng

| Trước đây | Với dự án này |
| --- | --- |
| Khách trả tiền xong vẫn phải chờ nhân viên đặt máy ở cổng khác | Create tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Chạy lại Create chỉ trả hoá đơn còn mở |
| Khách phải gửi ticket để khởi động lại máy ảo | Nguồn, console, cứu hộ, cài lại máy nằm ngay ở trang dịch vụ |

## Module HostBill làm được gì

<img src="images/features-vi.png" alt="Đặt đơn tự động; Nguồn và console; Cài lại và cứu hộ; Gia hạn; Tạm ngưng kèm tắt máy; Thao tác được bảo vệ">

## Từ hoá đơn đã trả đến máy chủ chạy được

<img src="images/flow-vi.png" alt="Kích hoạt tài khoản → Gửi đơn → Trả bằng số dư → Bàn giao máy chủ">

## Các tệp và plugin cần có

| Thành phần | Nhiệm vụ |
| --- | --- |
| class.hitechcloud_cloudserver.php | Module Hosting: các hàm vòng đời và option sản phẩm |
| lib/CloudServerGroup.php | Thao tác và từ khoá nhận sản phẩm của nhóm này |
| user/ + templates/clientarea/ | Controller và giao diện của widget HiTechCloud ở trang dịch vụ |
| hitechcloud-hostbill-core | Plugin bắt buộc: thông tin đăng nhập, HTTP client, nhập sản phẩm, đồng bộ cron, nhật ký API |

## Cài lên HostBill

1. Cài và cấu hình hitechcloud-hostbill-core
2. Giải nén vào thư mục gốc HostBill, kích hoạt hitechcloud_cloudserver
3. Thêm App connection rồi bấm Test connection
4. Nhập sản phẩm của nhóm này từ plugin lõi

```bash
unzip hitechcloud-hostbill-cloud-server-<version>.zip \
  -d /path/to/hostbill

# Settings > Modules > Hosting Modules
#   activate hitechcloud_cloudserver
# Settings > Apps > add connection
#   host: ote.hitechcloud.vn (test)
#   password: API token (empty = core token)
```

## Cần kiểm tra trước khi bán

- **Bắt buộc có plugin lõi.** Cài hitechcloud-hostbill-core trước: HostBill chạy PHP 8.1 đến 8.4
- **Terminate là yêu cầu huỷ.** Yêu cầu huỷ được gửi đi, cuối kỳ hoặc ngay, và được báo là đã gửi yêu cầu
- **Chưa có nút ở trang quản trị.** Thao tác nằm ở widget trang khách. Trang tài khoản phía quản trị mới chỉ hiện liên kết dịch vụ
- **Tắt máy là tuỳ chọn.** Nếu On suspend = local thì máy vẫn chạy và tính tiền; chọn poweroff để tắt máy

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-hostbill-cloud-server-vi.pdf)
