# Gió thoảng hiên nhà

**Đang chờ duyệt chuyển động ở cú 2.3–2.5.** [Xem bản thử 17 giây có tiếng](Gio-thoang-2.3-2.5.mp4) · [Tải mã dựng, âm thanh đã ghép và ba cú rời](Dung-thu.zip)

![Bố và con năm 2000](1.6.png)

## Mẫu nhân vật

[Bố qua ba độ tuổi](0_bo.png) · [Con gái lúc 5, 16 và 30 tuổi](0_con.png)

## Tranh anime 2D

Giải nén từng gói vào cùng thư mục. Mỗi gói mở độc lập và giữ đường dẫn bên trong.

- Đoạn 1, năm 2000, 28 PNG cho 7 cú máy. [Gói 1](Doan-1-1.zip) · [Gói 2](Doan-1-2.zip) · [Gói 3](Doan-1-3.zip) · [Gói 4](Doan-1-4.zip).
- Đoạn 2, năm 2011, 23 PNG gồm các dáng trung gian và lớp ghép. [Gói 1](Doan-2-1.zip) · [Gói 2](Doan-2-2.zip) · [Gói 3](Doan-2-3.zip).
- Các lớp ảnh cùng khổ 1664 × 936. Một số dáng được cắt từ bảng bốn hình rồi phóng lên khổ chung. Hai thư mục bo-15 và bo-19 giữ tên bộ tham chiếu gốc. Bộ đầu chỉ cần chín ảnh dùng trong hai cú mở màn.
- Quạt điện đặt tâm ở (816, 468) trên ảnh lớp, dời cả lồng và cánh sang trái khi ghép. Tay bố ở 2.3 lấy khuỷu làm trục, giữ lớp tay áo ở trên. B3_tay dùng phông xanh, B3_rgba đã có độ trong suốt.

## Chạy bản thử

Giải nén Dung-thu.zip bên cạnh thư mục doan-2. Dùng Node.js, FFmpeg và gói @napi-rs/canvas. Chạy từ thư mục vừa giải nén.

```sh
npm install --no-save @napi-rs/canvas
node dung/dung.cjs
```

Phim xuất 1920 × 1038, 48 hình/giây. Cú 2.3 dài 4 giây, 2.4 dài 5 giây, 2.5 dài 8 giây. Mốc duyệt tiếp theo là bản dựng tĩnh toàn phim sau khi hoàn thiện đoạn 3 và 4.

[Bộ Blender trước khi đổi phong cách](https://github.com/thanhthuy-ducdung/gio-thoang-hien-nha/tree/8bf7643b211370b49df6c371db5260b0ce3eef9f) chỉ dùng để đối chiếu.
