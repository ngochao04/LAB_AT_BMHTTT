# LAB 4 – TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

## 1. THÔNG TIN SINH VIÊN

- Họ và tên: Triệu Ngọc Hào
- MSSV: 1150080050
- Lớp: 11DHCNPM1
- Tên bài thực hành: LAB 4 – Trao đổi khóa Diffie–Hellman và TCP Socket

## 2. PHIÊN BẢN VÀ MÔI TRƯỜNG THỰC HIỆN

**Phần mềm và công cụ:**
- Apache NetBeans 32.
- Java JDK 23.
- Apache Maven.
- Microsoft SQL Server Express.
- SQL Server Management Studio (SSMS).
- Microsoft JDBC Driver 12.8.1.
- Java Swing GUI Builder.

**Thông tin project:**
- Project Name: LAB4_DHSocket.
- Project Location: C:\BaoMat.
- Group Id: vn.edu.lab.
- Package: week_04.
- Version: 1.0-SNAPSHOT.
- Java Compiler Release: 17.
- Main Class: week_04.frm_Menu.

**Các công nghệ sử dụng:**
- Diffie–Hellman Key Exchange.
- SHA-256.
- DES-CBC.
- AES-GCM.
- TCP Socket.
- Java Swing.
- JDBC.
- SQL Server.

**Thông tin SQL Server:**
- Server: 127.0.0.1.
- Port: 14333.
- Database: LAB4_DHSocket.
- Login: lab4_user.
- Bảng lưu lịch sử: dbo.EventHistory.

**Thông tin TCP Socket:**
- Server IP: 127.0.0.1.
- TCP Port: 12345.
- Protocol: TCP.
- Key Exchange: Diffie–Hellman.
- Encryption: AES-GCM.

## 3. CÁCH DỰNG MÔI TRƯỜNG

- Cài đặt Java JDK và Apache NetBeans.
- Tạo project Maven LAB4_DHSocket.
- Thiết lập package week_04.
- Cấu hình pom.xml với Maven Compiler Release 17 và thư viện Microsoft JDBC Driver.
- Thực hiện Clean and Build để tải thư viện và kiểm tra project.
- Tạo các lớp xử lý mã hóa, trao đổi khóa và đọc ghi dữ liệu.
- Thiết kế giao diện bằng Java Swing GUI Builder.
- Cài đặt và cấu hình SQL Server Express.
- Bật Mixed Mode Authentication và cấu hình TCP/IP sử dụng cổng 14333.
- Tạo database LAB4_DHSocket.
- Tạo bảng dbo.EventHistory để lưu lịch sử thao tác.
- Tạo tài khoản lab4_user và cấp quyền SELECT, INSERT trên bảng lịch sử.
- Cấu hình JDBC để kết nối Java với SQL Server.
- Thiết lập TCP Socket sử dụng cổng 12345 để trao đổi thông điệp giữa Server và Client.

**Các lớp xử lý chính:**

| Tên lớp | Chức năng |
|---|---|
| CryptoUtil | Diffie–Hellman, SHA-256, DES-CBC, AES-GCM |
| LocalExchange | Trao đổi khóa công khai thông qua tệp |
| FileTextIO | Đọc và ghi tệp văn bản |
| DbConfig | Quản lý kết nối SQL Server |
| HistoryDao | Ghi và đọc lịch sử thao tác |
| SocketProtocol | Giao thức trao đổi khóa và truyền dữ liệu TCP |
| ServerWorker | Chạy Socket Server trên luồng nền |

## 4. CÁC TÌNH HUỐNG THỰC HÀNH

### Tình huống 1: Chuẩn bị project và môi trường

- Tạo project Maven LAB4_DHSocket.
- Thiết lập package week_04.
- Cấu hình pom.xml.
- Thêm thư viện Microsoft JDBC Driver.
- Tạo các lớp xử lý CryptoUtil, LocalExchange và FileTextIO.
- Kiểm tra project bằng Clean and Build.

### Tình huống 2: Cấu hình SQL Server

- Tạo database LAB4_DHSocket.
- Tạo bảng dbo.EventHistory.
- Tạo tài khoản lab4_user.
- Cấp quyền SELECT và INSERT.
- Cấu hình SQL Server TCP/IP sử dụng port 14333.
- Tạo DbConfig để quản lý kết nối JDBC.
- Tạo HistoryDao để ghi và đọc lịch sử sự kiện.
- Thiết kế frm_KetNoiSQL và frm_LichSu.
- Kiểm tra kết nối SQL Server từ chương trình Java.

### Tình huống 3: Trao đổi khóa Diffie–Hellman giữa Alice và Bob

- Thiết kế form frm_Alice và frm_Bob.
- Alice tạo cặp khóa Diffie–Hellman 2048 bit.
- Lưu khóa công khai Alice vào A.pub.
- Bob đọc A.pub và tạo cặp khóa sử dụng cùng tham số p, g.
- Bob lưu khóa công khai vào B.pub.
- Alice và Bob đọc khóa công khai của nhau.
- Hai bên sử dụng khóa riêng của mình và khóa công khai của đối phương để tính bí mật chung.
- Sử dụng SHA-256 tạo dấu vân tay để so sánh kết quả.
- Tạo khóa DES từ bí mật chung và lưu vào A.txt, B.txt.

Kết quả: Bí mật chung và dấu vân tay SHA-256 của Alice và Bob giống nhau. Khóa DES được tạo ở hai phía cũng giống nhau.

### Tình huống 4: Mã hóa DES bằng khóa chung Diffie–Hellman

- Thiết kế form frm_DESCS.
- Nạp khóa DES của Alice từ A.txt.
- Nạp khóa DES của Bob từ B.txt.
- Nhập thông điệp Plaintext.
- Sử dụng thuật toán DES-CBC để mã hóa.
- Hiển thị Ciphertext dưới dạng Base64.
- Sử dụng khóa của Bob để giải mã bản mã đã tạo bằng khóa Alice.
- Kiểm tra kết quả giải mã.
- Thử thay đổi khóa để kiểm tra trường hợp giải mã thất bại.
- Sử dụng chức năng Save to File và Open File để lưu và mở bản mã.

### Tình huống 5: Xây dựng TCP Socket Server – Client

- Tạo lớp SocketProtocol để thiết lập giao thức trao đổi khóa.
- Tạo socket_Server và socket_Client chạy ở chế độ dòng lệnh.
- Server lắng nghe kết nối TCP tại cổng 12345.
- Client kết nối đến Server.
- Hai bên thực hiện trao đổi khóa Diffie–Hellman.
- Tạo khóa AES từ bí mật chung.
- Mã hóa thông điệp bằng AES-GCM trước khi gửi.
- Server nhận bản mã, giải mã và hiển thị thông điệp gốc.
- Kiểm tra dấu vân tay khóa AES giữa hai bên.
- Thử gửi nhiều thông điệp và ngắt kết nối.

### Tình huống 6: Xây dựng Socket Server bằng giao diện Swing

- Tạo lớp ServerWorker để chạy Socket Server trên luồng nền.
- Thiết kế giao diện frm_socket_Server.
- Cấu hình cổng TCP 12345.
- Xây dựng chức năng Start và Stop.
- Hiển thị nhật ký kết nối.
- Hiển thị Ciphertext nhận được và Plaintext sau giải mã.
- Ghi nhận các sự kiện Server vào SQL Server.
- Kiểm tra khả năng hoạt động của giao diện khi Server đang chờ kết nối.

### Tình huống 7: Xây dựng Socket Client bằng giao diện Swing

- Thiết kế giao diện frm_socket_Client.
- Nhập địa chỉ IP và cổng Server.
- Xây dựng chức năng Connect và Disconnect.
- Thiết lập bắt tay Diffie–Hellman khi kết nối.
- Nhập thông điệp tiếng Việt có dấu.
- Sử dụng AES-GCM để mã hóa thông điệp.
- Gửi Ciphertext đến Server.
- Hiển thị nhật ký phía Client.
- Kiểm tra khả năng kết nối lại sau khi ngắt kết nối.
- Ghi nhận sự kiện Client vào SQL Server.

### Tình huống 8: Hoàn thiện chương trình và kiểm tra tổng thể

- Thiết kế form frm_Menu làm giao diện chính.
- Tích hợp các chức năng Alice, Bob, DESCS, Socket Server, Socket Client.
- Tích hợp chức năng kết nối SQL Server và xem lịch sử.
- Thiết lập frm_Menu làm Main Class trong pom.xml.
- Chạy toàn bộ chương trình bằng Run Project.
- Thực hiện lại các tình huống trao đổi khóa và mã hóa.
- Kiểm tra lịch sử thao tác trong frm_LichSu.
- Chạy script 03_Kiem_Tra.sql để đối chiếu dữ liệu trong SQL Server.

## 5. KẾT QUẢ PASS/FAIL

**Kịch bản 1 – Chuẩn bị project:**

- Tạo project LAB4_DHSocket: PASS.
- Thiết lập package week_04: PASS.
- Cấu hình Maven và JDBC Driver: PASS.
- Tạo các lớp xử lý chính: PASS.
- Clean and Build project: PASS.

**Kịch bản 2 – SQL Server:**

- Tạo database LAB4_DHSocket: PASS.
- Tạo bảng dbo.EventHistory: PASS.
- Tạo tài khoản lab4_user: PASS.
- Cấp quyền SELECT và INSERT: PASS.
- Kết nối SQL Server bằng JDBC: PASS.
- Ghi và đọc lịch sử thao tác: PASS.

**Kịch bản 3 – Diffie–Hellman Alice – Bob:**

- Alice tạo cặp khóa: PASS.
- Lưu khóa công khai A.pub: PASS.
- Bob đọc A.pub và tạo cặp khóa: PASS.
- Lưu khóa công khai B.pub: PASS.
- Hai bên trao đổi khóa công khai: PASS.
- Tạo bí mật chung: PASS.
- So sánh dấu vân tay SHA-256: PASS.
- Tạo khóa DES và lưu A.txt, B.txt: PASS.

**Kịch bản 4 – DES-CBC:**

- Nạp khóa Alice: PASS.
- Nạp khóa Bob: PASS.
- Mã hóa Plaintext: PASS.
- Giải mã Ciphertext: PASS.
- Kiểm tra hai khóa DES: PASS.
- Lưu và mở tệp bản mã: PASS.
- Kiểm tra giải mã với khóa sai: PASS.

**Kịch bản 5 – TCP Socket CLI:**

- Khởi động Server tại cổng 12345: PASS.
- Client kết nối Server: PASS.
- Trao đổi khóa Diffie–Hellman: PASS.
- Tạo khóa AES-GCM: PASS.
- Gửi thông điệp đã mã hóa: PASS.
- Server giải mã chính xác thông điệp: PASS.
- Ngắt kết nối và chờ Client mới: PASS.

**Kịch bản 6 – Socket Server Swing:**

- Thiết kế giao diện Server: PASS.
- Chức năng Start: PASS.
- Chức năng Stop: PASS.
- Chạy Server trên luồng nền: PASS.
- Hiển thị Ciphertext và Plaintext: PASS.
- Ghi lịch sử Server: PASS.

**Kịch bản 7 – Socket Client Swing:**

- Thiết kế giao diện Client: PASS.
- Chức năng Connect: PASS.
- Chức năng Send to Server: PASS.
- Chức năng Disconnect: PASS.
- Truyền thông điệp tiếng Việt có dấu: PASS.
- Kết nối lại và tạo khóa phiên mới: PASS.
- Ghi lịch sử Client: PASS.

**Kịch bản 8 – Hoàn thiện chương trình:**

- Hoàn thành frm_Menu: PASS.
- Mở các form từ menu chính: PASS.
- Kết nối SQL Server từ chương trình: PASS.
- Xem lịch sử thao tác: PASS.
- Kiểm tra dữ liệu bằng SQL: PASS.

## 6. LỖI GẶP PHẢI VÀ CÁCH KHẮC PHỤC

### Lỗi 1: Maven không tìm thấy thư viện JDBC

Nguyên nhân:
- Thiếu dependency mssql-jdbc trong pom.xml.

Cách khắc phục:
- Kiểm tra dependency trong pom.xml.
- Thực hiện Clean and Build.
- Kiểm tra kết nối Internet để Maven tải thư viện.

### Lỗi 2: Login failed for user lab4_user

Nguyên nhân:
- Sai mật khẩu.
- Chưa bật Mixed Mode Authentication.
- Chưa tạo Login hoặc Database User.

Cách khắc phục:
- Kiểm tra tài khoản trong SQL Server.
- Bật SQL Server and Windows Authentication Mode.
- Khởi động lại dịch vụ SQL Server.
- Kiểm tra lại quyền truy cập database.

### Lỗi 3: TCP/IP connection port 14333 failed

Nguyên nhân:
- TCP/IP chưa được bật.
- Chưa cấu hình đúng cổng kết nối SQL Server.

Cách khắc phục:
- Mở SQL Server Configuration Manager.
- Vào SQL Server Network Configuration.
- Chọn Protocols for SQLEXPRESS.
- Bật TCP/IP.
- Trong IPAll đặt TCP Port = 14333.
- Khởi động lại dịch vụ SQL Server.

### Lỗi 4: The INSERT/SELECT permission was denied

Nguyên nhân:
- Tài khoản lab4_user chưa được cấp quyền truy vấn hoặc ghi dữ liệu.

Cách khắc phục:
- Chạy lại script 02_Tao_User_SQL.sql.
- Kiểm tra quyền SELECT và INSERT trên dbo.EventHistory.

### Lỗi 5: Chưa có tệp A.pub

Nguyên nhân:
- Bob tạo khóa trước khi Alice tạo khóa công khai.

Cách khắc phục:
- Chạy Alice's Key Generate trước.
- Sau đó mới chạy Bob's Key Generate.

### Lỗi 6: Vân tay SHA-256 của Alice và Bob khác nhau

Nguyên nhân:
- Alice tạo lại cặp khóa sau khi Bob đã đọc khóa công khai cũ.
- Hai bên đang sử dụng hai bộ khóa không tương ứng.

Cách khắc phục:
- Thực hiện lại theo đúng thứ tự:
  1. Alice Generate.
  2. Bob Generate.
  3. Alice và Bob Display khóa công khai của nhau.
  4. Hai bên Make Secret Key.
  5. So sánh dấu vân tay SHA-256.

### Lỗi 7: Giải mã DES thất bại

Nguyên nhân:
- Khóa DES không đúng.
- Bản mã bị thay đổi hoặc không hợp lệ.
- Khóa không đủ 8 byte.

Cách khắc phục:
- Kiểm tra khóa DES gồm 16 ký tự HEX.
- Nạp lại khóa từ A.txt hoặc B.txt.
- Kiểm tra lại dữ liệu Ciphertext.

### Lỗi 8: Address already in use

Nguyên nhân:
- Cổng TCP 12345 đang được sử dụng bởi một Server khác.

Cách khắc phục:
- Dừng Server đang chạy trong cửa sổ Output.
- Kiểm tra tiến trình đang sử dụng cổng.
- Khởi động lại Server sau khi giải phóng cổng.

### Lỗi 9: Connection refused

Nguyên nhân:
- Server chưa được Start.
- Client nhập sai địa chỉ IP hoặc cổng.
- Firewall chặn kết nối.

Cách khắc phục:
- Khởi động Server trước Client.
- Kiểm tra địa chỉ IP và cổng 12345.
- Kiểm tra Windows Firewall và cho phép Java sử dụng mạng Private.

### Lỗi 10: Giao diện Server bị đứng khi chờ kết nối

Nguyên nhân:
- Gọi accept() trực tiếp trong sự kiện của nút Start trên Swing.

Cách khắc phục:
- Sử dụng lớp ServerWorker.
- Chạy vòng lặp Server trên luồng nền.
- Sử dụng SwingUtilities.invokeLater để cập nhật giao diện an toàn.

## 7. LOG KIỂM TRA

**Các công cụ và vị trí kiểm tra:**

- NetBeans: Clean and Build, Run Project, Run File.
- Maven: kiểm tra quá trình biên dịch và dependency.
- SQL Server Management Studio: kiểm tra database và bảng dữ liệu.
- SQL Server Configuration Manager: kiểm tra TCP/IP và port 14333.
- Java Swing: kiểm tra các form và sự kiện.
- TCP Socket: kiểm tra kết nối Server – Client.
- CryptoUtil: kiểm tra kết quả Diffie–Hellman, SHA-256, DES-CBC và AES-GCM.

**Các tệp được tạo trong quá trình thực hành:**

- data_lab4/A.pub: khóa công khai của Alice.
- data_lab4/B.pub: khóa công khai của Bob.
- data_lab4/A.txt: khóa DES của Alice.
- data_lab4/B.txt: khóa DES của Bob.
- descs_ciphertext.txt: tệp lưu bản mã DES.

**Các bảng dữ liệu SQL Server:**

- Database: LAB4_DHSocket.
- Table: dbo.EventHistory.
- Các trường: id, event_time, actor, action_name, result_status.
- Truy vấn 20 sự kiện mới nhất.
- Kiểm tra tổng số sự kiện trong bảng EventHistory.
- Đối chiếu kết quả thao tác giữa chương trình Java và SQL Server.

## 8. KẾT LUẬN

LAB 4 tập trung vào việc xây dựng chương trình trao đổi khóa Diffie–Hellman và truyền thông điệp mã hóa thông qua giao thức TCP Socket bằng Java.

Trong quá trình thực hành, đã xây dựng project Maven LAB4_DHSocket, thiết kế giao diện bằng Java Swing và triển khai các lớp xử lý mã hóa, trao đổi khóa và kết nối cơ sở dữ liệu.

Đối với bài 4.1, chương trình thực hiện trao đổi khóa giữa Alice và Bob bằng Diffie–Hellman. Hai bên tạo được bí mật chung giống nhau, sử dụng SHA-256 để tạo dấu vân tay kiểm tra và dẫn xuất khóa DES để thực hiện mã hóa, giải mã dữ liệu bằng DES-CBC.

Đối với bài 4.2, chương trình triển khai mô hình TCP Socket Server – Client. Hai bên thực hiện trao đổi khóa Diffie–Hellman để tạo khóa AES, sau đó sử dụng AES-GCM để mã hóa và giải mã thông điệp trong quá trình truyền nhận dữ liệu.

Ngoài ra, chương trình được tích hợp giao diện Java Swing cho Server và Client, hỗ trợ kết nối, gửi thông điệp, ngắt kết nối và hiển thị nhật ký hoạt động. SQL Server được sử dụng để lưu lại lịch sử các sự kiện, giúp kiểm tra và đối chiếu quá trình thực hiện.

Qua bài thực hành, hiểu rõ hơn về cơ chế trao đổi khóa Diffie–Hellman, vai trò của hàm băm SHA-256, phương pháp mã hóa đối xứng DES và AES-GCM, cách xây dựng ứng dụng TCP Socket và kết nối Java với SQL Server thông qua JDBC.