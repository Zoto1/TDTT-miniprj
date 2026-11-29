# Báo cáo dự án Git & GitHub

## 1. Tổng quan dự án

Nhóm 1 xây dựng một website tĩnh giới thiệu nhóm và sáu thành viên trong khuôn khổ môn **Tư duy tính toán**. Mỗi thành viên phụ trách một trang HTML riêng và cộng tác thông qua branch, commit, Pull Request, review và merge trên GitHub.

- **Repository:** [Zoto1/TDTT-miniprj](https://github.com/Zoto1/TDTT-miniprj)
- **Công nghệ:** HTML5, CSS3, Git và GitHub

## 2. Đóng góp của thành viên

| Thành viên | Nhiệm vụ | Đóng góp hiện tại | Minh chứng |
| --- | --- | --- | --- |
| Sand (Harvey Huynh) | Task 2, Task 3 — Xây dựng trang cá nhân | Đã xây dựng trang portfolio Sand và thêm ảnh đại diện trên feature branch | [Branch](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-sand), [Commit 42737b7](https://github.com/Zoto1/TDTT-miniprj/commit/42737b77c13c3f1df3751e0d742aa83000910f7a) |
| Huy Khánh (`@DrakyNeUwU`) | Xây dựng trang chủ `index.html`, điều hướng chung và trang cá nhân `members/khanh.html` | Hoàn thiện trang chủ Nhóm 1 (kèm dark/light theme, ảnh nhóm, thẻ 6 thành viên, phần đồ án chung) và trang portfolio cá nhân tích hợp CV cùng hiệu ứng chuyển cảnh mượt | [PR #5](https://github.com/Zoto1/TDTT-miniprj/pull/5), [PR #6](https://github.com/Zoto1/TDTT-miniprj/pull/6), [Commit bd8907b](https://github.com/Zoto1/TDTT-miniprj/commit/bd8907b9cd05af73a67c489e40bba2397d93c699), [Commit 88e987e](https://github.com/Zoto1/TDTT-miniprj/commit/88e987e1bc2a4c2fe7caeda9b2d15b95693f46fb) |
| Thư Lê | Task 2, Task 3, Task 4 — Trang portfolio và merge conflict | Dựng trang portfolio theo Figma (hero, 10 things, Contact), tách CSS/assets, thêm hiệu ứng; cùng Thư Anh tạo và resolve conflict trên tiêu đề `index.html` | [Branch](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-thu-le), [Commit 02e9ead](https://github.com/Zoto1/TDTT-miniprj/commit/02e9eaded0d86ba692e2398a95f591e45100e2ea), [Conflict branch](https://github.com/Zoto1/TDTT-miniprj/tree/merge-conflict-situation), [Resolve 9c1e099](https://github.com/Zoto1/TDTT-miniprj/commit/9c1e09993bcfd4d6489e06a7dad5653ef1205a78) |
| Nguyễn Hiếu Thiện (25127504) | Xây dựng trang cá nhân và thực hành Git Revert | Hoàn thành trang portfolio, thiết kế responsive, tích hợp Dark/Light Mode, thực hiện Pull Request và tạo commit lỗi cho Task 5 | [Branch](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-thien), [PR #14](https://github.com/Zoto1/TDTT-miniprj/pull/14), [Commit a26a042](https://github.com/Zoto1/TDTT-miniprj/commit/a26a042) |
| Nguyễn Minh Nhật (25127446, `@Zoto1`) | Task 1, Task 2, Task 3 — Khởi tạo repository, trang cá nhân và review PR | Khởi tạo cấu trúc thư mục dự án, xây dựng trang portfolio `members/zt.html` (HTML/CSS thuần), thiết kế lại giao diện trên branch riêng và review các PR #5, #7, #8 | [PR #4](https://github.com/Zoto1/TDTT-miniprj/pull/4), [Commit c5a1d28](https://github.com/Zoto1/TDTT-miniprj/commit/c5a1d28cfc2c0f7762e15a3e2248a9a821836eb2), [Branch](https://github.com/Zoto1/TDTT-miniprj/tree/zt-editor-porfolio) |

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

### 3.2. Trang cá nhân của Thư Anh

Trang cá nhân giới thiệu Thư Anh, sinh viên năm hai ngành Công nghệ thông tin tại Trường Đại học Khoa học Tự nhiên. Nội dung đi từ phần giới thiệu với hình minh họa chú cáo đến tám sở thích, mục tiêu học tập, hành trình phát triển và thông tin liên hệ.

**Công việc đã thực hiện**

- Tạo `members/thu-anh.html` trên nhánh `feature/page-thu-anh`. Xây dựng các phần nội dung bằng HTML và định dạng giao diện bằng CSS trong cùng tệp.
- Dựng tám thẻ sở thích bằng CSS Grid. Lưới chuyển từ bốn cột xuống hai hoặc một cột tùy chiều rộng màn hình.
- Thêm ảnh xem trước khi rê chuột trên thiết bị hỗ trợ thao tác này. Điều chỉnh khung theo hình dạng của từng ảnh, chẳng hạn dùng khung tròn cho ảnh chiêm tinh.
- Gom 13 tệp PNG vào `members/thuanh_images/`, gồm hình chú cáo, hình cây, tám ảnh sở thích và ba biểu tượng liên hệ. Cập nhật đường dẫn tương đối trong HTML để tải các ảnh từ thư mục này.
- Dùng các thẻ có hình cây để trình bày bốn định hướng phát triển trong mục “Little by little, day by day”.
- Thêm liên kết Facebook, Instagram và nút đóng mở thông tin điện thoại. JavaScript cập nhật `aria-expanded` theo trạng thái của nút.

**Kết quả**

Bố cục thích ứng với màn hình rộng và hẹp. Người xem có thể xem ảnh minh họa của từng sở thích và mở thông tin liên hệ ngay trên trang. Trang chủ nhóm đặt liên kết đến hồ sơ dưới tên **Thư Nguyễn**.

**Minh chứng**

**Nhánh và tệp dự án**

- [Nhánh `feature/page-thu-anh`](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-thu-anh) và [lịch sử commit](https://github.com/Zoto1/TDTT-miniprj/commits/feature/page-thu-anh/).
- [Tệp `members/thu-anh.html`](https://github.com/Zoto1/TDTT-miniprj/blob/e75a878ba3213ce3f29dd142cda4b691d824076a/members/thu-anh.html).
- [Thư mục ảnh `members/thuanh_images/`](https://github.com/Zoto1/TDTT-miniprj/tree/e75a878ba3213ce3f29dd142cda4b691d824076a/members/thuanh_images).
- [Liên kết đến hồ sơ từ thẻ thành viên trong `index.html`](https://github.com/Zoto1/TDTT-miniprj/blob/d8d43e3/index.html#L71-L79).

**Các commit tiêu biểu**

| Thay đổi | Commit |
| --- | --- |
| Tạo trang cá nhân | [`17e1086`](https://github.com/Zoto1/TDTT-miniprj/commit/17e10865b48ebb18a5cc7d599e53b705812c3ea8) |
| Cập nhật HTML và CSS | [`0b98c5f`](https://github.com/Zoto1/TDTT-miniprj/commit/0b98c5fb294e0649d3ef0bb32b2bfdad08bdeb8a) |
| Hoàn thiện hồ sơ, thêm ảnh tương tác và tổ chức thư mục ảnh | [`99e84ff`](https://github.com/Zoto1/TDTT-miniprj/commit/99e84ffa3b585e1967546beaa4f91f16fa033f98) |
| Tinh chỉnh khung ảnh xem trước | [`e75a878`](https://github.com/Zoto1/TDTT-miniprj/commit/e75a878ba3213ce3f29dd142cda4b691d824076a) |

### 3.3. Thực hành xử lý xung đột Git của Thư Anh và Thư Lê

Hai thành viên thực hành trên nhánh `merge-conflict-situation`. Commit `5639944` của Thư Lê cập nhật README ở giai đoạn chuẩn bị. Tình huống xung đột xảy ra khi cả hai sửa cùng dòng tiêu đề chính trong `index.html`.

1. Hai thành viên lấy thông tin mới từ remote bằng `git fetch origin` và kiểm tra mốc `origin/main` bằng `git rev-parse origin/main`. Commit `5ba0248` ghi lại lần hợp nhất nhánh thực hành trước khi sửa tiêu đề. [Ảnh của Thư Anh](images/commits/thu-anh0.png), [ảnh của Thư Lê](images/commits/thu-le0.png), [commit hợp nhất](images/git_history/commit_thuanh.png).
2. Thư Anh đổi tiêu đề thành “Chúng mình là Nhóm 1 — phiên bản Thư Anh”, tạo commit `547191d` và đẩy thành công lên nhánh chung. Thư Lê sửa cùng dòng thành phiên bản mang tên mình trong commit cục bộ `09a7cd9`. Khi Thư Lê đẩy lên, Git từ chối với thông báo `fetch first` vì nhánh trên remote đã có commit của Thư Anh. [Ảnh Thư Anh đẩy commit](images/commits/thu-anh1.png), [ảnh Git từ chối lượt đẩy của Thư Lê](images/commits/thu-le2.png).
3. Khi Thư Lê chạy `git pull`, Git báo hai nhánh đã phân kỳ và yêu cầu chọn cách tích hợp. Trong lần hợp nhất, VS Code hiển thị bản của Thư Lê ở mục **Current Change** và bản của Thư Anh ở mục **Incoming Change**. Thư Lê chọn **Accept Both Changes** để giữ cả hai dòng tiêu đề. [Ảnh thông báo phân kỳ](images/commits/thu-le3a.png), [ảnh xung đột trong VS Code](images/commits/thu-le3b.png), [ảnh sau khi giữ cả hai thay đổi](images/commits/thu-le3c.png).
4. Commit hợp nhất `9c1e099` nối hai commit `09a7cd9` và `547191d` và đã có trên nhánh thực hành của remote. Git ghi lại cả hai dòng tiêu đề trong `index.html`. [Ảnh lịch sử Git](images/commits/thu-le4.png), [ảnh commit của Thư Lê](images/git_history/commit_thule.png), [ảnh diff sau khi hợp nhất](images/git_history/commit.png).

Lần thực hành cho thấy Git từ chối lượt đẩy khi remote có commit mà nhánh cục bộ chưa tích hợp. Xung đột nội dung xuất hiện ở bước hợp nhất vì cả hai thay đổi chồng lên cùng một dòng. Kết quả minh họa cách giữ cả hai thay đổi, đồng thời để lại hai thẻ `<h1>` dùng chung `id="site-title"`. Nếu dùng kết quả này cho trang chủ chính thức, có thể gộp nội dung vào một tiêu đề để bảo đảm ID duy nhất.

**Minh chứng trên GitHub**

- [Nhánh thực hành `merge-conflict-situation`](https://github.com/Zoto1/TDTT-miniprj/tree/merge-conflict-situation) và [lịch sử commit của nhánh](https://github.com/Zoto1/TDTT-miniprj/commits/merge-conflict-situation/).
- Hai thay đổi ở cùng dòng tiêu đề. [Commit `547191d` của Thư Anh](https://github.com/Zoto1/TDTT-miniprj/commit/547191d8e48104601907e77925c4244d349b5527), [commit `09a7cd9` của Thư Lê](https://github.com/Zoto1/TDTT-miniprj/commit/09a7cd9ae1bb8ac157d43c6b942f44ff309bebcd).
- Kết quả hợp nhất hai thay đổi. [Commit `9c1e099`](https://github.com/Zoto1/TDTT-miniprj/commit/9c1e09993bcfd4d6489e06a7dad5653ef1205a78), [tệp `index.html` sau hợp nhất](https://github.com/Zoto1/TDTT-miniprj/blob/9c1e09993bcfd4d6489e06a7dad5653ef1205a78/index.html#L31-L39).
### 3.2. Trang chủ nhóm và trang portfolio cá nhân của Huy Khánh

**Công việc đã thực hiện**

- Xây dựng trang chủ nhóm tại `index.html`, stylesheet dùng chung `assets/style.css` và bộ chuyển đổi sáng/tối `assets/theme.js` (lưu trạng thái bằng `localStorage`).
- Thiết kế phần mở đầu với ảnh họp nhóm thật, lưới 6 thẻ thành viên liên kết trực tiếp đến 6 trang trong `members/`, phần câu chuyện nhóm (3 bước phát triển) và phần giới thiệu đồ án chung *Trợ lý lập kế hoạch du lịch ảo (Travel Planning Virtual Assistant)*.
- Xây dựng trang cá nhân tại `members/khanh.html` cùng `assets/khanh.css`, `assets/khanh.js` thuần HTML/CSS/Vanilla JS: bố cục sidebar trái cố định (chuyển thành topbar/drawer gọn trên điện thoại), tích hợp CV PDF tại `assets/docs/CV_NguyenHuyKhanh.pdf`, giới thiệu dự án nhóm, kỹ năng theo 3 nhóm, thông tin liên hệ và thanh điều hướng giữa 6 thành viên.
- Bổ sung hiệu ứng chuyển cảnh Fixed Stage kết hợp `clip-path` mượt theo cuộn chuột trên desktop (`>= 960px`), tự động trả về luồng cuộn bình thường trên thiết bị di động và chế độ giảm chuyển động (`prefers-reduced-motion`).
- Thực hiện tách nhánh riêng cho từng phần việc (`feature/homepage-nav-review`, `feature/page-khanh-review`, `docs/report-khanh-contribution`) và gửi Pull Request vào `main`.

**Kết quả**

- Trang chủ `index.html` đã được merge vào `main` qua PR #5, hiển thị đầy đủ 6 thành viên, hỗ trợ giao diện sáng/tối và hiển thị gọn trên cả desktop (`1440px`) lẫn mobile (`390px`).
- Trang cá nhân `members/khanh.html` (PR #6) hoạt động ổn định, không lỗi console, liên kết chéo đầy đủ về trang chủ và các thành viên khác trong nhóm.

**Minh chứng**

- Feature branches: [`feature/homepage-nav-review`](https://github.com/Zoto1/TDTT-miniprj/tree/feature/homepage-nav-review), [`feature/page-khanh-review`](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-khanh-review)
- Pull Requests: [PR #5 (Merged — Trang chủ & CSS dùng chung)](https://github.com/Zoto1/TDTT-miniprj/pull/5), [PR #6 (Open — Trang cá nhân Huy Khánh)](https://github.com/Zoto1/TDTT-miniprj/pull/6)
- Commits tiêu biểu:
  - [`eb4fd61 - Use real group Discord call screenshot as homepage hero cover`](https://github.com/Zoto1/TDTT-miniprj/commit/eb4fd61)
  - [`bbc037a - Refine homepage hero clarity, readable member cards, team story timeline, and project showcase`](https://github.com/Zoto1/TDTT-miniprj/commit/bbc037a)
  - [`bd8907b - Keep mobile homepage header nav on single row with anchored theme toggle`](https://github.com/Zoto1/TDTT-miniprj/commit/bd8907b9cd05af73a67c489e40bba2397d93c699)
  - [`b2aa106 - Remove Hero top-right CTA and add Fixed Stage scrubbed clip-path scroll transitions`](https://github.com/Zoto1/TDTT-miniprj/commit/b2aa106)
  - [`88e987e - Focus course version of khanh.html on Group 1 project and concise About section`](https://github.com/Zoto1/TDTT-miniprj/commit/88e987e1bc2a4c2fe7caeda9b2d15b95693f46fb)
- File chính: [`index.html`](https://github.com/Zoto1/TDTT-miniprj/blob/main/index.html), [`assets/style.css`](https://github.com/Zoto1/TDTT-miniprj/blob/main/assets/style.css), [`members/khanh.html`](https://github.com/Zoto1/TDTT-miniprj/blob/feature/page-khanh-review/members/khanh.html)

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

### 3.4. Trang portfolio cá nhân của Nguyễn Hiếu Thiện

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


### 3.5. Trang portfolio cá nhân của Nguyễn Minh Nhật (Zt)

- **Họ và tên:** Nguyễn Minh Nhật
- **MSSV:** 25127446
- **GitHub:** Zoto1

**Công việc đã thực hiện**

- Khởi tạo cấu trúc thư mục ban đầu của dự án (`Init Tree folder`).
- Tạo và làm việc trên branch `feature/page-zt`.
- Xây dựng trang cá nhân tại `members/zt.html` bằng HTML và CSS thuần: giới thiệu bản thân, lĩnh vực quan tâm, đồ án Travel Assistant và liên kết mạng xã hội.
- Thêm gạch chân khi rê chuột hoặc focus bàn phím vào các liên kết điều hướng.
- Mở Pull Request #4 để đưa trang vào `main`.
- Review và để lại nhận xét ở PR #5 (trang chủ), PR #7 (trang Sand) và PR #8 (báo cáo của Sand).
- Tạo branch `zt-editor-porfolio` để thiết kế lại giao diện trang cá nhân: chuyển theme sáng/tối có hiệu ứng, tự lưu lựa chọn, font lưu sẵn trong `fonts/` và một hiệu ứng tương tác nhỏ.
- Viết `README.md` (có hướng dẫn chạy) và `CHANGELOG.md` cho nhóm.

**Lịch sử commit**

| Commit | Nội dung |
| --- | --- |
| [`e24dc6d`](https://github.com/Zoto1/TDTT-miniprj/commit/e24dc6d014b5465da8f42a290750287e6795cb8d) | Init Tree folder |
| [`c5a1d28`](https://github.com/Zoto1/TDTT-miniprj/commit/c5a1d28cfc2c0f7762e15a3e2248a9a821836eb2) | Add Zt introduction |
| [`785f52c`](https://github.com/Zoto1/TDTT-miniprj/commit/785f52c31ff7904892c57641941b845cbf1cb57c) | Preserve shared project files |
| [`81479f3`](https://github.com/Zoto1/TDTT-miniprj/commit/81479f3) | Edit zoto porfolito (branch `zt-editor-porfolio`) |

**Kết quả**

Trang `members/zt.html` đã được merge vào `main` qua PR #4. Bản thiết kế lại nằm trên branch `zt-editor-porfolio` và chưa được merge vào `main` tại thời điểm viết báo cáo.

**Minh chứng**

- Feature branch: [`feature/page-zt`](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-zt)
- Pull Request: [PR #4 — Add HCMUS student portfolio](https://github.com/Zoto1/TDTT-miniprj/pull/4)
- Nhận xét review: [PR #5](https://github.com/Zoto1/TDTT-miniprj/pull/5#issuecomment-7235781166), [PR #7](https://github.com/Zoto1/TDTT-miniprj/pull/7#issuecomment-7235764618), [PR #8](https://github.com/Zoto1/TDTT-miniprj/pull/8#issuecomment-7235803051)
- Branch thiết kế lại: [`zt-editor-porfolio`](https://github.com/Zoto1/TDTT-miniprj/tree/zt-editor-porfolio)

#### Hình ảnh minh chứng

**Hình 1. Commit và push branch `zt-editor-porfolio` lên GitHub**

![Commit và push branch zt-editor-porfolio](images/zt-commit-push.png)

**Hình 2. Chuyển sang branch `docs/report-zt` để viết báo cáo**

![Chuyển sang branch docs/report-zt](images/zt-switch-branch.png)

#### Kết quả lệnh Git

Các lệnh dưới đây được chạy trên repository và dán lại nguyên văn kết quả.

**Commit của Zt trên `main`:** `git log origin/main --author="Zoto1" --no-merges --format='%h %ad %an %s' --date=short`

```text
785f52c 2026-11-27 Zoto1 Preserve shared project files
c5a1d28 2026-11-27 Zoto1 Add Zt introduction
e24dc6d 2026-11-25 Zoto1 Init Tree folder
```

**Branch của Zt trên remote:** `git branch -r | grep -i zt`

```text
  origin/feature/page-zt
  origin/zt-editor-porfolio
```

**Trạng thái PR #4:** `gh pr view 4 --json number,title,state,headRefName,baseRefName,mergedAt`

```text
#4 Add HCMUS student portfolio | MERGED | feature/page-zt -> main | merged 2026-11-27T11:02:19Z
```

**Commit mới nhất trên `zt-editor-porfolio`:** `git log zt-editor-porfolio --format='%h %ad %s' --date=short -1`

```text
81479f3 2026-11-29 Edit zoto porfolito
```
