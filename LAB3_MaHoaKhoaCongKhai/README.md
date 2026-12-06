# LAB 3 – MÃ HÓA KHÓA CÔNG KHAI (RSA, ECC, RSA + AES, ECDSA)

## 1. THÔNG TIN SINH VIÊN

- Họ và tên: Triệu Ngọc Hào
- MSSV: 1150080050
- Lớp: 11_ĐHCNPM1
- Tên bài thực hành: LAB 3 – Mã hóa khóa công khai

## 2. PHIÊN BẢN VÀ MÔI TRƯỜNG THỰC HIỆN

**Phần mềm phát triển:**
- Apache NetBeans IDE 32.
- JDK 17 trở lên.
- Apache Maven.
- Java Swing (NetBeans GUI Builder).

**Cơ sở dữ liệu:**
- Microsoft SQL Server Express.
- SQL Server Management Studio (SSMS).
- Microsoft JDBC Driver 12.8.1.
- TCP/IP Port: 14333.

**Công nghệ và thuật toán:**

| Thành phần | Công nghệ / Thuật toán |
|---|---|
| Ngôn ngữ lập trình | Java |
| Giao diện | Java Swing |
| Quản lý thư viện | Maven |
| Mã hóa khóa công khai | RSA |
| Trao đổi khóa | ECC / ECDH |
| Mã hóa dữ liệu | AES-256-GCM |
| Đóng gói khóa | RSA-OAEP-SHA256 |
| Chữ ký số | ECDSA-SHA256 |
| Cơ sở dữ liệu | Microsoft SQL Server |
| Kết nối CSDL | JDBC |

**Thông tin project:**

- Project Name: `LAB3_MaHoaKhoaCongKhai`
- Group Id: `vn.edu.lab`
- Version: `1.0-SNAPSHOT`
- Package: `week_03`
- Project Location: `C:\BaoMat`
- Database: `LAB3_MaHoaKhoaCongKhai`
- SQL Server: `127.0.0.1,14333`
- SQL Login: `lab3_user`

## 3. CÁCH DỰNG MÔI TRƯỜNG

- Cài đặt JDK và Apache NetBeans IDE.
- Tạo project Maven `LAB3_MaHoaKhoaCongKhai`.
- Cấu hình Java Compiler Release 17.
- Khai báo thư viện Microsoft JDBC Driver trong `pom.xml`.
- Sử dụng Java Security API và Java Cryptography Extension để triển khai các thuật toán.
- Tạo package `week_03` để chứa các lớp xử lý và giao diện.
- Sử dụng NetBeans GUI Builder để thiết kế các JFrame Form.
- Tạo các lớp dùng chung `CryptoSupport` và `FileTextIO`.
- Cài đặt và cấu hình SQL Server Express.
- Bật giao thức TCP/IP và cấu hình cổng 14333.
- Bật SQL Server Authentication (Mixed Mode).
- Tạo database `LAB3_MaHoaKhoaCongKhai`.
- Tạo tài khoản `lab3_user` và phân quyền truy cập database.
- Tạo lớp `DbConfig` và `HistoryDao` để kết nối, ghi và đọc lịch sử thao tác.

**Thông tin kết nối SQL Server:**

| Thuộc tính | Giá trị |
|---|---|
| Server | 127.0.0.1 |
| Port | 14333 |
| Database | LAB3_MaHoaKhoaCongKhai |
| Username | lab3_user |
| Authentication | SQL Server Authentication |

Lưu ý: Không lưu mật khẩu SQL Server trực tiếp trong mã nguồn hoặc tệp README. Mật khẩu chỉ được nhập khi chạy chương trình.

## 4. CÁC CHỨC NĂNG THỰC HÀNH

### 4.1. RSA – Mã hóa khóa công khai

- Tạo cặp khóa RSA.
- Hỗ trợ khóa 2048 bit và 3072 bit.
- Sử dụng RSA-OAEP với SHA-256.
- Mã hóa dữ liệu bằng khóa công khai.
- Giải mã bằng khóa riêng.
- Kiểm tra giới hạn độ dài dữ liệu.
- Lưu và nạp cặp khóa thông qua tệp.

### 4.2. ECC – Trao đổi khóa và mã hóa

- Tạo cặp khóa ECC.
- Thực hiện trao đổi khóa bằng ECDH.
- Sử dụng HKDF-SHA256 để dẫn xuất khóa AES.
- Mã hóa dữ liệu bằng AES-256-GCM.
- Giải mã bằng khóa tương ứng.
- Kiểm tra trường hợp sử dụng sai khóa.
- Lưu và nạp khóa thông qua tệp.

### 4.3. RSA + AES – Hệ mã lai

- Tạo cặp khóa RSA.
- Sinh khóa AES-256 ngẫu nhiên.
- Sinh nonce 12 byte.
- Sử dụng AES-256-GCM để mã hóa văn bản dài.
- Sử dụng RSA-OAEP để mã hóa khóa AES.
- Kết hợp khóa AES đã mã hóa, nonce và dữ liệu mã hóa thành bản mã.
- Kiểm tra khả năng giải mã văn bản dài trên 1.000 ký tự.
- Thử sửa bản mã để kiểm tra tính toàn vẹn dữ liệu.

### 4.4. Chữ ký số ECDSA

- Tạo cặp khóa ECC.
- Ký thông điệp bằng khóa riêng.
- Sử dụng SHA256withECDSA.
- Xác minh chữ ký bằng khóa công khai.
- Kiểm tra chữ ký hợp lệ và không hợp lệ.
- Thử thay đổi thông điệp để kiểm tra khả năng phát hiện chỉnh sửa.
- Lưu và nạp khóa thông qua tệp.

### 4.5. Tích hợp SQL Server

- Tạo lớp `DbConfig` quản lý thông tin kết nối.
- Tạo lớp `HistoryDao` thực hiện các truy vấn SQL.
- Thiết kế form `frm_KetNoiSQL`.
- Thiết kế form `frm_LichSu`.
- Kiểm tra kết nối SQL Server.
- Ghi lại lịch sử Encrypt, Decrypt, Sign và Verify.
- Hiển thị lịch sử thao tác trên JTable.
- Truy vấn thống kê lịch sử trong SSMS.

**Thông tin bảng lịch sử:**

Database: `LAB3_MaHoaKhoaCongKhai`

Table: `dbo.History`

Các trường dữ liệu:
- Id
- CreatedAt
- Algorithm
- Operation
- InputLength
- Success

## 5. KẾT QUẢ PASS/FAIL

| STT | Nội dung kiểm thử | Kết quả |
|---|---|---|
| 1 | Tạo project Maven và cấu hình JDK | Chưa xác nhận |
| 2 | Tạo lớp CryptoSupport | Chưa xác nhận |
| 3 | Tạo lớp FileTextIO | Chưa xác nhận |
| 4 | RSA 2048 bit – Encrypt/Decrypt | Chưa kiểm thử |
| 5 | RSA 3072 bit – Encrypt/Decrypt | Chưa kiểm thử |
| 6 | ECC – Encrypt/Decrypt HELLO ECC | Chưa kiểm thử |
| 7 | ECC – Thử giải mã bằng khóa sai | Chưa kiểm thử |
| 8 | RSA + AES – Mã hóa văn bản trên 1.000 ký tự | Chưa kiểm thử |
| 9 | RSA + AES – Phát hiện bản mã bị sửa | Chưa kiểm thử |
| 10 | ECDSA – Ký và xác minh thông điệp | Chưa kiểm thử |
| 11 | ECDSA – Thay đổi thông điệp và xác minh lại | Chưa kiểm thử |
| 12 | Kết nối SQL Server | Chưa xác nhận |
| 13 | Ghi lịch sử vào dbo.History | Chưa kiểm thử |
| 14 | Hiển thị lịch sử trên JTable | Chưa kiểm thử |
| 15 | Chạy toàn bộ chương trình bằng frm_Menu | Chưa kiểm thử |

**Các kết quả mong đợi theo tài liệu:**

- RSA: Giải mã chính xác thông điệp `HELLO RSA` với cả hai kích thước khóa.
- ECC: Giải mã chính xác `HELLO ECC`; sử dụng khóa sai phải thất bại.
- RSA + AES: Giải mã chính xác văn bản dài trên 1.000 ký tự; bản mã bị sửa phải bị từ chối.
- ECDSA: Thông điệp `THONG DIEP A` cho kết quả VALID; khi thay đổi thông điệp thành `THONG DIEP B`, kết quả phải là INVALID.
- SQL Server: Sau một lần Encrypt thành công phải có bản ghi tương ứng trong `dbo.History`.

## 6. LỖI GẶP PHẢI VÀ CÁCH KHẮC PHỤC

### Lỗi 1: Maven không tải được thư viện

Nguyên nhân:
- Máy tính không có kết nối Internet.
- Maven không thể tải dependency từ repository.

Cách khắc phục:
- Kiểm tra kết nối Internet.
- Kiểm tra dependency trong `pom.xml`.
- Chọn Clean and Build để Maven tải lại thư viện.

### Lỗi 2: Không tìm thấy lớp hoặc biến

Nguyên nhân:
- Đặt sai tên lớp.
- Sai package.
- Tên biến điều khiển trên giao diện không trùng với tên trong code.

Cách khắc phục:
- Kiểm tra package `week_03`.
- Kiểm tra tên Java Class.
- Sử dụng Change Variable Name trong NetBeans để sửa tên biến.

### Lỗi 3: Thiếu JOptionPane

Nguyên nhân:
- Chưa khai báo thư viện import.

Cách khắc phục:

Thêm dòng:

`import javax.swing.JOptionPane;`

Ngay bên dưới khai báo package.

### Lỗi 4: RSA không mã hóa được văn bản dài

Nguyên nhân:
- RSA chỉ hỗ trợ mã hóa dữ liệu có kích thước giới hạn.
- RSA 2048 bit với OAEP-SHA256 chỉ mã hóa tối đa 190 byte dữ liệu.

Cách khắc phục:
- Sử dụng RSA + AES (hệ mã lai) để mã hóa dữ liệu dài.

### Lỗi 5: Giải mã ECC thất bại

Nguyên nhân:
- Sử dụng sai cặp khóa.
- Khóa AES dẫn xuất không giống khóa đã sử dụng khi mã hóa.
- Bản mã bị thay đổi.

Cách khắc phục:
- Nạp đúng cặp khóa đã sử dụng.
- Kiểm tra lại tệp khóa.
- Không chỉnh sửa nội dung bản mã.

### Lỗi 6: AEADBadTagException – Tag mismatch

Nguyên nhân:
- Khóa giải mã không đúng.
- Nonce không đúng.
- Dữ liệu mã hóa đã bị chỉnh sửa.

Cách khắc phục:
- Sử dụng đúng khóa và bản mã ban đầu.
- Kiểm tra dữ liệu khi lưu và nạp tệp.

### Lỗi 7: SQL Server Login failed (Error 18456)

Nguyên nhân:
- Sai thông tin đăng nhập.
- Chưa bật Mixed Mode.
- Tài khoản SQL chưa được tạo hoặc chưa được cấp quyền.

Cách khắc phục:
- Kiểm tra tài khoản SQL.
- Bật SQL Server Authentication.
- Kiểm tra quyền truy cập database.
- Khởi động lại dịch vụ SQL Server nếu vừa thay đổi cấu hình.

### Lỗi 8: Không kết nối được SQL Server qua cổng 14333

Nguyên nhân:
- TCP/IP chưa được bật.
- Chưa cấu hình TCP Port trong IPAll.
- Dịch vụ SQL Server chưa được khởi động lại.

Cách khắc phục:
- Mở SQL Server Configuration Manager.
- Vào SQL Server Network Configuration.
- Chọn Protocols for SQLEXPRESS01.
- Enable TCP/IP.
- Trong IPAll, đặt TCP Port là 14333.
- Khởi động lại SQL Server Service.

### Lỗi 9: SQL Server từ chối INSERT hoặc SELECT

Nguyên nhân:
- Tài khoản `lab3_user` chưa được cấp quyền truy cập bảng.

Cách khắc phục:
- Kiểm tra quyền của tài khoản.
- Chạy lại script phân quyền SQL.
- Đảm bảo tài khoản có quyền SELECT và INSERT trên bảng `dbo.History`.



## 7. KẾT LUẬN

LAB 3 tập trung nghiên cứu và triển khai các thuật toán mật mã khóa công khai, bao gồm RSA, ECC, hệ mã lai RSA + AES và chữ ký số ECDSA.

Thông qua bài thực hành, sinh viên tìm hiểu cách tạo và quản lý cặp khóa công khai – khóa riêng, thực hiện mã hóa, giải mã, trao đổi khóa và xác minh chữ ký số.

Bên cạnh đó, bài thực hành tích hợp Microsoft SQL Server để quản lý lịch sử thao tác, giúp theo dõi các hoạt động mã hóa, giải mã, ký và xác minh trong chương trình.

Việc kết hợp Java Swing, Maven và SQL Server giúp củng cố kiến thức lập trình hướng đối tượng, xử lý dữ liệu, quản lý khóa mật mã và xây dựng ứng dụng bảo mật có giao diện.

