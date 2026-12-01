# Sprint 2 — Tìm kiếm và hoàn tất mua hàng cơ bản

Bản cập nhật thực hiện FR-02, FR-03 và FR-06 theo kế hoạch Sprint 2 ban đầu, cùng luồng mua hàng COD tối thiểu được đưa lên sớm trong kế hoạch điều chỉnh. Công nghệ tiếp tục là JavaScript, React/Vite, Express, PostgreSQL và Prisma 7.

## Áp dụng các tệp thay đổi

Bản tải xuống chỉ chứa tệp mới hoặc thay đổi so với bản Sprint 1 đã hiệu chỉnh. Chép vào thư mục gốc dự án, giữ đúng đường dẫn. Giữ `server/.env` thực tế, migration hiện có, cơ sở dữ liệu, hình ảnh và lịch sử Git. Nếu đã sửa cùng tệp trên máy, hãy hợp nhất các chỉnh sửa.

Dừng backend khi cập nhật schema. Trong `server`, chạy:

```sh
npm ci
npx prisma migrate dev
npx prisma generate
npx prisma db seed
npm run dev
```

Trong terminal thứ hai, tại `client`:

```sh
npm ci
npm run dev
```

Không cần reset. Migration mới bổ sung bảng giỏ/đơn hàng và trường phiên bản/nhu cầu sử dụng, giữ tồn kho/tài khoản/sản phẩm hiện có và chỉ gắn tag cho các SKU mẫu ban đầu. Các migration cũ được giữ nguyên. Seed tiếp tục giữ chỉnh sửa sản phẩm và mật khẩu Admin hiện có.

Cấu hình tùy chọn trong `server/.env`:

```dotenv
SHIPPING_FEE_VND=30000
```

Phí giao hàng mặc định cố định 30.000 VND cho mỗi giỏ có sản phẩm. Đặt số nguyên VND không âm, kể cả 0 để miễn phí giao hàng. Khi phí thay đổi, khách phải kiểm tra lại thông tin đặt hàng. SESSION_SECRET và cấu hình DEMO_ADMIN tùy chọn hiện có vẫn hoạt động.

## Chức năng và hướng dẫn nghiệm thu

1. Duyệt sản phẩm khi chưa đăng nhập. Kết hợp từ khóa, danh mục, thương hiệu, giá tối thiểu/tối đa, tình trạng tồn kho, nhu cầu và thông số. Đổi thứ tự sắp xếp; xóa bộ lọc khi không có kết quả. Phân trang 9 sản phẩm/trang. Trên điện thoại mở bộ lọc bằng Search & filters.
2. Đăng nhập Customer. Thêm sản phẩm và kiểm tra số lượng trên header. Mở `/cart`, đặt số lượng tuyệt đối, xóa dòng hàng, tải lại và kiểm tra dữ liệu còn lưu. Số lượng sai hoặc vượt tồn bị từ chối. Giỏ hàng không giữ chỗ tồn kho.
3. Với quyền Admin, mở `/admin/products`. Thêm/sửa sản phẩm, gán danh mục/thương hiệu/nhu cầu, nhập bảo hành, thông số và URL ảnh. Cập nhật tồn, ẩn/hiển thị sản phẩm. Quản lý danh mục và thương hiệu; không thể xóa khi còn sản phẩm tham chiếu.
4. Tải ảnh PNG, JPEG hoặc WebP từ trình chỉnh sửa Admin (mỗi lần một tệp, tối đa 2 MB; tối đa 8 ảnh/sản phẩm). Kiểm tra định dạng qua chữ ký tệp và MIME. Từ chối tải SVG; đường dẫn SVG mẫu vẫn được hỗ trợ.
5. Lưu sản phẩm từ hai tab chỉnh sửa: lần lưu thứ hai với phiên bản cũ phải trả 409 và yêu cầu tải lại. Thay đổi tồn do đặt hàng cũng làm phiên bản trình chỉnh sửa cũ mất hiệu lực.
6. Đặt hàng bằng COD với tên người nhận, điện thoại và địa chỉ đầy đủ. Kiểm tra tổng tiền do server tính. Thành công hiển thị mã đơn, thông tin giao hàng, bản chụp sản phẩm/giá và trạng thái đơn/thanh toán Pending. Giảm tồn và xóa giỏ đã mua trong cùng giao dịch.
7. Đổi tồn/giá sau khi mở checkout. Xác nhận phải trả 409; kiểm tra giỏ đã cập nhật trước khi thử lại. Sản phẩm ẩn/không khả dụng chặn đặt hàng.
8. Nếu mất phản hồi checkout, dùng Retry this checkout. Body và khóa đang chờ được giữ trong sessionStorage của tab, kể cả sau khi tải lại; thử lại trả về cùng đơn. Thông tin giao hàng bị xóa khỏi bộ nhớ này sau khi xác nhận thành công. Nếu chưa biết kết quả, tiếp tục thử lại bằng khóa cũ để tránh tạo đơn mới.
9. Mở `/orders` và chi tiết đơn. Customer chỉ đọc đơn của chính mình; tài khoản khác nhận 404 với cùng ID.

## Danh sách tệp

| Tệp | Trách nhiệm |
| --- | --- |
| `server/src/app.js` | Middleware kiểm tra dữ liệu/phiên/CSRF, route xác thực, đăng ký module và phản hồi lỗi |
| `server/src/catalog.js` | Tìm kiếm công khai, bộ lọc, tùy chọn thông số, thương hiệu, danh mục và chi tiết |
| `server/src/admin-catalog.js` | CRUD danh mục sản phẩm và dữ liệu phân loại, kiểm tra upload và phục vụ ảnh công khai |
| `server/src/commerce.js` | Lưu giỏ, báo giá, khóa tồn kho, checkout COD, đọc đơn thuộc tài khoản |
| `server/src/http-errors.js` | Kiểm tra yêu cầu và lỗi HTTP dùng chung |
| `server/prisma/schema.prisma` | Giỏ hàng, đơn hàng, bản chụp dữ liệu mua và quan hệ |
| `client/src/Catalog.jsx` | Danh sách, điều hướng danh mục/nhu cầu, bộ lọc, sắp xếp và thẻ sản phẩm |
| `client/src/CartProvider.jsx`, `shop-context.js` | Trạng thái giỏ dùng chung và số lượng trên header |
| `client/src/ShopPages.jsx` | Giỏ, checkout/khôi phục, chi tiết và danh sách đơn tối giản |
| `client/src/AdminCatalog.jsx` | Chỉnh sửa sản phẩm, quản lý dữ liệu phân loại và tải ảnh |
| `client/src/api.js` | Yêu cầu JSON/FormData, CSRF và header chống lặp checkout |
| `client/src/useRemote.js`, `shop-ui.jsx`, `format.js` | Xử lý tải/lỗi, UI cửa hàng dùng chung và hiển thị số nguyên VND chính xác |

## Bổ sung và thay đổi API

Các đường dẫn dưới đây có tiền tố `/api`. Thao tác ghi yêu cầu cookie phiên và header CSRF do `api.js` xử lý.

| Phương thức | Đường dẫn | Đặc tả |
| --- | --- | --- |
| GET | `/products` | q, category, brand, min_price, max_price, in_stock=true, use_case, sort, page, spec |
| GET | `/brands` | Danh sách thương hiệu công khai |
| GET | `/catalog-filters?category=1` | Tùy chọn thông số sản phẩm đang bán; danh mục tùy chọn |
| GET | `/cart` | Giỏ của mình, khả dụng, tổng chính xác và token báo giá dạng opaque |
| PUT | `/cart/items/:productId` | `{quantity: 2}` đặt số lượng tuyệt đối nguyên, 1–999 |
| DELETE | `/cart/items/:productId` | Xóa dòng giỏ của mình |
| POST | `/orders` | Trường giao hàng, paymentMethod="COD", cartToken và header UUID `Idempotency-Key` |
| GET | `/orders?page=1` | Danh sách đơn của mình (10/trang) |
| GET | `/orders/:id` | Chi tiết đơn của mình và bản chụp dữ liệu mua |
| GET/POST | `/admin/products` | Liệt kê toàn bộ sản phẩm kể cả bị ẩn / tạo sản phẩm |
| GET/PATCH/DELETE | `/admin/products/:id` | Đọc/sửa/ẩn sản phẩm; sửa/ẩn yêu cầu phiên bản hiện tại |
| POST | `/admin/categories`, `/admin/brands` | Tạo dữ liệu phân loại với `{name}` |
| PATCH/DELETE | `/admin/categories/:id`, `/admin/brands/:id` | Đổi tên/xóa nếu không được tham chiếu |
| POST | `/admin/uploads` | multipart/form-data, trường `image`; trả URL ảnh |
| GET | `/uploads/:filename` | Phục vụ tệp ảnh công khai |

`sort`: featured, price_asc, price_desc, name, newest. `spec` là đối tượng JSON được mã hóa URL, ví dụ `{"Memory":"16 GB","Storage":"512 GB SSD"}` (tối đa 8 cặp). Tên/đơn vị tương đương phổ biến được chuẩn hóa khi Admin ghi và khi nhập bộ lọc. Giá, phí vận chuyển và tổng dùng số nguyên VND; backend lưu kiểu decimal, tính bằng số nguyên và từ chối tổng do client gửi.

## Quy tắc giao dịch và xử lý đồng thời

Thao tác ghi giỏ và checkout khóa dòng User của khách hiện tại. Checkout tiếp tục khóa các dòng sản phẩm theo ID tăng dần, đọc lại giá/tồn, so sánh báo giá mới nhất, trừ tồn có điều kiện, tạo đơn/các dòng đơn và xóa giỏ trong một transaction. Bất kỳ lỗi nào cũng rollback toàn bộ.

Cơ sở dữ liệu bảo đảm `(userId, idempotencyKey)` duy nhất. Dùng lại khóa với yêu cầu chuẩn hóa giống nhau trả đơn hiện có (200 thay cho 201); dùng lại khóa với chi tiết khác trả 409. Sửa sản phẩm yêu cầu phiên bản hiện tại để form tồn cũ không ghi đè giao dịch bán hàng. Bản chụp đơn không đổi khi sửa sản phẩm hoặc hồ sơ.

## Hình ảnh và phát triển nhóm

Ảnh mới lưu trong `server/uploads/`, phục vụ qua `/api/uploads/` và loại khỏi Git. Giữ thư mục này khi khởi động lại/cập nhật server cục bộ. Giống dữ liệu cục bộ, ảnh không tự đồng bộ giữa thành viên. Môi trường hosting dùng chung cần lưu trữ bền vững dùng chung hoặc URL HTTPS từ dịch vụ lưu trữ đối tượng. Chưa bổ sung tài khoản cloud hoặc tích hợp upload bên ngoài.

Ảnh mẫu vẫn nằm trong `client/public/images/`. Tệp ảnh nằm ngoài PostgreSQL; ProductImage lưu URL.

## Kiểm thử

Trong `client`: `npm test`, `npm run lint`, `npm run build`.

Trong `server`: đặt `TEST_DATABASE_URL` trong `.env`, sau đó chạy `npm test`. Kiểm thử tích hợp dùng schema tạm riêng và chỉ xóa các schema đó. Tài khoản cơ sở dữ liệu phải có quyền tạo schema. Phạm vi gồm hồi quy Sprint 1, lọc kết hợp, phân quyền, upload, quyền sở hữu/kiểm tra giỏ, chỉnh sửa phiên bản cũ, thay đổi báo giá, checkout đồng thời cùng/khác khóa, tranh mua sản phẩm cuối, quyền riêng tư đơn và rollback cưỡng bức.

## Sprint 3 trở đi

Đây là luồng COD Sprint 2 đã điều chỉnh. Chưa triển khai mô phỏng thanh toán, hủy/hoàn tồn, chuyển trạng thái giao hàng, quản trị tài khoản, báo cáo doanh thu/bán chạy, khuyến mãi và kiểm tra tương thích PC. Danh sách/chi tiết đơn mới chỉ phục vụ xác nhận mua cơ bản, chưa quản lý toàn bộ vòng đời đơn. Công bố demo chung và review với thành viên vẫn là công việc nghiệm thu riêng.
