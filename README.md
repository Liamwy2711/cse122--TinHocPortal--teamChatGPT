# TinHocPortal 3.0 – Bản chỉnh theo đề tài BTL-20

## Chạy dự án
1. Giải nén thư mục `TinHocPortal3`.
2. Mở thư mục bằng Visual Studio Code.
3. Mở `index.html` bằng Live Server hoặc trình duyệt.
4. Tại màn hình đăng nhập, có thể dùng một trong 3 tài khoản demo bên dưới nút đăng nhập; nhấn “Dùng thử” để tự điền thông tin.

Dự án dùng HTML, CSS và JavaScript thuần, không cần cài thư viện hoặc chạy lệnh build.

## 4 vai trò và 16 màn hình theo đề tài

- **Khách – 3 màn hình:** Tổng quan khóa học (`visitorOverview`); Bài thực hành mẫu (`visitorPreview`); Góp ý chủ đề (`visitorFeedback`).
- **Sinh viên – 5 màn hình:** Bảng điều khiển (`dashboard`); Xem bài giảng (`lesson`); Thực hành phần mềm (`practice`); Trắc nghiệm (`quiz`); Kết quả nộp bài (`submissionResult`).
- **Giáo viên / Giảng viên – 5 màn hình chung:** Bảng điều khiển (`dashboard`); Quản lý thực hành (`practiceManage`); Soạn bài giảng (`lessonManage`); Chấm bài (`grading`); Phân tích năng lực (`analysis`).
- **Quản trị viên – 3 màn hình:** Bảng điều khiển (`dashboard`); Quản lý người dùng (`userManagement`); Cấu hình khóa học (`curriculumConfig`).

Giáo viên và giảng viên dùng chung một vai trò, không còn tách thành hai không gian làm việc. Khách là vai trò công khai, không cần tài khoản học tập.

## Nội dung học tập
Có 8 học phần, mỗi học phần gồm 3 chương và 9 bài học; tổng cộng 72 bài học. Ngân hàng trắc nghiệm có 15 câu cho mỗi học phần (120 câu), kèm đáp án và giải thích.

## Các cách truyền đạt kiến thức trực quan
- Mô phỏng thao tác phần mềm từng bước trong phòng thực hành.
- Hướng dẫn bài học có ví dụ và nội dung trực quan.
- Trắc nghiệm nhanh kèm giải thích đáp án.
- Bảng điều khiển thể hiện tiến độ học tập theo học phần.

## Dữ liệu và giới hạn demo
- Tiến độ, góp ý, bài thực hành tự tạo, bài nộp và nhật ký được lưu trong LocalStorage.
- Sinh viên có thể tự đăng ký tài khoản; biểu mẫu đăng ký chỉ tạo vai trò sinh viên.
- Giảng viên và quản trị viên không có chức năng tự đăng ký. Bản demo cung cấp sẵn tài khoản cho cả ba vai trò để người chấm có thể kiểm tra các không gian.
- Tài khoản demo: Sinh viên `student@tinhocportal.vn` / `Student@123`; Giảng viên `teacher@tinhocportal.vn` / `Teacher@123`; Quản trị viên `admin@tinhocportal.vn` / `Admin@123`.
- Đăng nhập kiểm tra email và mật khẩu trong LocalStorage, chỉ là xác thực mô phỏng phía trình duyệt; không dùng cho môi trường thực tế.
- Tệp nộp chỉ ghi nhận tên tệp; chưa tải nội dung tệp lên máy chủ.
- Dữ liệu lớp và số liệu minh họa không đại diện cho dữ liệu thật.
- Bản demo chưa có backend, cơ sở dữ liệu tập trung hoặc phân quyền an toàn phía máy chủ.

## Cấu trúc
- `index.html`: khung ứng dụng và đăng nhập demo.
- `css/style.css`: giao diện responsive.
- `js/data.js`: dữ liệu học phần, bài học, vai trò và câu hỏi.
- `js/app.js`: điều hướng, hiển thị màn hình, tương tác và lưu dữ liệu cục bộ.
- `db.json`: dữ liệu mẫu cho mock API/JSON Server, gồm các entity theo đề tài (mỗi entity có bản ghi mẫu).

## Các cập nhật giao diện và tương tác bổ sung
- Thẻ thao tác nhanh trên dashboard dùng biểu tượng mũi tên thay cho dòng chữ “Mở chức năng”.
- Lịch sử hoạt động hiển thị riêng người thực hiện, thời điểm và nhãn vai trò.
- Màn hình Soạn bài giảng có biểu mẫu soạn giáo án, chọn học phần/chương, mục tiêu, nội dung, trạng thái bản nháp/công bố và danh sách giáo án đã lưu.
- Dashboard quản lý có biểu đồ cột thống kê; màn hình Phân tích năng lực tổng hợp tiến độ bài học, kết quả trắc nghiệm, thực hành và bài tập đã chấm. Chỉ số chưa có dữ liệu được ghi rõ thay vì tự gán điểm.
- AI Chat có thể mở, đóng và trao đổi các câu hỏi hướng dẫn cơ bản theo chủ đề Tin học. Đây là chatbot mô phỏng theo kịch bản, chưa kết nối mô hình AI hoặc API bên ngoài.

## Cập nhật phiên bản 3.3
- Giáo viên có thể xem đánh giá năng lực theo tất cả lớp hoặc chọn từng lớp; bảng hiển thị nhiều sinh viên, tiến độ, điểm trung bình và trạng thái cần hỗ trợ.
- Có thao tác xem hồ sơ năng lực từng sinh viên (tiến độ, điểm trắc nghiệm, điểm thực hành, điểm trung bình và nội dung cần cải thiện).
- Quản trị viên khi tạo tài khoản nhập họ tên, lớp và vai trò; hệ thống tự sinh mã 5 chữ số từ tên + lớp, tự kiểm tra trùng mã và chọn mã kế tiếp nếu bị trùng.
- Các số liệu năng lực ban đầu là dữ liệu minh họa lưu trong mã nguồn demo; chưa phải dữ liệu từ máy chủ hay lớp học thật.


## Tính năng Flashcard ghi nhớ (bản 3.7)

- Sinh viên mở mục **Flashcard ghi nhớ** trên thanh điều hướng.
- Chọn một trong 8 học phần để ôn tập. Mỗi bài học có thẻ hỏi về kiến thức cốt lõi và ví dụ áp dụng, lấy từ nội dung bài giảng hiện có.
- Nhấn vào thẻ để lật xem đáp án; sau đó chọn **Đã nhớ** hoặc **Cần ôn lại** và chuyển qua thẻ tiếp theo.
- Trạng thái ghi nhớ được lưu trên trình duyệt bằng LocalStorage; thẻ đã nhớ lần đầu được cộng 2 XP.
- Đây là tính năng demo phía trình duyệt, tiến độ flashcard chưa đồng bộ giữa các thiết bị hoặc tài khoản.

### Tiến độ học tập theo từng tài khoản (bản 3.10)

Tiến độ bài học, XP, trạng thái mở khóa chương, flashcard, lịch sử trắc nghiệm và trạng thái hoàn thành phòng thực hành được lưu riêng theo email của từng tài khoản sinh viên trên cùng trình duyệt. Khi đăng xuất và đăng nhập bằng sinh viên khác, hệ thống sẽ hiển thị tiến độ riêng của tài khoản đó. Dữ liệu vẫn được lưu cục bộ bằng LocalStorage; xóa dữ liệu trình duyệt sẽ làm mất dữ liệu demo.
