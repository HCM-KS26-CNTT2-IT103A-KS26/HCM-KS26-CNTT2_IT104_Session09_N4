# Trả lời bài N4 - Thủy cung mini Sóng Biếc

## 1. Số đo bề rộng và chiều cao của ba thẻ số liệu

- Ở khung nhìn 390 px:
  - Thẻ 1 và thẻ 2 (cùng hàng): rộng 171 px, cao 109.2 px
  - Thẻ 3 (xuống dòng): rộng 358 px, cao 86.8 px
- Ở khung nhìn 1280 px:
  - Cả ba thẻ (cùng hàng): rộng 405.3 px, cao 86.8 px

## 2. Vì sao hai thẻ cùng hàng cao bằng nhau mà không cần đặt height?

Vì ở hộp cha `.stats` (là flex container theo hàng ngang), giá trị mặc định của `align-items` là `stretch`. Do đó, mọi thẻ con nằm trên cùng một hàng sẽ tự động kéo giãn chiều cao bằng với thẻ cao nhất trong hàng đó mà không cần khai báo `height` cố định.