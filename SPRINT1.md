# Sprint 1 — Tra cứu và truy cập

Mục tiêu: khách vãng lai có thể khám phá sản phẩm, khách hàng có thể truy cập và cập nhật tài khoản, backend phân biệt quyền Customer và Admin.

## Áp dụng bản cập nhật

Chép các tệp mã nguồn vào dự án, giữ lại `server/.env` riêng và lịch sử Git. Migration Category ban đầu được giữ nguyên; migration mới bổ sung các bảng Sprint 1 mà không xóa danh mục hiện có.

Trong thư mục `server`, chạy:

```sh
npm ci
npx prisma migrate dev
npx prisma generate
npx prisma db seed
npm run dev
```

Giữ SESSION_SECRET đã tạo hoặc tạo giá trị dài ít nhất 32 ký tự bằng lệnh trong README. Sao chép cấu hình Admin tùy chọn từ `.env.example` nếu cần. Trong terminal thứ hai, chạy `npm ci` và `npm run dev` trong `client`.

## Danh sách kiểm tra nghiệm thu

- Duyệt sáu sản phẩm mẫu khi chưa đăng nhập; đổi danh mục và mở chi tiết sản phẩm.
- Xem giá VND, thông số, thương hiệu, bảo hành và tồn kho. Card đồ họa minh họa trạng thái hết hàng.
- Sản phẩm bị ẩn không xuất hiện trong danh sách và endpoint chi tiết trả về 404.
- Đăng ký bằng họ tên, email và mật khẩu dài 8–128 ký tự. Người dùng mới luôn có quyền Customer.
- Email trùng và dữ liệu sai trả về lỗi theo trường; mật khẩu không xuất hiện trong phản hồi API.
- Đăng nhập, tải lại trang, sửa họ tên/số điện thoại, tải lại và xác nhận giá trị đã lưu.
- Đăng xuất rồi xác nhận trang tài khoản yêu cầu đăng nhập lại.
- Customer gọi `/api/admin/overview` nhận 403; khách chưa đăng nhập nhận 401.
- Tạo Admin dùng thử theo README và mở `/admin`.
- Thử các trang trên màn hình máy tính và điện thoại, điều hướng bằng bàn phím.
- Dừng và khởi động lại backend, xác nhận phiên chưa hết hạn vẫn hợp lệ với cùng session secret.

## Các route API

| Phương thức | Route | Quyền truy cập |
| --- | --- | --- |
| GET | `/api/health` | Công khai; kiểm tra kết nối cơ sở dữ liệu |
| GET | `/api/categories` | Công khai |
| GET | `/api/products?page=1&category=1` | Công khai; danh mục tùy chọn, 9 sản phẩm/trang |
| GET | `/api/products/:id` | Công khai; chỉ sản phẩm đang bán |
| GET | `/api/auth/session` | Công khai; trả trường tài khoản an toàn hoặc null, cùng CSRF token |
| POST | `/api/auth/register` | Công khai; họ tên, email, mật khẩu; số điện thoại tùy chọn |
| POST | `/api/auth/login` | Công khai; email, mật khẩu |
| POST | `/api/auth/logout` | Phiên hiện tại |
| PATCH | `/api/account` | Người dùng đăng nhập và đang hoạt động; họ tên và số điện thoại tùy chọn |
| GET | `/api/admin/overview` | Chỉ Admin đã đăng nhập và đang hoạt động |

Yêu cầu thay đổi dữ liệu cần cookie phiên và `X-CSRF-Token` lấy từ `/api/auth/session`. Đăng ký/đăng nhập thay mới cả phiên và token. Hàm hỗ trợ API phía frontend xử lý việc này. Các route xác thực không lưu phản hồi vào bộ nhớ đệm. Số lần xác thực được giới hạn ở 30 lần/IP/15 phút.

## Kiểm thử

```sh
# client/
npm run lint
npm run build

# server/ (đặt TEST_DATABASE_URL trong .env để chạy cả kiểm thử tích hợp)
npm test
```

Các bài kiểm thử tạo schema ngẫu nhiên, áp dụng cả hai migration đã commit rồi xóa schema đó. Phạm vi gồm hiển thị/lọc danh mục sản phẩm, ràng buộc cơ sở dữ liệu, CSRF, đăng ký, email trùng, băm mật khẩu, cập nhật hồ sơ, duy trì phiên/đăng xuất, tài khoản bị khóa, phân quyền và khả năng chạy seed nhiều lần. Không bài kiểm thử nào sử dụng hoặc sửa bảng public.

## Công việc còn lại

Đây là bản triển khai Sprint 1 trên máy cá nhân. Triển khai môi trường demo dùng chung và review với thành viên vẫn là công việc nghiệm thu. Bản này chưa được công bố hoặc push lên repository từ xa.

Tìm kiếm/lọc đầy đủ theo thông số, giỏ hàng, đặt hàng, lịch sử đơn, chỉnh sửa danh mục sản phẩm và báo cáo thuộc các Sprint sau. Số liệu tổng quan Admin chỉ minh họa phân quyền, chưa phải chức năng báo cáo hoàn chỉnh. Chưa triển khai đổi email, đặt lại mật khẩu và xác minh email.

Sản phẩm mẫu, thông số, giá, thương hiệu và hình minh họa vector đều là dữ liệu giả định. Seed bổ sung bản ghi còn thiếu và giữ các chỉnh sửa hiện có; không đồng bộ các cơ sở dữ liệu riêng. Seed Admin tùy chọn không nâng quyền Customer hiện có hoặc đặt lại mật khẩu.

Proxy Vite phục vụ phát triển. Khi triển khai thực tế, máy chủ cần định tuyến riêng `/api` tới Express, phục vụ các route frontend qua `index.html`, cung cấp HTTPS và bí mật cấu hình, đồng thời thiết lập trusted proxy phù hợp môi trường hosting. Giới hạn tần suất đăng nhập hiện dùng bộ nhớ của một tiến trình backend; phiên dùng PostgreSQL.
