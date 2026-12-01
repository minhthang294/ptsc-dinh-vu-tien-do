# Tiến độ sửa chữa cầu cảng PTSC Đình Vũ

- Trang xem báo cáo: `index.html`
- Form nhập tiến độ: `nhap.html`
- Sổ tiến độ: https://docs.google.com/spreadsheets/d/17zurasvU-54SQCI0ZiX64AmdEGYGtky0dJecA9SoFGc/edit

Trang đọc trực tiếp sổ Google Sheet mỗi lần mở. Sheet phải được chia sẻ "Bất kỳ ai có đường liên kết: Người xem" thì dashboard và form mới đọc được.

## Dùng form nhập (điện thoại)

1. Mở `nhap.html`.
2. Nhập **Người nhập** (máy nhớ lại lần sau) và **Ngày** (mặc định hôm nay).
3. Tab **Tin nhắn**: viết **công tác trước, mã sau**; có thể gõ nhiều mã, nhiều công tác trong một tin. Mã nhận cả mã cấu kiện (C64) lẫn vị trí trên mặt bằng (A-33):
   - `đục hà C64, C65` → C64, C65 xong "Đục hà, mài vệ sinh".
   - `bơm vữa A-33` → quy về mã C64, ghi xong "Bơm vữa".
   - `đục hà, quét keo C65` → một mã, hai công tác.
   - `bắt đầu dán sợi C64` → ghi **Đang làm**; không ghi "bắt đầu" thì hiểu là **Xong**.
   - `ngày 28/11 trám đầu cọc C1` → lấy ngày 28/11 thay cho ngày đang chọn.
   - `nghiệm thu NT-12 C64 C65` → ghi "Hoàn thành toàn bộ" kèm số BBNT NT-12.
   - `nghiệm thu trám đầu cọc NT-12 C65` → nghiệm thu đúng công tác kèm BBNT.
   - `xong toàn bộ C64` → ghi công tác đặc biệt "Hoàn thành toàn bộ".
   Tên công tác được khớp theo **nhóm của từng mã** trong tab `Công tác`; từ viết tắt như đục, keo/phun cát, vỏ/composite, ván khuôn/bịt đáy, vữa, trám, sợi/carbon, sơn, epoxy, đào bùn, bê tông… Công tác không thuộc nhóm của mã sẽ cảnh báo và không lưu.
4. Tab **Sơ đồ**: chọn loại cấu kiện và công tác trước, rồi chạm cọc trên mặt bằng (5 phân đoạn, hàng G–A, trục theo phân đoạn). Cọc chưa đủ điều kiện hoặc đã xong bị mờ; vẫn chạm được và sẽ cảnh báo vàng. Dầm/bản/đệm tàu chưa có vị trí thì hiện danh sách chip theo phân đoạn.
5. Xem trước: mỗi nhóm công tác có chip mã (kèm vị trí), nút đổi **Bắt đầu / Xong**, cảnh báo (đã xong rồi, chưa xong bước trước). Bấm chip để bỏ mã; bấm "Khôi phục" nếu bỏ nhầm.
6. Mã ngoài danh mục hiện màu cam. Chỉ lưu khi đánh dấu **"Đúng mã này, thêm làm phát sinh"** và chọn nhóm; khi đó form ghi thêm một dòng vào `Danh mục`.
7. Bấm **Lưu N dòng**. Mất mạng thì tin được xếp hàng trong máy, tự gửi lại khi có mạng hoặc mở lại trang. Nút **Hủy** ở "5 lần nhập gần nhất" đánh dấu các dòng của lần đó thành `Hủy` (không xóa dữ liệu); dashboard bỏ qua các dòng này.

## Cấu trúc Google Sheet (giữ nguyên)

- `Danh mục`: Mã | Loại | Nhóm | Phân đoạn | Mũi | Vị trí | Ghi chú.
- `Công tác`: Nhóm | Thứ tự | Công tác. Mỗi nhóm có chuỗi bước riêng; form đọc từ Sheet, không hard-code.
- `Nhật ký`: Ngày | Mã cấu kiện | Công tác | Trạng thái | Số BBNT | Người nhập | Ghi chú. Trạng thái: `Xong`, `Đang làm`, `Hủy`. Công tác đặc biệt: `Hoàn thành toàn bộ`.
- `Cấu hình`: Khóa | Giá trị. Khóa `Link Apps Script` chứa URL web app.

Không đổi tiêu đề các tab. ID lần gửi được ghi ở cột `Ghi chú` dạng `#nhap:<id>` để chống ghi trùng và hủy đúng lần nhập, không thêm cột mới.

## Deploy Apps Script (lần đầu)

1. Mở Google Sheet → **Tiện ích mở rộng → Apps Script**.
2. Xóa nội dung mặc định, dán toàn bộ `apps-script/Code.gs`, bấm **Lưu**.
3. Chọn hàm `setup` → **Chạy**, cấp quyền khi Google hỏi. Hàm này kiểm tra/tiêu đề các tab còn thiếu và thêm khóa `Link Apps Script` trong `Cấu hình` nếu chưa có.
4. **Deploy → New deployment → Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
   - Bấm **Deploy**, cấp quyền, rồi copy **Web app URL** (dạng `https://script.google.com/macros/s/.../exec`).
5. Mở tab `Cấu hình`, dán URL vào dòng **Link Apps Script**.
6. Mở `nhap.html`, nhập thử một tin, bấm Lưu; kiểm tra tab `Nhật ký`.

Khi sửa `Code.gs`: **Deploy → Manage deployments → biểu tượng bút → New version → Deploy** để giữ nguyên URL. Nếu tạo deployment mới thì phải dán lại URL vào `Cấu hình`.

## Chạy test bộ đọc tin

```
node test/parser.test.js
```

Test dùng `node:assert`, không cần cài thư viện. `common.js` dùng chung cho form và test; dashboard `index.html` giữ nguyên logic đọc/tính tiến độ.
