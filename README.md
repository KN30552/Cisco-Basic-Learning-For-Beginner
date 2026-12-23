# Cisco-Basic-Learning-For-Beginner

Các bài lab Cisco Packet Tracer cơ bản.

| Bài | File lab |
|---|---|
| 1. DHCP và DHCP Relay | [BASICDHCP.pkt](BASICDHCP.pkt) |
| 2. Default Routing | [BASICROUTING.pkt](BASICROUTING.pkt) |

Báo cáo Word: [BaoCao_Lab_DHCP_DefaultRouting.docx](BaoCao_Lab_DHCP_DefaultRouting.docx)

## BÁO CÁO 1: DHCP VÀ DHCP RELAY

Phần mềm: Cisco Packet Tracer

### 1. Tên bài Lab

Cấu hình DHCP Server cấp IP cho hai mạng LAN khác mạng với server, dùng
DHCP Relay (file BASICDHCP.pkt).

### 2. Nội dung thực hiện

- Quan sát mô hình gồm 1 router Cisco 2911, 1 server và 2 PC.

- Đặt IP cho 3 cổng router và cho server.

- Bật dịch vụ DHCP trên server, tạo 2 pool cho 2 mạng LAN.

- Cấu hình ip helper-address trên 2 cổng nối xuống PC.

- Chuyển PC0, PC1 sang chế độ nhận IP tự động.

### 3. Configuration

#### Bảng địa chỉ

| **Thiết bị** | **Cổng** | **IP / Mask**  | **Gateway** | **DNS** |
|--------------|----------|----------------|-------------|---------|
| Router0      | g0/0     | 8.8.8.1 /24    | —           | —       |
| Router0      | g0/1     | 10.10.10.1 /24 | —           | —       |
| Router0      | g0/2     | 20.20.20.1 /24 | —           | —       |
| DHCP Server  | Fa0      | 8.8.8.8 /24    | 8.8.8.1     | —       |
| PC0          | Fa0      | DHCP           | 10.10.10.1  | 8.8.8.8 |
| PC1          | Fa0      | DHCP           | 20.20.20.1  | 8.8.8.8 |

/24 tương ứng subnet mask 255.255.255.0.

#### Router0

```
enable
configure terminal
interface g0/0
ip address 8.8.8.1 255.255.255.0
no shutdown
interface g0/1
ip address 10.10.10.1 255.255.255.0
ip helper-address 8.8.8.8
no shutdown
interface g0/2
ip address 20.20.20.1 255.255.255.0
ip helper-address 8.8.8.8
no shutdown
end
write memory
```

#### DHCP Server (Services \> DHCP: On)

| **Pool** | **Gateway** | **Start IP** | **DNS** | **Tối đa** |
|----------|-------------|--------------|---------|------------|
| LAN_PC0  | 10.10.10.1  | 10.10.10.2   | 8.8.8.8 | 50         |
| LAN_PC1  | 20.20.20.1  | 20.20.20.2   | 8.8.8.8 | 50         |

VLAN: bài này chưa cấu hình VLAN và không có switch. Nhãn “VLAN 10”,
“VLAN 20” trên mô hình thực chất là hai mạng LAN nối vào hai cổng
router.

#### Kết quả

File lab ghi nhận server đã cấp 10.10.10.2 cho PC0 và 20.20.20.2 cho
PC1.

### 4. Knowledge

#### Nguyên lý hoạt động

DHCP tự động cấp IP, subnet mask, gateway và DNS. Quá trình gồm 4 bước
(DORA):

- Discover: PC gửi broadcast để tìm DHCP server.

- Offer: server đề nghị một địa chỉ IP.

- Request: PC xin dùng địa chỉ đó.

- Acknowledge: server xác nhận.

Router không chuyển broadcast sang mạng khác. Lệnh ip helper-address
giúp router nhận yêu cầu của PC rồi gửi thẳng (unicast) đến server.
Server dựa vào địa chỉ cổng router đã nhận yêu cầu để chọn đúng pool.

#### Vai trò thiết bị

- Router0: làm gateway cho các mạng, chuyển tiếp yêu cầu DHCP.

- Server: quản lý và cấp phát địa chỉ IP.

- PC0, PC1: DHCP client, nhận cấu hình tự động.

#### Vấn đề cần lưu ý và bài học

- Server thiếu gateway thì không gửi trả lời về mạng khác được.

- Đặt helper-address ở cổng phía PC, không đặt ở cổng phía server.

- Mỗi mạng LAN cần một pool đúng dải và đúng gateway.

- Cổng router mặc định bị tắt, phải gõ no shutdown.

- Dòng router rip đang để trống trong cấu hình là không cần thiết vì các
  mạng đều nối trực tiếp.

### 5. Ý nghĩa bài Lab

Trong công ty, trường học, một DHCP server đặt tập trung có thể cấp IP
cho nhiều phòng ban. Người quản trị không phải đặt IP thủ công cho từng
máy, giảm trùng địa chỉ và dễ thay đổi cấu hình.

### 6. Kết quả

![Ảnh](images/images/image1.png)

*Hình 1. Mô hình lab DHCP*

![Ảnh](images/images/image2.png)
![Ảnh](images/images/image3.png)

![Ảnh](images/images/image4.png)

Đánh giá: cả hai PC đã được server cấp đúng dải địa chỉ, đạt yêu cầu cấp
IP tự động qua DHCP Relay.

## BÁO CÁO 2: DEFAULT ROUTING

Phần mềm: Cisco Packet Tracer

### 1. Tên bài Lab

Cấu hình Default Route và Static Route để mạng LAN đi ra mạng Internet
mô phỏng (file BASICROUTING.pkt).

### 2. Nội dung thực hiện

- Quan sát mô hình gồm 3 router, 1 switch, 1 router Wi-Fi, 1 PC và 1
  laptop.

- Đặt IP cho các cổng router, tạo Loopback 8.8.8.8 giả lập Internet.

- Cấu hình default route và static route.

- Cấu hình DHCP trên ROUTER-VIETTEL; cho PC và laptop nhận IP tự động.

### 3. Configuration

#### Bảng địa chỉ

| **Thiết bị**   | **Cổng**  | **IP / Mask**     | **Nối đến**    |
|----------------|-----------|-------------------|----------------|
| INTERNET       | g0/0      | 100.100.100.1 /30 | VIETTEL        |
| INTERNET       | Loopback0 | 8.8.8.8 /32       | —              |
| VIETTEL        | g0/0      | 100.100.100.2 /30 | INTERNET       |
| VIETTEL        | g0/1      | 172.16.10.1 /30   | ROUTER-VIETTEL |
| ROUTER-VIETTEL | g0/0/1    | 172.16.10.2 /30   | VIETTEL        |
| ROUTER-VIETTEL | g0/0/0    | 192.168.0.1 /24   | SWITCH         |
| WIFI: PHUC     | LAN       | 192.168.0.254 /24 | SWITCH         |

/30 = 255.255.255.252 (2 địa chỉ dùng được); /24 = 255.255.255.0; /32 =
255.255.255.255.

#### Định tuyến

INTERNET:

```
ip route 172.16.10.0 255.255.255.252 100.100.100.2
ip route 192.168.0.0 255.255.255.0 100.100.100.2
```

VIETTEL:

```
ip route 0.0.0.0 0.0.0.0 100.100.100.1
ip route 192.168.0.0 255.255.255.0 172.16.10.2
```

ROUTER-VIETTEL:

```
ip route 0.0.0.0 0.0.0.0 172.16.10.1
```

#### DHCP và DNS trên ROUTER-VIETTEL

```
ip dhcp excluded-address 192.168.0.1 192.168.0.99
ip dhcp excluded-address 192.168.0.200 192.168.0.254
ip dhcp pool LAN
network 192.168.0.0 255.255.255.0
default-router 192.168.0.1
dns-server 8.8.8.8
```

Switch dùng cấu hình mặc định, không chia VLAN riêng (tất cả cổng thuộc
VLAN 1). Địa chỉ 8.8.8.8 được khai báo làm DNS nhưng mô hình chưa có
dịch vụ DNS thật.

### 4. Knowledge

#### Nguyên lý hoạt động

- Router xem địa chỉ đích và tra bảng định tuyến để chọn đường đi.

- Static route: người quản trị tự khai báo đường đến một mạng cụ thể.

- Default route (0.0.0.0 0.0.0.0): dùng khi không có route nào cụ thể
  hơn khớp với đích.

- Gói tin phải có cả đường đi và đường về, nên INTERNET cần route ngược
  lại mạng LAN.

#### Vai trò thiết bị

- INTERNET: giả lập mạng bên ngoài.

- VIETTEL: giả lập router nhà mạng, nối khách hàng với Internet.

- ROUTER-VIETTEL: gateway của mạng LAN, cấp DHCP.

- SWITCH: kết nối các thiết bị trong LAN.

- WIFI: PHUC: phát sóng cho thiết bị không dây.

- PC, laptop: thiết bị người dùng.

#### Vấn đề phát sinh và cách khắc phục

Lúc đầu trong file lab, PC và laptop nhận gateway 192.168.0.254 (router
Wi-Fi) thay vì 192.168.0.1. Nguyên nhân: router Wi-Fi vẫn bật DHCP, nên
trong LAN có hai DHCP server. Router Wi-Fi được nối bằng cổng LAN, cổng
Internet của nó không nối, nên máy dùng gateway .254 sẽ không ra được
mạng ngoài.

Cách khắc phục:

- WIFI: PHUC \> GUI \> Setup: tắt DHCP Server (Disabled), bấm Save
  Settings.

- Trên PC và laptop: chuyển sang Static rồi chọn lại DHCP.

- Kiểm tra lại: gateway phải là 192.168.0.1.

Ngoài ra, cần gõ write memory trên các router để không mất cấu hình khi
khởi động lại.

### 5. Ý nghĩa bài Lab

Đây là mô hình thu nhỏ của mạng gia đình hoặc văn phòng kết nối Internet
qua nhà mạng. Router phía khách hàng chỉ cần một default route về nhà
mạng, không phải khai báo từng mạng trên Internet.

### 6. Kết quả

![Ảnh](images/images/image5.png)

*Hình 2. Sơ đồ lab (vẽ lại từ cấu hình trong file)*

![Ảnh](images/images/image6.png)

![Ảnh](images/images/image7.png)
![Ảnh](images/images/image8.png)
![Ảnh](images/images/image9.png)

![Ảnh](images/images/image10.png)

![Ảnh](images/images/image11.png)
![Ảnh](images/images/image12.png)
![Ảnh](images/images/image13.png)

Đánh giá: phần địa chỉ và định tuyến trên 3 router đã khai báo đủ đường
đi và đường về. Sau khi tắt DHCP trên router Wi-Fi, PC nhận IP 192.168.0.100, gateway 192.168.0.1 và ping được đến 8.8.8.8.
