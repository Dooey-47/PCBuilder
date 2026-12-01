# Sprint 3 — Xử lý đơn hàng và thanh toán mô phỏng

Tiếp nối bản Sprint 2 đã điều chỉnh, Sprint này hoàn thành vòng đời mua hàng FR-04/FR-05 trên máy cá nhân: chọn phương thức thanh toán, xem lịch sử/chi tiết đơn của mình, hủy Pending và xử lý đơn bởi Admin. JavaScript, React/Vite/Bootstrap, Express, PostgreSQL và Prisma **7.10.1** được giữ nguyên.

## Áp dụng bản cập nhật

1. Dừng backend và frontend. Giải nén ZIP chứa tệp thay đổi vào thư mục gốc dự án hiện có, giữ đường dẫn `client/` và `server/`. Hợp nhất các chỉnh sửa của bạn trên cùng tệp. ZIP dựa trên bản Sprint 2; áp dụng Sprint 2 trước nếu cần.
2. Từ thư mục gốc dự án:

   ```sh
   cd server
   npx prisma migrate deploy
   npx prisma generate
   npm run dev
   ```

3. Trong terminal riêng từ thư mục gốc dự án:

   ```sh
   cd client
   npm run dev
   ```

Không cần thêm thư viện npm, biến môi trường, chạy seed hoặc reset cơ sở dữ liệu. Giữ `.env` cục bộ, ảnh tải lên, migration cũ và thông tin đăng nhập Admin. Không thay SQL migration trước đó hoặc chạy `prisma migrate reset` để áp dụng bản cập nhật.

Migration bổ sung `SIMULATED`, `REFUNDED`, phiên bản/mốc thời gian đơn và bản ghi hoạt động. Giữ nguyên đơn/dòng đơn, địa chỉ, tổng tiền, tài khoản và tồn kho hiện có. Đơn được nhập có một sự kiện bản chụp được ghi nhãn rõ ràng; migration không tạo lịch sử chuyển trạng thái giả định. Khi sửa schema sau này, tiếp tục tạo migration mới có tên bằng `prisma migrate dev --name ...` và commit migration.

## Quy tắc nghiệp vụ

| Phạm vi | Hành vi đã triển khai |
| --- | --- |
| Xử lý đơn | Pending → Confirmed → Shipping → Delivered. Chỉ cho phép Pending → Cancelled. Không bỏ bước, quay lui hoặc mở lại đơn. |
| Hủy đơn | Customer có thể hủy đơn Pending của mình; Admin có thể hủy đơn Pending từ trang chi tiết. Hoàn tồn, tăng phiên bản sản phẩm, cập nhật trạng thái và hoạt động được commit cùng nhau. Hủy lặp không hoàn tồn lần nữa. Sản phẩm bị ẩn cũng được hoàn tồn. |
| COD | Checkout bắt đầu với thanh toán Pending. Xử lý giao hàng không tự chuyển Paid. Sau giao hàng, Admin xác nhận đã thu đủ tiền COD. Customer không được ghi nhận thu tiền. |
| Mô phỏng | Checkout giữ tồn kho và tạo đơn/thanh toán Pending. Chủ đơn chọn mô phỏng thành công hoặc thất bại tại trang chi tiết. Thất bại giữ đơn Pending và tồn kho đã giữ; có thể thử lại hoặc hủy. Chặn xác nhận đơn cho đến khi thanh toán thành công. Không có cổng thanh toán thật, dữ liệu thẻ hoặc tiền thật. |
| Hủy đơn Pending đã thanh toán | Đơn mô phỏng đã thanh toán bị hủy sẽ chuyển thanh toán sang Refunded trong cùng transaction. Đây chỉ là hoàn tiền mô phỏng. Hủy trước thanh toán giữ trạng thái thanh toán cuối Pending/Failed. |
| Đơn đã giao | Không thể hủy/hoàn tiền qua endpoint của Sprint này. Không tự hoàn tồn cho đơn đã giao. Đổi trả và hoàn tiền thật nằm ngoài phạm vi. |
| Lịch sử | Giá, tên, SKU, địa chỉ giao hàng và tổng tiền được lưu tại thời điểm mua. Bản ghi hoạt động hiển thị thay đổi giao hàng/thanh toán, mốc thời gian và vai trò tác nhân mà không lộ thông tin đăng nhập. |
| Làm mới | Dùng Refresh details/orders để xem thay đổi ở nơi khác. Thao tác với phiên bản cũ nhận 409 và tải lại chi tiết hiện tại. Không có truy vấn nền định kỳ hoặc cập nhật thời gian thực. |

Việc giữ tồn của đơn Pending không tự hết hạn trong bài tập này. Hủy các đơn demo không còn sử dụng để giải phóng tồn. Mô phỏng thất bại không tạo đơn khác hoặc trừ tồn lần nữa.

## Hướng dẫn trải nghiệm

1. **Thanh toán thất bại/thử lại:** thêm sản phẩm còn hàng, checkout bằng Simulated payment, chọn Simulate failed payment. Kiểm tra thanh toán Failed, đơn Pending và tồn đã giữ không đổi. Chọn Simulate successful payment; kiểm tra Paid và hoạt động mới.
2. **Hoàn tiền/hủy:** khi đơn mô phỏng đã thanh toán vẫn Pending, chọn Cancel order và xác nhận. Kiểm tra Cancelled + Refunded, tồn được hoàn và không còn nút thanh toán. Làm mới/gửi lại yêu cầu: tồn không được tăng lần nữa.
3. **COD:** checkout bằng COD. Với Admin hiện có, mở **Admin → Manage orders**, mở mã đơn, chọn Confirm order → Mark as shipping → Mark as delivered. Thanh toán vẫn Pending. Chọn Record COD collection và xác nhận đã thu tiền; thanh toán chuyển Paid.
4. **Tab dữ liệu cũ:** giữ trang chi tiết đơn Pending của khách mở. Xác nhận đơn bằng Admin ở trình duyệt/phiên khác. Thử hủy từ tab khách cũ. Phải báo xung đột và tải trạng thái Confirmed, không hoàn tồn.
5. **Quyền riêng tư:** Customer khác không thể đọc/hủy/thanh toán đơn theo ID hoặc dùng endpoint Admin. Kiểm tra quyền giao diện bổ trợ kiểm tra backend.
6. **Lịch sử/danh sách xử lý:** lọc theo trạng thái đơn, trạng thái/phương thức thanh toán và khoảng ngày tạo UTC bao gồm hai đầu. Customer tìm theo mã đơn; Admin còn có thể tìm theo người nhận và email khách. Bộ lọc giữ trong URL; phân trang 10 dòng. Mở kết quả và kiểm tra bản chụp giao hàng/sản phẩm/tổng tiền ban đầu.
7. **Khôi phục:** làm mới sau khi mất phản hồi thanh toán/trạng thái/hủy. Lặp thao tác kết thúc giống nhau không thể nhân đôi thay đổi tồn hoặc hoạt động. Mất phản hồi checkout vẫn dùng Retry this checkout của Sprint 2 với cùng body/khóa, kể cả sau tải lại.

## Danh sách tệp và luồng dữ liệu

| Tệp | Trách nhiệm |
| --- | --- |
| `client/src/ShopPages.jsx` | Giỏ và checkout/khôi phục hiện có; checkout gửi phương thức COD/SIMULATED đã chọn. |
| `client/src/OrderPages.jsx` | Danh sách đơn Customer/Admin, bộ lọc, chi tiết, tiến trình/hoạt động, mô phỏng thanh toán, hủy và xử lý. |
| `client/src/App.jsx` | Route, liên kết danh sách đơn Admin và trang được bảo vệ theo quyền. |
| `client/src/api.js` (giữ nguyên) | Gửi JSON cùng origin với cookie phiên và header CSRF; trả dữ liệu/lỗi cho trang. |
| `server/src/app.js` | Phiên, middleware xác thực/CSRF/lỗi và đăng ký module route. |
| `server/src/commerce.js` | Giỏ, báo giá và checkout chống lặp đã kiểm tra; chấp nhận cả hai phương thức thanh toán và ghi nhận đặt đơn. |
| `server/src/order-management.js` | Đọc đơn thuộc tài khoản, lọc Admin, kiểm tra chuyển trạng thái/thanh toán, khóa đơn, hủy nguyên tử và ghi hoạt động. |
| `server/src/order-data.js` | Chọn rõ các trường phản hồi đơn/dòng đơn/sự kiện an toàn dùng chung cho checkout và quản lý. |
| `server/prisma/schema.prisma`, migration mới | Bổ sung cơ sở dữ liệu; migration trước đó được giữ nguyên. |

Checkout: **ShopPages.jsx → api.js → app.js → commerce.js → Prisma/PostgreSQL**. Phản hồi làm mới giỏ và chuyển tới chi tiết đơn.

Thao tác đơn: **OrderPages.jsx → api.js → app.js → order-management.js → Prisma/PostgreSQL**. Trang tải lại chi tiết đã lưu, kể cả sau phản hồi chưa rõ kết quả. Backend kiểm tra quyền sở hữu/vai trò và trạng thái hiện tại; frontend không cung cấp tổng tiền hoặc điều chỉnh tồn làm dữ liệu tin cậy.

## Đặc tả API

Mọi đường dẫn có tiền tố `/api`. Thao tác ghi cần cookie phiên hiện có và `X-CSRF-Token`. Trước khi thay đổi, đọc `order.version` từ phản hồi chi tiết mới nhất. Dữ liệu sai trả 422, xung đột trạng thái/phiên bản trả 409, ID đơn khách không có quyền truy cập trả 404, thiếu quyền Admin trả 403.

| Phương thức | Đường dẫn | Body / mục đích |
| --- | --- | --- |
| POST | `/orders` | Thông tin giao hàng hiện có + `cartToken`, cùng `paymentMethod: "COD"` hoặc `"SIMULATED"`; header UUID `Idempotency-Key` giữ nguyên. |
| GET | `/orders` | Đơn thuộc tài khoản; bộ lọc và phân trang bên dưới. |
| GET | `/orders/:id` | Chi tiết đơn của mình gồm `version`, `updatedAt`, dòng đơn và sự kiện. |
| POST | `/orders/:id/cancel` | `{ "version": 0 }`; chỉ Pending. Đã hủy thì trả chi tiết hiện tại mà không ghi thêm. |
| POST | `/orders/:id/simulated-payment` | `{ "version": 0, "outcome": "SUCCESS" }` hoặc `"FAILURE"`; chỉ đơn mô phỏng Pending của mình. Thành công không thể quay về thất bại. |
| GET | `/admin/orders` | Tất cả đơn, tóm tắt thông tin khách an toàn, bộ lọc và phân trang. |
| GET | `/admin/orders/:id` | Chi tiết đơn và danh tính khách an toàn; không có trường mật khẩu/hash/phiên. |
| PATCH | `/admin/orders/:id/status` | `{ "version": 0, "status": "CONFIRMED" }`; chuyển tiến hoặc hủy Pending. |
| POST | `/admin/orders/:id/collect-cod` | `{ "version": 3 }`; chỉ COD đã giao. Ghi nhận thu tiền lặp không nhân đôi hoạt động. |

Tham số truy vấn danh sách: `page`, `q`, `status`, `paymentStatus`, `paymentMethod`, `after=YYYY-MM-DD`, `before=YYYY-MM-DD`. Ngày theo lịch UTC, bao gồm cả hai đầu. Bộ lọc không nhận diện/ngày không hợp lệ bị từ chối. Danh sách trả `{ orders, total, page, pageSize: 10 }`; chi tiết/thao tác ghi trả `{ order }`. Checkout giữ `{ order, replayed }` và hành vi 201/200. Body thao tác ghi được kiểm tra nghiêm ngặt, không nhận giá, tổng tiền, ID khách hoặc thay đổi tồn.

## Giao dịch và thử lại

Mọi thao tác thay đổi đơn khóa dòng đơn bằng `SELECT ... FOR UPDATE`. Hủy khóa thêm các dòng sản phẩm theo ID tăng dần, hoàn số lượng và tăng phiên bản sản phẩm để chỉnh tồn từ form Admin cũ không ghi đè phần hoàn tồn. Không khóa dòng User, tránh vòng khóa với thứ tự User → Product của checkout. Mọi thao tác ghi dùng Prisma Client của transaction; nếu lỗi, rollback đồng thời đơn, tồn, phiên bản và hoạt động.

Kiểm tra phiên bản từ chối thao tác xung đột từ màn hình cũ. Lặp thao tác có trạng thái đích đã hiện hành trả đơn đã lưu mà không ghi sự kiện khác; không lặp hoàn tồn hoặc thu COD. Sau khi mất phản hồi, làm mới để xác định kết quả trước thao tác tiếp theo. Checkout vẫn dựa vào khóa duy nhất theo khách/idempotency và hash yêu cầu, kể cả khi gửi lại đơn đã bị hủy hoặc xử lý.

## Kiểm thử

Từ `server`: đặt `TEST_DATABASE_URL` tới cơ sở dữ liệu kiểm thử PostgreSQL mà người dùng có quyền tạo schema, rồi chạy `npm test`. Kiểm thử tạo/xóa schema ngẫu nhiên riêng. Từ `client`: `npm test`, `npm run lint`, `npm run build`.

Đã xác minh trên mã nguồn bàn giao:

- **47 kiểm thử backend** đạt trên PostgreSQL 17 thực tế, gồm hồi quy Sprint 1/2; nâng cấp dữ liệu Sprint 2 giữ dòng đơn/địa chỉ/giá/tồn; quyền sở hữu/vai trò/CSRF; đầu vào nghiêm ngặt; hủy lặp; hủy và xác nhận đồng thời; phiên bản Admin cũ; kết quả thanh toán đồng thời; thanh toán và hủy; xác nhận thu COD rõ ràng; thử lại/hoàn tiền mô phỏng; rollback nhiều sản phẩm và rollback khi tràn tồn kho; lọc/phân trang; gửi lại checkout sau hủy.
- **10 kiểm thử frontend**, ESLint và build production đều đạt.
- `prisma migrate deploy` trên cơ sở dữ liệu mới áp dụng đủ bốn migration. So sánh migration/schema Prisma báo **không có khác biệt**.
- Chromium headless, desktop 1365×1000 và mobile 390×844: đăng nhập thực tế, chọn phương thức checkout, mô phỏng thất bại/thành công, cố ý mất phản hồi thanh toán, hủy bởi Customer/Admin, xung đột tab khách cũ, hoàn tất giao hàng/thu COD, lọc lịch sử và danh sách/chi tiết Admin. Không có lỗi trang chưa được xử lý hoặc tràn ngang toàn trang trên màn hình đã kiểm tra. Bảng trên mobile cuộn trong khung.

## Phạm vi và nghiệm thu còn lại

Triển khai và xác minh cục bộ đã hoàn thành. Definition of Done trong tài liệu kỹ thuật còn yêu cầu review/tích hợp và demo trên môi trường chung: triển khai và nghiệm thu cùng thành viên vẫn đang chờ. Bản bàn giao chưa công bố ứng dụng hoặc thay đổi hạ tầng chung. Cơ sở dữ liệu/ảnh tải lên cục bộ của từng thành viên vẫn độc lập.

Quản trị tài khoản và báo cáo Sprint 4, tích hợp thanh toán thật, đổi trả, khuyến mãi và công cụ tương thích nằm ngoài bản cập nhật. Trạng thái mô phỏng Refunded mới phải được loại khỏi mọi phép tính doanh thu đã thanh toán sau này.
