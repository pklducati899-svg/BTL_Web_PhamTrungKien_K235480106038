BÀI TẬP LỚN – LẬP TRÌNH WEB

Thông tin	Nội dung

Họ và tên	Phạm Trung Kiên

Mã sinh viên	K235480106038

Lớp	K59KMT.K01

Học phần	Lập trình Web

Website 1	https://web1.btlkien.id.vn

Website 2 (API)	https://web2.btlkien.id.vn

API endpoint	https://web2.btlkien.id.vn/api/dssv

Dự án: BTL_Web_PhamTrungKien_K235480106038

Mục lục

Cấu trúc dự án

BÀI TẬP 1: Hạ tầng máy chủ và Multi-domain Hosting

BÀI TẬP 2: Xây dựng và tích hợp dịch vụ API

Cấu trúc dự án

BTL_Web_PhamTrungKien_K235480106038/

        ├── docker-compose.yml
        ├── .env.example            (mẫu, không chứa token thật)
        ├── nginx/
        │   └── conf.d/default.conf
        ├── nodered-data/
        │   └── flows.json
        ├── sites/
        │   ├── site1/index.html
        │   └── site2/index.html
        ├── images/                 (ảnh minh chứng)
        └── README.md
BÀI TẬP 1: Hạ tầng máy chủ và Multi-domain Hosting

Bước 1. Thiết lập môi trường Linux (WSL2 + Ubuntu)

Mở PowerShell bằng quyền Administrator:

     powershell
     
     wsl --install -d Ubuntu
     
     wsl -l -v

Kiểm tra phiên bản hệ điều hành trong Ubuntu:

       bash
       
       lsb_release -a && uname -a

Cài đặt WSL và Ubuntu

<img width="1102" height="632" alt="image" src="https://github.com/user-attachments/assets/c9dfed39-aac5-433a-8358-a0687e2c39b9" />


Bước 2. Cài đặt Docker và Docker Compose

       bash
       
       sudo apt update && sudo apt upgrade -y
       
       sudo apt install -y ca-certificates curl
       
       curl -fsSL https://get.docker.com | sudo sh
       
       sudo usermod -aG docker $USER && newgrp docker
       
       sudo systemctl enable --now docker
       
       docker --version
       
       docker compose version
       
       docker run --rm hello-world

       Docker và Docker Compose

<img width="1102" height="632" alt="image" src="https://github.com/user-attachments/assets/91090657-179b-4c11-9f95-4f06f56bf5ea" />


Bước 3. Tạo thư mục dự án (chứa họ tên và MSSV)

        bash
        
        mkdir -p ~/BTL_Web_PhamTrungKien_K235480106038
        
        cd ~/BTL_Web_PhamTrungKien_K235480106038
        
        mkdir -p nginx/conf.d nodered-data sites/site1 sites/site2 images
        
        sudo chown -R 1000:1000 nodered-data

<img width="1900" height="1077" alt="image" src="https://github.com/user-attachments/assets/f23a2f61-bffe-4c03-87a0-8f6ce8c07f9a" />


Cấu trúc thư mục

Bước 4. Tạo Cloudflare Tunnel và trỏ tên miền

Vào Cloudflare Zero Trust, chọn Networks → Tunnels → Create a tunnel → Cloudflared.

Đặt tên tunnel, chọn môi trường Docker và lấy token.

Ở tab Public Hostname, thêm 2 tên miền phụ:

Subdomain	Domain	Type	URL

web1	btlkien.id.vn	HTTP	nginx:80

web2	btlkien.id.vn	HTTP	nginx:80

Cloudflare Tunnel

<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/31f61ca1-8300-4081-9aa0-ef64263261e9" />



<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/0e705807-a22f-42b1-b893-49ab7b6538b4" />


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/ba99fe96-0e06-4980-bdae-8e621b6e0d53" />


Bước 5. Các tệp cấu hình

           .env (không đưa lên GitHub, chỉ đưa bản mẫu .env.example)
            env
            TUNNEL_TOKEN=dan_token_cloudflare_cua_ban
            MYSQL_ROOT_PASSWORD=dat_mat_khau_cua_ban
            docker-compose.yml
            yaml
            services:
            nginx:
            image: nginx:alpine
            container_name: kien_nginx
            restart: unless-stopped
            volumes:
        - ./nginx/conf.d:/etc/nginx/conf.d:ro
        - ./sites:/usr/share/nginx/html:ro
      depends_on: [nodered]

  nodered:
    image: nodered/node-red:latest
    container_name: kien_nodered
    restart: unless-stopped
    volumes:
      - ./nodered-data:/data
    ports:
      - "127.0.0.1:1880:1880"

  mariadb:
    image: mariadb:11
    container_name: kien_mariadb
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MARIADB_DATABASE: btl_web
    volumes:
      - mariadb_data:/var/lib/mysql

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: kien_phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: mariadb
    depends_on: [mariadb]
    ports:
      - "127.0.0.1:8081:80"

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: kien_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${TUNNEL_TOKEN}
    depends_on: [nginx]

volumes:
  mariadb_data:
nginx/conf.d/default.conf (Virtual Host cho 2 tên miền)
nginx
# Website 1
server {
    listen 80;
    server_name web1.btlkien.id.vn;
    root /usr/share/nginx/html/site1;
    index index.html;

    location / { try_files $uri $uri/ =404; }
}

# Website 2 + reverse proxy tới Node-RED
     server {
        listen 80;
               server_name web2.btlkien.id.vn;
               root /usr/share/nginx/html/site2;
               index index.html;

               location / { try_files $uri $uri/ =404; }

    location /api/ {
               proxy_pass http://nodered:1880/api/;
               proxy_set_header Host $host;
               proxy_set_header X-Real-IP $remote_addr;
               proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
               proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
          }
      }

Nginx phân biệt hai website dựa vào server_name (trường Host của request).

Các tệp cấu hình

Bước 6. Khởi chạy hệ thống

       bash
       
       docker compose config > /dev/null && echo "YAML OK"
       
       docker compose up -d

       docker compose ps
       
       docker compose logs cloudflared --tail 20

       docker compose exec nginx nginx -t

Cả 5 dịch vụ (nginx, nodered, mariadb, phpmyadmin, cloudflared) ở trạng thái Up, log cloudflared có dòng Registered tunnel connection.

docker compose ps

Bước 7. Kiểm tra Node-RED và phpMyAdmin

     Node-RED: http://127.0.0.1:1880

     phpMyAdmin: http://127.0.0.1:8081 (user root, mật khẩu là MYSQL_ROOT_PASSWORD), thấy database btl_web.

Node-RED phpMyAdmin

Bước 8. Nghiệm thu qua tên miền thật

Hai website hiển thị nội dung khác nhau trên hai tên miền phụ, truy cập công khai qua Internet thông qua Cloudflare Tunnel.

Website 1: https://web1.btlkien.id.vn

Website 1

Website 2: https://web2.btlkien.id.vn

Website 2

Tổng kết và bài học kinh nghiệm (Bài 1)

Lỗi gặp phải và cách khắc phục:


mapping key "image" already defined at line 5 khi chạy docker compose up -d.

Nguyên nhân: tệp docker-compose.yml bị trùng khóa image trong cùng một service do thiếu dòng tên service khi dán nội dung.

Khắc phục: viết lại tệp đúng cấu trúc, kiểm tra bằng docker compose config.

Lỗi YAML

curl: (7) Failed to connect to localhost port 80.

Nguyên nhân: nginx không publish cổng ra máy chủ, chỉ lắng nghe trong mạng Docker (cloudflared gọi tới nginx:80).

Khắc phục: kiểm tra bằng docker compose exec nginx nginx -t và test từ bên trong container.
Lỗi curl

Kiến thức rút ra:


Các container trong cùng Docker Compose gọi nhau bằng tên service, không dùng localhost.

YAML rất nhạy với thụt lề và khóa trùng lặp; luôn kiểm tra bằng docker compose config.

Nginx tách nhiều website trên cùng một cổng bằng server_name (virtual host).

Cloudflare Tunnel công khai dịch vụ ra Internet mà không cần mở cổng trên router.
BÀI TẬP 2: Xây dựng và tích hợp dịch vụ API

2.1. Thiết kế API và thuật toán

Endpoint: GET /api/dssv

Tham số tùy chọn:

Tham số	Ý nghĩa	Mặc định

min	Chỉ giữ sinh viên có money >= min	0

sort	Sắp xếp theo money: asc hoặc desc	desc

Thuật toán xử lý gồm 3 bước: (1) lọc theo min, (2) sắp xếp theo sort, (3) tính tổng và trung bình tiền của danh sách đã lọc.

Định dạng JSON phản hồi:

           json
          {
             "ok": 1,
             "msg": "thành công",
             "tong": 2118,
             "trung_binh": 424,
             "dssv": [
        {"name": "Linh", "money": 789},
        {"name": "Phạm Trung Kiên", "money": 500}
     ]
   }
2.2. Flow Node-RED (http in → function → http response)

Flow gồm 3 node nối tiếp: http in (GET /api/dssv) → function → http response.

Mã trong node function:

        javascript
            let ds = [
                      {name: 'Phạm Trung Kiên', money: 500},
                      {name: 'Cốp', money: 123},
                      {name: 'David', money: 456},
                      {name: 'Linh', money: 789},
                      {name: 'Nam', money: 250}
                 ];

        const min = Number(msg.req.query.min) || 0;
        const sort = (msg.req.query.sort || 'desc').toLowerCase();

        ds = ds.filter(x => x.money >= min);  
        ds.sort((a, b) => sort === 'asc' ? a.money - b.money : b.money - a.money);

        const tong = ds.reduce((s, x) => s + x.money, 0);
        const tb = ds.length ? Math.round(tong / ds.length) : 0;

        msg.payload = { ok: 1, msg: 'thành công', tong: tong, trung_binh: tb, dssv: ds };
        msg.headers = {'Content-Type': 'application/json; charset=utf-8'};
    return msg;

Flow Node-RED Mã node function

2.3. Kiểm tra API trực tiếp trên Node-RED

bash
     curl -s "http://localhost:1880/api/dssv"

     curl -s "http://localhost:1880/api/dssv?min=300&sort=asc"

API qua localhost:1880

2.4. Định tuyến API qua Nginx Reverse Proxy

Khối location /api/ trong website 2 chuyển tiếp yêu cầu sang Node-RED:

              nginx
                  location /api/ {
                       proxy_pass http://nodered:1880/api/;
                       proxy_set_header Host $host;
                       proxy_set_header X-Real-IP $remote_addr;
                       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                       proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
                    }  

Nạp lại cấu hình và kiểm tra proxy từ trong mạng Docker:

    bash
     
     docker compose exec nginx nginx -t
    
     docker compose exec nginx nginx -s reload
     
     docker compose exec nginx wget -qO- --header="Host: web2.btlkien.id.vn" "http://127.0.0.1/api/dssv?min=200"

Vì sao không gặp lỗi CORS / Mixed Content? Trình duyệt chỉ gọi đường dẫn tương đối /api/... trên cùng tên miền https://web2.btlkien.id.vn, Nginx chuyển tiếp nội bộ sang Node-RED. Do cùng origin và luôn dùng HTTPS nên không phát sinh các lỗi bảo mật này.

Cấu hình Nginx proxy

2.5. Tích hợp Frontend (JavaScript fetch)

Đoạn mã chính trong sites/site2/index.html:

           javascript
                   async function loadData() {
                         const min = document.getElementById('min').value || 0;
                         const sort = document.getElementById('sort').value;
                         const status = document.getElementById('status');
                         status.textContent = 'Đang tải...';
                   try {
                         const res = await fetch(`/api/dssv?min=${min}&sort=${sort}`);
                         const data = await res.json();
                         if (data.ok !== 1) throw new Error(data.msg);
                         status.textContent = 'Trạng thái: ' + data.msg;
                         document.getElementById('tbody').innerHTML = data.dssv
                         .map((s, i) => `<tr><td>${i + 1}</td><td>${s.name}</td><td>${s.money}</td></tr>`).join('');
                          document.getElementById('summary').textContent =
                         `Tổng: ${data.tong} | Trung bình: ${data.trung_binh}`;
                 } catch (e) {
                        status.textContent = 'Lỗi: ' + e.message;
                 }
          }
          loadData();

Toàn bộ mã nguồn HTML/CSS/JS xem tại sites/site2/index.html.

Mã JavaScript

2.6. Kết quả trên tên miền thật

API trả JSON: https://web2.btlkien.id.vn/api/dssv

JSON qua tên miền

Giao diện Website 2 hiển thị dữ liệu:

Giao diện Website 2

Sau khi đổi bộ lọc (min=300, tăng dần):

Giao diện sau khi lọc

Trình duyệt (F12 → Network), request /api/dssv trả về 200:

Network

Tổng kết và bài học kinh nghiệm (Bài 2)

Lỗi gặp phải và cách khắc phục:

wget: can't connect to remote host: Connection refused khi test proxy bên trong container nginx.

Nguyên nhân: localhost có thể được phân giải sang IPv6 trong khi nginx chỉ lắng nghe IPv4.

Khắc phục: dùng 127.0.0.1 thay cho localhost.

Nginx ghi log mã 444 (đóng kết nối không phản hồi).

Nguyên nhân: tên miền trong header Host không khớp với server_name nào.

Khắc phục: đối chiếu bằng grep -n "server_name" nginx/conf.d/default.conf, dùng đúng tên miền khi test.

Log nginx mã 444

HTTP/1.1 404 Not Found khi gọi /api/dssv.

Nguyên nhân: test bằng tên miền của website 1, khối server này không có location /api/.

Khắc phục: dùng đúng tên miền của website 2 (khối có location /api/).
Lỗi 404


<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/93ff1fc9-c789-4bb2-8830-f034f71cd184" />



<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/b3eed054-185e-43bf-9e19-ad61a8105c37" />


Kiến thức rút ra:

Reverse proxy giúp web và API cùng origin, tránh lỗi CORS và Mixed Content.

Debug theo từng lớp: Node-RED → Nginx → Cloudflare Tunnel → trình duyệt.

Node-RED dựng REST API bằng chuỗi http in → function → http response.

Tên miền phải thống nhất giữa server_name, Cloudflare Public Hostname và mã nguồn.

Dấu / cuối của location và proxy_pass ảnh hưởng cách Nginx ghép đường dẫn.

Sinh viên thực hiện: Phạm Trung Kiên – K235480106038 – Học phần Lập trình Web
