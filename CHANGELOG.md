# Changelog

Mọi thay đổi đáng chú ý của dự án được ghi tại đây, theo từng phiên bản.

## [1.0.0] - 2026-11-29

### Added

- Trang chủ nhóm `index.html` với điều hướng chung, CSS dùng chung và ảnh giao diện (PR #1, #5).
- Sáu trang cá nhân trong `members/`: Khánh, Zt, Sand, Thư Anh, Thư Lê, Thiện (PR #2, #4, #7, #11, #13).
- Chế độ sáng/tối cho trang chủ và trang của Thiện.
- Báo cáo `docs/REPORT.md` cùng ảnh minh chứng trong `docs/images/` (PR #8, #9, #10, #16).
- `README.md` (giới thiệu và cách chạy), `.gitignore` và `CHANGELOG.md`.
- Thiết kế mới cho trang `members/zt.html` và `assets/zt.css`.

### Fixed

- Khôi phục trang của Thiện sau lần revert thử nghiệm (PR #12, #14).
- Sửa liên kết điều hướng hỏng `../index-typo.html` trong `members/thien.html` sau bài tập revert (PR #17, đang chờ merge).

### Changed

- Giải quyết xung đột merge trên tiêu đề `index.html` bằng cách giữ cả hai thay đổi (nhánh `merge-conflict-situation`).
- Thực hành `git revert` với commit điều hướng lỗi `a26a042`, revert bằng `86f43a4` (PR #15).
