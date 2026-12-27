# NOTE TỔNG HỢP CHI TIẾT DỰ ÁN: HỆ THỐNG CƠ SỞ DỮ LIỆU QUẢN LÝ BÁN HÀNG (SQL SERVER / T-SQL)

> **Hướng dẫn dành cho AI khi bổ sung vào Website chính (Portfolio):**
> - Tài liệu này là **nguồn thông tin chuẩn (Single Source of Truth)** để AI trích xuất nội dung và đưa dự án lên website cá nhân (Project Card, trang chi tiết Case Study, phần Tech Stack, nút liên kết GitHub, biểu đồ/chỉ số nổi bật).
> - Mọi số liệu, tên bảng, tên thủ tục, hàm, trigger và tình huống kỹ thuật trong file này đều được đối chiếu trực tiếp từ mã nguồn thực tế (`TST_5250.sql`).
> - **Lưu ý quan trọng về danh tính tác giả:** Chủ sở hữu repository là tài khoản GitHub `XDTrSyTai` (mã viết tắt `TST`, mã CSDL `TST_5250`). Các họ tên sinh viên bên trong lệnh `INSERT INTO KhachHang` / `NhanVien` của file SQL là **dữ liệu mẫu giả lập phục vụ kiểm thử** — AI không lấy tên trong dữ liệu mẫu đó làm tên tác giả trên website chính.

---

## 0. Thông tin định danh, Liên kết & Bản tóm tắt sẵn dùng cho Web

### Thông tin cơ bản (Metadata)
- **Tên dự án (Tiếng Việt):** Hệ thống Cơ sở dữ liệu Quản lý Bán hàng & Tồn kho
- **Tên dự án (Tiếng Anh):** Sales & Inventory Management Database System
- **Tên CSDL / Mã nguồn chính:** `TST_5250` (`TST_5250.sql` — 1,872 dòng T-SQL)
- **Link GitHub Repository (Web):** https://github.com/XDTrSyTai/quan-ly-ban-hang
- **Link Git Clone (HTTPS):** `https://github.com/XDTrSyTai/quan-ly-ban-hang.git`
- **Link trực tiếp tới file mã nguồn SQL:** https://github.com/XDTrSyTai/quan-ly-ban-hang/blob/main/TST_5250.sql
- **Chủ sở hữu / Tác giả:** `XDTrSyTai` (`TST`)
- **Loại dự án:** Database Engineering / Backend Data Layer / Relational Database Design
- **Vai trò:** Thiết kế & Triển khai Toàn phần Cơ sở dữ liệu (Solo Developer)
- **Hệ quản trị CSDL:** Microsoft SQL Server (T-SQL)
- **Từ khóa / Tech Stack Badges:** `SQL Server`, `T-SQL`, `Database Design`, `3NF Normalization`, `Data Integrity`, `Stored Procedures`, `User-Defined Functions`, `DML Triggers`, `Inventory Automation`, `Business Analytics`

### Chỉ số nổi bật (Key Metrics — dùng cho thẻ thống kê trên Web)
| Hạng mục | Số liệu thực tế |
| :--- | :--- |
| Quy mô mã nguồn | **1,872 dòng** T-SQL (`TST_5250.sql`) |
| Cấu trúc bảng dữ liệu | **14 bảng** (11 bảng nghiệp vụ cốt lõi + 3 bảng địa chỉ chuẩn hóa 3NF) |
| Ràng buộc toàn vẹn | **44 ràng buộc đặt tên** (29 `CHECK`, 4 `UNIQUE`, 9 `FOREIGN KEY` cascade, 2 `DEFAULT`) + 14 khóa chính + 3 khóa ngoại chuẩn hóa địa chỉ (tổng **12 `FOREIGN KEY`**) |
| Dữ liệu kiểm thử mẫu | **162 bản ghi** (bao phủ đầy đủ trường hợp biên & kịch bản nghiệp vụ) |
| Truy vấn phân tích & báo cáo | **16 truy vấn** thống kê kinh doanh & chuẩn hóa địa chỉ |
| Khối lệnh xử lý T-SQL | **8 khối lệnh** xử lý nghiệp vụ nâng cao |
| Stored Procedures | **8 thủ tục** (có tham số đầu vào & tham số `OUTPUT`) |
| User-Defined Functions | **12 hàm** (5 Scalar Functions + 7 Inline Table-Valued Functions) |
| DML Triggers | **6 triggers** (đủ `INSERT` / `UPDATE` / `DELETE` cho Bán hàng & Nhập kho, xử lý đa dòng) |

### Đoạn mô tả sẵn dùng (Copy-ready cho các vị trí trên Web chính)
- **Tagline (1 dòng):**
  > Thiết kế và tự động hóa hoàn chỉnh tầng cơ sở dữ liệu Quản lý Bán hàng & Kho trên SQL Server (14 bảng, 44+ ràng buộc toàn vẹn, 8 Stored Procedures, 12 Functions và 6 Multi-row Triggers).
- **Mô tả ngắn cho Project Card (2–3 câu):**
  > Hệ thống CSDL quan hệ phục vụ nghiệp vụ bán lẻ thiết bị công nghệ trên Microsoft SQL Server, quản lý khép kín từ danh mục sản phẩm, khách hàng, nhân viên phân quyền, nhà cung cấp, phiếu nhập kho đến đơn hàng và hóa đơn điện tử. Dự án tích hợp chuẩn hóa địa chỉ 3NF, tự động sinh mã định danh, hệ thống báo cáo doanh thu/tồn kho bằng Stored Procedure & Function, cùng 6 DML Trigger xử lý đa dòng giúp đồng bộ tồn kho và tự động định giá bán theo biên lợi nhuận 30% theo thời gian thực.

---

## 1. Bài toán cần giải quyết

Trong hoạt động kinh doanh bán lẻ thiết bị và linh kiện công nghệ (chuột, bàn phím, tai nghe, màn hình, SSD, RAM, phụ kiện...), việc quản lý bằng sổ sách rời rạc hoặc cơ sở dữ liệu thiếu ràng buộc thường dẫn đến 6 nhóm vấn đề lớn:

1. **Đứt gãy dữ liệu trong chuỗi nghiệp vụ Bán hàng – Nhập kho – Giao nhận:**
   - Cần một mô hình dữ liệu thống nhất liên kết chặt chẽ toàn bộ vòng đời giao dịch: Khách hàng đặt hàng -> Nhân viên tiếp nhận, đóng gói, giao hàng theo đúng chức vụ -> Xuất hóa đơn điện tử (tùy chọn) -> Nhập hàng từ Nhà cung cấp khi tồn kho chạm ngưỡng cảnh báo (`soLuongCanDuoi`).
2. **Rủi ro sai lệch tồn kho và chênh lệch giá bán (Data Inconsistency):**
   - Khi tạo, sửa hoặc hủy chi tiết đơn hàng / phiếu nhập mà phụ thuộc hoàn toàn vào code ứng dụng phía trên, dữ liệu rất dễ bị âm tồn kho, quên cộng trả hàng khi hủy đơn, hoặc lưu sai đơn giá bán thực tế tại thời điểm mua.
   - Cần cơ chế tự động hóa trực tiếp tại tầng CSDL để đồng bộ tồn kho tức thời, chặn giao dịch vượt tồn kho, tự động khóa đơn giá bán khi đặt hàng và tự tính lại giá bán đảm bảo biên lợi nhuận 30% (`donGiaBan = giaNhap * 1.3`) khi có đợt nhập hàng mới.
3. **Thiếu chuẩn hóa và toàn vẹn dữ liệu đầu vào:**
   - Dữ liệu dễ bị rác nếu không kiểm soát chặt định dạng email, số điện thoại 10–11 chữ số, độ tuổi tối thiểu (đủ 18 tuổi), số dư/lương/giá tiền không âm, thứ tự logic thời gian của đơn hàng (`ngày tạo < ngày thanh toán < ngày giao hàng < hiện tại`), và trạng thái đơn hàng hợp lệ.
4. **Dư thừa và phân mảnh dữ liệu địa lý:**
   - Lưu địa chỉ khách hàng dạng văn bản phẳng (`phuongXa`, `quanHuyen`, `diaChiTTP`) dễ gây sai chính tả, trùng lặp và khó thống kê theo khu vực. Cần tái cấu trúc chuẩn hóa thành 3 thực thể phân cấp (`Tinh_ThanhPho` -> `Quan_Huyen` -> `Phuong_Xa`) có khóa ngoại liên kết mà vẫn bảo toàn dữ liệu hiện hữu.
5. **Nhu cầu báo cáo, phân hạng khách hàng và tính chính sách giá/khuyến mãi linh hoạt:**
   - Doanh nghiệp cần nhanh chóng truy xuất top sản phẩm bán chạy, sản phẩm tồn đọng chưa bán được, biến động giá nhập (min/max/avg), nhà cung cấp chiến lược, doanh thu theo tháng/năm, phân hạng khách hàng (`Khách hàng thân thiết`, `Khách Vip`, `Khách tiềm năng`), cũng như áp dụng chính sách miễn phí vận chuyển / giảm giá lũy tiến bậc thang (10% đến tối đa 30%).
6. **Quản lý mã định danh nghiệp vụ có quy ước:**
   - Các bảng thực thể mạnh sử dụng mã chuỗi có tiền tố định dạng cố định (`KH01`, `NV01`, `NCC01`, `SP25001`, `DHTST01`, `PN52501`) thay vì số nguyên tự tăng thuần túy, đòi hỏi cơ chế tự động tách chuỗi và sinh mã kế tiếp chuẩn xác.

---

## 2. Các chức năng chính

Dự án được tổ chức bài bản thành **6 phân hệ chức năng cốt lõi** trong `TST_5250.sql`:

### 2.1. Thiết kế lược đồ CSDL & Chuẩn hóa địa chỉ 3NF (14 bảng)
- **Quản lý con người & phân quyền:**
  - `KhachHang`: Thông tin cá nhân, địa chỉ chi tiết (kèm khóa ngoại `maPX`), SĐT, Email, số dư tài khoản, ngày sinh, giới tính.
  - `NhanVien`, `ChucVu`, `NhanVien_ChucVu`: Hỗ trợ quan hệ nhiều–nhiều (M:N) cho phép một nhân viên kiêm nhiệm nhiều vai trò (`Nhân viên bán hàng`, `Nhân viên kho`, `Nhân viên giao hàng`, `Quản lý viên`).
- **Quản lý cung ứng & hàng hóa:**
  - `NhaCungCap`: Danh mục đối tác cung ứng theo tỉnh/thành và người liên hệ.
  - `SanPham`: Thông tin sản phẩm, đơn giá bán, số lượng hiện còn và ngưỡng tồn kho cận dưới (`soLuongCanDuoi`).
  - `PhieuNhap` & `ChiTietPhieuNhap`: Quản lý chứng từ nhập kho nhiều mặt hàng cùng lịch sử giá nhập.
- **Quản lý bán hàng, giao nhận & khuyến mãi:**
  - `DonDatHang_HoaDon` & `ChiTietDonHang`: Quản lý trọn vòng đời đơn hàng (4 trạng thái: *Chờ duyệt* -> *Đã duyệt – Đang đóng gói* -> *Đang giao* -> *Đã giao*), trạng thái giao (`BT`, `ER`, `LL`), hóa đơn điện tử tùy chọn (`maHoaDonDienTu` cho phép `NULL`), thanh toán và giao nhận.
  - `KhuyenMai`: Danh mục chương trình khuyến mãi theo mức giảm tiền và khoảng thời gian hiệu lực (`ngayKetThuc >= ngayBatDau`).
- **Chuẩn hóa địa chỉ hành chính 3 cấp:**
  - Tách 3 bảng `Tinh_ThanhPho` -> `Quan_Huyen` -> `Phuong_Xa`, tự động ánh xạ và cập nhật khóa ngoại `maPX` vào bảng `KhachHang`.

### 2.2. Hệ thống ràng buộc toàn vẹn dữ liệu đa tầng (44 ràng buộc đặt tên + 12 khóa ngoại)
- **Ràng buộc miền giá trị & định dạng (`CHECK` & `UNIQUE`):**
  - Email hợp lệ theo domain quy định (`@gmail.com`, `@yahoo.com`, `@ute.udn.vn`) và duy nhất (`UNIQUE`).
  - SĐT đúng 10 hoặc 11 chữ số bắt đầu bằng `0` và duy nhất (`UNIQUE`).
  - Khách hàng & nhân viên phải đủ 18 tuổi (`DoB <= DATEADD(YEAR, -18, GETDATE())`), giới tính chỉ nhận `'F'`/`'M'`.
  - Chặn giá trị âm cho giá bán, giá nhập, số lượng tồn, ngưỡng cận dưới, số dư, lương, tổng tiền, mức giảm khuyến mãi.
- **Ràng buộc thứ tự thời gian (Temporal Constraints):**
  - `ngayTaoDH < GETDATE()`, `ngayThanhToan > ngayTaoDH`, `ngayGiaoHang > ngayThanhToan` (hỗ trợ `NULL` khi đơn chưa thanh toán hoặc chưa giao).
- **Ràng buộc tham chiếu (`FOREIGN KEY`):**
  - Toàn bộ khóa ngoại nghiệp vụ cài đặt `ON DELETE CASCADE ON UPDATE CASCADE` đảm bảo tính nhất quán tham chiếu.

### 2.3. Hệ thống truy vấn phân tích & báo cáo kinh doanh (16 truy vấn)
- Thống kê sản phẩm thuộc top 3 mức giá cao nhất, sản phẩm trong khoảng giá 500k–2.000k, top 3 sản phẩm bán chạy nhất (`TOP 3 WITH TIES`), sản phẩm chưa bán được cái nào (`NOT IN`), sản phẩm có số lần nhập nhiều nhất.
- Thống kê biến động giá nhập và giá bán (`AVG`, `MAX`, `MIN`) cho từng sản phẩm.
- Báo cáo đơn hàng giao thành công kèm chi tiết nhân viên giao hàng (join 4 bảng `DonDatHang_HoaDon` – `NhanVien` – `NhanVien_ChucVu` – `ChucVu`), đơn hàng theo khu vực Đà Nẵng / Quảng Nam, đơn hàng không cần xuất hóa đơn điện tử (`IS NULL`).
- Thống kê doanh thu theo tháng vượt định mức tham số (`@DinhMucTien`), tần suất mua hàng của khách, nhà cung cấp nhập trên 3 lần, và phân bố khách hàng theo Tỉnh/TP (cả dạng bảng gốc lẫn join 4 bảng sau chuẩn hóa địa chỉ).

### 2.4. Khối lệnh xử lý nghiệp vụ T-SQL (8 kịch bản tự động)
- Xuất dạng văn bản giá sản phẩm cao nhất; tách phần chữ & phần số của mã sản phẩm lớn nhất; tự tính ID tiếp theo và chèn sản phẩm mới.
- Phân loại khách hàng theo lịch sử mua hàng: `>= 10` lần (*Khách hàng thân thiết* / *Khách hàng tiềm năng*) và `> 5` lần (*Khách Vip* / *Khách tiềm năng*).
- Tự động tính tiền và cập nhật đơn hàng mới nhất theo 3 bậc chính sách (`> 1.000.000` giảm 10%; `400.000 – 1.000.000` miễn phí ship; `< 400.000` cộng phí ship 40.000đ).
- Quét và xử lý an toàn giỏ hàng đặt vượt tồn kho (gán `soLuongDat = 0` cho các mục không đủ tồn).
- Tính chiết khấu lũy tiến bậc thang: đơn `> 1 triệu` giảm 10%, cứ tăng thêm 1 triệu giảm thêm 2%, trần tối đa 30% (`FLOOR` + `CASE`).

### 2.5. Hệ thống Stored Procedures (8 thủ tục) & User-Defined Functions (12 hàm)
| Chức năng nghiệp vụ | Stored Procedure | User-Defined Function tương ứng | Kiểu Function |
| :--- | :--- | :--- | :--- |
| Sinh mã ID tự động cho 6 bảng thực thể mạnh | `pr_TangMaTuDong` | `fn_TangMaTuDong`, `dbo.fn_LayMaTuDongTatCaBang` | Scalar + Inline TVF |
| Top N sản phẩm bán chạy (có tham số) | `pr_ThongKeSanPhamBanChay` | `dbo.fn_ThongKeSanPhamBanChay` | Inline TVF |
| Các tháng có doanh thu vượt định mức | `pr_DoanhThuTheoThang` | `dbo.fn_DoanhThuTheoThang` | Inline TVF |
| Thống kê số lượng khách theo Tỉnh/TP | `pr_ThongKeKhachHangTheoTinhTP` | `dbo.fn_ThongKeKhachHangTheoTinhTP` | Inline TVF |
| Thống kê giá nhập Avg / Max / Min theo SP | `pr_ThongKeGiaNhapSanPham` | `dbo.fn_ThongKeGiaNhapSanPham` | Inline TVF |
| Thống kê số lần mua của từng khách hàng | `pr_ThongKeSoLanMuaHang` | `dbo.fn_ThongKeSoLanMuaHang` | Inline TVF |
| Tìm năm có doanh thu cao nhất (2 giá trị) | `pr_NamDoanhThuLonNhat` (`OUTPUT`) | `dbo.fn_NamDoanhThuLonNhat` | Inline TVF |
| Tính thành tiền từ đơn giá & số lượng | `pr_TinhThanhTien` (`OUTPUT`) | `dbo.fn_TinhThanhTien` | Scalar |
| Tính tổng tiền đơn hàng theo `maDH` | — | `dbo.fn_TinhTongTienDonHang` | Scalar |
| Tính thành tiền sau áp mã khuyến mãi | — | `dbo.fn_TinhThanhTienSauKM` | Scalar |
| Tính tổng tiền thu vào theo Tháng – Năm | — | `dbo.fn_TongTienThuTheoThangNam` | Scalar |

### 2.6. Tự động hóa tồn kho & giá bán bằng 6 DML Triggers
- **Nhóm Trigger Bán hàng (`ChiTietDonHang`):**
  - `trg_ChiTietDonHang_Insert`: Kiểm tra đủ tồn kho (rollback nếu thiếu), tự động trừ `SanPham.soLuongHienCon` và đồng bộ `ChiTietDonHang.donGia` theo `SanPham.donGiaBan` hiện tại.
  - `trg_ChiTietDonHang_Delete`: Tự động cộng trả lại số lượng đã mua vào `SanPham.soLuongHienCon`.
  - `trg_ChiTietDonHang_Update`: Tính chênh lệch tồn kho từ 2 bảng logic `deleted` và `inserted`, kiểm tra chống âm tồn kho (rollback nếu không đủ) rồi cập nhật tồn kho chính xác.
- **Nhóm Trigger Nhập kho (`ChiTietPhieuNhap`):**
  - `trg_ChiTietPhieuNhap_Insert`: Tự động cộng tăng `SanPham.soLuongHienCon` và cập nhật lại `SanPham.donGiaBan = giaNhap * 1.3` để duy trì biên lợi nhuận 30%.
  - `trg_ChiTietPhieuNhap_Delete`: Kiểm tra tồn kho đủ để trừ (tránh âm kho khi hàng đã bán bớt) trước khi giảm `soLuongHienCon`.
  - `trg_ChiTietPhieuNhap_Update`: Tính chênh lệch số lượng nhập mới – cũ qua `inserted` & `deleted`, chặn âm kho và cập nhật lại `soLuongHienCon`.
- Mỗi trigger đều đi kèm **kịch bản kiểm thử tự động Trước/Sau (Before/After verification script)** có kiểm tra điều kiện tồn tại để dễ chạy lặp lại.

---

## 3. Đóng góp cá nhân

Đây là **dự án cá nhân thực hiện trọn vẹn 100% (End-to-End Solo Ownership)** ở tầng Cơ sở dữ liệu:

1. **Phân tích nghiệp vụ & Thiết kế mô hình quan hệ:** Tự thiết kế toàn bộ 14 bảng dữ liệu, xác định khóa chính, khóa ngoại, quan hệ 1–N và M–N (`NhanVien_ChucVu`, `ChiTietDonHang`, `ChiTietPhieuNhap`) và 44 ràng buộc nghiệp vụ đảm bảo dữ liệu sạch ngay từ gốc.
2. **Tái cấu trúc & Chuẩn hóa địa chỉ 3NF:** Chủ động triển khai bước nâng cấp lược đồ từ địa chỉ dạng chuỗi phẳng sang 3 thực thể hành chính chuẩn hóa (`Tinh_ThanhPho`, `Quan_Huyen`, `Phuong_Xa`), viết script migrate dữ liệu an toàn sang khóa ngoại `maPX` và kiểm chứng lại bằng truy vấn thống kê 4 bảng.
3. **Thiết kế bộ dữ liệu kiểm thử có chủ đích (162 bản ghi):** Tự xây dựng tập dữ liệu mẫu thỏa mãn đồng thời mọi điều kiện nghiệp vụ phức tạp (khách mua >= 10 đơn và > 5 đơn, nhà cung cấp nhập > 3 lần, đơn không xuất hóa đơn điện tử, nhân viên kiêm nhiệm 2 chức vụ, sản phẩm dưới ngưỡng cận dưới, đơn đặt vượt tồn kho).
4. **Phát triển toàn bộ logic lập trình T-SQL:** Tự viết và kiểm thử 16 truy vấn báo cáo, 8 khối lệnh nghiệp vụ, 8 Stored Procedures, 12 Functions và 6 DML Triggers theo hướng set-based (xử lý đa dòng).
5. **Phân tích đánh đổi kỹ thuật & Phát hiện lỗi đề bài:** So sánh rõ giới hạn giữa Stored Procedure và Function trong SQL Server (như lỗi `Msg 1033` của `ORDER BY` trong Inline TVF, giới hạn trả về đa giá trị của Scalar Function), đồng thời phát hiện và hiệu chỉnh sai sót logic nghiệp vụ khi nhập kho trong yêu cầu gốc.
6. **Đóng gói mã nguồn & Tài liệu hóa trên GitHub:** Chuẩn hóa script, kiểm thử kịch bản Before/After cho từng trigger, biên soạn tài liệu kỹ thuật và quản lý phiên bản trên GitHub (`https://github.com/XDTrSyTai/quan-ly-ban-hang`).

---

## 4. Khó khăn và cách xử lý

Các khó khăn kỹ thuật thực tế gặp phải trong quá trình xây dựng hệ thống và hướng giải quyết đã áp dụng trực tiếp trong mã nguồn:

### Khó khăn 1: Chuẩn hóa dữ liệu địa chỉ từ bảng phẳng sang 3NF mà không làm gián đoạn dữ liệu cũ
- **Vấn đề:** Bảng `KhachHang` ban đầu lưu địa chỉ dạng text (`phuongXa`, `quanHuyen`, `diaChiTTP`). Khi tách thành 3 bảng phân cấp `Tinh_ThanhPho` – `Quan_Huyen` – `Phuong_Xa`, cần vừa tạo liên kết chuẩn hóa vừa bảo toàn đầy đủ dữ liệu khách hàng đã nạp.
- **Cách xử lý:** Tạo 3 bảng thực thể với chuỗi khóa ngoại `CASCADE`, nạp dữ liệu danh mục chuẩn hóa, sau đó dùng `ALTER TABLE KhachHang ADD maPX ... FOREIGN KEY` kết hợp câu lệnh `UPDATE kh SET kh.maPX = px.maPX FROM KhachHang kh INNER JOIN Phuong_Xa px ON kh.phuongXa = px.tenPX` để ánh xạ tự động toàn bộ bản ghi cũ và đối chiếu kết quả bằng truy vấn `LEFT JOIN` 4 bảng.

### Khó khăn 2: Chuyển đổi Stored Procedure sang User-Defined Function gặp giới hạn cú pháp của SQL Server
- **Vấn đề A (Lỗi biên dịch `Msg 1033`):** Các thủ tục `pr_DoanhThuTheoThang`, `pr_ThongKeKhachHangTheoTinhTP`, `pr_ThongKeSoLanMuaHang` có mệnh đề `ORDER BY`, nhưng SQL Server không cho phép dùng `ORDER BY` trực tiếp trong Inline Table-Valued Function nếu không kèm `TOP`/`OFFSET` (và mẹo `TOP 100 PERCENT` cũng không đảm bảo thứ tự thực tế).
- **Cách xử lý A:** Tách mệnh đề `ORDER BY` ra khỏi thân Inline TVF, giữ hàm tập trung vào truy vấn tập dữ liệu và áp dụng `ORDER BY` ở câu lệnh `SELECT` bên ngoài khi gọi hàm; riêng `fn_ThongKeSanPhamBanChay` giữ được `ORDER BY` hợp lệ vì đi kèm `TOP (@TopN) WITH TIES`.
- **Vấn đề B (Trả về đồng thời 2 giá trị):** Thủ tục `pr_NamDoanhThuLonNhat` trả về cả `@Nam` và `@DoanhThuMax` qua tham số `OUTPUT`, trong khi Function trong SQL Server không hỗ trợ tham số `OUTPUT` và Scalar Function chỉ trả về 1 giá trị duy nhất.
- **Cách xử lý B:** Chuyển sang thiết kế Inline Table-Valued Function (`dbo.fn_NamDoanhThuLonNhat() RETURNS TABLE`) trả về 1 dòng gồm 2 cột `[Nam]` và `[DoanhThuLonNhat]`, dùng `TOP 1 WITH TIES` để không bỏ sót trường hợp nhiều năm có doanh thu cao nhất bằng nhau.

### Khó khăn 3: Xử lý Trigger đa dòng (Multi-row DML) và việc SQL Server không có bảng logic `updated`
- **Vấn đề:** Nếu viết Trigger theo kiểu gán biến đơn (`SELECT @sl = soLuongDat FROM inserted`), hệ thống sẽ tính sai tồn kho ngay khi người dùng `INSERT`, `UPDATE` hoặc `DELETE` nhiều dòng cùng lúc (hoặc sửa đổi mã sản phẩm trong một giao dịch). Bên cạnh đó, SQL Server không cung cấp bảng `updated` riêng biệt.
- **Cách xử lý:**
  - Thiết kế toàn bộ 6 trigger theo tư duy **set-based**: tổng hợp số lượng theo từng `maSP` bằng `GROUP BY maSP` + `SUM(...)` trước khi cập nhật `SanPham`.
  - Với trigger `UPDATE` (`trg_ChiTietDonHang_Update`, `trg_ChiTietPhieuNhap_Update`), kết hợp 2 bảng logic `deleted` (dữ liệu cũ) và `inserted` (dữ liệu mới) thông qua `UNION ALL` để tính chính xác `ChenhLech` tồn kho cho mọi mặt hàng bị ảnh hưởng.
  - Luôn kiểm tra điều kiện chống âm tồn kho trước khi ghi dữ liệu và gọi `ROLLBACK TRANSACTION` + thông báo lỗi rõ ràng nếu vi phạm.

### Khó khăn 4: Phát hiện và hiệu chỉnh mâu thuẫn nghiệp vụ trong yêu cầu ban đầu
- **Vấn đề:** Yêu cầu gốc ở mục Trigger 5d (`ChiTietPhieuNhap` – `AFTER INSERT`) ghi nhầm là *"giảm số lượng ở bảng SanPham"* khi nhập hàng. Nếu làm máy móc theo câu chữ, hệ thống sẽ bị ngược nghiệp vụ thực tế và mâu thuẫn trực tiếp với Trigger 5e (xóa chi tiết phiếu nhập thì giảm số lượng đã nhập).
- **Cách xử lý:** Rà soát tính đối xứng của vòng đời nhập kho (Nhập hàng -> tăng tồn; Hủy phiếu nhập -> giảm tồn; Sửa phiếu nhập -> cộng chênh lệch `mới - cũ`), triển khai đúng logic cộng tồn kho (`soLuongHienCon + TongSoLuongNhap`) đồng thời cập nhật `donGiaBan = giaNhap * 1.3` và ghi chú minh bạch ngay trong mã nguồn.

### Khó khăn 5: Kiểm soát ràng buộc thời gian, định dạng ngày tháng và thứ tự phụ thuộc khi nạp dữ liệu
- **Vấn đề:** Với 44 ràng buộc đặt tên (`CHECK` đủ 18 tuổi, `ngayTaoDH < ngayThanhToan < ngayGiaoHang < GETDATE()`, `UNIQUE` email/SĐT, chuỗi `FOREIGN KEY`), chỉ cần sai định dạng ngày `dd/MM/yyyy` hoặc nạp sai thứ tự bảng cha–con là script sẽ lỗi ngay lập tức.
- **Cách xử lý:** Khai báo tường minh `SET DATEFORMAT dmy;`, tổ chức thứ tự tạo bảng và chèn 162 bản ghi mẫu theo đúng cây phụ thuộc khóa ngoại, xử lý nhánh `IS NULL` trong các ràng buộc ngày thanh toán/ngày giao cho đơn đang chờ duyệt hoặc đang đóng gói.

### Khó khăn 6: Tự động sinh mã định danh dạng chuỗi có tiền tố và đệm số 0
- **Vấn đề:** Các bảng thực thể mạnh dùng mã chuỗi có quy ước riêng (`KH01`, `NCC01`, `SP25001`, `DHTST01`, `PN52501`) thay vì cột `IDENTITY`, dễ phát sinh lỗi khi bảng chưa có dữ liệu hoặc khi nối chuỗi thiếu số `0` ở đầu.
- **Cách xử lý:** Xây dựng hàm dùng chung `fn_TangMaTuDong(@MaHienTai, @TienTo, @DoDaiSo)` xử lý an toàn trường hợp `NULL`/chuỗi rỗng, tách phần số bằng `SUBSTRING` theo độ dài `@TienTo`, tăng `+1` rồi định dạng lại bằng `REPLICATE('0', @DoDaiSo)` + `RIGHT(...)`, tái sử dụng thống nhất cho cả `pr_TangMaTuDong` và `fn_LayMaTuDongTatCaBang`.

---

## 5. Kết quả hoặc bài học rút ra

### Kết quả đạt được
- **Hoàn thiện trọn vẹn một kịch bản CSDL quản lý bán hàng thực chiến** gồm **1,872 dòng T-SQL**, cấu trúc mạch lạc, có thể triển khai chạy xuyên suốt từ khởi tạo CSDL (`CREATE DATABASE TST_5250`) đến kiểm thử toàn bộ truy vấn, thủ tục, hàm và trigger.
- **Đảm bảo tính toàn vẹn dữ liệu ở mức cao** với **14 bảng**, **44 ràng buộc đặt tên**, **12 khóa ngoại** và bộ **6 DML Triggers** tự động bảo vệ tồn kho, đồng bộ đơn giá bán và tự tính giá bán đạt biên lãi 30%.
- **Khả năng tái sử dụng & mở rộng tốt:** Toàn bộ nghiệp vụ thống kê và tính toán được đóng gói thành **8 Stored Procedures** và **12 Functions** (tái sử dụng hàm lồng nhau như `fn_TinhTongTienDonHang` và `fn_TinhThanhTienSauKM` gọi lại `fn_TinhThanhTien`), sẵn sàng làm tầng dữ liệu nền tảng cho ứng dụng Web/Desktop backend (ASP.NET, Java, Node.js...).
- **Mã nguồn được quản lý và công khai chuyên nghiệp trên GitHub:** https://github.com/XDTrSyTai/quan-ly-ban-hang

### Bài học rút ra
1. **Bảo vệ toàn vẹn dữ liệu ngay tại tầng Database (Database-First Integrity):** Không nên đẩy hết logic kiểm tra ràng buộc và tồn kho lên tầng ứng dụng; đặt `CHECK`, `UNIQUE`, `FOREIGN KEY` và `TRIGGER` đúng chỗ giúp dữ liệu luôn nhất quán kể cả khi có nhiều ứng dụng hoặc tác vụ cùng ghi vào DB.
2. **Tư duy Set-based thay vì Row-by-row trong SQL:** Khi viết Trigger và truy vấn tổng hợp trên SQL Server, tư duy xử lý theo tập hợp (`GROUP BY`, `UNION ALL` trên `inserted`/`deleted`) là bắt buộc để tránh lỗi âm thầm với thao tác đa dòng và đạt hiệu năng tốt.
3. **Hiểu rõ ranh giới kỹ thuật giữa Stored Procedure và User-Defined Function:** Biết chính xác khi nào nên dùng Procedure (có `OUTPUT`, thay đổi dữ liệu, linh hoạt điều khiển luồng) và khi nào nên dùng Scalar / Inline Table-Valued Function (nhúng trực tiếp trong `SELECT`/`JOIN`, tái sử dụng biểu thức tính toán, tuân thủ quy tắc không đặt `ORDER BY` trần trong Inline TVF).
4. **Phản biện yêu cầu dựa trên logic nghiệp vụ thực tế:** Việc phát hiện ra yêu cầu nhập kho bị ghi nhầm thành "giảm tồn kho" cho thấy kỹ sư phần mềm cần luôn kiểm chứng tính nhất quán nghiệp vụ trước khi lập trình, thay vì triển khai máy móc.
5. **Thiết kế dữ liệu kiểm thử bao phủ Edge Cases ngay từ đầu:** Chuẩn bị đầy đủ các kịch bản biên (đơn hàng vượt tồn kho, đơn không xuất hóa đơn điện tử, khách mua nhiều lần, kịch bản Before/After idempotent) giúp việc kiểm chứng logic nhanh chóng và đáng tin cậy.
6. **Hướng mở rộng tiếp theo cho phiên bản sau:** Có thể bổ sung khóa ngoại liên kết trực tiếp `KhuyenMai` với `DonDatHang_HoaDon`, thêm `INDEX` cho các cột truy vấn lọc ngày/trạng thái (`ngayTaoDH`, `trangThaiDonHang`), tách lịch sử thay đổi giá bán, và xây dựng API backend + giao diện Web kết nối trực tiếp vào CSDL này.

---

## 6. Sơ đồ quan hệ thực thể (ERD) & Dữ liệu JSON gợi ý cho AI

### Sơ đồ ERD (Mermaid — có thể nhúng trực tiếp vào trang chi tiết dự án)
```mermaid
erDiagram
    Tinh_ThanhPho ||--o{ Quan_Huyen : "maTTP"
    Quan_Huyen ||--o{ Phuong_Xa : "maQH"
    Phuong_Xa ||--o{ KhachHang : "maPX"

    KhachHang ||--o{ DonDatHang_HoaDon : "maKH"
    NhanVien ||--o{ DonDatHang_HoaDon : "maNV"
    NhanVien ||--o{ NhanVien_ChucVu : "maNV"
    ChucVu ||--o{ NhanVien_ChucVu : "maChucVu"

    DonDatHang_HoaDon ||--o{ ChiTietDonHang : "maDH"
    SanPham ||--o{ ChiTietDonHang : "maSP"

    NhaCungCap ||--o{ PhieuNhap : "maNCC"
    PhieuNhap ||--o{ ChiTietPhieuNhap : "maPN"
    SanPham ||--o{ ChiTietPhieuNhap : "maSP"

    KhuyenMai {
        int maKM PK
        nvarchar tenKM
        money soTienGiam
        date ngayBatDau
        date ngayKetThuc
    }
```
> *Ghi chú ERD:* Bảng `KhuyenMai` đóng vai trò danh mục chương trình ưu đãi độc lập, được truy vấn động thông qua hàm `dbo.fn_TinhThanhTienSauKM(@MaKM, @SoLuongBan, @DonGia)`.

### Cấu trúc dữ liệu JSON gợi ý (Để AI map nhanh vào data của Web chính)
```json
{
  "id": "quan-ly-ban-hang-sql-server",
  "slug": "quan-ly-ban-hang",
  "title": "Hệ thống Cơ sở dữ liệu Quản lý Bán hàng & Tồn kho",
  "titleEn": "Sales & Inventory Management Database System",
  "category": "Database Engineering / Backend",
  "role": "Solo Database Developer",
  "githubUrl": "https://github.com/XDTrSyTai/quan-ly-ban-hang",
  "gitCloneUrl": "https://github.com/XDTrSyTai/quan-ly-ban-hang.git",
  "sourceFileUrl": "https://github.com/XDTrSyTai/quan-ly-ban-hang/blob/main/TST_5250.sql",
  "techStack": [
    "Microsoft SQL Server",
    "T-SQL",
    "Database Design (3NF)",
    "Stored Procedures",
    "User-Defined Functions",
    "DML Triggers"
  ],
  "metrics": [
    { "label": "Dòng mã T-SQL", "value": "1,872" },
    { "label": "Bảng dữ liệu (3NF)", "value": "14" },
    { "label": "Ràng buộc toàn vẹn", "value": "44+" },
    { "label": "Stored Procedures", "value": "8" },
    { "label": "Functions (Scalar & TVF)", "value": "12" },
    { "label": "Multi-row Triggers", "value": "6" }
  ],
  "shortDescription": "Hệ thống CSDL quan hệ Quản lý Bán hàng & Tồn kho trên SQL Server với 14 bảng (chuẩn hóa địa chỉ 3NF), 44+ ràng buộc toàn vẹn, 8 Stored Procedures, 12 Functions và 6 DML Triggers xử lý đa dòng tự động đồng bộ tồn kho và định giá bán theo biên lãi 30%.",
  "highlights": [
    "Thiết kế 14 bảng (11 bảng nghiệp vụ cốt lõi + 3 bảng chuẩn hóa địa chỉ Tinh_ThanhPho / Quan_Huyen / Phuong_Xa) kèm 44 ràng buộc đặt tên và 12 khóa ngoại.",
    "Xây dựng 6 DML Triggers set-based (INSERT/UPDATE/DELETE) cho bán hàng và nhập kho: tự động cập nhật tồn kho, chống âm kho bằng ROLLBACK TRANSACTION, khóa giá bán tại thời điểm mua và tự định giá bán lãi 30% khi nhập hàng.",
    "Phát triển 8 Stored Procedures và 12 Functions (Scalar & Inline TVF) phục vụ sinh mã tự động theo tiền tố, tính giá/khuyến mãi và báo cáo doanh thu, sản phẩm bán chạy, phân hạng khách VIP.",
    "Kèm bộ 162 bản ghi kiểm thử bao phủ đầy đủ edge cases và kịch bản kiểm thử Before/After cho toàn bộ Trigger."
  ]
}
```
