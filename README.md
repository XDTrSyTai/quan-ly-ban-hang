# Hệ thống Cơ sở dữ liệu Quản lý Bán hàng & Tồn kho (SQL Server / T-SQL)

[![SQL Server](https://img.shields.io/badge/Database-Microsoft%20SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/en-us/sql-server)
[![T-SQL](https://img.shields.io/badge/Language-T--SQL-0078D4)](https://learn.microsoft.com/en-us/sql/t-sql/)
[![Tables](https://img.shields.io/badge/Tables-14%20(3NF)-2EA44F)](#kiến-trúc-cơ-sở-dữ-liệu)
[![Triggers](https://img.shields.io/badge/DML%20Triggers-6%20Set--Based-orange)](#tự-động-hóa-bằng-dml-triggers)

Hệ thống Cơ sở dữ liệu quan hệ **Quản lý Bán hàng & Tồn kho** (`TST_5250`) được thiết kế và triển khai hoàn chỉnh trên **Microsoft SQL Server (T-SQL)**, phục vụ vòng đời nghiệp vụ bán lẻ thiết bị công nghệ từ quản lý danh mục hàng hóa, khách hàng, nhân viên phân quyền, nhà cung cấp, phiếu nhập kho đến đơn hàng, hóa đơn điện tử, khuyến mãi và báo cáo thống kê.

> **Tài liệu tổng hợp chi tiết (dành cho Portfolio / AI):** Xem [NOTE_DU_AN_QUAN_LY_BAN_HANG.md](./NOTE_DU_AN_QUAN_LY_BAN_HANG.md)

---

## Tổng quan quy mô dự án

| Thành phần | Số lượng | Mô tả |
| :--- | :---: | :--- |
| Mã nguồn T-SQL (`TST_5250.sql`) | **1,872 dòng** | Kịch bản đầy đủ từ tạo DB, bảng, ràng buộc, nạp dữ liệu đến truy vấn & kiểm thử |
| Bảng dữ liệu | **14 bảng** | 11 bảng nghiệp vụ cốt lõi + 3 bảng chuẩn hóa địa chỉ 3NF |
| Ràng buộc toàn vẹn | **44 đặt tên** | 29 `CHECK`, 4 `UNIQUE`, 9 `FOREIGN KEY` cascade, 2 `DEFAULT` (+ 3 FK địa chỉ & 14 PK) |
| Dữ liệu mẫu kiểm thử | **162 bản ghi** | Bao phủ đầy đủ kịch bản biên (khách VIP, vượt tồn kho, không xuất HĐĐT, kiêm nhiệm) |
| Truy vấn phân tích & báo cáo | **16 truy vấn** | Doanh thu, sản phẩm bán chạy/tồn đọng, biến động giá nhập–bán, thống kê địa bàn |
| Khối lệnh nghiệp vụ T-SQL | **8 khối lệnh** | Tự sinh mã SP, phân hạng khách hàng, phí ship/giảm giá bậc thang, xử lý vượt tồn |
| Stored Procedures | **8 thủ tục** | Hỗ trợ tham số đầu vào & tham số `OUTPUT` |
| User-Defined Functions | **12 hàm** | 5 Scalar Functions + 7 Inline Table-Valued Functions |
| DML Triggers | **6 triggers** | Đầy đủ `INSERT` / `UPDATE` / `DELETE` cho Bán hàng & Nhập kho (xử lý đa dòng) |

---

## Kiến trúc Cơ sở dữ liệu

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

### Danh sách 14 bảng
- **Khách hàng & Địa chỉ chuẩn hóa (3NF):** `KhachHang`, `Tinh_ThanhPho`, `Quan_Huyen`, `Phuong_Xa`
- **Nhân sự & Phân quyền (M:N):** `NhanVien`, `ChucVu`, `NhanVien_ChucVu`
- **Hàng hóa & Cung ứng:** `SanPham`, `NhaCungCap`, `PhieuNhap`, `ChiTietPhieuNhap`
- **Bán hàng, Hóa đơn & Ưu đãi:** `DonDatHang_HoaDon`, `ChiTietDonHang`, `KhuyenMai`

---

## Điểm nổi bật kỹ thuật

### 1. Toàn vẹn dữ liệu chặt chẽ ở tầng Database
- Kiểm soát định dạng Email (`@gmail.com`, `@yahoo.com`, `@ute.udn.vn`), SĐT 10–11 chữ số bắt đầu bằng `0`, tính duy nhất (`UNIQUE`), độ tuổi tối thiểu 18 tuổi (`DATEADD`).
- Ràng buộc trình tự thời gian giao dịch: `ngayTaoDH < ngayThanhToan < ngayGiaoHang < GETDATE()` (hỗ trợ `NULL` với đơn chưa thanh toán/chưa giao).
- Chuẩn hóa địa chỉ từ chuỗi phẳng sang mô hình phân cấp 3NF và migrate khóa ngoại `maPX` an toàn.

### 2. Stored Procedures & User-Defined Functions
- **Sinh mã tự động có tiền tố:** `fn_TangMaTuDong`, `pr_TangMaTuDong`, `fn_LayMaTuDongTatCaBang` (`KH01`, `NV01`, `NCC01`, `SP25001`, `DHTST01`, `PN52501`).
- **Thống kê & Báo cáo:** `pr_ThongKeSanPhamBanChay` / `fn_ThongKeSanPhamBanChay`, `pr_DoanhThuTheoThang` / `fn_DoanhThuTheoThang`, `pr_ThongKeKhachHangTheoTinhTP` / `fn_ThongKeKhachHangTheoTinhTP`, `pr_ThongKeGiaNhapSanPham` / `fn_ThongKeGiaNhapSanPham`, `pr_ThongKeSoLanMuaHang` / `fn_ThongKeSoLanMuaHang`, `pr_NamDoanhThuLonNhat` (`OUTPUT`) / `fn_NamDoanhThuLonNhat`.
- **Tính toán nghiệp vụ tái sử dụng:** `pr_TinhThanhTien`, `fn_TinhThanhTien`, `fn_TinhTongTienDonHang`, `fn_TinhThanhTienSauKM`, `fn_TongTienThuTheoThangNam`.

### 3. Tự động hóa bằng DML Triggers
Toàn bộ 6 trigger đều được thiết kế theo tư duy **set-based** (hỗ trợ tác động đa dòng, dùng `GROUP BY` và kết hợp `deleted` / `inserted` qua `UNION ALL`), tích hợp kiểm tra chống âm tồn kho kèm `ROLLBACK TRANSACTION`:
- `trg_ChiTietDonHang_Insert` / `Delete` / `Update`: Tự động trừ/hoàn trả/điều chỉnh tồn kho và đồng bộ `donGia` theo `SanPham.donGiaBan`.
- `trg_ChiTietPhieuNhap_Insert` / `Delete` / `Update`: Tự động tăng/giảm/điều chỉnh tồn kho và tự tính lại đơn giá bán theo biên lợi nhuận 30% (`donGiaBan = giaNhap * 1.3`).

---

## Cấu trúc thư mục

```text
quan-ly-ban-hang/
├── TST_5250.sql                       # Toàn bộ mã nguồn CSDL SQL Server (DDL, DML, Queries, SP, Functions, Triggers & Tests)
├── NOTE_DU_AN_QUAN_LY_BAN_HANG.md     # File note tổng hợp chi tiết dự án (dùng cho Portfolio / AI)
├── README.md                          # Tài liệu giới thiệu repository
└── .gitignore                         # Cấu hình bỏ qua file tạm
```

---

## Hướng dẫn chạy dự án

### Cách 1: Sử dụng SQL Server Management Studio (SSMS) hoặc Azure Data Studio
1. Clone repository về máy:
   ```bash
   git clone https://github.com/XDTrSyTai/quan-ly-ban-hang.git
   ```
2. Mở file `TST_5250.sql` trong **SSMS** hoặc **Azure Data Studio**.
3. Đảm bảo CSDL `TST_5250` chưa tồn tại (hoặc xóa bản cũ trước khi chạy lại), sau đó nhấn **Execute (`F5`)**.

### Cách 2: Chạy qua dòng lệnh `sqlcmd`
```bash
sqlcmd -S localhost -E -i TST_5250.sql
```

---

## Tác giả

- **GitHub:** [@XDTrSyTai](https://github.com/XDTrSyTai)
- **Repository:** https://github.com/XDTrSyTai/quan-ly-ban-hang
