# Nhóm 1 — Website giới thiệu nhóm

Website tĩnh giới thiệu **Nhóm 1** và sáu thành viên, thực hiện trong môn **Tư duy tính toán** (HCMUS). Chủ đề chung của nhóm là *Trợ lý lập kế hoạch du lịch ảo*. Mỗi thành viên phụ trách một trang cá nhân, cả nhóm cộng tác bằng Git và GitHub (branch, Pull Request, review, merge).

## Team Members

| Thành viên | MSSV | GitHub | Trang cá nhân |
|---|---|---|---|
| Huy Khánh | _(điền MSSV)_ | [@DrakyNeUwU](https://github.com/DrakyNeUwU) | [members/khanh.html](members/khanh.html) |
| Nguyễn Minh Nhật (Zt) | 25127446 | [@Zoto1](https://github.com/Zoto1) | [members/zt.html](members/zt.html) |
| Sand (Harvey Huynh) | _(điền MSSV)_ | [@sand012](https://github.com/sand012) | [members/sand.html](members/sand.html) |
| Thư Lê | _(điền MSSV)_ | [@thhuule](https://github.com/thhuule) | [members/thu-le.html](members/thu-le.html) |
| Nguyễn Hiếu Thiện | 25127504 | [@thienguyen0302-art](https://github.com/thienguyen0302-art) | [members/thien.html](members/thien.html) |
| Thư Anh | _(điền MSSV)_ | [@ThuAhn](https://github.com/ThuAhn) | [members/thu-anh.html](members/thu-anh.html) |

## Features

- Trang chủ nhóm với phần giới thiệu, câu chuyện nhóm và thẻ sáu thành viên ([index.html](index.html)).
- Sáu trang portfolio cá nhân, mỗi trang có phong cách riêng, liên kết qua thanh điều hướng.
- Giao diện sáng/tối ở trang chủ và trang của Thiện (xem [assets/theme.js](assets/theme.js)).
- Báo cáo quá trình làm việc với Git và GitHub: [docs/REPORT.md](docs/REPORT.md).

## Technologies

- HTML5, CSS3, JavaScript thuần (không framework, không backend, không cơ sở dữ liệu)
- Git và GitHub (branch, Pull Request, review, tag)
- GitHub Pages để triển khai

## Cách chạy

Website là các file tĩnh, không cần cài đặt hay build.

**Cách 1 — mở trực tiếp:** clone repo rồi mở `index.html` bằng trình duyệt.

```bash
git clone https://github.com/Zoto1/TDTT-miniprj.git
cd TDTT-miniprj
# Mở index.html: double-click, hoặc
xdg-open index.html     # Linux
open index.html         # macOS
start index.html        # Windows
```

**Cách 2 — chạy bằng server cục bộ (khuyên dùng):** cần Python 3.

```bash
python3 -m http.server 8000
```

Sau đó mở <http://localhost:8000> trên trình duyệt. Nhấn `Ctrl+C` trong terminal để dừng.

Font của các trang được lưu sẵn trong thư mục `fonts/`, nên không cần kết nối mạng.

## Cấu trúc thư mục

```text
.
├── index.html        Trang chủ nhóm
├── members/          Trang cá nhân của từng thành viên
├── assets/           CSS, JS và ảnh dùng chung
├── fonts/            Font cục bộ
├── docs/             Báo cáo (REPORT.md) và ảnh minh chứng
├── CHANGELOG.md      Lịch sử thay đổi
└── README.md
```


## Links

- Repository: <https://github.com/Zoto1/TDTT-miniprj>
- Báo cáo dự án: [docs/REPORT.md](docs/REPORT.md)
- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Website (GitHub Pages): _(chưa triển khai — điền link sau khi bật Pages)_
