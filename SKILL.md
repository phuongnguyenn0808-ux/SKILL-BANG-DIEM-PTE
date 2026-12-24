---
name: che-thong-tin-bang-diem-pte
description: Che thông tin cá nhân trên ảnh bảng điểm PTE (bảng điểm, trang myPTE, ảnh chụp tin nhắn) bằng layer trùng màu nền, rồi lưu ảnh PNG lên Google Drive.
---

# Che thông tin bảng điểm PTE

Dùng khi người dùng gửi ảnh bảng điểm PTE Academic (bản PDF Score Report, trang Scores Overview trên mypte.pearsonpte.com, hoặc ảnh chụp tin nhắn có kèm bảng điểm) và muốn che thông tin cá nhân trước khi đăng hoặc lưu.

## 1. Nguyên tắc che

- Chỉ phủ layer hình chữ nhật lên ảnh gốc. Không blur, không pixel hóa, không thay bằng dấu *. Không vẽ lại hay sửa bất kỳ ký tự, điểm số nào.
- Màu layer = màu nền đúng vị trí đó (nền trắng/xám nhạt → lấy màu nền trắng/xám; dải xanh ngọc phía trên → lấy màu xanh tương ứng). Lấy màu bằng giá trị pixel xuất hiện nhiều nhất trong vùng, không đoán.
- Layer không viền, không bóng, không bo góc. Vùng che phải trông như khoảng trống tự nhiên.
- Giữ nguyên kích thước, độ phân giải, ICC profile và DPI của ảnh gốc. Xuất PNG để không bị nén thêm.

## 2. Các vùng cần che (mặc định)

| Thông tin | Cách che |
|---|---|
| Ảnh chân dung | Layer trắng opacity 90% (pixel = 0.1·gốc + 0.9·255), vẫn thấy lờ mờ |
| Score Report Code | Che 1/2 số ký tự phía sau, opacity 100% |
| Test Taker ID | Che 1/2 số ký tự phía sau (PTE001234567 → PTE001) |
| Registration ID | Che 1/2 phía sau; 9 số lẻ → giữ 4 số đầu, che 5 số cuối, và nói rõ với người dùng |
| Date of Birth | Che ngày và tháng, giữ năm |
| Test Date | Che ngày và tháng, giữ năm |
| Valid Until | Che ngày và tháng, giữ năm |
| Dòng chữ dọc bên phải | Chỉ che 4 số cuối của Registration ID; giữ tên, dấu "-" và các số đầu (vd. NGUYEN VAN A - 512345678 → NGUYEN VAN A - 51234) |

Giữ nguyên: họ tên, Overall Score, điểm 4 kỹ năng, biểu đồ Skills Breakdown, logo, Test Centre, Gender, quốc tịch và mọi thứ khác.

### Trường hợp đặc biệt

- **Ảnh chụp tin nhắn có bảng điểm thu nhỏ**: che bảng điểm nhỏ đó theo đúng quy tắc trên.
- **Tên file chứa Registration ID** (vd. thanh tiêu đề `NGUYEN_VAN_A_512345678.pdf`): che luôn dãy số và báo người dùng.
- **Sticker/hình đã che sẵn** ảnh chân dung hoặc ngày sinh: giữ nguyên, không phủ thêm, và báo người dùng.
- **Trang myPTE** không có Score Report Code, ngày sinh hay dòng chữ dọc: chỉ che những trường có.
- Tên nhóm chat, tên người gửi, avatar, dòng ghim có ngày thi: giữ nguyên nhưng **nhắc người dùng** và hỏi có muốn che thêm không.

## 3. Cách làm (Python + Pillow + NumPy)

1. Mở ảnh, ghi nhận size, `icc_profile`, `dpi`.
2. Ước lượng khung chữ nhật quanh từng giá trị. Với mỗi khung, tìm các cột có pixel khác màu nền > ~40 để tách từng ký tự (với dòng chữ dọc thì tách theo hàng). In ra vị trí từng ký tự.
3. Phóng to các vùng cắt (crop + resize) ghép thành ảnh kiểm tra và xem lại để đọc ký tự, đếm số ký tự và chọn điểm cắt.
4. Điểm cắt đặt vào khe giữa hai ký tự (cột có tổng chênh lệch nhỏ nhất quanh vị trí dự kiến). Với ngày tháng: che từ đầu giá trị tới khe trước năm. Với dòng chữ dọc: đếm từ cuối lên đúng 4 chữ số và che từ khe trước chữ số thứ 4 từ cuối.
5. Chiều cao layer: bao trọn chữ + 2–3 px. Với ảnh JPEG nén mạnh, nới layer thêm 2–3 px mỗi phía để không sót vệt nén mờ quanh chữ.
6. Tô layer, rồi **kiểm tra**: số pixel thay đổi ngoài các vùng che phải bằng 0 (`assert`), và kích thước ảnh không đổi.
7. Xem lại ảnh kết quả phóng to từng vùng: không còn sót nửa ký tự, không che nhầm nhãn hay chữ số cần giữ. Sửa và chạy lại nếu lệch.
8. Đặt tên file chỉ dùng chữ, số, `_`, `-`, `.` (vd. `02_Nguyen_Van_A_-_bang_diem.png`), đánh số theo thứ tự ảnh người dùng gửi. Khi nhiều ảnh, gửi từng ảnh kèm một file zip.

## 4. Báo kết quả

Trả lời ngắn bằng tiếng Việt: một bảng liệt kê phần còn hiển thị của từng trường cho mỗi học viên, rồi các điểm cần lưu ý (Registration ID lẻ, tên file chứa ID, sticker, tên/avatar/ghim còn lộ). Kết thúc bằng một câu hỏi nếu có thứ nên che thêm.

## 5. Lưu lên Google Drive (khi người dùng yêu cầu)

- Tạo một thư mục mới, vd. `PTE - Bang diem da che - YYYY-MM-DD` (`mimeType` `application/vnd.google-apps.folder`).
- Tải từng ảnh bằng `create_file` với `contentMimeType: image/png`, `parentId` là thư mục mới, nội dung dạng tham chiếu file `sha256:<hash>:<đường dẫn tuyệt đối>` (lấy hash bằng `sha256sum`).
- **Bắt buộc đặt `disableConversionToGoogleType: true`**. Nếu thiếu, Drive biến ảnh thành Google Docs trống. Người dùng muốn file ở dạng ảnh.
- Kiểm tra kết quả trả về có `mimeType: image/png` và `fileSize` đúng.
- Không tự xóa hay chuyển vào thùng rác file nào trên Drive. Nếu lỡ tạo file sai, báo người dùng và hỏi trước khi dọn.
- Gửi link thư mục cho người dùng.
