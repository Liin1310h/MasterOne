# Hướng dẫn sử dụng cho Data Steward

Dành cho người vận hành hằng ngày: nạp dữ liệu khách hàng từ nhiều hệ thống, duyệt các hồ sơ nghi trùng, chọn thông tin đúng và xuất kết quả. Cách cài đặt: [README](../README.md).

## 1. Khái niệm

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Phiên** | Một lần xử lý độc lập (một run). Không đối chiếu với phiên khác |
| **Hồ sơ** | Một dòng trong CSV nguồn (CRM, ERP, BILL hoặc CSV chăm sóc khách hàng) |
| **Cặp** | Hai hồ sơ có khả năng thuộc cùng một khách hàng |
| **Nhóm** | Các hồ sơ đã được nối với nhau bằng các cặp bạn đồng ý gộp (2–20 hồ sơ) |
| **Hồ sơ đại diện (Golden Record)** | Thông tin đúng nhất của một khách hàng, chọn từng trường từ các hồ sơ nguồn |

Nguyên tắc: **hệ thống chỉ đề xuất, bạn quyết định**. AI chỉ giải thích; không có thao tác nào tự gộp hồ sơ nếu bạn chưa đồng ý.

## 2. Đăng nhập và quyền

- Đăng ký tạo tài khoản chỉ xem (`VIEWER`). Để thao tác, quản trị viên nâng lên *Phụ trách dữ liệu* (`STEWARD`).
- Nút **Demo sản phẩm** ở màn hình đăng nhập mở một phiên thử có dữ liệu giả lập và hướng dẫn từng bước; không cần tài khoản.
- Nút bị mờ nghĩa là tài khoản chưa có quyền tương ứng. Phiên demo tự hết hạn; dữ liệu demo được dọn theo chính sách retention.

## 3. Bước 0 — Tải dữ liệu lên

Vào **Tổng quan** (`/app`) → **Tải tệp mới**.

1. Chọn tối đa 10 file CSV (UTF-8). Cột bắt buộc: mã hồ sơ (`source_record_id`/`record_id`/`id`...), nguồn (`source_system`/`source`: `CRM`, `ERP`, `BILL`, `CSV`) và tên. Điện thoại, email, ngày sinh, địa chỉ, giấy tờ là tùy chọn nhưng càng đầy đủ càng chính xác. Danh sách tên cột chấp nhận: [README](../README.md#dữ-liệu-đầu-vào).
2. Hệ thống tải theo từng phần (tiếp tục được khi mất kết nối), rồi **kiểm tra**: header, mã trùng, nguồn không hợp lệ. Lỗi được báo theo từng file kèm cột thiếu; sửa file hoặc thay file rồi kiểm tra lại.
3. (Tùy chọn) bật **đối chiếu bằng embedding** để thêm bằng chứng ngữ nghĩa cho tên và địa chỉ. Tùy chọn này gọi dịch vụ ngoài, tốn thêm thời gian và chi phí; không bật thì chỉ dùng luật.
4. Bấm **Tạo phiên từ dữ liệu đã kiểm tra**. Sau đó theo dõi tiến độ chuẩn bị và vào bước 1.

Chưa có dữ liệu? Ở Tổng quan, mở **Kho dữ liệu mẫu** để tải bộ dữ liệu giả lập (4 file × 500 hồ sơ) rồi tải lại lên. **Không dùng dữ liệu khách hàng thật trên bản demo.**

## 4. Bước 1 — Hồ sơ khách hàng

Kiểm tra dữ liệu vừa nạp trước khi duyệt:

- **Hồ sơ theo nguồn tải lên**, **Mức độ đầy đủ thông tin** (trường nào còn thiếu nhiều), **Thông tin cần kiểm tra**.
- Danh sách hồ sơ có tìm kiếm và phân trang.

Sau khi chuẩn bị xong, hệ thống tự phân loại các cặp (không cần bấm). Khi chưa xong, các tab sau sẽ báo lý do chưa mở.

## 5. Bước 2 — Các cặp hồ sơ khách hàng

Đây là bước chính. Các cặp được xếp vào nhóm theo mức bằng chứng:

| Nhóm | Ý nghĩa | Cách xử lý |
|---|---|---|
| Trùng giấy tờ hoặc nhiều thông tin | Tên phù hợp cùng giấy tờ, hoặc điện thoại + ngày sinh | Thường đáng tin; vẫn cần bạn xác nhận |
| Trùng thông tin liên hệ | Tên phù hợp cùng điện thoại hoặc email | Kiểm tra kỹ nếu số/email dùng chung (gia đình, công ty) |
| Có căn cứ cần xác minh thêm | Có dữ liệu hỗ trợ nhưng chưa chắc | Đối chiếu từng trường |
| Có thông tin mâu thuẫn | Ngày sinh, tên, giấy tờ... khác nhau hoặc các agent bất đồng | Cẩn trọng; **cần ghi lý do** nếu đồng ý gộp |
| Chưa đủ căn cứ | Có tín hiệu nhưng thiếu thông tin đối chiếu | Không bắt buộc duyệt; có thể xem lại sau |
| Chưa được phép gộp | Vi phạm ràng buộc cứng (khác loại thực thể, giấy tờ/ngày sinh đã xác minh mâu thuẫn, đã bị từ chối) | Không thể gộp |

Thao tác trên một cặp: **So sánh** (hai hồ sơ cạnh nhau, giá trị khác nhau được tô nổi) rồi chọn:

- **Đồng ý gộp**: hai hồ sơ cùng một khách hàng.
- **Không gộp**: giữ riêng theo quyết định hiện tại, vẫn có thể đổi ý.
- **Từ chối ghép cặp (Deny)**: khẳng định khác người; tạo ràng buộc lâu dài, ngăn nhóm chứa hai hồ sơ này kể cả qua liên kết gián tiếp.
- **Hoãn**: để quyết định sau; cặp hoãn vẫn chặn việc hoàn tất.

Mẹo:

- Dùng ô chọn để **duyệt hàng loạt**: chọn trang hiện tại, hoặc *Chọn toàn bộ kết quả* theo bộ lọc nhóm/phân nhóm. Hệ thống **kiểm tra trước** số cặp đủ điều kiện (cặp bị chặn được giữ nguyên), bạn xác nhận rồi việc chạy nền, bạn tiếp tục duyệt được.
- **Nhờ AI hỗ trợ đối chiếu** và biểu tượng MasterBot giải thích vì sao hai hồ sơ giống/khác, bằng tiếng Việt, theo từng bước. AI chỉ gợi ý; kết luận vẫn là của bạn.
- Sai quyết định? Mở lại cặp và **sửa kèm lý do**; lịch sử được giữ trong nhật ký kiểm toán.

Mỗi lần **Đồng ý gộp** hàng loạt, hệ thống tự cập nhật các nhóm ở nền (bước 3) và hiển thị số cặp đã xác nhận đang chờ tạo nhóm.

## 6. Bước 3 — Các nhóm hồ sơ khách hàng

Các cặp bạn đã đồng ý được nối thành nhóm. Ở đây bạn:

- Mở một nhóm, so sánh các hồ sơ và bấm vào ô thông tin muốn giữ cho hồ sơ đại diện (ô được chọn nổi bật).
- Dùng **Tự động chọn thông tin đại diện** để hệ thống đề xuất theo quy tắc: giá trị đã xác minh, chất lượng, nguồn ưu tiên (CRM > ERP > BILL), thời điểm cập nhật. Lựa chọn thủ công của bạn luôn được giữ.
- **Xác nhận hồ sơ đại diện** khi đã đúng. Lựa chọn chưa lưu được báo là *Bản nháp chưa lưu*.
- Nếu có **xung đột** (ví dụ nhóm vượt 20 hồ sơ hoặc một liên kết vi phạm ràng buộc), nhóm hiển thị là *dự kiến*: đọc và lưu nháp được, chưa xác nhận hay xuất được. Dùng **Tự xử lý & tạo hồ sơ đại diện** để hệ thống đề xuất tách liên kết gây xung đột; bạn xem trước/sau, **Áp dụng** hoặc **Hoàn tác đề xuất vừa áp dụng**.
- Nhóm 21–100 hồ sơ đã được bạn rà soát có luồng **Duyệt ngoại lệ nhóm** riêng (xem trước, phân trang bằng chứng, nhập lý do). Nhóm trên 100 hồ sơ bị chặn.

## 7. Bước 4 — Hồ sơ đại diện và xuất dữ liệu

Có hai cách xuất, tùy nhu cầu:

**A. Xuất nhanh các hồ sơ đã chọn** (tab *Hồ sơ đại diện*)

1. Duyệt danh sách, lọc theo trạng thái (*Đang hoàn thiện*, *Đã xác nhận*, *Đã chốt*), tìm theo tên/điện thoại/email, mở từng hồ sơ để xem hoặc chỉnh.
2. Tích các hồ sơ muốn xuất (hoặc *Chọn tất cả*) rồi bấm **Xuất CSV (n)**. Tệp chứa giá trị Golden đã lưu của các hồ sơ đó; không cần chốt phiên. Lựa chọn của bạn được nhớ khi chuyển tab.

**B. Chốt phiên và xuất kết quả đầy đủ** (*Chốt & xuất dữ liệu*)

1. *Kiểm tra trước khi chốt*, rồi **Chốt phiên** (cần mọi hồ sơ đại diện đã xác nhận và không còn xung đột).
2. **Xem trước CSV**: số dòng dự kiến; bản xem trước hết hạn sau 15 phút và phải tạo lại nếu dữ liệu đổi.
3. **Xuất CSV** để lưu một bản snapshot vào *Tệp đã xuất*, rồi **Tải CSV**.
4. Mỗi hồ sơ nguồn xuất hiện đúng một lần, thuộc một nhóm hoặc được giữ riêng.
5. Cần sửa sau khi chốt? Dùng **Mở lại phân loại** (nhập *Lý do mở lại*); nhóm và Golden sẽ được tạo lại.

Cả hai cách đều thêm dấu nháy vào ô bắt đầu bằng `=`, `+`, `-`, `@` để Excel không chạy công thức.

## 8. Tiện ích

Tab *Tiện ích* (`utilities`): **Lịch sử thao tác** (nhật ký kiểm toán), **Các tệp đã xuất** (tải lại CSV, so sánh trước/sau, **Tách và gộp lại nhóm** đối với người có quyền Senior Steward), **Chính sách** đang áp dụng.

## 9. Xử lý sự cố thường gặp

| Hiện tượng | Nguyên nhân / cách xử lý |
|---|---|
| Tab Cặp/Nhóm chưa mở | Dữ liệu chưa chuẩn bị xong; theo dõi tiến độ ở thanh trạng thái, thử *Làm mới* |
| `409` hoặc thông báo "dữ liệu đã thay đổi" | Có thao tác khác (tab khác, người khác) vừa đổi phiên; tải lại rồi làm lại |
| Không thể gộp một cặp "Chưa được phép gộp" | Ràng buộc cứng; kiểm tra lý do trong màn hình so sánh |
| Nhóm báo xung đột `CLUSTER_SIZE_LIMIT` | Nhóm vượt 20 hồ sơ; dùng *Tự xử lý* hoặc rà lại các liên kết |
| Nút AI báo chưa sẵn sàng | Dịch vụ AI chưa được cấp phép/hết ngân sách; quy trình vẫn dùng được không cần AI |
| Phiên cũ mở ở `/app/legacy` | Phiên tạo bằng quy trình cũ, chỉ để xem |
