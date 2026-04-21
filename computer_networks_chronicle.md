# Biên Niên Sử Mạng Máy Tính
### Dựa trên *Computer Networks: A Top-Down Approach* — Kurose & Ross
> *"Mạng máy tính không phải là phát minh của một thiên tài cô độc. Chúng là sản phẩm của những cuộc chiến tranh lạnh, những giấc mơ kết nối, và vô số kỹ sư làm việc trong đêm khuya."*

---

## CHƯƠNG 1: Computer Networks and the Internet — Khai Sinh Từ Nỗi Sợ Hãi

### 1. Bối Cảnh Lịch Sử & Vấn Đề

Năm 1957, Liên Xô phóng Sputnik lên quỹ đạo. Tiếng *beep-beep* vô hại từ vệ tinh bé nhỏ ấy đã làm rung chuyển Washington như một quả bom. Người Mỹ nhận ra rằng nếu Liên Xô có thể phóng vệ tinh, họ cũng có thể phóng tên lửa hạt nhân — và hệ thống chỉ huy quân sự tập trung của Mỹ sẽ bị xóa sổ chỉ bằng một cú đánh chính xác vào Washington D.C.

DARPA (Defense Advanced Research Projects Agency) được thành lập năm 1958 để giải quyết bài toán sống còn này: *Làm thế nào để xây dựng một mạng lưới thông tin liên lạc có thể tồn tại sau một cuộc tấn công hạt nhân?* Câu trả lời truyền thống — mạng điện thoại tập trung với những tổng đài trung tâm — rõ ràng là không đủ bền vững. Phá hủy một nút trung tâm là cắt đứt toàn bộ liên lạc.

Paul Baran tại RAND Corporation năm 1962 đề xuất một ý tưởng cách mạng: **mạng phân tán với chuyển mạch gói** (distributed packet-switched network). Thay vì dữ liệu đi theo một đường cố định như cuộc gọi điện thoại, hãy cắt nhỏ dữ liệu thành các "gói" và để chúng tự tìm đường đi qua mạng. Nếu một nút bị phá hủy, các gói khác sẽ tìm đường vòng.

Năm 1969, ARPANET ra đời — bốn nút đầu tiên kết nối UCLA, Stanford Research Institute, UC Santa Barbara, và University of Utah. Ngày 29 tháng 10 năm 1969, sinh viên Charley Kline gõ lệnh "LOGIN" đến Stanford. Hệ thống crash sau chữ "LO". Đó là thông điệp đầu tiên được truyền qua mạng trong lịch sử nhân loại.

---

### 2. Khái Niệm Cốt Lõi

**Mạng máy tính là gì?** Không chỉ là "máy tính kết nối với nhau" — đó là một hạ tầng cho phép bất kỳ thiết bị nào giao tiếp với bất kỳ thiết bị nào khác, bất kể khoảng cách địa lý và công nghệ phần cứng.

Kurose định nghĩa Internet theo hai góc nhìn:

**Góc nhìn thành phần (nuts-and-bolts view):**
- **Hosts / End systems**: Thiết bị đầu cuối (laptop, smartphone, server) — những "diễn viên" trong vở kịch mạng.
- **Communication links**: Cáp đồng, cáp quang, sóng vô tuyến — "con đường" giữa các nút.
- **Packet switches**: Router và switches — "ngã tư giao thông" quyết định gói tin đi đường nào.
- **ISPs (Internet Service Providers)**: Các tầng lớp nhà cung cấp dịch vụ, từ Tier-1 (như AT&T, NTT) đến ISP địa phương của bạn (như Viettel, VNPT).

**Góc nhìn dịch vụ (service view):**
Internet là hạ tầng cung cấp dịch vụ cho các ứng dụng — email, web, video call, game online. Nó cung cấp hai loại dịch vụ:
- **Connection-oriented service** (TCP): Cam kết giao hàng đáng tin cậy, theo thứ tự.
- **Connectionless service** (UDP): Nhanh nhưng không đảm bảo — phù hợp khi tốc độ quan trọng hơn độ chính xác.

**Trade-off cốt lõi đầu tiên — Circuit Switching vs. Packet Switching:**

Mạng điện thoại truyền thống dùng **circuit switching**: dành riêng một kênh liên lạc suốt thời gian cuộc gọi. Hiệu quả nếu bạn liên tục nói chuyện, nhưng lãng phí khi im lặng. Với dữ liệu máy tính, phần lớn thời gian kết nối là... im lặng.

**Packet switching** của ARPANET dùng nguyên lý **statistical multiplexing**: chia sẻ đường truyền giữa nhiều người dùng, tận dụng thực tế rằng họ hiếm khi cùng gửi dữ liệu một lúc. Kết quả: hiệu quả cao hơn nhiều, nhưng đổi lại là **delay không xác định** và khả năng **congestion** (tắc nghẽn).

---

### 3. Cơ Chế Hoạt Động

**Hành trình của một gói tin:**

Khi bạn gõ `google.com` vào trình duyệt, điều xảy ra là:

```
[Máy tính bạn]
    → tạo HTTP request
    → cắt thành các gói tin (packets)
    → mỗi gói có header chứa: địa chỉ nguồn, địa chỉ đích, số thứ tự
    → gói đi ra card mạng (NIC) → cáp/wifi
    → đến Router của nhà bạn (default gateway)
    → Router đọc địa chỉ đích, tra bảng routing, chuyển tiếp
    → qua nhiều router của ISP, qua cáp quang biển
    → đến datacenter của Google
    → Google xử lý, trả về response theo cùng cơ chế
```

**Các loại delay trong mạng:**

Tại mỗi router, gói tin phải đối mặt với 4 loại delay:

1. **Processing delay (d_proc)**: Thời gian router đọc header, kiểm tra lỗi, tra bảng routing. Thường < 1ms.

2. **Queuing delay (d_queue)**: Nếu đường ra đang bận, gói tin phải xếp hàng chờ. Đây là thành phần **không xác định** nhất — có thể từ 0 đến hàng trăm ms tùy mức độ tắc nghẽn.

3. **Transmission delay (d_trans)**: Thời gian "đẩy" toàn bộ gói tin lên đường truyền.
   - Công thức: `d_trans = L / R` (L = kích thước gói [bits], R = băng thông [bps])

4. **Propagation delay (d_prop)**: Thời gian tín hiệu đi từ đầu này sang đầu kia của đường truyền.
   - Công thức: `d_prop = d / s` (d = khoảng cách [m], s ≈ 2×10⁸ m/s trong cáp quang)

**Tổng delay nút đơn:** `d_nodal = d_proc + d_queue + d_trans + d_prop`

---

### 4. Công Thức / Tính Toán Cụ Thể

#### Công thức Transmission Delay

```
d_trans = L / R
```
- **L**: Kích thước gói tin (bits)
- **R**: Tốc độ đường truyền (bits/second)

#### Công thức Propagation Delay

```
d_prop = d / s
```
- **d**: Khoảng cách vật lý (meters)
- **s**: Tốc độ truyền tín hiệu (~2×10⁸ m/s trong cáp quang, ~3×10⁸ m/s trong không khí)

#### Ví dụ tính tay hoàn chỉnh:

**Bài toán:** Gửi file 1 MB từ Hà Nội đến Tokyo (khoảng cách ~3.500 km) qua cáp quang với băng thông 100 Mbps. File được chia thành các gói 1.500 bytes (MTU chuẩn Ethernet). Có 5 router trung gian, mỗi router có processing delay 0.5ms. Không có queuing delay.

**Bước 1: Tính số gói tin**
```
File size = 1 MB = 1 × 10⁶ × 8 = 8 × 10⁶ bits
Packet size = 1.500 bytes = 1.500 × 8 = 12.000 bits
Số gói = 8.000.000 / 12.000 ≈ 667 gói
```

**Bước 2: Tính transmission delay cho một gói**
```
d_trans = L / R = 12.000 bits / (100 × 10⁶ bps) = 0,12 ms/gói
```

**Bước 3: Tính propagation delay**
```
d_prop = d / s = 3.500.000 m / (2 × 10⁸ m/s) = 17,5 ms
```

**Bước 4: Tính tổng delay (store-and-forward)**

Với **store-and-forward** (router phải nhận đủ gói trước khi chuyển tiếp):
- Qua N router (6 links kể cả link đến đích):
```
d_total = N × d_trans + d_prop (cho gói cuối cùng)
        + (N-1) × d_trans (pipeline effect cho các gói giữa)
```

Thực tế với 667 gói và 6 links (5 router + 1 link cuối):
```
d_total ≈ 667 × 0,12ms (truyền tất cả gói ở link đầu)
         + 5 × 0,12ms (pipeline qua 5 router còn lại)
         + 5 × 0,5ms (processing ở 5 router)
         + 17,5ms (propagation)
         
= 80,04ms + 0,6ms + 2,5ms + 17,5ms
≈ 100,6 ms
```

**Kết luận:** File 1MB truyền Hà Nội → Tokyo mất khoảng **100ms** — gần như instantaneous với con người nhưng là cả một hành trình đáng kể về mặt công nghệ.

---

#### Công thức Traffic Intensity (phân tích queuing delay)

```
Traffic Intensity = La / R
```
- **L**: Kích thước gói trung bình (bits)
- **a**: Tốc độ gói đến trung bình (packets/second)
- **R**: Tốc độ đường truyền (bits/second)

| Traffic Intensity | Hành vi |
|---|---|
| La/R → 0 | Queuing delay ≈ 0 (đường trống) |
| La/R → 1 | Queuing delay → ∞ (bão hòa) |
| La/R > 1 | Hàng chờ vô hạn, gói bị drop |

---

### 5. Hệ Quả & Liên Kết

Chương 1 đặt nền móng triết học cho toàn bộ cuốn sách: **Internet được xây dựng trên nguyên lý phân tán và chia sẻ thống kê, không phải độc quyền và đảm bảo tuyệt đối.** Đây vừa là sức mạnh (scale, resilience) vừa là nguồn gốc mọi vấn đề (congestion, unreliability) mà các chương sau sẽ phải giải quyết.

Câu hỏi được mở ra cho Chương 2: *Nếu mạng không đảm bảo gì — gói có thể mất, đến lộn thứ tự, bị delay — thì các ứng dụng như email, web, video làm thế nào để hoạt động đáng tin cậy?*

---

## CHƯƠNG 2: Application Layer — Nơi Con Người Gặp Máy Tính

### 1. Bối Cảnh Lịch Sử & Vấn Đề

Năm 1991, Tim Berners-Lee, một kỹ sư người Anh tại CERN (Thụy Sĩ), đối mặt với một vấn đề tưởng chừng nhỏ: làm thế nào để các nhà khoa học ở khắp nơi thế giới có thể chia sẻ tài liệu nghiên cứu một cách dễ dàng? Email đã tồn tại từ 1971, FTP từ 1973, nhưng chúng đều đòi hỏi người dùng biết địa chỉ chính xác của file và cách sử dụng các lệnh dòng lệnh.

Berners-Lee đề xuất World Wide Web — một hệ thống hypertext cho phép tài liệu **liên kết với nhau** thông qua URL và HTTP. Ý tưởng đơn giản đến mức ban quản lý CERN ban đầu ghi nhận đề xuất của ông là "vague but exciting" (mơ hồ nhưng thú vị). Không ai ngờ rằng "vague but exciting" ấy sẽ thay đổi văn minh nhân loại.

Năm 1993, trình duyệt Mosaic ra đời — lần đầu tiên web có hình ảnh. Số lượng website tăng từ vài trăm lên hàng triệu chỉ trong vài năm. Và toàn bộ hệ thống ấy chạy trên một giao thức mà Berners-Lee viết trong vài tuần: **HTTP (HyperText Transfer Protocol)**.

Song song đó, một câu hỏi khác nảy sinh: với hàng tỷ website và địa chỉ IP số khó nhớ, làm sao người dùng có thể nhập `google.com` thay vì `142.250.207.46`? Câu trả lời là **DNS (Domain Name System)** — cuốn "danh bạ điện thoại" của Internet, được Paul Mockapetris thiết kế năm 1983.

---

### 2. Khái Niệm Cốt Lõi

**Kiến trúc ứng dụng:**

Tầng ứng dụng là nơi duy nhất mà lập trình viên "chạm tay" vào mạng. Có hai mô hình kiến trúc chính:

**Client-Server:** Một server luôn chạy, có địa chỉ IP cố định, phục vụ nhiều client. Mô hình rõ ràng, dễ quản lý, nhưng tốn kém (chi phí server) và có single point of failure.

**Peer-to-Peer (P2P):** Không có server trung tâm — mỗi "peer" vừa là client vừa là server. BitTorrent là ví dụ điển hình. Mô hình tự scale (càng nhiều người dùng, hệ thống càng mạnh), nhưng khó quản lý và kiểm soát.

**Socket API — Giao diện giữa ứng dụng và mạng:**

Ứng dụng giao tiếp với tầng transport thông qua **socket** — một khái niệm được Douglas Comer ví như "cái ổ điện": bạn cắm phích vào, điện (dữ liệu) chạy qua mà không cần hiểu hệ thống điện hoạt động thế nào.

---

### 3. Cơ Chế Hoạt Động

#### HTTP — Giao Thức Của Web

HTTP là giao thức **stateless** (không trạng thái): mỗi request độc lập, server không nhớ gì về client sau khi trả response. Đây là quyết định thiết kế quan trọng — đơn giản hóa server (không cần lưu state), nhưng tạo ra vấn đề cho ứng dụng cần "nhớ" người dùng (giải pháp: cookies).

**HTTP/1.0 — Non-persistent connections:**
```
Client → mở TCP connection → gửi request → nhận response → đóng connection
Client → mở TCP connection MỚI → gửi request KHÁC → ...
```
Vấn đề: Mỗi object (HTML, CSS, image, JS) cần một TCP connection riêng. Với trang web có 20 objects: 20 lần bắt tay TCP → rất chậm.

**HTTP/1.1 — Persistent connections (mặc định):**
```
Client → mở TCP connection → gửi request 1 → nhận response 1
                           → gửi request 2 → nhận response 2
                           → ...
                           → đóng connection (khi idle)
```
Với **pipelining**: Client có thể gửi nhiều request liên tiếp mà không cần chờ response từng cái.

**Cấu trúc HTTP Request:**
```
GET /index.html HTTP/1.1\r\n
Host: www.example.com\r\n
Connection: keep-alive\r\n
User-Agent: Mozilla/5.0\r\n
\r\n
[body - trống với GET, có dữ liệu với POST]
```

**Cấu trúc HTTP Response:**
```
HTTP/1.1 200 OK\r\n
Content-Type: text/html\r\n
Content-Length: 6821\r\n
Last-Modified: Tue, 01 Jan 2025 00:00:00 GMT\r\n
\r\n
[HTML content...]
```

**HTTP Status codes quan trọng:**

| Code | Ý nghĩa |
|---|---|
| 200 OK | Thành công |
| 301 Moved Permanently | Redirect vĩnh viễn |
| 304 Not Modified | Cache còn hiệu lực |
| 400 Bad Request | Request lỗi cú pháp |
| 404 Not Found | Resource không tồn tại |
| 500 Internal Server Error | Lỗi phía server |

**Cookies — Vá lỗ hổng stateless:**

1. Server gửi: `Set-Cookie: user=abc123` trong response header
2. Browser lưu cookie
3. Mọi request tiếp theo đến cùng domain, browser tự thêm: `Cookie: user=abc123`
4. Server đọc cookie, tra database → nhận ra người dùng

**Web Caching (Proxy Cache):**
Thay vì mọi request đều đến origin server (ví dụ: server Google ở Mỹ), ISP đặt **proxy cache** gần người dùng. Nếu cache có object → trả về ngay. Nếu không → lấy từ origin, lưu vào cache, trả cho client.

**Conditional GET** — cơ chế kiểm tra cache:
```
Client → If-Modified-Since: [ngày cache được lưu]
Server → 304 Not Modified (nếu không thay đổi) → client dùng cache cũ
Server → 200 OK + [dữ liệu mới] (nếu có thay đổi)
```

---

#### DNS — Cuốn Danh Bạ Phân Tán

**Vấn đề:** Với hàng tỷ tên miền, không thể có một server DNS duy nhất chứa toàn bộ database (single point of failure, bottleneck, quá tải).

**Giải pháp: Phân cấp phân tán**

```
Phân cấp DNS:
                    Root DNS Servers (13 cụm, ~600 servers toàn cầu)
                   /                                    \
     .com TLD servers                          .vn TLD servers
    /              \                           /              \
google.com       amazon.com            google.com.vn      vnexpress.net
authoritative    authoritative         authoritative      authoritative
```

**Quá trình phân giải DNS (Recursive + Iterative):**

Khi bạn gõ `www.google.com`:

```
1. Browser kiểm tra cache DNS cục bộ → không có
2. Hỏi Local DNS server (của ISP/router): "www.google.com là IP nào?"
3. Local DNS (nếu không biết) hỏi Root DNS: "ai quản lý .com?"
4. Root DNS trả: "TLD server .com là: 192.5.6.30"
5. Local DNS hỏi TLD .com: "ai quản lý google.com?"
6. TLD trả: "Authoritative server google.com là: 216.239.32.10"
7. Local DNS hỏi Authoritative google.com: "www.google.com là IP nào?"
8. Authoritative trả: "142.250.207.46"
9. Local DNS cache kết quả (theo TTL) → trả về cho browser
10. Browser kết nối đến 142.250.207.46
```

**Các loại DNS record:**

| Type | Ý nghĩa | Ví dụ |
|---|---|---|
| A | Hostname → IPv4 | `www.google.com → 142.250.207.46` |
| AAAA | Hostname → IPv6 | `www.google.com → 2404:6800::46` |
| NS | Domain → Authoritative DNS | `google.com → ns1.google.com` |
| CNAME | Alias → Canonical name | `www.foo.com → foo.com` |
| MX | Domain → Mail server | `gmail.com → smtp.gmail.com` |

---

#### SMTP — Bưu Điện Kỹ Thuật Số

Email hoạt động theo mô hình **store-and-forward**:

```
Alice viết email → Alice's Mail Server (SMTP push) → Bob's Mail Server → Bob đọc (POP3/IMAP)
```

SMTP chỉ dùng để **gửi** (push). Để **đọc** mail, dùng:
- **POP3**: Tải về và xóa khỏi server (phù hợp 1 thiết bị)
- **IMAP**: Đồng bộ — mail ở server, truy cập từ nhiều thiết bị

**SMTP session (handshake điển hình):**
```
S: 220 mail.example.com ESMTP
C: HELO sender.com
S: 250 Hello sender.com
C: MAIL FROM:<alice@sender.com>
S: 250 OK
C: RCPT TO:<bob@receiver.com>
S: 250 OK
C: DATA
S: 354 Start input, end with <CRLF>.<CRLF>
C: From: alice@sender.com
C: Subject: Hello
C: [body...]
C: .
S: 250 Message accepted
C: QUIT
```

---

#### P2P — BitTorrent và Triết Lý Chia Sẻ

Kiến trúc P2P giải quyết bài toán phân phối file lớn đến nhiều người dùng. Trong BitTorrent:

- File được chia thành **chunks** (256 KB mỗi chunk)
- **Torrent** = nhóm peers chia sẻ cùng file
- **Tracker** server theo dõi ai đang trong torrent
- Mỗi peer tải chunks từ nhiều peer khác đồng thời
- **Tit-for-tat**: Peer ưu tiên upload cho những ai đang upload lại cho mình → tránh "free-rider" (kẻ chỉ tải không upload)

---

### 4. Công Thức / Tính Toán Cụ Thể

#### Non-Persistent HTTP: Thời gian lấy một object

**RTT (Round-Trip Time)**: Thời gian để một gói tin đi từ client đến server và quay lại.

**Thời gian tải một object (non-persistent HTTP):**
```
T = 2 × RTT + d_trans(object)
```
- 1 RTT đầu: TCP handshake (SYN → SYN-ACK)
- 1 RTT thứ hai: HTTP request + nhận header response
- `d_trans(object)`: Thời gian truyền nội dung object

**Ví dụ:**
RTT = 50ms, HTML file = 10KB, băng thông = 1Mbps, trang có 10 images (mỗi image 50KB).

```
d_trans(HTML) = 10KB × 8 / 1Mbps = 80ms
d_trans(image) = 50KB × 8 / 1Mbps = 400ms

Thời gian lấy HTML:
T_html = 2 × 50ms + 80ms = 180ms

Thời gian lấy 10 images (non-persistent, nối tiếp):
T_images = 10 × (2 × 50ms + 400ms) = 10 × 500ms = 5.000ms

Tổng: 180ms + 5.000ms = 5.180ms ≈ 5,2 giây
```

**So sánh với Persistent HTTP (pipelining):**
```
T_html = 2 × 50ms + 80ms = 180ms  (TCP handshake + request)
T_images ≈ 1 RTT + 10 × d_trans(image)  (1 RTT cho tất cả requests)
         = 50ms + 10 × 400ms = 4.050ms

Tổng: 180ms + 4.050ms ≈ 4,2 giây
```
→ Persistent giảm ~1 giây so với non-persistent trong ví dụ này.

---

#### Phân Phối File P2P vs Client-Server

Cho F = kích thước file, N = số người muốn nhận, u_s = upload bandwidth server, d_min = download bandwidth nhỏ nhất trong N clients, u_i = upload bandwidth của peer i.

**Client-Server:**
```
T_CS = max{ N×F / u_s ,  F / d_min }
```
T tăng tuyến tính theo N → server là bottleneck.

**P2P:**
```
T_P2P = max{ F / u_s ,  F / d_min ,  N×F / (u_s + Σu_i) }
```
Tổng bandwidth tăng theo N (mỗi peer mới mang thêm bandwidth) → scale tốt hơn nhiều.

**Ví dụ:** F = 1 GB, N = 1.000 người, u_s = 10 Mbps, d_min = 1 Mbps, mỗi peer có u_i = 0.5 Mbps.

```
Client-Server:
T_CS = max{ 1000 × 8000Mb / 10Mbps ,  8000Mb / 1Mbps }
     = max{ 800.000s ,  8.000s }
     = 800.000s ≈ 9,3 ngày (!)

P2P:
T_P2P = max{ 8000Mb/10Mbps ,  8000Mb/1Mbps ,  
            1000×8000Mb / (10Mbps + 1000×0,5Mbps) }
     = max{ 800s ,  8000s ,  8.000.000Mb / 510Mbps }
     = max{ 800s ,  8.000s ,  15.686s }
     = 15.686s ≈ 4,4 giờ
```
Khoảng cách khổng lồ — P2P nhanh hơn 1.500 lần với 1.000 peers!

---

### 5. Hệ Quả & Liên Kết

Chương 2 cho thấy rằng các ứng dụng có thể hoạt động đáng tin cậy **dù mạng bên dưới không đảm bảo** — nhờ thiết kế giao thức thông minh (cache, retry, stateless) và kiến trúc phù hợp (client-server hay P2P tùy bài toán).

Nhưng câu hỏi lớn vẫn còn: HTTP dùng TCP và kỳ vọng dữ liệu đến đầy đủ, đúng thứ tự. Ai đảm bảo điều đó? Tầng nào của mạng chịu trách nhiệm cho "reliable delivery"? Câu trả lời ở **Chương 3: Transport Layer**.

---

## CHƯƠNG 3: Transport Layer — Hai Triết Lý Về Độ Tin Cậy

### 1. Bối Cảnh Lịch Sử & Vấn Đề

Năm 1974, Vint Cerf và Bob Kahn công bố bài báo "A Protocol for Packet Network Intercommunication" — văn kiện khai sinh TCP/IP. Họ đối mặt với một bài toán triết học sâu sắc: *Ai phải chịu trách nhiệm cho độ tin cậy của dữ liệu?*

Hai trường phái tư duy xuất hiện:

**Trường phái "thông minh ở trong mạng" (network-centric)**: Mạng lõi phải đảm bảo gói tin đến đúng, đủ. Mô hình điện thoại truyền thống theo triết lý này.

**Trường phái "ngu ngốc ở trong mạng, thông minh ở đầu cuối" (end-to-end principle)**: Mạng lõi chỉ làm một việc — forward gói tin, nhanh nhất có thể. Độ tin cậy là trách nhiệm của hai đầu cuối (end systems). Đây là triết lý của ARPANET và Internet.

Kết quả của triết lý thứ hai: **TCP** (Transmission Control Protocol) và **UDP** (User Datagram Protocol) — hai giao thức với hai cá tính hoàn toàn đối lập.

---

### 2. Khái Niệm Cốt Lõi

**UDP — Triết Lý Tối Giản:**
UDP là "best-effort delivery" — gửi gói và không quan tâm gói có đến không. Không handshake, không xác nhận, không kiểm soát tắc nghẽn. Mạng mất gói → gói mất, ứng dụng tự xử lý.

Khi nào dùng UDP?
- **Real-time applications**: Video call, game online — thà mất vài frame còn hơn bị giật lag do phải retransmit.
- **Simple request-response**: DNS — query nhỏ, nếu không có response thì thử lại.
- **Multicast**: Gửi đến nhiều người cùng lúc (TCP không hỗ trợ).

**TCP — Triết Lý Cam Kết:**
TCP đảm bảo: (1) dữ liệu đến đầy đủ, (2) đúng thứ tự, (3) không trùng lặp, (4) kiểm soát tắc nghẽn để không "nghẹt thở" mạng. Đổi lại: phức tạp hơn, có overhead, và **delay do feedback loop** (phải chờ ACK).

---

### 3. Cơ Chế Hoạt Động

#### UDP Header (8 bytes — cực kỳ đơn giản)

```
┌─────────────────────┬─────────────────────┐
│   Source Port (16)  │   Dest Port (16)    │
├─────────────────────┼─────────────────────┤
│    Length (16)      │   Checksum (16)     │
├─────────────────────┴─────────────────────┤
│                   Data                    │
└───────────────────────────────────────────┘
```

Checksum UDP: Tính tổng 16-bit của header + data. Nếu có lỗi → discard gói (không retransmit — đó là việc của ứng dụng nếu muốn).

---

#### TCP — Hành Trình Từ Bắt Tay Đến Chia Tay

**Three-way Handshake (Thiết lập kết nối):**
```
Client                                  Server
  │──────── SYN (seq=x) ──────────────────▶│
  │◀──── SYN-ACK (seq=y, ack=x+1) ─────────│
  │──────── ACK (ack=y+1) ────────────────▶│
  │              [Kết nối sẵn sàng]         │
```
- **SYN**: "Tôi muốn kết nối, số thứ tự khởi đầu của tôi là x"
- **SYN-ACK**: "Đồng ý, số của tôi là y, tôi đã nhận x của bạn (ack=x+1)"
- **ACK**: "Tôi nhận y của bạn"
- Sau handshake: **ISN (Initial Sequence Number)** được đồng bộ → bắt đầu truyền dữ liệu

**TCP Header (20 bytes tối thiểu):**
```
┌──────────────┬──────────────┐
│  Src Port    │  Dest Port   │
├──────────────┴──────────────┤
│         Sequence Number     │
├─────────────────────────────┤
│      Acknowledgment Number  │
├──┬──┬─────┬─────────────────┤
│HL│  │Flags│   Window Size   │
├──┴──┴─────┴─────────────────┤
│  Checksum   │  Urgent Ptr   │
└─────────────┴───────────────┘
```

**Flags quan trọng:** SYN, ACK, FIN, RST, PSH

**Sequence và Acknowledgment Numbers:**
- **Sequence number**: Số byte đầu tiên trong segment này
- **ACK number**: Số byte tiếp theo mà receiver muốn nhận (= xác nhận đã nhận đủ đến byte ACK-1)

**Ví dụ truyền dữ liệu:**
```
Client gửi 3 segments: [0..999], [1000..1999], [2000..2999]

Client                              Server
  │── Seq=0, 1000 bytes ──────────────▶│
  │── Seq=1000, 1000 bytes ───────────▶│
  │◀── ACK=1000 (đã nhận 0..999) ──────│
  │── Seq=2000, 1000 bytes ───────────▶│
  │◀── ACK=2000 (đã nhận 0..1999) ─────│
  │◀── ACK=3000 (đã nhận 0..2999) ─────│
```

**Retransmission (Timeout-based):**
- TCP đặt **timer** cho mỗi segment gửi đi
- Nếu timeout trước khi nhận ACK → **retransmit** segment đó
- **EstimatedRTT** được cập nhật liên tục:
  ```
  EstimatedRTT = (1-α) × EstimatedRTT + α × SampleRTT   (α = 0.125)
  DevRTT = (1-β) × DevRTT + β × |SampleRTT - EstimatedRTT|  (β = 0.25)
  TimeoutInterval = EstimatedRTT + 4 × DevRTT
  ```

**Four-way Handshake (Đóng kết nối):**
```
Client              Server
  │── FIN ─────────────▶│
  │◀── ACK ─────────────│  (Client vào TIME_WAIT, chờ 2×MSL ≈ 2 phút)
  │◀── FIN ─────────────│
  │── ACK ─────────────▶│
```

**Flow Control — Tránh tràn bộ đệm receiver:**

TCP dùng **receive window (rwnd)** để báo cho sender biết còn bao nhiêu buffer:
```
Receiver → sender: rwnd = [số bytes còn trong buffer]
Sender: không gửi quá rwnd bytes chưa được ACK
```

---

#### TCP Congestion Control — Trái Tim Của Internet

Năm 1986, Internet trải qua **congestion collapse** lần đầu tiên: throughput của ARPANET giảm từ 32 kbps xuống còn 40 bps — sụt giảm 800 lần! Van Jacobson tại LBNL (Lawrence Berkeley National Laboratory) là người chẩn đoán và chữa trị căn bệnh này, thiết kế cơ chế congestion control cho TCP năm 1988.

**Nguyên lý:** Sender phải tự giới hạn tốc độ gửi dựa trên tình trạng mạng, không cần mạng "la lên" (không có báo hiệu tắc nghẽn tường minh từ router trong TCP kinh điển).

**Congestion Window (cwnd):** Sender tự đặt giới hạn:
```
Effective Send Rate ≤ min(cwnd, rwnd) / RTT
```

**Ba giai đoạn TCP Congestion Control (Reno):**

**Giai đoạn 1: Slow Start**
- cwnd bắt đầu = 1 MSS (Maximum Segment Size, thường = 1460 bytes)
- Mỗi ACK nhận được: cwnd += 1 MSS → **tăng mũ** (exponential)
- Tiếp tục cho đến khi cwnd = **ssthresh** (slow start threshold)

**Giai đoạn 2: Congestion Avoidance**
- cwnd ≥ ssthresh
- Mỗi RTT (sau khi nhận đủ ACK của một window): cwnd += 1 MSS → **tăng tuyến tính** (additive increase)

**Khi phát hiện tắc nghẽn:**

*Trường hợp 1: Timeout (nghiêm trọng)*
```
ssthresh = cwnd / 2
cwnd = 1 MSS → quay về Slow Start
```

*Trường hợp 2: 3 duplicate ACKs (ít nghiêm trọng hơn)*
```
ssthresh = cwnd / 2
cwnd = ssthresh + 3 MSS → vào Congestion Avoidance (Fast Recovery)
```

**AIMD (Additive Increase, Multiplicative Decrease):**

Hành vi tổng quát: tăng tuyến tính (cẩn thận thăm dò), giảm nhân (phản ứng mạnh khi tắc nghẽn) → dạng **răng cưa** (sawtooth) trên đồ thị cwnd theo thời gian.

---

### 4. Công Thức / Tính Toán Cụ Thể

#### TCP Throughput

Throughput trung bình của một kết nối TCP:

```
Throughput ≈ (0.75 × W) / RTT
```
với W = kích thước window lúc xảy ra loss (bytes).

Hoặc công thức chính xác hơn của Mathis et al.:
```
Throughput = (MSS / RTT) × (1 / √p)
```
- **MSS**: Maximum Segment Size (bytes)
- **RTT**: Round-trip time (seconds)
- **p**: Xác suất mất gói (packet loss rate)

#### Ví dụ tính toán TCP throughput:

**Bài toán:** RTT = 100ms, MSS = 1460 bytes, tỷ lệ mất gói p = 0.001 (0.1%).

```
Throughput = (1460 / 0.1) × (1 / √0.001)
           = 14.600 × (1 / 0.03162)
           = 14.600 × 31.62
           = 461.652 bytes/s
           ≈ 461 KB/s ≈ 3.7 Mbps
```

Điều này có nghĩa là dù đường truyền có băng thông cao hơn, với p = 0.1% và RTT = 100ms, TCP chỉ đạt tối đa ~3.7 Mbps — giải thích tại sao latency và packet loss ảnh hưởng lớn đến hiệu năng.

#### Slow Start + AIMD — Ví dụ timeline:

```
ssthresh_ban_đầu = 8 MSS, cwnd_ban_đầu = 1 MSS

RTT 1: cwnd = 1 → gửi 1 MSS, nhận 1 ACK → cwnd = 2 (Slow Start)
RTT 2: cwnd = 2 → gửi 2 MSS, nhận 2 ACK → cwnd = 4
RTT 3: cwnd = 4 → cwnd = 8 = ssthresh → chuyển Congestion Avoidance
RTT 4: cwnd = 8 → +1 = 9
RTT 5: cwnd = 9 → +1 = 10
...
RTT K: Loss xảy ra (timeout)!
   ssthresh = cwnd/2 = K/2
   cwnd = 1 → quay Slow Start
```

---

### 5. Hệ Quả & Liên Kết

TCP giải quyết câu hỏi của Chương 2: ứng dụng như HTTP có thể yêu cầu reliable delivery và TCP sẽ đảm bảo — dù mạng bên dưới không làm thế.

Nhưng bây giờ câu hỏi mới xuất hiện: Khi gói tin đi từ Hà Nội đến Tokyo, qua hàng chục router, **ai quyết định gói đó đi đường nào?** Và **làm sao router biết địa chỉ 142.250.207.46 nằm ở đâu?** → **Chương 4: Network Layer — Data Plane**.

---

## CHƯƠNG 4: Network Layer — Data Plane — Công Nghệ Của Sự Vô Hình

### 1. Bối Cảnh Lịch Sử & Vấn Đề

Năm 1977, khi ARPANET mở rộng ra ngoài biên giới Mỹ, một câu hỏi thực tiễn nảy sinh: mỗi mạng có công nghệ riêng (Ethernet, Token Ring, ATM...), địa chỉ riêng, frame size riêng. Làm thế nào để tất cả chúng nói chuyện được với nhau?

Bob Kahn và Vint Cerf đã trả lời bằng cách thiết kế **IP (Internet Protocol)** — một lớp "phiên dịch viên" ngồi giữa, che giấu sự khác biệt của các mạng bên dưới. IP là **giao thức của sự thỏa hiệp**: nó không cố gắng làm tốt mọi thứ, chỉ làm một việc đủ tốt — **chuyển gói tin từ điểm A đến điểm B**.

Triết lý thiết kế IP: **"Thin waist" (eo mảnh)** — tầng network chỉ cần cung cấp một dịch vụ tối thiểu: địa chỉ hóa và best-effort delivery. Mọi thứ phức tạp hơn (reliability, ordering, flow control) để cho tầng trên (TCP) xử lý.

---

### 2. Khái Niệm Cốt Lõi

**Hai chức năng cốt lõi của tầng Network:**

1. **Forwarding (Data Plane)**: Chuyển gói từ link vào đến link ra đúng của router — thực hiện trong phần cứng, tốc độ nanoseconds. Đây là chủ đề của Chương 4.

2. **Routing (Control Plane)**: Tính toán đường đi tốt nhất cho gói, điền vào forwarding table — phần mềm, chạy chậm hơn. Đây là chủ đề Chương 5.

**IPv4 — Địa Chỉ 32-bit và Sự Kiệt Sức**

IPv4 dùng địa chỉ 32-bit → 2³² = ~4,3 tỷ địa chỉ. Năm 1981 khi thiết kế, con số này tưởng như vô tận. Năm 2011, IANA (Internet Assigned Numbers Authority) phân bổ khối IPv4 cuối cùng. **IPv4 exhaustion** — cuộc khủng hoảng được dự báo từ 1991 và giải quyết bằng hai cơ chế tạm thời: **CIDR** và **NAT**, và giải pháp lâu dài: **IPv6** (128-bit, 2¹²⁸ địa chỉ).

---

### 3. Cơ Chế Hoạt Động

#### IPv4 Datagram Format

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
┌─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┐
│Ver│ IHL │   DSCP    │ECN│           Total Length                │
├─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┤
│         Identification        │Flags│     Fragment Offset       │
├─────────────────────────────────────────────────────────────────┤
│  Time to Live │    Protocol   │         Header Checksum        │
├─────────────────────────────────────────────────────────────────┤
│                        Source IP Address                       │
├─────────────────────────────────────────────────────────────────┤
│                      Destination IP Address                    │
├─────────────────────────────────────────────────────────────────┤
│                    Options (nếu IHL > 5)                       │
├─────────────────────────────────────────────────────────────────┤
│                          Data...                               │
```

**Các trường quan trọng:**
- **TTL (Time to Live)**: Số hop tối đa (giảm 1 ở mỗi router). Nếu = 0 → discard + gửi ICMP error → ngăn gói "đi lạc vĩnh viễn".
- **Protocol**: Cho biết dữ liệu trong payload là gì (6 = TCP, 17 = UDP, 1 = ICMP).
- **Identification, Flags, Fragment Offset**: Dùng cho IP fragmentation khi MTU của link nhỏ hơn datagram.

#### IP Addressing và Subnetting

**Địa chỉ IP có cấu trúc phân cấp:** `[Network prefix] [Host part]`

**CIDR (Classless Inter-Domain Routing):**
```
Ký hiệu: a.b.c.d/x
  x = số bit của network prefix (subnet mask)
  Ví dụ: 192.168.1.0/24
    → Network: 192.168.1   (24 bit đầu)
    → Host: .0 đến .255   (8 bit cuối, 256 địa chỉ)
    → Usable hosts: .1 đến .254 (trừ .0 = network address, .255 = broadcast)
```

**Phép toán subnet:**

Muốn biết `192.168.1.100` có thuộc subnet `192.168.1.0/24` không?
```
IP:      11000000.10101000.00000001.01100100
Mask:    11111111.11111111.11111111.00000000
AND:     11000000.10101000.00000001.00000000 = 192.168.1.0 ✓ (trùng với network address)
```

**NAT (Network Address Translation) — Chia sẻ một IP công cộng:**

Mạng nhà bạn có 10 thiết bị nhưng chỉ có 1 IP công cộng từ ISP. NAT router duy trì một **translation table**:

```
Private (IP:Port)          Public (IP:Port)       Server (IP:Port)
192.168.1.2:54321    ↔    203.0.113.5:40001  ↔   142.250.207.46:443
192.168.1.5:33456    ↔    203.0.113.5:40002  ↔   142.250.207.46:443
```

Khi packet ra ngoài: NAT thay source IP:port private → public
Khi packet vào: NAT tra bảng, thay dest IP:port public → private → forward đến thiết bị đúng.

#### Forwarding Table và Longest Prefix Matching

Router tra **forwarding table** để quyết định gói đi link nào:

```
Destination Prefix    Interface
142.250.0.0/16        eth0
142.250.207.0/24      eth1
0.0.0.0/0             eth2  (default route)
```

Gói đến với dest = `142.250.207.46`:
- Match với `142.250.0.0/16` (16 bit) ✓
- Match với `142.250.207.0/24` (24 bit) ✓
- **Longest Prefix Match** → chọn `/24` (dài hơn) → forward ra eth1

---

#### DHCP — Cấp Địa Chỉ IP Động

**DORA process (Discover, Offer, Request, Acknowledge):**
```
Client                              DHCP Server
  │──── DHCP Discover (broadcast) ──────▶│ "Có ai là DHCP server không?"
  │◀─── DHCP Offer ──────────────────────│ "Tôi đây, IP của bạn là 192.168.1.50"
  │──── DHCP Request (broadcast) ────────▶│ "Tôi chấp nhận IP 192.168.1.50"
  │◀─── DHCP ACK ────────────────────────│ "Confirmed! Lease time: 24 giờ"
```

---

#### SDN — Cuộc Cách Mạng Tách Biệt Data & Control Plane

Truyền thống: router tích hợp cả forwarding (data plane) và routing algorithm (control plane) trong một hộp đen của vendor (Cisco, Juniper). Muốn thay đổi routing policy phải mua firmware mới từ vendor.

**SDN (Software-Defined Networking)**, ra đời từ Stanford (~2008, Nick McKeown và Scott Shenker): tách biệt hoàn toàn hai plane:

```
┌────────────────────────────────────────┐
│    SDN Controller (Central Software)   │
│  (OpenFlow controller: ONOS, Ryu...)   │
│     Tính toán routing, đẩy rules       │
└──────────────┬─────────────────────────┘
               │ Southbound API (OpenFlow)
    ┌──────────┼──────────────┐
    ▼          ▼              ▼
[Switch 1] [Switch 2]  [Switch 3]
(Chỉ forward dựa trên flow table)
```

SDN cho phép: lập trình mạng như lập trình software, thay đổi routing policy mà không cần touch hardware, tối ưu load balancing toàn cục.

---

### 4. Công Thức / Tính Toán Cụ Thể

#### Subnetting — Chia mạng lớn thành các subnet nhỏ

**Bài toán:** Công ty có 200.0.0.0/24 (256 địa chỉ). Cần chia thành 4 subnet, mỗi subnet cần ≥ 50 hosts.

**Bước 1:** 50 hosts cần bao nhiêu bit host? 2⁶ = 64 ≥ 50 → cần 6 bit host → prefix = /26.

**Bước 2:** /26 có 2⁶ = 64 địa chỉ, usable = 62 hosts. Đủ rồi.

**Bước 3:** Chia 4 subnet /26:
```
Subnet 1: 200.0.0.0/26   → .0   đến .63   (usable: .1   đến .62)
Subnet 2: 200.0.0.64/26  → .64  đến .127  (usable: .65  đến .126)
Subnet 3: 200.0.0.128/26 → .128 đến .191  (usable: .129 đến .190)
Subnet 4: 200.0.0.192/26 → .192 đến .255  (usable: .193 đến .254)
```

#### IP Fragmentation

Nếu datagram 4000 bytes phải qua link có MTU = 1500 bytes:

```
Original datagram: 4000 bytes total = 20 bytes IP header + 3980 bytes data

Fragment 1: 1500 bytes total
  Header: 20 bytes
  Data: 1480 bytes (offset = 0, MF = 1)
  Fragment Offset field = 0/8 = 0

Fragment 2: 1500 bytes total
  Header: 20 bytes
  Data: 1480 bytes (offset = 1480, MF = 1)
  Fragment Offset field = 1480/8 = 185

Fragment 3: 1040 bytes total
  Header: 20 bytes
  Data: 1020 bytes (offset = 2960, MF = 0 - cuối cùng)
  Fragment Offset field = 2960/8 = 370
```

*Lưu ý: Fragment Offset tính theo đơn vị 8 bytes (để tiết kiệm bits trong header).*

---

### 5. Hệ Quả & Liên Kết

Chương 4 cho thấy rằng forwarding — việc di chuyển gói tin qua từng router — là một vấn đề kỹ thuật phần cứng. Nhưng ai **điền vào** forwarding table? Làm sao router ở Hà Nội biết rằng 142.250.207.46 phải đi theo hướng nào? Đây là câu hỏi của **Chương 5: Network Layer — Control Plane**.

---

## CHƯƠNG 5: Network Layer — Control Plane — Bản Đồ Của Internet

### 1. Bối Cảnh Lịch Sử & Vấn Đề

Vào những năm 1980, khi Internet bắt đầu mở rộng ra ngoài phạm vi nghiên cứu, một vấn đề chính trị-kỹ thuật nảy sinh: **Ai kiểm soát routing?** Không có chính phủ nào, không có tổ chức tập trung nào kiểm soát Internet. Mỗi công ty, mỗi trường đại học, mỗi quốc gia vận hành một **Autonomous System (AS)** — một "đế quốc" mạng độc lập.

Yusuf Khwaja Hameed tại BBN Technologies và các kỹ sư IETF phải thiết kế hai lớp routing:
1. **Intra-AS routing** (bên trong một AS): Tối ưu kỹ thuật thuần túy — tìm đường ngắn nhất.
2. **Inter-AS routing** (giữa các AS): Phức tạp hơn nhiều — vừa là kỹ thuật, vừa là **chính trị và kinh doanh**. Viettel không muốn traffic của FPT đi qua mạng mình miễn phí.

---

### 2. Khái Niệm Cốt Lõi

**Routing Algorithms — Hai Trường Phái:**

**Link State (LS):** Mỗi router biết **toàn bộ topology** của mạng (ai kết nối với ai, chi phí link bao nhiêu). Dùng Dijkstra để tính đường ngắn nhất. → OSPF (Open Shortest Path First).

**Distance Vector (DV):** Mỗi router chỉ biết **hàng xóm trực tiếp** và vector khoảng cách đến mọi đích. Chia sẻ vector với hàng xóm, cập nhật dần. → RIP (Routing Information Protocol), và về bản chất là BGP.

**Trade-off:**

| | Link State | Distance Vector |
|---|---|---|
| Thông tin biết | Toàn bộ topology | Chỉ hàng xóm |
| Tính toán | Dijkstra (tập trung) | Bellman-Ford (phân tán) |
| Hội tụ | Nhanh | Chậm hơn |
| Vấn đề | Scalability (flood LSA) | Count-to-infinity |
| Ví dụ giao thức | OSPF, IS-IS | RIP, BGP |

---

### 3. Cơ Chế Hoạt Động

#### Dijkstra — Thuật Toán Link State

**Khởi tạo:** D(v) = chi phí đến node v từ nguồn u (∞ nếu không kề trực tiếp).

**Lặp:** Chọn node w chưa thăm có D(w) nhỏ nhất → thêm vào tập N' → cập nhật D của hàng xóm w:
```
D(v) = min(D(v), D(w) + c(w,v))
```

#### OSPF — Giao Thức Intra-AS

OSPF dùng Link State, hoạt động:
1. Mỗi router broadcast **LSA (Link State Advertisement)** chứa danh sách hàng xóm và chi phí link → flood khắp mạng.
2. Mỗi router xây **link-state database** (bản đồ toàn mạng).
3. Chạy Dijkstra cục bộ → xây forwarding table.

**OSPF hỗ trợ:**
- **Hierarchical routing**: Chia AS thành các **area** (vùng) → giảm overhead flooding.
- **Authentication**: Ngăn router giả mạo inject LSA độc hại.
- **Multiple metrics**: Có thể tối ưu theo bandwidth, delay, cost.
- **Load balancing**: Hỗ trợ equal-cost multi-path (ECMP).

#### BGP — Giao Thức Chính Trị Của Internet

**BGP (Border Gateway Protocol)** là "keo dán" giữ Internet không vỡ ra thành từng mảnh. Nó không tối ưu "đường ngắn nhất" theo hop count hay bandwidth — nó tối ưu theo **policy kinh doanh**.

**Hai loại BGP:**
- **iBGP** (Internal BGP): Giữa các router trong cùng một AS.
- **eBGP** (External BGP): Giữa các router của hai AS khác nhau.

**BGP quảng bá prefix (NLRI - Network Layer Reachability Information):**

```
AS100 (Viettel) quảng bá: "Tôi có thể đến 203.162.0.0/16"
→ AS200 (VNPT) nhận, thêm AS_PATH: "203.162.0.0/16 via AS100"
→ AS200 quảng bá tiếp: "203.162.0.0/16 via AS200, AS100"
→ Cứ thế lan ra toàn Internet
```

**BGP attributes quan trọng:**
- **AS_PATH**: Danh sách AS đã đi qua (tránh vòng lặp).
- **NEXT_HOP**: IP của router tiếp theo.
- **LOCAL_PREF**: Ưu tiên nội bộ (AS chọn đường ra ưu tiên).
- **MED (Multi-Exit Discriminator)**: Gợi ý AS bên ngoài nên đi vào qua link nào.

---

### 4. Công Thức / Tính Toán Cụ Thể

#### Dijkstra — Ví dụ hoàn chỉnh

Mạng 6 node, nguồn = u:

```
        2
    u ───── x
    │ \     │
   5│  7\   │1
    │    \  │
    w ─── v ─── y
       3     1
              │
              z (chi phí u→z = ?)
```

Chi phí links: u-x=2, u-v=7, u-w=5, x-v=1, v-w=3, v-y=1, y-z=2, w-y=4

**Bảng Dijkstra:**

| Step | N' | D(x) | D(v) | D(w) | D(y) | D(z) |
|---|---|---|---|---|---|---|
| Init | {u} | 2,u | 7,u | 5,u | ∞ | ∞ |
| 1 | {u,x} | — | 3,x | 5,u | ∞ | ∞ |
| 2 | {u,x,v} | — | — | 5,u | 4,v | ∞ |
| 3 | {u,x,v,y} | — | — | 5,u | — | 6,y |
| 4 | {u,x,v,y,w} | — | — | — | — | 6,y |
| 5 | {u,x,v,y,w,z} | — | — | — | — | — |

**Kết quả shortest paths từ u:**
- u→x: cost 2, path u-x
- u→v: cost 3, path u-x-v
- u→w: cost 5, path u-w
- u→y: cost 4, path u-x-v-y
- u→z: cost 6, path u-x-v-y-z

#### Distance Vector — Bellman-Ford

**Phương trình Bellman-Ford:**
```
Dx(y) = min_v { c(x,v) + Dv(y) }
```
- **Dx(y)**: Chi phí đường ngắn nhất từ x đến y, theo ước lượng hiện tại của x
- **c(x,v)**: Chi phí link trực tiếp x → v
- **Dv(y)**: Ước lượng của v về đường ngắn nhất đến y

Mỗi node x duy trì vector `Dx = [Dx(y) for all y in network]`, chia sẻ với hàng xóm, cập nhật khi nhận vector mới.

**Vấn đề Count-to-Infinity:**

Nếu link x-y bị cắt đứt và Dy(x) = ∞ thực, nhưng z nghĩ nó có thể đến x qua y với cost 5:
```
y nhận vector của z: z nói "tao đến x được với cost 5"
y tính: Dy(x) = c(y,z) + Dz(x) = 1 + 5 = 6
z nhận vector của y: y nói "tao đến x được với cost 6"
z tính: Dz(x) = c(z,y) + Dy(x) = 1 + 6 = 7
...cứ tăng dần cho đến ∞
```

**Giải pháp: Poisoned Reverse** — nếu z đến x qua y, thì z báo với y rằng Dz(x) = ∞ → y không dùng z để đến x → ngăn vòng lặp.

---

### 5. Hệ Quả & Liên Kết

Chương 5 hoàn thiện bức tranh về "ai quyết định gói đi đâu". Nhưng tất cả những thứ phức tạp ở tầng network và transport đều giả định rằng hai thiết bị **kề nhau vật lý** (same link) có thể gửi frame cho nhau. Điều gì xảy ra ở cấp độ đó? Làm thế nào thiết bị trên cùng mạng Ethernet tìm thấy nhau? → **Chương 6: Link Layer**.

---

## CHƯƠNG 6: Link Layer & LANs — Nghệ Thuật Chia Sẻ Dây Dẫn

### 1. Bối Cảnh Lịch Sử & Vấn Đề

Năm 1973, Bob Metcalfe — một kỹ sư trẻ tại Xerox PARC — đối mặt với bài toán kết nối vài chục máy tính Alto trong cùng một tòa nhà. Cách hiển nhiên: mỗi cặp máy tính một dây riêng → N² dây với N máy. Không thực tế.

Metcalfe lấy ý tưởng từ... Hawaii. Hệ thống ALOHA (1971) của Đại học Hawaii truyền dữ liệu qua sóng vô tuyến giữa các đảo — nhiều máy tính chia sẻ **một kênh vô tuyến**. Nếu hai máy phát cùng lúc → collision → cả hai đều hỏng → cần giao thức để tránh collision.

Metcalfe phát triển ý tưởng này cho mạng có dây và tạo ra **Ethernet** — chuẩn LAN thống trị cho đến ngày nay. Thay vì mỗi cặp máy một dây, tất cả dùng chung một **bus** (dây đồng trục). Giao thức tránh collision: **CSMA/CD (Carrier Sense Multiple Access / Collision Detection)**.

---

### 2. Khái Niệm Cốt Lõi

**Link Layer phục vụ gì?**

Tầng link nhận **datagram** từ tầng network và đóng gói thành **frame** để gửi qua một link vật lý đơn (one-hop). Không giống TCP giải quyết end-to-end reliability, link layer chỉ lo một link.

**Hai dạng link:**
- **Point-to-point**: Một dây, hai đầu (PPP — Point-to-Point Protocol). Đơn giản.
- **Broadcast**: Nhiều thiết bị chia sẻ một kênh (Ethernet, WiFi). Phức tạp hơn — cần giao thức MAC.

**MAC (Medium Access Control) — Ai được phép nói?**

Ba họ giao thức:
1. **Channel Partitioning**: TDMA (chia thời gian), FDMA (chia tần số) — đảm bảo không collision nhưng lãng phí khi kênh trống.
2. **Random Access**: CSMA/CD (Ethernet), CSMA/CA (WiFi) — hiệu quả cao nhưng có collision.
3. **Taking Turns**: Token Ring, polling — trade-off giữa hai hướng trên.

---

### 3. Cơ Chế Hoạt Động

#### CSMA/CD — Giao Thức Ethernet Kinh Điển

**Logic:**

```
1. CARRIER SENSE: Nghe trước khi nói
   → Nếu kênh bận: chờ
   → Nếu kênh trống: bắt đầu truyền

2. COLLISION DETECTION: Nghe trong khi nói
   → Nếu phát hiện collision (tín hiệu mình gửi ≠ tín hiệu trên bus):
     a. Dừng truyền ngay
     b. Gửi jam signal (48 bits) để báo hiệu collision cho tất cả
     c. Vào BINARY EXPONENTIAL BACKOFF

3. BINARY EXPONENTIAL BACKOFF:
   Sau lần collision thứ n (n ≤ 10):
   → Chờ ngẫu nhiên K × 512 bit times
   → K được chọn ngẫu nhiên từ {0, 1, 2, ..., 2^min(n,10) - 1}
   → Sau 16 lần collision: báo lỗi cho tầng trên
```

**Tại sao cần tối thiểu frame size?**

Để CSMA/CD hoạt động, collision phải được phát hiện **trong khi đang truyền**. Thời gian truyền frame phải ≥ 2 × propagation delay (round-trip time của tín hiệu trên link).

```
Minimum frame size = 2 × d_prop × R (bps)

Ethernet 10Mbps, max segment 2.5km:
d_prop ≈ 2500m / (2×10⁸ m/s) = 12.5μs
Minimum = 2 × 12.5μs × 10Mbps = 250 bits ≈ 64 bytes

Đây chính là lý do Ethernet frame tối thiểu = 64 bytes!
```

---

#### Ethernet Frame Format

```
┌──────────┬──────────┬──────┬──────────────┬─────┐
│Preamble  │ Dest MAC │Src   │  Type/Length │Data │CRC│
│(7B+1B SFD│  (6B)    │MAC   │    (2B)      │46-  │4B │
│10101010..│          │(6B)  │              │1500B│   │
└──────────┴──────────┴──────┴──────────────┴─────┘
```

- **Preamble**: 7 bytes `10101010` + 1 byte `10101011` (SFD) → đồng bộ clock
- **Dest/Src MAC**: Địa chỉ 48-bit (6 bytes), ghi theo hex: `00:1A:2B:3C:4D:5E`
- **Type**: `0x0800` = IPv4, `0x0806` = ARP, `0x86DD` = IPv6
- **CRC**: Cyclic Redundancy Check — phát hiện lỗi (không sửa)

---

#### ARP — Cầu Nối Giữa IP và MAC

**Vấn đề:** Router muốn forward gói đến `192.168.1.100`. Nó biết IP, nhưng để gửi Ethernet frame, cần **MAC address** của thiết bị đó.

**Giải pháp: ARP (Address Resolution Protocol)**

```
1. Router broadcast: "Ai có IP 192.168.1.100? Cho tôi biết MAC của bạn."
   ARP Request: src_IP=192.168.1.1, src_MAC=AA:BB:CC:DD:EE:01
                dst_IP=192.168.1.100, dst_MAC=FF:FF:FF:FF:FF:FF (broadcast)

2. Thiết bị 192.168.1.100 unicast reply:
   ARP Reply: src_IP=192.168.1.100, src_MAC=11:22:33:44:55:66

3. Router lưu vào ARP cache (có TTL ~20 phút)
4. Gửi frame với dst_MAC=11:22:33:44:55:66
```

**ARP Spoofing**: Attacker gửi ARP Reply giả → đầu độc ARP cache → MITM attack. Đây là lý do tại sao các mạng enterprise dùng **Dynamic ARP Inspection** trên switch.

---

#### Switch — Người Quản Lý Thông Minh Của LAN

Switch thay thế hub (chỉ khuếch đại tín hiệu ra tất cả port) bằng khả năng **chuyển frame thông minh**: chỉ gửi frame ra port mà MAC đích kết nối.

**Switch self-learning:**
```
1. Frame đến từ port 1, src_MAC = AA:BB:CC:11:22:33
   → Switch học: "AA:BB:CC:11:22:33 ở port 1" → ghi vào switch table
   
2. Frame dest_MAC = 11:22:33:44:55:66
   → Tra switch table: biết 11:22:33:44:55:66 ở port 3
   → Forward chỉ ra port 3 (không flood)
   
3. Frame dest_MAC = FF:FF:FF:FF:FF:FF (broadcast)
   → Flood ra tất cả port trừ port vào
   
4. Frame dest_MAC không có trong table
   → Flood (unknown unicast)
```

**STP (Spanning Tree Protocol) — Tránh vòng lặp switch:**

Nếu hai switch kết nối hai đường (cho redundancy), broadcast frame sẽ loop mãi mãi (broadcast storm). STP tự động disable một số link để tạo cây không có vòng lặp.

---

### 4. Công Thức / Tính Toán Cụ Thể

#### CSMA/CD — Efficiency

Gọi:
- **t_prop** = thời gian propagation tối đa trên link
- **t_trans** = thời gian truyền một frame

```
Efficiency = 1 / (1 + 5×t_prop/t_trans)
```

**Ví dụ:** Ethernet 1 Gbps, khoảng cách 100m, frame 1500 bytes:
```
t_prop = 100m / (2×10⁸ m/s) = 0.5 μs
t_trans = 1500×8 bits / 10⁹ bps = 12 μs

Efficiency = 1 / (1 + 5×0.5/12) = 1 / (1 + 0.208) ≈ 0.83 = 83%
```

Với frame nhỏ hơn (64 bytes):
```
t_trans = 64×8 / 10⁹ = 0.512 μs
Efficiency = 1 / (1 + 5×0.5/0.512) = 1 / (5.88) ≈ 17%
```

→ **Frame nhỏ rất kém hiệu quả trên Ethernet tốc độ cao** — đây là lý do tại sao Ethernet hiện đại (1Gbps trở lên) thường dùng **full-duplex** (không cần CSMA/CD vì mỗi link point-to-point) và switch thay vì bus.

#### CRC — Cyclic Redundancy Check

**Nguyên lý:** Coi dữ liệu D là một đa thức. Chia D × 2^r cho "generator polynomial" G (r+1 bits), lấy phần dư R → R là CRC.

Gửi frame: D + R
Receiver: Nếu (D+R) mod G = 0 → không lỗi (hoặc lỗi không phát hiện được).

**Ví dụ đơn giản:**

D = `1101`, G = `1011` (r=3, tức CRC-3)

```
D × 2³ = 1101 000

Chia 1101000 cho 1011 (XOR):
  1101000
  1011
  ───────
  0110000
   1011
   ──────
   0101 0
    1011
    ─────
    1100 (remainder)
    
Wait - let's redo properly:
1101000 ÷ 1011:
1101000
1011___  XOR at position 4
────────
 110000
 1011__ XOR at position 3
 ──────
  10100
  1011_ XOR at position 2
  ─────
   0010 (remainder R = 010, padded to 3 bits)

Frame được gửi: 1101 010
Receiver kiểm tra: 1101010 mod 1011 = 0 → OK
```

---

#### VLAN — Phân Đoạn Logic

VLAN (Virtual LAN) cho phép tạo các LAN logic trên cùng hạ tầng vật lý. Frame 802.1Q thêm **VLAN tag** 4 bytes:

```
┌──────────┬──────────┬───────────┬──────┬──────────────┬──────┐
│ Dest MAC │ Src MAC  │VLAN Tag   │Type  │     Data     │ CRC  │
│  (6B)    │  (6B)    │ (4B)      │(2B)  │              │      │
│          │          │0x8100+VID │      │              │      │
└──────────┴──────────┴───────────┴──────┴──────────────┴──────┘
```

Switch chỉ forward frame trong cùng VLAN → isolate traffic giữa các phòng ban (HR vs Engineering vs Finance).

---

### 5. Hệ Quả & Liên Kết

Chương 6 khép lại hành trình top-down: từ Application (HTTP, DNS) → Transport (TCP, UDP) → Network (IP, routing) → Link (Ethernet, ARP, switch). Mỗi tầng giải quyết một vấn đề cụ thể và giao diện rõ ràng với tầng trên và dưới.

Sự kết nối cuối cùng: khi bạn mở `youtube.com`, DNS phân giải tên miền (Ch.2), HTTP gửi request (Ch.2), TCP đảm bảo reliable delivery (Ch.3), IP route các gói qua Internet (Ch.4-5), và Ethernet/WiFi vận chuyển từng frame qua từng link (Ch.6). **Đây là Internet — không phải một phát minh đơn lẻ, mà là một kiến trúc sư đồng thuận của nhiều thế hệ kỹ sư.**

---

## CHƯƠNG 7: Wireless & Mobile Networks — Giải Phóng Dây Dẫn

### 1. Bối Cảnh Lịch Sử & Vấn Đề

Năm 1985, FCC (Ủy ban Truyền thông Liên bang Mỹ) mở cửa ba băng tần ISM (Industrial, Scientific, Medical) — 900 MHz, 2.4 GHz, 5 GHz — cho sử dụng không cần license. Đây là quyết định chính sách có lẽ quan trọng hơn bất kỳ phát minh công nghệ đơn lẻ nào trong lịch sử truyền thông không dây tiêu dùng.

Tại NCR Corporation năm 1991, kỹ sư Vic Hayes (sau được gọi là "Cha đẻ của WiFi") dẫn dắt nhóm thiết kế chuẩn 802.11 đầu tiên để kết nối máy tính tiền thu ngân trong siêu thị — không cần chạy dây Ethernet khắp sàn. Năm 1997, chuẩn 802.11 được IEEE phê duyệt. Năm 1999, Apple đưa WiFi (AirPort) vào iBook — lần đầu tiên người tiêu dùng phổ thông có thể dùng laptop không dây.

Wireless mang đến tự do, nhưng cũng mang đến những thách thức vật lý mà mạng có dây không gặp: **sóng bị phản xạ, nhiễu, suy hao theo khoảng cách bình phương, và điều kỳ lạ nhất — hidden terminal problem**.

---

### 2. Khái Niệm Cốt Lõi

**Wireless ≠ Mobility**

Kurose phân biệt rõ hai khái niệm:
- **Wireless link**: Kết nối không dây (laptop WiFi trong phòng). Thiết bị không di chuyển.
- **Mobility**: Thiết bị di chuyển và duy trì kết nối (smartphone đang gọi video trên xe buýt).

Kết hợp cả hai mới là mạng di động thực sự (cellular networks).

**Đặc tính vật lý của wireless:**

1. **Path loss**: Cường độ tín hiệu giảm tỷ lệ nghịch với bình phương khoảng cách.
   ```
   P_received ∝ P_transmitted / d²
   ```

2. **Multipath fading**: Sóng phản xạ từ tường, đồ vật → đến receiver theo nhiều đường → có thể gây **destructive interference** (tín hiệu triệt tiêu nhau).

3. **Interference**: Lò vi sóng, Bluetooth, các WiFi khác → tất cả dùng chung băng 2.4 GHz.

4. **SNR (Signal-to-Noise Ratio)**: Tỷ lệ tín hiệu/nhiễu — quyết định BER (Bit Error Rate).
   ```
   Cao SNR → BER thấp → có thể dùng modulation cao (QAM-64 = 6 bits/symbol)
   Thấp SNR → BER cao → phải dùng modulation đơn giản (BPSK = 1 bit/symbol)
   ```

---

### 3. Cơ Chế Hoạt Động

#### WiFi 802.11 — CSMA/CA (Collision Avoidance)

Wireless không thể dùng CSMA/CD vì:
1. **Hidden terminal problem**: A và C đều muốn nói với B, nhưng A và C không nghe thấy nhau (bị vật cản chặn) → không phát hiện collision với nhau.
2. **Cannot hear while transmitting**: Tín hiệu gửi đi mạnh hơn nhiều tín hiệu nhận được → không thể "nghe" collision trong khi đang gửi.

**Giải pháp: CSMA/CA (Collision Avoidance)**

```
1. DIFS (DCF Interframe Space): Sau khi kênh trống, chờ thêm DIFS
2. Random Backoff: Chọn ngẫu nhiên số slot (Binary Exponential Backoff)
   → Đếm ngược slot trong khi kênh trống
   → Dừng đếm khi kênh bận, tiếp tục khi trống
3. Khi counter = 0: Gửi frame
4. Chờ ACK:
   → Nếu nhận ACK trong SIFS: Thành công
   → Nếu không có ACK: Assume collision, tăng backoff, thử lại
```

**RTS/CTS (Request to Send / Clear to Send) — Giải quyết Hidden Terminal:**
```
A muốn gửi cho B:
A → RTS (Resource reservation) → B
B → CTS (broadcast) → tất cả nghe được (kể cả C!)
C nghe CTS: biết B đang bận → im lặng trong NAV (Network Allocation Vector)
A → Data → B
B → ACK → A
```

#### 802.11 Frame Format

```
┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
│Frame │Dur/  │Addr1 │Addr2 │Addr3 │Seq   │Addr4 │Payload│CRC│
│Control│ID   │      │      │      │Ctrl  │(opt) │      │   │
│(2B)  │(2B)  │(6B)  │(6B)  │(6B)  │(2B)  │(6B)  │0-2312B│4B│
└──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘
```

**4 địa chỉ thay vì 2** như Ethernet — vì frame có thể đi qua Access Point:
- Addr1: Nhận tiếp theo (AP hoặc wireless receiver)
- Addr2: Gửi tiếp theo (AP hoặc wireless sender)
- Addr3: Đích cuối (router address trong BSS)
- Addr4: Chỉ dùng trong ad-hoc / WDS

#### Cellular Networks — 4G LTE Architecture

```
UE (User Equipment)
    │ (LTE air interface)
    ▼
eNodeB (base station) ─── eNodeB (handoff)
    │
    ▼ (S1 interface)
EPC (Evolved Packet Core):
  ├── MME (Mobility Management Entity): Xác thực, tracking UE
  ├── S-GW (Serving Gateway): Forward data packets
  ├── P-GW (PDN Gateway): Kết nối ra Internet
  └── HSS (Home Subscriber Server): Database subscriber
    │
    ▼
Internet
```

**Handoff (Handover) trong LTE:**

Khi UE di chuyển từ cell này sang cell khác:
1. eNodeB nguồn đo SNR, nhận measurement report từ UE
2. Quyết định handoff → báo eNodeB đích
3. eNodeB đích chuẩn bị tài nguyên
4. UE được lệnh chuyển sang eNodeB đích
5. Traffic được chuyển hướng (path switch) qua S-GW
6. eNodeB nguồn xóa context

---

### 4. Công Thức / Tính Toán Cụ Thể

#### Shannon Capacity — Giới Hạn Lý Thuyết

```
C = B × log₂(1 + SNR)
```
- **C**: Channel capacity (bits/second)
- **B**: Bandwidth (Hz)
- **SNR**: Signal-to-Noise Ratio (linear, không phải dB)

**Ví dụ:** WiFi 802.11ac, channel bandwidth B = 80 MHz, SNR = 30 dB

```
SNR(linear) = 10^(30/10) = 10^3 = 1000

C = 80×10⁶ × log₂(1 + 1000)
  = 80×10⁶ × log₂(1001)
  = 80×10⁶ × 9.97
  ≈ 797 Mbps
```

Đây là lý thuyết. Thực tế 802.11ac đạt ~433 Mbps (1 spatial stream) — overhead, guard intervals, và hiệu quả modulation thực tế làm giảm từ lý thuyết.

**Chuyển đổi dB sang linear:**
```
SNR(dB) = 10 × log₁₀(SNR_linear)
→ SNR_linear = 10^(SNR_dB / 10)
```

#### Free Space Path Loss (FSPL)

```
FSPL (dB) = 20log₁₀(d) + 20log₁₀(f) + 20log₁₀(4π/c)
           ≈ 20log₁₀(d) + 20log₁₀(f) - 147.55
```
- **d**: khoảng cách (meters)
- **f**: tần số (Hz)
- **c**: tốc độ ánh sáng (3×10⁸ m/s)

**Ví dụ:** WiFi 2.4 GHz, khoảng cách 10m:
```
FSPL = 20×log₁₀(10) + 20×log₁₀(2.4×10⁹) - 147.55
     = 20×1 + 20×9.38 - 147.55
     = 20 + 187.6 - 147.55
     = 60.05 dB
```

Nếu AP phát 20 dBm (~100mW), receiver threshold = -70 dBm:
```
P_received = 20 dBm - 60.05 dB = -40.05 dBm >> -70 dBm → kết nối tốt
```

---

### 5. Hệ Quả & Liên Kết

Chương 7 khép lại "biên niên sử" này ở một địa điểm phù hợp: mọi tầng công nghệ từ ARPANET 1969 đến 5G 2020 đều phải đối mặt với cùng một câu hỏi triết học — *Làm thế nào để chia sẻ tài nguyên hạn chế (bandwidth, channel, địa chỉ) giữa nhiều người dùng một cách công bằng và hiệu quả?* Câu trả lời của mỗi thế hệ — từ CSMA/CD đến OFDMA của LTE, từ IP/32-bit đến IPv6/128-bit — phản ánh sự tiến bộ không ngừng của kỹ thuật mạng.

---

## TÓM TẮT — TLDR

| Chương | Câu hỏi cốt lõi | Giải pháp | Giao thức chính |
|---|---|---|---|
| Ch.1 | Internet là gì? Gói tin di chuyển thế nào? | Packet switching, layered architecture | TCP/IP stack |
| Ch.2 | Ứng dụng giao tiếp thế nào qua Internet? | Client-server, P2P, socket API | HTTP, DNS, SMTP |
| Ch.3 | Ai đảm bảo dữ liệu đến đúng, đủ? | UDP (best-effort) vs TCP (reliable + congestion control) | TCP, UDP |
| Ch.4 | Gói tin tìm đường thế nào qua router? | IP addressing, CIDR, NAT, forwarding table | IP, DHCP, NAT |
| Ch.5 | Forwarding table được điền thế nào? | Dijkstra (OSPF), Bellman-Ford, BGP policy | OSPF, BGP |
| Ch.6 | Hai thiết bị cùng link giao tiếp thế nào? | MAC protocols, ARP, Ethernet frame, switch | Ethernet, ARP |
| Ch.7 | Không dây khác gì có dây? | CSMA/CA (thay CSMA/CD), Shannon limit | 802.11, LTE |

**Chuỗi nhân quả qua các chương:**
```
Không có reliable mạng (Ch.1) 
→ TCP bù đắp ở Application (Ch.2-3)
→ IP cung cấp global addressing (Ch.4)
→ Routing algorithms điền forwarding table (Ch.5)
→ Link layer vận chuyển từng hop (Ch.6)
→ Wireless mở rộng mọi thứ ra không gian (Ch.7)
```

**Công thức cần nhớ:**
- Transmission delay: `d_trans = L/R`
- Propagation delay: `d_prop = d/s`
- TCP throughput: `≈ MSS / (RTT × √p)`
- Shannon capacity: `C = B × log₂(1 + SNR)`
- Minimum Ethernet frame: `2 × d_prop × R` (→ 64 bytes)
