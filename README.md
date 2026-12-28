# Motorbike Rescue & Volunteer Network

**Ứng dụng Kết nối & Tình nguyện Xe máy** — Đồ án Nhóm 18, lớp 65KTPM

> Đây là **bản sao lưu cá nhân** của đồ án nhóm. Mã nguồn và tài liệu do cả nhóm cùng thực hiện (xem mục [Thành viên và phân công](#thành-viên-và-phân-công)).
> Kho làm việc gốc của nhóm: <https://github.com/lucthuan1601/project-ptuddd> (thư mục `nhom18-65ktpm`).

**English summary.** Motorbike Rescue & Volunteer Network is a Flutter + Supabase mobile app that connects motorbike riders with nearby repair shops and gas stations, and routes SOS roadside requests to shop owners and volunteers. It is a group project (Group 18, class 65KTPM) for the course *Mobile Application Development*, supervised by M.Sc. Đỗ Oanh Cường. This repository is a personal archive copy; the original team repository is linked above.

---

## Giới thiệu

Ứng dụng giúp người đi xe máy tìm nhanh tiệm sửa xe và cây xăng gần nhất, gọi hotline, xem đường đi, và gửi yêu cầu **cứu hộ SOS** khi gặp sự cố. Yêu cầu SOS được chuyển đến chủ tiệm và tình nguyện viên ở gần để nhận ca hỗ trợ.

## Tính năng theo vai trò

| Vai trò | Chức năng chính |
|---|---|
| **Khách hàng (Rider)** | Định vị vị trí hiện tại, tìm tiệm sửa xe và cây xăng quanh đây, xem chi tiết địa điểm, gọi nhanh hotline, chỉ đường, gửi yêu cầu SOS, đánh giá và nhận xét |
| **Chủ tiệm (Owner)** | Đăng ký và chỉnh sửa tiệm, ghim vị trí trên bản đồ, bật/tắt trạng thái mở cửa, tiếp nhận yêu cầu SOS |
| **Tình nguyện viên (Volunteer)** | Đăng ký hồ sơ, bật trạng thái sẵn sàng hỗ trợ, tiếp nhận yêu cầu SOS trong bán kính hỗ trợ |
| **Quản trị (Admin)** | Duyệt, từ chối hoặc khóa tiệm; quản lý tài khoản và tình nguyện viên; xem thống kê hệ thống |

Đặc tả đầy đủ 15 use case (UC-01 đến UC-15) nằm trong các file `dac-ta-use-case-*.md` và báo cáo Word ở thư mục gốc.

## Công nghệ

- **Ứng dụng:** Flutter / Dart (Android là nền tảng chính, có thể chạy thử trên trình duyệt)
- **Máy chủ và dữ liệu:** Supabase — Auth, PostgreSQL + PostGIS, Row Level Security, Storage, Realtime, Edge Function `notify-sos`
- **Bản đồ:** `flutter_map` với OpenStreetMap, chỉ đường bằng OSRM, tìm địa chỉ bằng Nominatim
- **Khác:** `geolocator`, `image_picker`, `url_launcher`, Firebase Cloud Messaging (không bắt buộc, dùng cho thông báo SOS khi app ở nền)

## Thành viên và phân công

| Thành viên | Vai trò | Tài liệu | Mã nguồn |
|---|---|---|---|
| Lục Văn Thuận | Trưởng nhóm | Thu thập và phân tích yêu cầu, rà soát báo cáo | Hạ tầng Flutter + Supabase (CSDL, RLS, RPC, Storage), Firebase, đăng nhập/đăng ký (UC-01), tích hợp và gộp code |
| Nguyễn Khắc Minh Hiếu | Thành viên | Sơ đồ use case tổng quát và phân rã theo tác nhân | Phân hệ Chủ tiệm (UC-09, UC-10, UC-11) và Quản trị (UC-14, UC-15) |
| Trần Văn Hồng Quân | Thành viên | Đặc tả UC-01 đến UC-07 | Phân hệ Khách hàng: định vị, tìm kiếm, chi tiết địa điểm, gọi nhanh, chỉ đường (UC-02 đến UC-06) |
| Hoàng Tùng | Thành viên | Đặc tả UC-08 đến UC-15 | SOS, đánh giá, tình nguyện viên (UC-07, UC-08, UC-12, UC-13, UC-11 phần tình nguyện viên) và Edge Function thông báo FCM |

Giảng viên hướng dẫn: ThS. Đỗ Oanh Cường.

## Cấu trúc thư mục

```
.
├── src/                    # Ứng dụng Flutter
│   ├── lib/
│   │   ├── core/           # Cấu hình, theme, validators, shell theo vai trò
│   │   ├── models/         # Mô hình dữ liệu
│   │   ├── repositories/   # Truy cập dữ liệu Supabase
│   │   └── features/       # auth, map, shop, call, navigation, sos,
│   │                       # review, owner, volunteer, admin
│   ├── test/               # Kiểm thử đơn vị và widget
│   └── env.json.example    # Mẫu cấu hình (không chứa khóa thật)
├── supabase/               # Script CSDL 01 đến 06 và Edge Function notify-sos
├── documents/              # Tài liệu cá nhân của thành viên
├── dac-ta-use-case-*.md    # Đặc tả use case
├── danhsachnhom.md         # Danh sách nhóm
└── UngDungKetNoi&TinhNguyenXeMay.docx   # Báo cáo phân tích và thiết kế
```

## Chạy thử

**Yêu cầu:** Flutter 3.47 trở lên (Dart 3.13.2 trở lên), Android Studio hoặc VS Code, một project Supabase.

1. **Tạo CSDL.** Trong Supabase Dashboard → SQL Editor, chạy lần lượt `supabase/01_schema.sql` đến `06_sos_volunteer.sql`. Tạo trước các tài khoản mẫu để file seed chạy được. Chi tiết xem [`supabase/README.md`](supabase/README.md).
2. **Cấu hình khóa.** Trong thư mục `src`, sao chép `env.json.example` thành `env.json` và điền `SUPABASE_URL`, `SUPABASE_ANON_KEY` (lấy ở Project Settings → API). Các khóa `FIREBASE_*` có thể để trống, app vẫn chạy nhưng không có thông báo đẩy.
3. **Chạy ứng dụng.**

   ```bash
   cd src
   flutter pub get
   flutter run --dart-define-from-file=env.json
   ```

4. **Kiểm thử.**

   ```bash
   flutter analyze
   flutter test
   ```

## Lưu ý bảo mật

- `env.json` đã được `.gitignore` bỏ qua, không đưa lên GitHub.
- Chỉ dùng `anon key` hoặc `publishable key` trong app. **Không bao giờ** đưa `service_role key` vào mã nguồn ứng dụng.
- Các tài khoản `@test.local` trong `supabase/README.md` chỉ dành cho môi trường thử nghiệm.

## Ghi chú

Dự án thực hiện cho mục đích học tập trong học phần *Phát triển Ứng dụng cho các Thiết bị Di động*. Mọi quyền đối với mã nguồn và tài liệu thuộc về các thành viên của Nhóm 18.
