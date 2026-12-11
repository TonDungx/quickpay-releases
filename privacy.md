# Chính sách quyền riêng tư của Kipi

Có hiệu lực từ: 07/12/2026

Kipi là app Android giúp bạn quét mã VietQR, mở app ngân hàng đã điền sẵn thông tin chuyển khoản và tự ghi lại các khoản thu chi. Kipi do một cá nhân phát triển: Dương Tôn Dũng ("chúng tôi").

Tóm tắt: Kipi không có tài khoản người dùng, không có máy chủ lưu dữ liệu của bạn, không có quảng cáo và không bán dữ liệu cho ai. Dữ liệu của bạn nằm trên điện thoại. Dữ liệu chỉ rời máy trong các trường hợp ghi ở mục 3, và hầu hết các trường hợp đó do bạn tự bật hoặc tự bấm.

## 1. Kipi lưu gì trên điện thoại của bạn

- Giao dịch: số tiền, thời gian, nội dung, phân loại, ngân hàng.
- Số dư và tên các tài khoản bạn theo dõi.
- Người nhận gần đây: tên, số tài khoản, ngân hàng.
- Mã QR nhận tiền bạn lưu ("QR của tôi"), trong đó có số tài khoản của bạn.
- Danh sách ngân hàng bạn chọn, phân loại, ngân sách tháng và các cài đặt giao diện.

Các dữ liệu này nằm trong bộ nhớ riêng của Kipi trên máy. App khác không đọc được.

## 2. Quyền Kipi xin và lý do

| Quyền | Dùng để | Dữ liệu có rời máy không |
|---|---|---|
| Truy cập thông báo | Đọc thông báo biến động số dư của **những ngân hàng bạn đã chọn** để tự ghi giao dịch. Thông báo của mọi app khác bị bỏ qua ngay, không lưu lại. | Không |
| Camera | Quét mã QR. Ảnh được xử lý ngay trên máy bằng ML Kit của Google, không lưu và không gửi đi. | Không |
| Sinh trắc học (vân tay, khuôn mặt, mã PIN) | Khoá app khi bạn bật "Khoá Kipi". Việc nhận diện do hệ thống Android làm, Kipi chỉ nhận kết quả đúng hoặc sai. | Không |
| Internet | Tải danh sách ngân hàng, đồng bộ Google Drive (nếu bạn bật), gửi góp ý. | Xem mục 3 |
| Danh sách app đã cài | Biết máy có app ngân hàng nào để mở đúng app khi bạn trả tiền, và để bạn chọn app ngân hàng trong danh sách. | Không |

Bạn có thể tắt quyền truy cập thông báo bất cứ lúc nào trong Cài đặt của Android. Kipi vẫn dùng được, chỉ là bạn phải ghi giao dịch bằng tay.

## 3. Khi nào dữ liệu rời khỏi điện thoại

**a. Khi bạn bấm trả tiền.** Với một số ngân hàng, Kipi mở đường dẫn `dl.vietqr.io/pay` của dịch vụ VietQR.io để chuyển bạn sang app ngân hàng đã điền sẵn thông tin. Đường dẫn này chứa số tài khoản, tên người nhận, ngân hàng nhận, số tiền và nội dung chuyển khoản. Với các ngân hàng khác, Kipi chỉ mở app ngân hàng hoặc lưu ảnh QR vào album trên máy. Kipi không nhận và không biết kết quả giao dịch của bạn.

**b. Danh sách ngân hàng.** Kipi tải danh sách ngân hàng và app ngân hàng công khai từ `api.vietqr.io`. Yêu cầu này không chứa dữ liệu nào của bạn.

**c. Đồng bộ Google Drive (chỉ khi bạn bật).** Khi bạn bật "Đồng bộ Google Drive", Kipi xin quyền ghi vào thư mục ẩn dành riêng cho app trong Google Drive **của bạn** (quyền `drive.appdata`). Kipi không xem được các file khác trong Drive của bạn. Toàn bộ dữ liệu ở mục 1 được lưu ở đó để các điện thoại của bạn dùng chung một sổ. Kipi cũng đọc địa chỉ email của tài khoản Google để hiện cho bạn biết đang đồng bộ với tài khoản nào. Dữ liệu đi thẳng từ điện thoại tới Google qua kết nối mã hoá (HTTPS). Chúng tôi không có bản sao nào. File trên Drive không được Kipi mã hoá thêm. Google lưu file theo [Chính sách quyền riêng tư của Google](https://policies.google.com/privacy).

**d. Sao lưu của Android.** Nếu bạn bật sao lưu Google trên điện thoại, Android có thể sao lưu dữ liệu của Kipi. Kipi chỉ cho phép việc này khi bản sao lưu được mã hoá đầu cuối bằng khoá màn hình của bạn. Khi chuyển dữ liệu từ máy cũ sang máy mới bằng cáp hoặc Wi-Fi, dữ liệu của Kipi được chuyển theo.

**e. Khi bạn gửi góp ý.** Nội dung bạn tự viết, loại góp ý, phiên bản Kipi, phiên bản Android và tên dòng máy được gửi tới hộp thư của chúng tôi qua Google Apps Script. Nếu bạn gửi bằng app email, nội dung đó đi qua nhà cung cấp email của bạn. Kipi không tự đính kèm số dư, giao dịch hay số tài khoản. Bạn đừng viết những thông tin này vào góp ý. Chúng tôi chỉ dùng góp ý để sửa lỗi và cải thiện app, và xoá khi bạn yêu cầu.

Ngoài các trường hợp trên, Kipi không gửi dữ liệu của bạn đi đâu. Kipi không dùng SDK quảng cáo, không dùng công cụ phân tích hành vi và không gửi báo cáo lỗi tự động.

## 4. Chia sẻ với bên thứ ba

Chúng tôi không bán, không cho thuê và không chia sẻ dữ liệu của bạn để quảng cáo. Các bên thứ ba duy nhất có liên quan là những bên đã nêu ở mục 3: VietQR.io (khi bạn bấm trả tiền), Google (Drive, sao lưu Android, Apps Script, ML Kit chạy trên máy) và nhà cung cấp email của bạn.

## 5. Giữ và xoá dữ liệu

- Dữ liệu trên máy: xoá giao dịch ngay trong app, hoặc gỡ app hay xoá dữ liệu app trong Cài đặt Android để xoá hết.
- Dữ liệu trên Google Drive: tắt đồng bộ trong Kipi, rồi vào Google Drive trên web, chọn **Cài đặt › Quản lý ứng dụng › Kipi › Xoá dữ liệu ứng dụng ẩn**.
- Góp ý đã gửi: gửi email cho chúng tôi để xoá.

## 6. Trẻ em

Kipi không dành cho trẻ em dưới 13 tuổi và không cố ý thu thập dữ liệu của trẻ em.

## 7. Bảo mật

Dữ liệu nằm trong bộ nhớ riêng của app. Mọi kết nối mạng dùng HTTPS. Bạn có thể bật "Khoá Kipi" để app đòi vân tay, khuôn mặt hoặc mã PIN mỗi lần mở. Khi bật Khoá Kipi, widget ngoài màn hình chính cũng ẩn số tiền và người nhận. Không có cách bảo mật nào chắc chắn tuyệt đối, nên bạn hãy giữ khoá màn hình cho điện thoại.

## 8. Thay đổi chính sách

Khi chính sách thay đổi, chúng tôi cập nhật trang này và ngày hiệu lực ở đầu trang. Nếu thay đổi đó cho phép dữ liệu rời máy theo cách mới, app sẽ báo cho bạn trước.

## 9. Liên hệ

Dương Tôn Dũng. Email: dungduongton@gmail.com
