# BÁO CÁO BÀI TẬP LỚN - MÔN LẬP TRÌNH WEB
## BÀI TẬP 1: XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)

### Thông tin chung
* **Họ và tên sinh viên:** Nguyễn Duy
* **Mã sinh viên:** K235480106102
* **Lớp:** K59KTP
* **Tên học phần:** Lập trình Web
* **Tên miền chính:** `laptrinhwebn4.id.vn`
* **Tên miền phụ triển khai:** `web1.laptrinhwebn4.id.vn`, `web2.laptrinhwebn4.id.vn`
* **Tên Cloudflare Tunnel:** `NguyenDuy`

---

### 1. Mục tiêu và tổng quan kiến trúc hệ thống

Mục tiêu của **Bài tập 1** là xây dựng hoàn chỉnh một hạ tầng máy chủ web trên hệ điều hành Linux ảo hóa, sử dụng **Docker** và **Docker Compose** để điều phối đồng thời nhiều dịch vụ (`nginx`, `nodered`, `mariadb`, `phpmyadmin`, `cloudflared`), cấu hình **Nginx** làm Reverse Proxy / Virtual Host phục vụ độc lập hai website theo tên miền phụ, và xuất bản hệ thống an toàn ra Internet thông qua **Cloudflare Tunnel** với tên miền thực tế `laptrinhwebn4.id.vn`.

#### Kiến trúc luồng dữ liệu
1. Người dùng từ Internet truy cập `https://web1.laptrinhwebn4.id.vn` hoặc `https://web2.laptrinhwebn4.id.vn`.
2. Yêu cầu đi qua mạng biên của **Cloudflare** (được bảo vệ và mã hóa TLS/SSL), phân giải bản ghi DNS loại `Tunnel` trỏ tới tunnel `NguyenDuy`.
3. Container `btl_cloudflared` trên máy ảo Ubuntu duy trì kết nối outbound tới Cloudflare và chuyển tiếp lưu lượng vào mạng nội bộ Docker `btl_web_nguyenduy_k235480106102_btl_net` tới dịch vụ `nginx:80`.
4. Container `btl_nginx` dựa vào `server_name` (`web1.laptrinhwebn4.id.vn` hoặc `web2.laptrinhwebn4.id.vn`) để trả về nội dung website tương ứng từ thư mục `web1/` hoặc `web2/`.

---

### 2. Cấu trúc thư mục dự án

Thư mục gốc của dự án được đặt tên theo quy chuẩn định danh sinh viên: `BTL_Web_NguyenDuy_K235480106102`.

```text
BTL_Web_NguyenDuy_K235480106102/
├── .env                  # Lưu TUNNEL_TOKEN 
├── .env.example          # Tệp mẫu khai báo biến môi trường
├── .gitignore            # Quy tắc loại trừ tệp nhạy cảm và tệp tạm
├── docker-compose.yml    # Định nghĩa 5 dịch vụ, mạng nội bộ và volume dữ liệu
├── nginx/
│   └── conf.d/
│       └── default.conf  # Cấu hình Virtual Host cho web1 và web2
├── web1/
│   └── index.html        # Nội dung website 1
├── web2/
│  └── index.html        # Nội dung website 2
├──images/
└── README.md             # Báo cáo chi tiết Bài tập 1
```

<img width="940" height="525" alt="image" src="https://github.com/user-attachments/assets/13091b0a-a132-4d06-b6af-8223013c226e" />

---

### 3. Quy trình thực hiện chi tiết

#### 3.1. Thiết lập máy ảo Linux và cài đặt Docker + Docker Compose
1. Khởi tạo máy ảo Ubuntu Linux trên VMware Workstation và cấu hình mạng ổn định.
2. Cập nhật danh sách gói hệ thống, cài đặt Docker Engine và Docker Compose plugin (`docker compose`), kiểm tra dịch vụ `docker` đang chạy.
3. Tạo cây thư mục làm việc `~/BTL_Web_NguyenDuy_K235480106102` bao gồm các thư mục `nginx/conf.d`, `web1`, `web2` và `images`.

<img width="1915" height="1062" alt="image" src="https://github.com/user-attachments/assets/b19e565c-ccda-49a3-a3cd-5ea09e76c468" />

#### 3.2. Xây dựng các tệp cấu hình dịch vụ

##### Tệp `docker-compose.yml`
Cấu hình khởi chạy đồng thời 5 container (`btl_nginx`, `btl_nodered`, `btl_mariadb`, `btl_phpmyadmin`, `btl_cloudflared`) trên cùng một mạng bridge nội bộ và sử dụng volume để lưu trữ dữ liệu bền vững cho MariaDB và Node-RED:

```yaml
services:
  nginx:
    image: nginx:alpine
    container_name: btl_nginx
    ports:
      - "8080:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./web1:/usr/share/nginx/html/web1:ro
      - ./web2:/usr/share/nginx/html/web2:ro
    networks:
      - btl_net
    restart: unless-stopped

  nodered:
    image: nodered/node-red:latest
    container_name: btl_nodered
    ports:
      - "1880:1880"
    volumes:
      - nodered_data:/data
    networks:
      - btl_net
    restart: unless-stopped

  mariadb:
    image: mariadb:11
    container_name: btl_mariadb
    environment:
      MARIADB_ROOT_PASSWORD: rootpassword
      MARIADB_DATABASE: btl_web_db
    ports:
      - "3306:3306"
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - btl_net
    restart: unless-stopped

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: btl_phpmyadmin
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    ports:
      - "8081:80"
    depends_on:
      - mariadb
    networks:
      - btl_net
    restart: unless-stopped

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: btl_cloudflared
    command: tunnel --no-autoupdate run --token ${TUNNEL_TOKEN}
    environment:
      - TUNNEL_TOKEN=${TUNNEL_TOKEN}
    depends_on:
      - nginx
    networks:
      - btl_net
    restart: unless-stopped

networks:
  btl_net:
    name: btl_web_nguyenduy_k235480106102_btl_net

volumes:
  mariadb_data:
  nodered_data:
```

##### Tệp `nginx/conf.d/default.conf`
Cấu hình hai khối `server` độc lập tương ứng với hai tên miền phụ `web1.laptrinhwebn4.id.vn` và `web2.laptrinhwebn4.id.vn`:

```nginx
server {
    listen 80;
    server_name web1.laptrinhwebn4.id.vn;

    location / {
        root /usr/share/nginx/html/web1;
        index index.html;
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80;
    server_name web2.laptrinhwebn4.id.vn;

    location / {
        root /usr/share/nginx/html/web2;
        index index.html;
        try_files $uri $uri/ =404;
    }
}
```

##### Tệp giao diện `web1/index.html` và `web2/index.html`
Mỗi trang hiển thị rõ thông tin định danh của sinh viên thực hiện (**Họ và tên**, **Mã sinh viên**, **Lớp**, **Tên học phần**) và thông tin dịch vụ triển khai:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Hệ thống Web 1 - laptrinhwebn4.id.vn</title>
</head>
<body style="font-family: Arial, sans-serif; margin: 40px;">
  <h1>Hệ thống Web 1 - laptrinhwebn4.id.vn</h1>
  <p><strong>Họ và tên:</strong> Nguyễn Duy</p>
  <p><strong>Mã sinh viên:</strong> K235480106102</p>
  <p><strong>Lớp:</strong> K59KTP</p>
  <p><strong>Tên học phần:</strong> Lập trình Web</p>
  <p><strong>Dịch vụ:</strong> Docker + Nginx + Cloudflare Tunnel</p>
</body>
</html>
```

```html
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <title>Hệ thống Web 2 - laptrinhwebn4.id.vn</title>
</head>
<body style="font-family: Arial, sans-serif; margin: 40px;">
  <h1>Hệ thống Web 2 - laptrinhwebn4.id.vn</h1>
  <p><strong>Họ và tên:</strong> Nguyễn Duy</p>
  <p><strong>Mã sinh viên:</strong> K235480106102</p>
  <p><strong>Lớp:</strong> K59KTP</p>
  <p><strong>Tên học phần:</strong> Lập trình Web</p>
  <p><strong>Dịch vụ:</strong> Docker + Nginx + Cloudflare Tunnel</p>
</body>
</html>
```

#### 3.3. Khởi chạy các dịch vụ bằng Docker Compose
Thực hiện khởi động toàn bộ hệ thống và kiểm tra trạng thái các container:

```bash
cd ~/BTL_Web_NguyenDuy_K235480106102
docker compose up -d
docker compose ps
```

<img width="940" height="527" alt="image" src="https://github.com/user-attachments/assets/e044f082-31db-4c58-8840-3035d8fdeeb1" />

#### 3.4. Cấu hình tên miền trên Cloudflare và định tuyến Tunnel `NguyenDuy`
1. Thêm tên miền `laptrinhwebn4.id.vn` vào tài khoản Cloudflare và cập nhật Nameserver tại nhà đăng ký tên miền `.id.vn` cho đến khi tên miền đạt trạng thái **Active**.
2. Trong tunnel `NguyenDuy` (mục **Routes**), thêm 2 **Published application** trỏ tới dịch vụ Nginx trong mạng Docker:
   * Hostname: `web1.laptrinhwebn4.id.vn` → Service URL: `http://nginx:80`
   * Hostname: `web2.laptrinhwebn4.id.vn` → Service URL: `http://nginx:80`
3. Kiểm tra mục **DNS → Records** của `laptrinhwebn4.id.vn` để xác nhận hai bản ghi `web1.laptrinhwebn4.id.vn` và `web2.laptrinhwebn4.id.vn` đã được tạo tự động với kiểu `Tunnel`, trỏ tới `NguyenDuy` và bật trạng thái **Proxied**.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e4cb34cd-ce6a-4f5a-a566-c7c1d9b11e46" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a336628e-6b93-4108-a330-f8d8b54ab5e2" />

<img width="1914" height="1077" alt="image" src="https://github.com/user-attachments/assets/71666678-e979-4d0a-bb69-34152ad5bb04" />

#### 3.5. Kiểm thử truy cập thực tế trên trình duyệt
Truy cập trực tiếp từ trình duyệt bên ngoài tới hai tên miền phụ:
* `https://web1.laptrinhwebn4.id.vn`
* `https://web2.laptrinhwebn4.id.vn`

<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/ceefd076-0be6-47f2-b6bf-98b4fcbcaac8" />


<img width="1917" height="1079" alt="image" src="https://github.com/user-attachments/assets/30957a65-9f3e-4e56-b836-f617f31b0af6" />


---

### 4. Tổng kết và bài học kinh nghiệm

* **Các lỗi kỹ thuật gặp phải và phương pháp khắc phục:**
  1. **Chuyển tài khoản Cloudflare và thiếu bản ghi DNS tự động ban đầu:** Khi đổi sang tài khoản Cloudflare mới và tên miền đang ở trạng thái chờ cập nhật Nameserver, việc tạo route trước khi zone kích hoạt dẫn đến bảng DNS chưa có sẵn bản ghi tương ứng. Sau khi cập nhật Nameserver tại nhà quản lý tên miền, xác nhận tên miền `laptrinhwebn4.id.vn` chuyển sang trạng thái **Active** và cấu hình lại 2 route `web1`, `web2` trỏ về `http://nginx:80`, Cloudflare đã tự động sinh đầy đủ 2 bản ghi `Tunnel` ở trạng thái **Proxied**, giúp truy cập thành công qua Internet.
  2. **Đảm bảo đầy đủ thông tin định danh trên cả hai website và an toàn khóa cấu hình:** Rà soát và cập nhật đầy đủ Họ và tên, Mã sinh viên (`K235480106102`), Lớp (`K59KTP`) và Tên học phần (`Lập trình Web`) lên cả `web1/index.html` và `web2/index.html`, đồng thời đưa `TUNNEL_TOKEN` vào `.env` và loại trừ khỏi Git qua `.gitignore`.
* **Kiến thức rút ra:**
  * Nắm được cách tổ chức hệ thống đa dịch vụ bằng Docker Compose trong mạng nội bộ và duy trì dữ liệu qua Docker Volume.
  * Hiểu rõ cách cấu hình Virtual Host trên Nginx để phục vụ nhiều tên miền phụ độc lập và xuất bản dịch vụ ra Internet thông qua Cloudflare Tunnel.
