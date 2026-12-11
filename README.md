# Praktikum Jaringan Komputer 2025

Kumpulan laporan dan file proyek praktikum Jaringan Komputer, mulai dari analisis paket sampai membangun jaringan lengkap di **GNS3**.

| NRP | Nama | Kelas |
|:---:|:---|:---:|
| 5025241021 | Kartika Nana Naulita | A |

## Daftar Modul

| Modul | Topik | Laporan | File GNS3 |
|:---:|---|:---:|:---:|
| 1 | Analisis paket dengan Wireshark (TCP, Telnet, HTTP, FTP) | [Buka](jarkom-modul-1-K-naulita/README.md) | Tidak ada |
| 2 | Subnetting, routing, akses internet, DHCP | [Buka](jarkom-modul-2-K-naulita/README.md) | [Unduh](jarkom-modul-2-K-naulita/Jarkom2.gns3project) |
| 3 | DNS, web server Nginx, reverse proxy, load balancing | [Buka](jarkom-modul-3-K-naulita/README.md) | [Unduh](jarkom-modul-3-K-naulita/jarkom3.gns3project) |
| 4 | VLSM, dynamic routing, firewall | [Buka](jarkom-modul-4-K-naulita/README.md) | [Unduh](jarkom-modul-4-K-naulita/Jarkom%20M4.gns3project) |
| Final | Gabungan seluruh materi | [Buka](jarkom-modul-final-K-naulita/README.md) | [Unduh](jarkom-modul-final-K-naulita/FP%20Jarkom.gns3project) |

## Modul 2: Routing dan DHCP

19 node, 18 link.

![Pembagian subnet Modul 2](https://i.imgur.com/fQzhChA.png)

- Pembagian subnet dan konfigurasi routing antar node
- Akses internet untuk seluruh node
- DHCP server dengan rentang IP khusus, lease time, dan IP tetap
- DHCP failover dan load balancing

## Modul 3: DNS dan Web Server

14 node, 13 link.

![Topologi Modul 3](https://i.imgur.com/rFZ9aId.png)

- DNS master dan slave, CNAME, serta delegasi subdomain
- Web server Nginx dengan custom access log
- Reverse proxy dan load balancing ke tiga web server

## Modul 4: Routing dan Firewall

17 node, 16 link.

![Topologi Modul 4](https://i.imgur.com/9iGAeYl.png)

- Subnetting dengan metode VLSM
- Dynamic routing dan akses internet
- Aturan `iptables` untuk membatasi port, SSH, ICMP, protokol, dan jam akses
- Logging paket yang di-drop

## Final: Jaringan Terintegrasi

31 node, 30 link.

![Topologi Final](https://i.imgur.com/F5A7O7C.png)

- VLSM, static routing, lalu migrasi ke dynamic routing
- DHCP, DNS master dan slave
- Web server Nginx dan reverse proxy dengan round robin
- Firewall dan logging

## Tools

GNS3, Docker, Wireshark, iptables, FRRouting (RIP), ISC DHCP, BIND9, Nginx
