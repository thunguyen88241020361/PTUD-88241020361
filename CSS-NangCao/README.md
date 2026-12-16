# CSS Nâng cao – Lab 07: Advanced CSS – Layout

## Thông tin sinh viên
| | |
|---|---|
| Họ và tên | Nguyễn Huỳnh Anh Thư |
| MSSV | 88241020361 |
| GitHub cá nhân| https://github.com/nhanhthu140/nguyenhuynhanhthu |

## Mục tiêu
Thực hành Lab 07 (Fundamentals of Web Development, 2nd Ed.): điều khiển document flow, định vị phần tử (relative/absolute), xếp lớp với z-index, float & clear, bố cục hai/ba cột, responsive design với media queries và viewport, hiệu ứng CSS3 (transforms, transitions, filters, animations) và Bootstrap grid system.

## Cấu trúc thư mục
```
CSS-NangCao/
├── index.html              # Trang chủ / portfolio
├── README.md
├── css/style.css           # CSS của trang chủ
├── images/avatar.svg       # Ảnh đại diện (thay bằng ảnh cá nhân)
└── Lab07/
    ├── index.html          # Danh sách Exercise
    ├── lab07-exercise01.html / .css
    ├── ...
    ├── lab07-exercise12.html
    ├── lab07-exercise12-desktop.css   # media="screen and (min-width:481px)"
    ├── lab07-exercise12-mobile.css    # media="screen and (max-width:480px)"
    ├── lab07-exercise14.html / .css ... lab07-exercise19.html
    ├── bootstrap/          # Bootstrap 3 (css, js, fonts)
    └── images/             # Tài nguyên hình ảnh
```

## Nội dung các nhóm Exercise
| Exercise | Nội dung |
|---|---|
| 7.1 – 7.4 | Document flow (`display`), relative/absolute positioning, `z-index` |
| 7.5 – 7.9 | `float`, float trong container, nhiều phần tử float, `clear`, đặt caption/banner chồng lên ảnh |
| 7.10 – 7.13 | Bố cục hai cột (float), ba cột (positioning), media queries, viewport |
| 7.14 – 7.18 | Transforms, transitions, filters, animations (`@keyframes`) |
| 7.19 | Bootstrap: grid, navbar, panel, list-group, jumbotron, nested columns |

> Exercise 7.13 được thực hiện trên bộ file của Exercise 7.12 (ZIP không có `lab07-exercise13.html`).
> Các bước trung gian của mỗi Exercise được giữ lại dưới dạng comment trong file CSS.

## Hướng dẫn truy cập
1. Mở trang chủ `CSS-NangCao/index.html`.
2. Chọn Exercise trong mục **Danh sách Exercise** (hoặc vào `Lab07/index.html`).
3. Với các bài float, multi-column và responsive (7.7, 7.10–7.13, 7.19): thay đổi độ rộng cửa sổ trình duyệt để quan sát.
4. Với 7.15–7.17: rê chuột lên nút / ảnh để xem transition và filter.
