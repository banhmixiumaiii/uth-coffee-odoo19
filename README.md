# Odoo Community UTH Coffee

Module quản lý quán cà phê tích hợp bán hàng POS, gọi món qua QR, quản lý nguyên vật liệu, mua hàng và báo cáo. Bản bàn giao **19.0.3.1.0** đã kiểm trên Odoo Community 19, PostgreSQL 16, Caddy 2.11.9 và Tailscale 1.106.4.

| Thư mục | Nội dung |
| --- | --- |
| `01_Bao_cao` | Thư mục trống để bổ sung báo cáo tổng thể Word. |
| `02_Ma_nguon` | Module cài đặt `uth_coffee_management`. |
| `03_Huong_dan` | Cài đặt, sử dụng, vận hành QR, sao lưu, phục hồi và rollback. |
| `04_Kiem_thu` | 30 ca chính thức, hồ sơ QR cố định, đổi số bàn, đồng bộ POS, log và ảnh tham chiếu. |
| `05_QR_Code` | 24 PNG bàn và một PNG chung, HTML tổng hợp và danh sách đối chiếu. |

Bắt đầu với [cài đặt và phục hồi](03_Huong_dan/CAI_DAT_VA_PHUC_HOI.md). Xem [hướng dẫn theo vai trò](03_Huong_dan/SU_DUNG_THEO_VAI_TRO.md), [kết quả kiểm thử](04_Kiem_thu/TEST_RESULTS.md) và [bộ QR để sử dụng hoặc in](05_QR_Code/index.html). Các đường dẫn tới hình và log trong bản sao hồ sơ đã được cập nhật theo vị trí mới.

Bộ tài liệu không kèm database, khóa xác thực hoặc báo cáo làm việc nội bộ.


## Database backups

The MAIN ZIP and restore guide are in [07_Database_Backup](07_Database_Backup/). See [BACKUP_INFO.md](07_Database_Backup/BACKUP_INFO.md) for checksum and validation limits. The QA ZIP is pending because its filestore path has not been confirmed. Do not put backup archives, dumps, or filestore in GitHub; ignore rules are included. Restore trials must use an isolated environment after separate confirmation.
