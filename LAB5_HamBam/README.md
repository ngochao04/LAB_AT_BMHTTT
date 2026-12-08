# LAB 5 – HÀM BĂM, CHỨNG CHỈ SỐ VÀ BCRYPT

## 1. THÔNG TIN SINH VIÊN

- Họ và tên: Triệu Ngọc Hào
- MSSV: 1150080050
- Lớp: 11DHCNPM1
- Tên bài thực hành: LAB 5 – Hàm băm, chứng chỉ số và BCrypt.

## 2. PHIÊN BẢN VÀ MÔI TRƯỜNG THỰC HIỆN

**Phần mềm và công cụ:**
- Java JDK 17 trở lên, Apache NetBeans, Apache Maven và Java Swing GUI Builder.
- Microsoft SQL Server Express và SQL Server Management Studio (SSMS).
- Microsoft JDBC Driver `12.8.1.jre11`, Bouncy Castle `1.78.1` và jBCrypt `0.4`.

**Thông tin project:**
- Project Name: `LAB5_HamBam`; Project Location: `C:\BaoMat`.
- Group Id: `vn.edu.lab`; package: `week_05`; version: `1.0-SNAPSHOT`.
- Java Compiler Release: `17`; Main Class: `week_05.frm_Menu`.

**Công nghệ sử dụng:** MD5, SHA-1, SHA-256, SHA-512, X.509, `SHA256withRSA`, BCrypt, Java Swing, JDBC và SQL Server.

**Thông tin SQL Server:**
- Server: `127.0.0.1`; port: `14333`; database: `LAB5_HamBam`.
- Các bảng: `dbo.HashHistory`, `dbo.PasswordUsers`, `dbo.CertificateHistory`.

## 3. CÁCH DỰNG MÔI TRƯỜNG

1. Cài JDK, NetBeans, Maven, SQL Server Express và SSMS. Kiểm tra `java -version` và `mvn -version`.
2. Trong NetBeans, tạo Java Application dùng Maven với thông tin project ở mục 2.
3. Cấu hình `pom.xml` theo tài liệu Lab 5: UTF-8, Java release 17, main class và dependency `mssql-jdbc`, `bcprov-jdk18on`, `bcpkix-jdk18on`, `jbcrypt`. Chạy Clean and Build.
4. Bật SQL Server Authentication và TCP/IP, cấu hình cổng `14333`, sau đó khởi động lại dịch vụ SQL Server.
5. Dùng SSMS chạy script tạo database, bảng và tài khoản theo phần 1.4 của tài liệu. Cấu hình `DbConfig` và kiểm tra bằng `frm_KetNoiSQL`.
6. Tạo các lớp tiện ích, lớp truy cập dữ liệu và JFrame Form trong package `week_05`. Chạy từng form bằng Run File trước khi hoàn thiện `frm_Menu`.

## 4. CÁC TÌNH HUỐNG THỰC HÀNH

### Tình huống 1: Chuẩn bị project và kết nối SQL Server

- Tạo project Maven, cài dependency và xây dựng `HashUtil`, `FileTextIO`, `DbConfig`, `HistoryDao`.
- Tạo các bảng lưu lịch sử băm, tài khoản và chứng chỉ. Kiểm tra kết nối qua `frm_KetNoiSQL` và lịch sử qua `frm_LichSu`.

### Tình huống 2: Băm MD5 – Bài 5.1

- Tạo `MD5Util` và form `frm_MD5`; nhập văn bản, tính hash và kiểm tra kết quả HEX.
- Với đầu vào chính xác `abc`, đối chiếu kết quả `900150983cd24fb0d6963f7d28e17f72`.
- Thay đổi đầu vào để quan sát giá trị băm thay đổi; kiểm tra lịch sử theo chức năng của chương trình.

### Tình huống 3: Băm SHA – Bài 5.2

- Tạo `SHAUtil` và form `frm_SHA`, thực hiện băm với SHA-1, SHA-256 và SHA-512.
- Kiểm tra đầu vào `abc`: SHA-1 là `a9993e364706816aba3e25717850c26c9cd0d89d`; SHA-256 là `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`.
- Đối chiếu độ dài HEX: SHA-1 là 40, SHA-256 là 64 và SHA-512 là 128 ký tự.

### Tình huống 4: Kiểm tra tính toàn vẹn tệp – Bài 5.3

- Tạo `FileHashUtil` và form `frm_FileHash`; chọn tệp, tính SHA-256 và dùng Save Hash tạo tệp `.sha256` bên cạnh tệp gốc.
- Verify khi tệp chưa thay đổi: `MATCH`. Sửa và lưu tệp, sau đó Verify: `MISMATCH`.
- Khôi phục chính xác nội dung ban đầu và Verify lại; thử Verify khi chưa có tệp `.sha256`.

### Tình huống 5: Tạo chứng chỉ số X.509 – Bài 5.4

- Tạo `SSLUtil` và form `frm_SSL`; nhập thông tin, tạo chứng chỉ tự ký với chữ ký `SHA256withRSA`.
- Lưu chứng chỉ, kiểm tra Subject, serial, fingerprint SHA-256 và thuật toán chữ ký; có thể dùng `certutil -dump lab5_certificate.crt`.
- Để trống Common Name (CN) và kiểm tra thông báo lỗi; kiểm tra lịch sử chứng chỉ trong SQL Server.

### Tình huống 6: Băm và xác thực mật khẩu BCrypt – Bài 5.5

- Tạo `BCryptUtil`, `UserDao` và form `frm_BCrypt`; băm mật khẩu với cost 12.
- Băm cùng mật khẩu hai lần: hai chuỗi khác nhau do salt ngẫu nhiên; xác thực đúng mật khẩu và thử lại với mật khẩu sai.
- Kiểm tra mật khẩu dưới 8 ký tự, đăng ký và đăng nhập SQL; xác nhận database chỉ lưu chuỗi hash, không lưu mật khẩu gốc.

### Tình huống 7: Hoàn thiện menu và kiểm tra tổng thể

- Tạo `frm_Menu` mở các form MD5, SHA, File Hash, X.509, BCrypt, kết nối SQL và lịch sử.
- Chạy project, thực hiện lại các bài 5.1–5.5 và đối chiếu dữ liệu trong SSMS.

## 5. KẾT QUẢ PASS/FAIL

Đánh dấu sau khi thực hành; đây là kết quả mong đợi, chưa phải kết quả đã kiểm chứng.

| Nội dung kiểm tra | Kết quả mong đợi |
|---|---|
| Clean and Build, chạy menu | Không lỗi, mở được các form |
| Kết nối SQL Server | Kết nối thành công |
| MD5 và SHA với `abc` | Khớp giá trị chuẩn và độ dài |
| File Hash | Tệp nguyên vẹn `MATCH`, tệp thay đổi `MISMATCH` |
| Chứng chỉ X.509 | Tạo, lưu và đọc được chứng chỉ; CN trống báo lỗi |
| BCrypt | Salt khác nhau; xác thực đúng/sai chính xác |
| Đăng ký, đăng nhập và lịch sử SQL | Hoạt động đúng; dữ liệu xuất hiện trong các bảng tương ứng |

## 6. LỖI GẶP PHẢI VÀ CÁCH KHẮC PHỤC

### Lỗi 1: Không tìm thấy thư viện hoặc JDBC driver

- Kiểm tra dependency trong `pom.xml`, kết nối Internet và chạy lại Clean and Build.

### Lỗi 2: Login failed hoặc không kết nối được cổng 14333

- Kiểm tra tài khoản, mật khẩu, SQL Server Authentication, TCP/IP, cổng và trạng thái dịch vụ.

### Lỗi 3: Không có quyền INSERT hoặc SELECT

- Kiểm tra database đang sử dụng và chạy lại phần cấp quyền cho tài khoản theo script của tài liệu.

### Lỗi 4: Không tìm thấy biến, lớp hoặc sự kiện trên form

- Kiểm tra tên điều khiển trong GUI Builder, tên lớp, package, import và sự kiện của đúng nút bấm.

### Lỗi 5: Giá trị MD5 hoặc SHA không khớp

- Nhập chính xác `abc`, không thêm dấu cách hoặc xuống dòng; kiểm tra UTF-8 và thuật toán đã chọn.

### Lỗi 6: Chưa có tệp `.sha256`

- Chọn đúng tệp và bấm Save Hash trước khi Verify Hash.

### Lỗi 7: Không tạo được chứng chỉ hoặc BCrypt

- Kiểm tra thư viện Bouncy Castle và jBCrypt; nhập CN và mật khẩu hợp lệ theo yêu cầu của form.

### Lỗi 8: Không chạy được `frm_Menu` hoặc dữ liệu SQL bị cắt

- Tạo đúng `week_05.frm_Menu`, kiểm tra main class; đối chiếu cấu trúc bảng với script, đặc biệt `HashValue CHAR(128)`.

## 7. LOG KIỂM TRA

**Công cụ và vị trí kiểm tra:**
- NetBeans: Clean and Build, Run File và Run Project.
- SSMS: kết nối database, kiểm tra dữ liệu và quyền truy cập.
- `certutil -dump`: kiểm tra thông tin chứng chỉ đã xuất.

**Các tệp và dữ liệu cần đối chiếu:**
- Tệp gốc và tệp `.sha256` được tạo khi lưu hash.
- Tệp chứng chỉ đã xuất, ví dụ `lab5_certificate.crt`.
- Các bảng `dbo.HashHistory`, `dbo.PasswordUsers`, `dbo.CertificateHistory`.

```sql
USE LAB5_HamBam;
GO
SELECT TOP (20) Id, Algorithm, InputType, FileName, HashValue, CreatedAt
FROM dbo.HashHistory ORDER BY Id DESC;
SELECT TOP (20) Username, PasswordHash, CreatedAt
FROM dbo.PasswordUsers ORDER BY Id DESC;
SELECT TOP (20) SubjectDN, SerialHex, Sha256Fingerprint, CreatedAt
FROM dbo.CertificateHistory ORDER BY Id DESC;
GO
```

## 8. KẾT LUẬN

Lab 5 thực hành MD5, SHA và ứng dụng SHA-256 để kiểm tra tính toàn vẹn tệp; tạo và kiểm tra chứng chỉ X.509; sử dụng BCrypt để băm và xác thực mật khẩu. Chương trình được tổ chức bằng Java Swing và kết nối SQL Server để lưu dữ liệu, lịch sử thực hành.

Hàm băm không phải mã hóa. MD5 và SHA-1 đã lỗi thời, chỉ dùng trong bài học; không dùng để bảo vệ mật khẩu hay đảm bảo an toàn trước đối tượng tấn công. Tệp `.sha256` chỉ đáng tin khi giá trị hash được bảo vệ hoặc nhận từ nguồn đáng tin cậy. Chứng chỉ tự ký trong bài không tự động được hệ thống tin cậy.
