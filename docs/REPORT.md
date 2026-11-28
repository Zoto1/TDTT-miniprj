# Báo cáo dự án Git & GitHub

## 1. Tổng quan dự án

Nhóm 1 xây dựng một website tĩnh giới thiệu nhóm và sáu thành viên trong khuôn khổ môn **Tư duy tính toán**. Mỗi thành viên phụ trách một trang HTML riêng và cộng tác thông qua branch, commit, Pull Request, review và merge trên GitHub.

- **Repository:** [Zoto1/TDTT-miniprj](https://github.com/Zoto1/TDTT-miniprj)
- **Công nghệ:** HTML5, CSS3, Git và GitHub

## 2. Đóng góp của thành viên

| Thành viên | Nhiệm vụ | Đóng góp hiện tại | Minh chứng |
| --- | --- | --- | --- |
| Sand (Harvey Huynh) | Xây dựng trang cá nhân | Đã xây dựng trang portfolio Sand và thêm ảnh đại diện trên feature branch | [Branch](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-sand), [Commit 42737b7](https://github.com/Zoto1/TDTT-miniprj/commit/42737b77c13c3f1df3751e0d742aa83000910f7a) |

| Nguyễn Hiếu Thiện (25127504) | Xây dựng trang cá nhân và thực hành Git Revert | Hoàn thành trang portfolio, thiết kế responsive, tích hợp Dark/Light Mode, thực hiện Pull Request và tạo commit lỗi cho Task 5 | [Branch](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-thien), [PR #14](https://github.com/Zoto1/TDTT-miniprj/pull/14), [Commit a26a042](https://github.com/Zoto1/TDTT-miniprj/commit/a26a042) |

> Các thành viên khác bổ sung hàng đóng góp của mình vào bảng trên.

## 3. Thực hiện và minh chứng

### 3.1. Trang portfolio cá nhân của Sand

**Công việc đã thực hiện**

- Tạo trang cá nhân tại `members/sand.html` bằng HTML và CSS thuần.
- Thiết kế giao diện responsive dựa trên phong cách academic portfolio.
- Bổ sung phần giới thiệu, lĩnh vực quan tâm, coursework và thông tin liên hệ.
- Thêm ảnh đại diện tại `assets/sand-avatar.jpg`.
- Thêm liên kết đến trang chủ nhóm, FIT-HCMUS, LinkedIn, GitHub và Discord.
- Sử dụng font Playfair Display và Lora cùng bảng màu tối olive.

**Kết quả**

Trang Sand hiển thị nội dung portfolio cá nhân, hoạt động trên màn hình máy tính và thiết bị di động, đồng thời có liên kết quay về trang chủ nhóm.

**Minh chứng**

- Feature branch: [`feature/page-sand`](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-sand)
- Commit: [`42737b7 - add sand portfolio page`](https://github.com/Zoto1/TDTT-miniprj/commit/42737b77c13c3f1df3751e0d742aa83000910f7a)
- File HTML: [`members/sand.html`](https://github.com/Zoto1/TDTT-miniprj/blob/feature/page-sand/members/sand.html)
- Ảnh đại diện: [`assets/sand-avatar.jpg`](https://github.com/Zoto1/TDTT-miniprj/blob/feature/page-sand/assets/sand-avatar.jpg)

### 3.2. Trang portfolio cá nhân của Nguyễn Hiếu Thiện

- **Họ và tên:** Nguyễn Hiếu Thiện
- **MSSV:** 25127504
- **Lớp:** 25C07
- **GitHub:** thienguyen0302-art

**Công việc đã thực hiện**

- Cấu hình thông tin Git cá nhân và clone repository của nhóm.
- Tạo và làm việc trên branch `feature/page-thien`.
- Xây dựng trang cá nhân tại `members/thien.html` bằng HTML5 và CSS3.
- Thiết kế giao diện riêng tại `assets/thien.css`.
- Trình bày nội dung bằng tiếng Anh, bao gồm thông tin cá nhân, kỹ năng, vai trò trong dự án, sở thích và mục tiêu.
- Thiết kế giao diện responsive, sử dụng các khối nội dung bo góc.
- Đồng bộ màu sắc và font chữ với trang chủ của nhóm.
- Tích hợp chức năng chuyển đổi Light Mode và Dark Mode thông qua JavaScript dùng chung.
- Bổ sung ảnh đại diện và các liên kết GitHub, Email, Facebook.
- Thực hiện commit, push, Pull Request và nhận review từ thành viên khác.

**Lịch sử commit**

| Commit | Nội dung |
| --- | --- |
| `0481870` | Add personal profile page structure |
| `1521667` | Translate profile to English and add project contributions |
| `4050f1a` | Design responsive portfolio with consistent theme and typography |
| `2a342d8` | Refine profile identity and add contact links |
| `3bd8c40` | Revert "Add Hieu Thien's personal portfolio page" |
| `1164ea2` | Khôi phục trang cá nhân bằng cách hoàn tác commit Revert |
| `a26a042` | Introduce broken navigation link for revert exercise |

**Quá trình thực hiện Pull Request**

- PR #11: Đưa trang portfolio cá nhân vào branch main.
- PR #12: Hoàn tác thay đổi từ PR #11, có nhận xét của thành viên khác trước khi merge.
- PR #14: Khôi phục trang portfolio và merge vào main.

**Kết quả**

Hoàn thành trang portfolio cá nhân với nội dung tiếng Anh, giao diện responsive và chức năng chuyển đổi chế độ sáng/tối. Trang cá nhân đã được tích hợp vào branch main thông qua Pull Request #14.

**Minh chứng**

- Feature branch: [`feature/page-thien`](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-thien)
- Branch thực hành: [`exercise/broken-navigation`](https://github.com/Zoto1/TDTT-miniprj/tree/exercise/broken-navigation)
- Pull Request ban đầu: [PR #11](https://github.com/Zoto1/TDTT-miniprj/pull/11)
- Pull Request Revert: [PR #12](https://github.com/Zoto1/TDTT-miniprj/pull/12)
- Pull Request khôi phục: [PR #14](https://github.com/Zoto1/TDTT-miniprj/pull/14)
- Commit tạo liên kết lỗi: [`a26a042`](https://github.com/Zoto1/TDTT-miniprj/commit/a26a042)
- File HTML: [`members/thien.html`](https://github.com/Zoto1/TDTT-miniprj/blob/main/members/thien.html)
- File CSS: [`assets/thien.css`](https://github.com/Zoto1/TDTT-miniprj/blob/main/assets/thien.css)

#### Hình ảnh minh chứng

**Hình 1. Cấu hình Git cá nhân**

![Cấu hình Git cá nhân](images/thien-git-config.png)

**Hình 2. Lịch sử commit**

![Lịch sử commit](images/thien-commits.png)

**Hình 3. Nhận xét và merge PR #12**

![Nhận xét và merge PR #12](images/thien-pr12-revert.png)

**Hình 4. Merge PR #14**

![Merge PR #14](images/thien-pr-merged.png)

**Hình 5. Giao diện Dark Mode**

![Giao diện Dark Mode](images/thien-dark-mode.png)

**Hình 6. Giao diện Light Mode**

![Giao diện Light Mode](images/thien-light-mode.png)
