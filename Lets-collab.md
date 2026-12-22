# SSH Lab — หนึ่งเซิร์ฟเวอร์ หลายอุปกรณ์

> **งานกลุ่ม [ Let's Collab ]**
> ให้สมาชิกทุกคน `ssh` เข้ามาที่เครื่องเดียวกันพร้อมกัน แล้วตรวจด้วยคำสั่ง `who`

---

## ข้อมูลเซิร์ฟเวอร์

| หัวข้อ | รายละเอียด |
|:------:|:-----------|
| **ระบบ** | Ubuntu 22.04 LTS บน WSL2 (ทำงานบน Windows 11) |
| **IP** | `192.168.21.106` |
| **พอร์ต SSH** | `2222` |
| **เครือข่าย** | Wi-Fi วงเดียวกัน, WSL ใช้โหมด mirrored |

**คำสั่งเชื่อมต่อ**

```bash
ssh <user>@192.168.21.106 -p 2222
```

---

## ใครต่อเข้ามาจากไหน

แต่ละคนใช้ชื่อของตัวเองเป็น username และเชื่อมต่อมาจากแอปคนละแบบ

| Username | ระบบ | แอป | Terminal | IP ที่ `who` แสดง |
|:---------|:--------|:-------|:--------:|:------------------|
| **`pichayachai`** | macOS | Terminal | `pts/3` | `192.168.21.102` |
| **`chanon`** | iPadOS | WebSSH | `pts/4` | `192.168.21.116` |
| **`sahasap`** | Android | Termius | `pts/5` | `192.168.21.108` |

---

## ขั้นตอนการทำ

### 1. ติดตั้งเซิร์ฟเวอร์

ลง Ubuntu 22.04 บน WSL2 แล้วติดตั้ง `openssh-server`

### 2. สร้างผู้ใช้ตามชื่อสมาชิก

```bash
sudo adduser pichayachai
sudo adduser chanon
sudo adduser sahasap
```

### 3. เปลี่ยนพอร์ตเป็น 2222

Ubuntu 22.04 เปิด sshd ผ่าน `ssh.socket` จึงต้องตั้งที่ socket

```bash
mkdir -p /etc/systemd/system/ssh.socket.d
cat > /etc/systemd/system/ssh.socket.d/listen.conf <<'EOF'
[Socket]
ListenStream=
ListenStream=2222
EOF
systemctl daemon-reload
systemctl restart ssh.socket ssh
```

### 4. ให้เครื่องอื่นในวง Wi-Fi เข้าถึง WSL

ตั้ง `networkingMode=mirrored` ใน `.wslconfig` แล้ว `wsl --shutdown`

### 5. เปิดไฟร์วอลล์พอร์ต 2222

เปิดทั้งกฎขาเข้าของ **Windows Firewall** และกฎ **Hyper-V Firewall**

### 6. เชื่อมต่อพร้อมกัน

แต่ละคนรัน `ssh <ชื่อ>@192.168.21.106 -p 2222` จากแอปของตัวเอง แล้วรัน `whoami` และ `who`

---

## ผลการทดสอบ

### ฝั่งเซิร์ฟเวอร์

ผลลัพธ์ `who` แสดงผู้ใช้ทั้งสามคนที่เชื่อมต่ออยู่พร้อมกัน พร้อม IP ต้นทางของแต่ละเครื่อง

![ผลลัพธ์ who บนเซิร์ฟเวอร์](/images/server-lc.png)

### ฝั่งผู้ใช้

#### sahasap — Android (Termius)

![sahasap บน Android](/images/sahasap-lc.jpg)

#### chanon — iPadOS (WebSSH)

![chanon บน iPadOS](/images/chanon-lc.png)

#### pichayachai — macOS (Terminal)

![pichayachai บน macOS](/images/pichayachai-lc.png)

---

## สมาชิกกลุ่ม CTUK

| ชื่อ - นามสกุล | รหัสนิสิต | GitHub Page |
|:---------------|:---------:|:-----------:|
| Pichayachai Kladprom | 6630200438 | [เปิดเว็บ](https://pichayachai-klad.github.io/Lets-collab) |
| Chanon Sirisuk | 6630200128 | [เปิดเว็บ](https://chanon-git-hub.github.io/Lets-collab) |
| Sahasap Photikham | 6630200616 | [เปิดเว็บ](https://salmon645.github.io/Lets-collab) |
