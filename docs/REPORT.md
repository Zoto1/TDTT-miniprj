# Báo cáo dự án Git & GitHub

## 1. Tổng quan dự án

Nhóm 1 xây dựng một website tĩnh giới thiệu nhóm và sáu thành viên trong khuôn khổ môn **Tư duy tính toán**. Mỗi thành viên phụ trách một trang HTML riêng và cộng tác thông qua branch, commit, Pull Request, review và merge trên GitHub.

- **Repository:** [Zoto1/TDTT-miniprj](https://github.com/Zoto1/TDTT-miniprj)
- **Công nghệ:** HTML5, CSS3, Git và GitHub

## 2. Đóng góp của thành viên

| Thành viên | Nhiệm vụ | Đóng góp hiện tại | Minh chứng |
| --- | --- | --- | --- |
| Sand (Harvey Huynh) | Xây dựng trang cá nhân | Đã xây dựng trang portfolio Sand và thêm ảnh đại diện trên feature branch | [Branch](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-sand), [Commit 42737b7](https://github.com/Zoto1/TDTT-miniprj/commit/42737b77c13c3f1df3751e0d742aa83000910f7a) |
| Thư Anh (Thư Nguyễn trên trang chủ) | Xây dựng trang cá nhân và thực hành xung đột Git | Xây dựng hồ sơ cá nhân, thêm ảnh tương tác cho phần sở thích và đưa thay đổi tiêu đề trang chủ lên nhánh thực hành | `17e1086`, `99e84ff`, `e75a878`, `547191d` |
| Thư Lê | Thực hành xử lý xung đột Git | Sửa tiêu đề trang chủ và hợp nhất hai phiên bản tiêu đề trên nhánh thực hành | `09a7cd9`, `9c1e099` |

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

Trang cá nhân giới thiệu Thư Anh, sinh viên năm hai ngành Công nghệ thông tin tại Trường Đại học Khoa học Tự nhiên. Người xem có thể mở hồ sơ từ thẻ **Thư Nguyễn** trên trang chủ nhóm.

**Nội dung trang**

| Phần | Nội dung và tương tác |
| --- | --- |
| Giới thiệu | Chia sẻ niềm yêu thích khám phá điều mới và lắng nghe những góc nhìn khác nhau, kèm hình minh họa chú cáo. |
| Sở thích | Tám thẻ, từ đọc sách, xem phim và nghe nhạc đến AI và công nghệ. Ảnh minh họa hiện khi rê chuột lên từng thẻ. |
| Mục tiêu học tập | Chia sẻ mong muốn mở rộng hiểu biết và tiến bộ từng ngày theo nhịp riêng. |
| Hành trình phát triển | Mục “Little by little, day by day” trình bày bốn định hướng cá nhân bằng các thẻ có hình cây. |
| Liên hệ | Có nút mở Facebook, Instagram và thông tin điện thoại. |

**Kết quả**

Bố cục điều chỉnh theo chiều rộng màn hình. Khung xem trước thay đổi theo hình dáng của ảnh minh họa, chẳng hạn khung tròn cho ảnh ở thẻ chiêm tinh.

#### 3.2.1. Minh chứng trang cá nhân Thư Anh

**Nhánh**

- [Nhánh `feature/page-thu-anh`](https://github.com/Zoto1/TDTT-miniprj/tree/feature/page-thu-anh) và [lịch sử commit trên nhánh](https://github.com/Zoto1/TDTT-miniprj/commits/feature/page-thu-anh/).

**Tệp và thư mục**

- [Tệp `members/thu-anh.html`](https://github.com/Zoto1/TDTT-miniprj/blob/e75a878ba3213ce3f29dd142cda4b691d824076a/members/thu-anh.html)
- Thư mục `members/thuanh_images/` chứa 13 tệp PNG, gồm hình chú cáo, tám ảnh sở thích, hình cây và ba biểu tượng liên hệ. [Xem thư mục ảnh trên GitHub](https://github.com/Zoto1/TDTT-miniprj/tree/e75a878ba3213ce3f29dd142cda4b691d824076a/members/thuanh_images)
- Một số tệp ảnh tiêu biểu được sử dụng trực tiếp trong trang. [Hình chú cáo ở phần giới thiệu](https://github.com/Zoto1/TDTT-miniprj/blob/e75a878ba3213ce3f29dd142cda4b691d824076a/members/thuanh_images/fox.png), [ảnh xem trước của sở thích đọc sách](https://github.com/Zoto1/TDTT-miniprj/blob/e75a878ba3213ce3f29dd142cda4b691d824076a/members/thuanh_images/book.png), [hình cây ở phần hành trình phát triển](https://github.com/Zoto1/TDTT-miniprj/blob/e75a878ba3213ce3f29dd142cda4b691d824076a/members/thuanh_images/tree.png)
- Trang chủ nhóm liên kết đến hồ sơ Thư Anh từ thẻ thành viên Thư Nguyễn. [Xem đoạn mã liên kết trong `index.html`](https://github.com/Zoto1/TDTT-miniprj/blob/d8d43e3/index.html#L71-L79)

**Commit**

- [Commit `17e1086` tạo trang cá nhân](https://github.com/Zoto1/TDTT-miniprj/commit/17e10865b48ebb18a5cc7d599e53b705812c3ea8)
- [Commit `0b98c5f` cập nhật trang cá nhân](https://github.com/Zoto1/TDTT-miniprj/commit/0b98c5fb294e0649d3ef0bb32b2bfdad08bdeb8a)
- [Commit `99e84ff` hoàn thiện hồ sơ và thêm ảnh tương tác](https://github.com/Zoto1/TDTT-miniprj/commit/99e84ffa3b585e1967546beaa4f91f16fa033f98)
- [Commit `e75a878` tinh chỉnh bố cục ảnh xem trước](https://github.com/Zoto1/TDTT-miniprj/commit/e75a878ba3213ce3f29dd142cda4b691d824076a)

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
