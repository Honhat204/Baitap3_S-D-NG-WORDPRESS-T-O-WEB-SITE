Môn: Phát triển ứng dụng với mã nguồn mở-TEE0421
Lớp: 58KTPM

Bài tập 03:

SỬ DỤNG WORDPRESS ĐỂ TẠO WEB SITE

deadline : 23h59 ngày 12 tháng 5 năm 2026.

SỬ DỤNG DOCKER TRÊN UBUNTU ĐỂ TẠO docker ccompose chứa:

Mariadb: sử dụng image: mariadb:latest để làm hệ quản trị csdl cho wordpress

Phpmyadmin: sư dụng image: phpmyadmin:latest để đăng nhập vào mariadb rồi tạo csdl trống (chỉ để xem, ko cần tạo bảng từ đây, wordpress sẽ làm 
hết)

WordPress: Sử dụng image: wordpress:latest, truyền các tham số môi trường cho wordpress là các thông tin truy cập csdl mariadb, tạo bởi 
Phpmyadmin

Yêu cầu: sau khi có 3 service này trong file docker-compose.yml :

Cấu hình để hệ thống chạy

Sử dụng cloudflare tunnel để public web này lên 1 sub-domain

Tạo 1 bài viết trong wordpress giới thiệu về bản thân sinh viên: thông tin cá nhân, sở thích, ... bài viết có thể chứa hình ảnh, âm thanh, 
video, ...

Tạo 1 bài viết trong wordpress giới thiệu về ngành học mà em yêu thích trong trường TNUT. bài viết phải chứa hình ảnh, video, ...

Nhận xét việc sử dụng mã nguồn mở wordpress để tạo website (tốn công sức thế nào, dễ/khó dùng ra sao, tốn kém tài nguyên(ssh/ram) của máy chủ 
ra sao,....)

BÀI LÀM

- Tạo thư mục project mkdir wordpress-docker cd wordpress-docker image

Tạo file docker-compose.yml

Tạo file: nano docker-compose.yml

<img width="955" height="993" alt="Ảnh chụp màn hình 2026-05-12 211805" src="https://github.com/user-attachments/assets/3977b51d-10d0-4e92-9c7d-4f38b974bb79" />

Tạo project WordPress mới

<img width="956" height="996" alt="Ảnh chụp màn hình 2026-05-12 211919" src="https://github.com/user-attachments/assets/38db2d1f-1f8c-4002-bee7-05681caadf70" />

Tạo file docker-compose.yml

<img width="960" height="1007" alt="Ảnh chụp màn hình 2026-05-12 212105" src="https://github.com/user-attachments/assets/23085c78-cc7a-48a6-815a-c3f4bdc1c582" />

Chạy hệ thống WordPress
Kiểm tra container

<img width="887" height="228" alt="Ảnh chụp màn hình 2026-05-12 212131" src="https://github.com/user-attachments/assets/37f35a6a-0384-4f1e-9587-b981ee068e54" />

Mở trình duyệt WordPress: http://localhost:8080/

thông tin WordPress

<img width="1158" height="983" alt="Ảnh chụp màn hình 2026-05-12 212637" src="https://github.com/user-attachments/assets/7204cb9d-e07d-4a38-96c9-9c0ec6bae4b0" />

đăng nhập WordPress

<img width="969" height="1076" alt="Ảnh chụp màn hình 2026-05-12 212841" src="https://github.com/user-attachments/assets/e9df5647-280e-4dc1-baa8-9ca6aaa7cad5" />

<img width="1919" height="1079" alt="Ảnh chụp màn hình 2026-05-12 212914" src="https://github.com/user-attachments/assets/c10804ac-ab85-4feb-8d61-95de093c0873" />

phpMyAdmin http://localhost:8081

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7dcd7d88-2039-4471-a1f3-363c3d72ecde" />

Tạo một bài viết giới thiệu về ngành học

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-05-12 213550" src="https://github.com/user-attachments/assets/61f7bdea-0141-4c90-a59c-70196a45142f" />

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-05-12 213609" src="https://github.com/user-attachments/assets/991db3b0-b2ff-4e3f-862b-14e0cba93824" />

Tạo một bài viết giới thiệu về bản thân

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-05-12 213630" src="https://github.com/user-attachments/assets/b5138de6-2bb3-44df-8047-04c05141a909" />

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-05-12 213646" src="https://github.com/user-attachments/assets/8bae0c2e-a727-4b7f-8b4e-a900aff7cdca" />

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-05-12 213701" src="https://github.com/user-attachments/assets/05288bae-34a5-4875-a152-38d18635ef00" />

Đăng nhập php

<img width="963" height="1079" alt="Ảnh chụp màn hình 2026-05-12 213814" src="https://github.com/user-attachments/assets/d8e238d7-d3ca-4ab8-8f07-4d1834a02801" />

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-05-12 213923" src="https://github.com/user-attachments/assets/2d9cbdef-b890-4eb1-ad92-0afa518a105d" />

