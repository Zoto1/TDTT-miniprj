# Báo cáo dự án Git & GitHub

## 1. Tổng quan dự án

Nhóm 1 xây dựng một website tĩnh giới thiệu nhóm và sáu thành viên trong khuôn khổ môn **Tư duy tính toán**. Mỗi thành viên phụ trách một trang HTML riêng và cộng tác thông qua branch, commit, Pull Request, review và merge trên GitHub.

- **Repository:** [Zoto1/TDTT-miniprj](https://github.com/Zoto1/TDTT-miniprj)
- **Công nghệ:** HTML5, CSS3, Git và GitHub

## 2. Đóng góp của thành viên

| Thành viên | Nhiệm vụ | Đóng góp hiện tại | Minh chứng |
| --- | --- | --- | --- |
| Sand (Harvey Huynh) | Task 2, Task 3 — Xây dựng trang cá nhân | Đã xây dựng trang portfolio Sand và thêm ảnh đại diện trên feature branch | [Branch](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-sand), [Commit 42737b7](https://github.com/Zoto1/TDTT-miniprj/commit/42737b77c13c3f1df3751e0d742aa83000910f7a) |
| Thư Lê | Task 2, Task 3, Task 4 — Trang portfolio và merge conflict | Dựng trang portfolio theo Figma (hero, 10 things, Contact), tách CSS/assets, thêm hiệu ứng; cùng Thư Anh tạo và resolve conflict trên tiêu đề `index.html` | [Branch](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-thu-le), [Commit 02e9ead](https://github.com/Zoto1/TDTT-miniprj/commit/02e9eaded0d86ba692e2398a95f591e45100e2ea), [Conflict branch](https://github.com/Zoto1/TDTT-miniprj/tree/merge-conflict-situation), [Resolve 9c1e099](https://github.com/Zoto1/TDTT-miniprj/commit/9c1e09993bcfd4d6489e06a7dad5653ef1205a78) |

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

### 3.3. Trang portfolio cá nhân của Thư Lê

**Công việc đã thực hiện**

- Tạo trang cá nhân tại `members/thu-le.html` từ frame thiết kế Figma `1440x4180`, gồm 3 phần: hero giới thiệu, bảng “10 things you need to know about me” và Contact.
- Tách stylesheet riêng tại `assets/thu-le.css`, dùng font local trong `fonts/` và ảnh/assets Figma trong `TLimages/`; dọn các file trùng ở root.
- Dựng nền texture giấy cho phần “10 things” với lớp phủ xanh `20%` đúng thiết kế Figma.
- Thêm hiệu ứng: chữ About → Melanie Le, ảnh hero tỏa ra từ tâm (star effect), tiêu đề và từng ô “10 things” hiện khi cuộn tới; có hỗ trợ `prefers-reduced-motion`.
- Tham gia Task 4: cùng Thư Anh tạo conflict có chủ đích trên tiêu đề `index.html` tại branch `merge-conflict-situation`, sau đó phối hợp resolve bằng “accept both”.

**Kết quả**

Trang Thư Lê hiển thị đúng bố cục thiết kế trên desktop và mobile, có liên kết về trang chủ nhóm. Conflict trên `index.html` đã được giải quyết; working tree sạch và lịch sử commit thể hiện đóng góp của cả Thư Anh lẫn Thư Lê.

**Minh chứng**

- Feature branch: [`feature/page-thu-le`](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-thu-le)
- Commit: [`5b1e1a4 - add picture page`](https://github.com/Zoto1/TDTT-miniprj/commit/5b1e1a49f0cf75836b610575e8b530ac222517df), [`4a5e655 - page 10 facts you need to know about`](https://github.com/Zoto1/TDTT-miniprj/commit/4a5e6556bd3168113e7f4366c909f005538fa5a0), [`8436fd0 - add contact section`](https://github.com/Zoto1/TDTT-miniprj/commit/8436fd0cedd7aaa4c456048b7987f47f6593d89b), [`b7557e5 - effect for first section`](https://github.com/Zoto1/TDTT-miniprj/commit/b7557e537eaf63f450111db1d61fac4a33063c4b), [`2d1fb02 - add effect for facts section`](https://github.com/Zoto1/TDTT-miniprj/commit/2d1fb024ff888ca859c4f9f2f1a792264018ed0d), [`02e9ead - update file in correct place`](https://github.com/Zoto1/TDTT-miniprj/commit/02e9eaded0d86ba692e2398a95f591e45100e2ea)
- File HTML: [`members/thu-le.html`](https://github.com/Zoto1/TDTT-miniprj/blob/feature/page-thu-le/members/thu-le.html)
- File CSS: [`assets/thu-le.css`](https://github.com/Zoto1/TDTT-miniprj/blob/feature/page-thu-le/assets/thu-le.css)
- Merge conflict branch: [`merge-conflict-situation`](https://github.com/Zoto1/TDTT-miniprj/tree/merge-conflict-situation)
- Commit conflict: [`547191d - student A (Thu-Anh): update tittle in index.html`](https://github.com/Zoto1/TDTT-miniprj/commit/547191d8e48104601907e77925c4244d349b5527), [`09a7cd9 - Student B (Thu Le): update title in index.html`](https://github.com/Zoto1/TDTT-miniprj/commit/09a7cd9ae1bb8ac157d43c6b942f44ff309bebcd)
- Commit resolve: [`9c1e099 - accept both change to solve conflict`](https://github.com/Zoto1/TDTT-miniprj/commit/9c1e09993bcfd4d6489e06a7dad5653ef1205a78)
- Hướng dẫn kịch bản: `docs/MERGE-CONFLICT-GUIDE.md` trên branch `merge-conflict-situation`
