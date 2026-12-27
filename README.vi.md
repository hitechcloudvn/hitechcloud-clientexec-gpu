# HiTechCloud Cloud GPU cho ClientExec

[English](README.md) · [hitechcloud-clientexec-core](https://github.com/hitechcloudvn/hitechcloud-clientexec-core)

Server plugin ClientExec **`hitechcloudgpu`** để bán lại HiTechCloud Cloud GPU (GPU Instance, NVIDIA B300/DGX B200/DGX H100/DGX Spark, GPU Clusters, AI Platform) của [my.hitechcloud.vn](https://my.hitechcloud.vn) qua User API công khai.

## Yêu cầu

ClientExec 6.x, PHP 8.1+, tài khoản my.hitechcloud.vn có token cá nhân (`hbuat_…`) và đủ số dư.

## Cài đặt

1. Tải `hitechcloud-clientexec-gpu-vX.Y.Z.zip` ở [Releases](../../releases), giải nén vào `plugins/server/` (được `plugins/server/hitechcloudgpu/`, thư viện trong `vendor/`).
2. Settings → Products → Servers → thêm server dùng plugin **HiTechCloud Cloud GPU**: token, bật OTE sandbox trước, trả bằng số dư. Ở từng sản phẩm, mở phần cài đặt plugin và nhập mã sản phẩm, chu kỳ HiTechCloud. ClientExec không có nhập sản phẩm tự động (không có API tài liệu hoá cho plugin tạo sản phẩm).

## Ánh xạ chức năng

| ClientExec | HiTechCloud User API |
|---|---|
| Cài đặt server | Token API (mã hoá), OTE sandbox có/không, trả bằng số dư; *Test connection* = `GET /details` |
| Cài đặt gói | Mã sản phẩm HiTechCloud, chu kỳ HiTechCloud (1/3/6 tháng, 1/2/3 năm), JSON tuỳ chọn, chế độ tạm ngưng |
| Create | `POST /order/{id}` + `POST /invoice/{id}/credit`; mã dịch vụ gốc được lưu vào *Server Acct Properties* trước, nên trả tiền lỗi không dẫn tới đặt lần hai (nạp tiền rồi dùng *PayUpstreamInvoice*) |
| Suspend / UnSuspend | Tạm ngưng / mở lại mọi máy ảo của dịch vụ (`POST /service/{id}/vms/{vm}/suspend|unsuspend`). |
| Delete | `POST /service/{id}/cancel` `immediate=true` (bỏ qua nếu đã huỷ) |
| Đổi gói (upgrade) | `POST /service/{id}/upgrade` + trả số dư |
| RenewUpstream (thao tác admin) | `POST /service/{id}/renew` + trả số dư — ClientExec không có hook gia hạn cho server plugin, nên chạy thao tác này khi khách gia hạn (hoặc tự động hoá) |
| PayUpstreamInvoice (thao tác admin) | `POST /invoice/{id}/credit` |

## Giới hạn (nói thẳng)

Thao tác User API không có sẽ **báo lỗi rõ ràng**, không giả thành công. Dịch vụ gốc tính tiền vào tài khoản HiTechCloud của bạn từ lúc tạo.

## Đã kiểm thử

Plugin này **chưa** chạy trong một bản ClientExec thật: ClientExec là phần mềm thương mại và không có giấy phép để thử. Đã kiểm: các lời gọi HiTechCloud mà plugin dùng, chạy trên OTE (27/12/2026, tài khoản sandbox): đặt mua sản phẩm 3201 + trả số dư, xem chi tiết, gia hạn + trả số dư, tạm ngưng theo nhóm, huỷ; phần nối với ClientExec được kiểm bằng kiểm thử đơn vị với ClientExec giả lập và HTTP giả lập, chạy trong CI. Hãy thử trên ClientExec staging với OTE trước.

## Giấy phép

MIT
