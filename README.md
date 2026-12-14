#  🌐 Panduan Belajar Network Engineer (Dari 0 Sampai Mahir)

Selamat datang di **Ruang Belajar Jaringan Komputer (Network Engineering Hub)**!  
Project ini **bukan** project pembuatan aplikasi atau pemrograman, melainkan **Buku Pintar, Peta Jalan (*Roadmap*), dan Dokumentasi Belajar Terstruktur** untuk menguasai dunia Jaringan Komputer & Administrasi Sistem mulai dari nol hingga siap terjun ke dunia profesional.

Seluruh struktur folder dan materi di sini disusun **100% selaras dengan [Network Engineer Roadmap](network-engineer.pdf)** agar kamu tidak pernah bingung harus mulai dari mana dan apa yang harus dipelajari selanjutnya.

---

## 🗺️ Peta Visual Perjalanan Belajar (4 Fase Menuju Mahir)

Agar belajarmu terasa ringan dan terarah, **15 Bab di dalam Roadmap** kita kelompokkan menjadi **4 Fase Bertahap**:

```mermaid
flowchart TD
    subgraph F1 ["🌱 FASE 1: FONDASI & KONSEP DASAR (Pemula / Dari 0)"]
        B01["01. Introduction &\nTerminologi Dasar"] --> B02["02. What are Networks?\n(Tipe & Arsitektur Jaringan)"]
        B02 --> B03["03. Network Devices\n(Modem, Switch, Router, AP)"]
        B03 --> B04["04. OSI Model\n(7 Layers)"]
        B04 --> B05["05. TCP/IP Model\n(4 Layers)"]
    end

    subgraph F2 ["🧱 FASE 2: INTI NETWORK ENGINEERING (Wajib Kuasai!)"]
        B06["06. IP Addressing\n(IPv4, IPv6, Public/Private, ARP)"] --> B07["07. Subnetting\n(Subnet Mask, CIDR, VLSM)"]
        B07 --> B08["08. Routing\n(Static/Dynamic, OSPF, BGP)"]
        B08 --> B09["09. Switching\n(MAC Table, VLAN, STP, LACP)"]
    end

    subgraph F3 ["🚀 FASE 3: LAYANAN, WIRELESS & OPTIMASI INFRASTRUKTUR"]
        B10["10. DNS\n(Cara Kerja & DNS Servers)"] --> B11["11. Wireless Networking\n(WiFi, Controller, WPA)"]
        B11 --> B12["12. Load Balancer\n(Round Robin, Failover)"]
        B12 --> B13["13. QoS - Quality of Service\n(Traffic Shaping & Prioritas)"]
    end

    subgraph F4 ["🛡️ FASE 4: KEAMANAN & PEMANTAUAN JARINGAN (Level Mahir)"]
        B14["14. Network Security\n(Firewall, VPN, IDS/IPS, Zero Trust)"] --> B15["15. Observability\n(Wireshark, Nmap, NetFlow, SNMP)"]
    end

    F1 ==> F2 ==> F3 ==> F4
```

---

## 📂 Struktur Folder Project

Klik nama bab di bawah ini untuk langsung membuka materi lengkap, analogi mudah, dan visualisasi di masing-masing folder:

```text
Network Map/
├── 📄 README.md                         <-- Halaman Pusat Navigasi & Progress Tracker (Kamu di sini)
├── 📄 network-engineer.pdf              <-- Referensi Asli Peta Jalan Network Engineer
│
├── 📁 01-Introduction/                  <-- Cara kerja Internet, Istilah Dasar, Media Kabel/Optik, & Core Protocols
├── 📁 02-What-are-Networks/             <-- LAN, WAN, MAN, WLAN, PAN, SAN, VPN, Cloud, Client-Server vs P2P
├── 📁 03-Network-Devices/               <-- Bedah fungsi Modem, Hub, Switch, Router, & Access Point
├── 📁 04-OSI-Model/                     <-- Memahami 7 Lapisan OSI dengan analogi pengiriman paket
├── 📁 05-TCP-IP-Model/                  <-- 4 Lapisan praktis Internet serta perbandingan TCP vs UDP
├── 📁 06-IP-Addressing/                 <-- IPv4 vs IPv6, IP Public vs Private (NAT), serta IP vs MAC vs ARP
├── 📁 07-Subnetting/                    <-- Cara mudah hitung Subnet Mask, CIDR (/24 - /30), VLSM, & Supernetting
├── 📁 08-Routing/                       <-- Default Gateway, Static vs Dynamic Routing, RIP, OSPF, EIGRP, BGP, MPLS
├── 📁 09-Switching/                     <-- MAC Address Table, sekat virtual VLAN, anti-looping STP, & Link Aggregation
├── 📁 10-DNS/                           <-- Buku telepon Internet & Public DNS (Cloudflare, Google, OpenDNS, Quad9)
├── 📁 11-Wireless-Networking/           <-- Standar WiFi, AP & Controller, Bluetooth, Hotspot, 4G/5G, WPA vs WPS
├── 📁 12-Load-Balancer/                 <-- Pembagi beban server: Round Robin, Least Connections, & Failover
├── 📁 13-QoS-Quality-of-Service/        <-- Jalur VIP anti-lag: Packet Prioritization & Traffic Shaping
├── 📁 14-Network-Security/              <-- 6 Tipe Firewall, VPN (IPSec/SSL), Enkripsi, DDoS, IDS/IPS, Zero Trust
└── 📁 15-Observability/                 <-- Mata elang Engineer: Wireshark, Nmap, NetFlow/sFlow, & SNMP
```

---

## ✅ Master Progress Tracker (Pantau Kemajuan Belajarmu!)

Cara pakai: Ganti tanda `- [ ]` menjadi `- [x]` setiap kali kamu selesai mempelajari dan memahami satu bab atau sub-materi!

### 🌱 Fase 1: Fondasi & Konsep Dasar
- [ ] **[Bab 01 - Introduction](./01-Introduction/README.md)**
  - [ ] *How does the Internet Work?*
  - [ ] *Basic Terminology* (Client, Server, Host, Packet, Frame, Bandwidth, Latency, Throughput, Protocol, Port, Socket, IP, MAC, ARP)
  - [ ] *Transmission Media Types* (Kabel Tembaga/UTP, Fiber Optik, Wireless)
  - [ ] *Core Protocols* (HTTP/HTTPS, SSL/TLS, SSH, FTP/SFTP, SMTP/IMAP, DHCP, NTP/SNTP)
- [ ] **[Bab 02 - What are Networks?](./02-What-are-Networks/README.md)**
  - [ ] *Network Types* (PAN, LAN, WLAN, MAN, WAN, SAN, VPN, Cloud)
  - [ ] *Client-Server Network* vs *Peer-to-Peer (P2P) Network*
- [ ] **[Bab 03 - Network Devices](./03-Network-Devices/README.md)**
  - [ ] Modem, Hub, Switch, Router, dan Access Point
- [ ] **[Bab 04 - OSI Model](./04-OSI-Model/README.md)**
  - [ ] 7 Layers: *Physical, Data Link, Network, Transport, Session, Presentation, Application*
- [ ] **[Bab 05 - TCP/IP Model](./05-TCP-IP-Model/README.md)**
  - [ ] 4 Layers: *Network Access, Internet, Transport (TCP vs UDP), Application*

### 🧱 Fase 2: Inti Network Engineering
- [ ] **[Bab 06 - IP Addressing](./06-IP-Addressing/README.md)**
  - [ ] IPv4 vs IPv6
  - [ ] Public vs Private Addresses (& konsep NAT)
  - [ ] IP vs MAC vs ARP
- [ ] **[Bab 07 - Subnetting](./07-Subnetting/README.md)**
  - [ ] Subnet Masks & CIDR (`/24` s/d `/30`)
  - [ ] VLSM (*Variable Length Subnet Mask*) & Supernetting
- [ ] **[Bab 08 - Routing](./08-Routing/README.md)**
  - [ ] Default Gateway, Static vs Dynamic Routing
  - [ ] Routing Protocols: RIP, OSPF, EIGRP, BGP, dan MPLS
- [ ] **[Bab 09 - Switching](./09-Switching/README.md)**
  - [ ] MAC Address Tables, VLANs, STP (*Spanning Tree Protocol*), & Link Aggregation

### 🚀 Fase 3: Layanan, Wireless & Optimasi Infrastruktur
- [ ] **[Bab 10 - DNS](./10-DNS/README.md)**
  - [ ] Cara kerja DNS & DNS Records (`A`, `AAAA`, `CNAME`, `MX`, `TXT`)
  - [ ] Public DNS Servers (Cloudflare `1.1.1.1`, Google `8.8.8.8`, OpenDNS, Quad9 `9.9.9.9`)
- [ ] **[Bab 11 - Wireless Networking](./11-Wireless-Networking/README.md)**
  - [ ] WiFi Standards (2.4 GHz vs 5/6 GHz), Access Points & Controllers
  - [ ] Bluetooth Basics, Hotspot & Tethering, Mobile Networks (4G/5G)
  - [ ] Wireless Security (WPA2/WPA3 vs WPS)
- [ ] **[Bab 12 - Load Balancer](./12-Load-Balancer/README.md)**
  - [ ] Round Robin, Least Connections, & Failover
- [ ] **[Bab 13 - QoS (Quality of Service)](./13-QoS-Quality-of-Service/README.md)**
  - [ ] Packet Prioritization & Traffic Shaping

### 🛡️ Fase 4: Keamanan & Pemantauan Jaringan (Mahir)
- [ ] **[Bab 14 - Network Security](./14-Network-Security/README.md)**
  - [ ] Firewalls (Packet Filtering, Stateful, NGFW, Proxy, Circuit Level, WAF)
  - [ ] VPNs (IPSec vs SSL VPN, Site-to-Site vs Remote Access)
  - [ ] Encryption Basics, Network Attacks (DoS & DDoS), IDS / IPS, & Zero Trust Architecture
- [ ] **[Bab 15 - Observability](./15-Observability/README.md)**
  - [ ] Wireshark, Nmap, NetFlow / sFlow, & SNMP

---

## 🧰 Contekan Cepat Command Line (CLI) Wajib Network Engineer

Kita tidak menggunakan kode pemrograman di sini, melainkan **Perintah Terminal (CLI)** sehari-hari untuk memeriksa dan mendiagnosis jaringan:

| Tujuan Pemeriksaan | Perintah di Windows (CMD/PowerShell) | Perintah di Linux / macOS |
| :--- | :--- | :--- |
| Cek IP Address, Subnet Mask, & Gateway | `ipconfig` atau `ipconfig /all` | `ip a` atau `ifconfig` |
| Tes sambungan & Latency ke perangkat lain | `ping 8.8.8.8` | `ping -c 4 8.8.8.8` |
| Lacak rute lompatan Router sampai tujuan | `tracert google.com` | `traceroute google.com` |
| Cek daftar MAC Address tetangga di LAN | `arp -a` | `ip neigh` atau `arp -a` |
| Cek terjemahan nama domain ke IP (DNS) | `nslookup google.com` | `dig google.com` atau `nslookup google.com` |
| Lihat port & koneksi TCP/UDP yang aktif | `netstat -an` | `ss -tuln` atau `netstat -tuln` |
| Lihat tabel rute (Routing Table) lokal | `route print` | `ip route` |
| Cek detail sinyal & keamanan WiFi | `netsh wlan show interfaces` | `iwconfig` / `nmcli dev wifi` |

---

## 🛠️ Cara Meng-Upgrade & Memperluas Project Belajar Ini

Seiring bertambahnya ilmu kuliah dan praktikummu di jurusan **Sistem Komputer**, kamu bisa membangun folder ini menjadi **Portofolio & Ensiklopedia Jaringan Pribadimu**:

1. **Tambahkan Catatan Kuliah & Rangkuman Sendiri:**  
   Di dalam tiap folder bab, buat file teks/markdown baru seperti `catatan-dosen.md` atau `latihan-soal.md`.
2. **Simpan File Simulasi Topologi Lab:**  
   Saat kamu mulai berlatih merakit jaringan virtual menggunakan **Cisco Packet Tracer** (`.pkt`) atau **GNS3 / EVE-NG**, buat subfolder `lab/` di dalam bab terkait (misal `08-Routing/lab/latihan-ospf.pkt` beserta gambar screenshot topologinya!).
3. **Dokumentasikan Hasil Eksperimen Wireshark:**  
   Di folder `15-Observability/`, simpan tangkapan paket hasil belajarmu dan tulis analisis singkat bagaimana wujud paket `ARP`, `ICMP`, atau `TCP Handshake` yang kamu temukan.
4. **Naik Kelas ke Roadmap Lanjutan:**  
   Setelah semua kotak `[x]` di atas tercentang, kamu bisa membuat folder besar tahap lanjutan seperti `16-Linux-Sysadmin/`, `17-MikroTik-dan-Cisco-Lab/`, hingga melanjutkan ke jalur **Cybersecurity**, **DevOps**, atau **System Design**!

---
*Selamat belajar, calon Network Engineer & Sysadmin andal! Ingat: setiap ahli jaringan kelas dunia juga pernah memulai dari memahami apa itu `ping` dan `192.168.1.1`.* 🚀
#   M o d u l - N e t w o r k - E n g i n e e r  
 