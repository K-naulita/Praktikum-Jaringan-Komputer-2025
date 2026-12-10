| Name                 | NRP        | Class |
| -------------------- | ---------- | :---: |
| Kartika Nana Naulita | 5025241021 |   A   |

## Put your topology config image here!

![Screenshot Description](https://i.imgur.com/9iGAeYl.png)

## Put your GNS3 Project file here!

[GNS3 Jarkom M4](./Jarkom%20M4.gns3project)

<br>

## Soal 1

> Lakukan subnetting pada topologi diatas menggunakan metode VLSM: [Referensi](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-4/Subnetting#2-vlsm-variable-length-subnet-masking)  
> _Cantumkan juga tabel dan diagram pembagian subnet pada laporan praktikum_.

> _Subnet the topology above using the VLSM method: [Reference](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-4/Subnetting#2-vlsm-variable-length-subnet-masking)_  
> _Also include the subnet table and diagram in the lab report._

**Answer:**

- Screenshot

  ![SS](https://i.imgur.com/zEz3YdS.png)
  ![SS](https://i.imgur.com/zdzHDVx.png)

- Explanation

  `Pada tahap pertama, proses subnetting dilakukan menggunakan metode Variable Length Subnet Mask (VLSM) untuk membagi jaringan besar menjadi beberapa subnet yang sesuai dengan kebutuhan host pada masing-masing segmen topologi. Daftar kebutuhan host terlebih dahulu dihitung berdasarkan spesifikasi: subnet IT membutuhkan total 50 + 25 + 40 host, HR membutuhkan 250 dan 200 host, sedangkan server seperti Web Server dan DB Server membutuhkan jumlah lebih kecil seperti 12–25 host. Setiap kebutuhan ini kemudian dicocokkan dengan ukuran subnet minimum menggunakan rumus 2ⁿ ≥ jumlah host + 2, karena setiap subnet memerlukan alamat untuk Network ID dan Broadcast. Dengan metode ini, subnet terbesar dialokasikan terlebih dahulu untuk menghindari kehabisan ruang pada blok IP yang disediakan.`

  `Setelah perhitungan kapasitas selesai, setiap subnet diberikan blok CIDR paling efisien berdasarkan urutan kebutuhan terbesar ke terkecil. Misalnya, HR-PC-1 dan HR-PC-2 membutuhkan total 450 host, sehingga dipilih subnet /23 (512 alamat), menghasilkan Subnet A8: 10.14.2.0/23. Kelompok IT-PC yang berjumlah 115 host dialokasikan subnet /25 (128 alamat), menghasilkan Subnet A1: 10.14.0.128/25. Server dengan kebutuhan yang lebih kecil seperti DB-Server-1 (12 host) mendapatkan blok /28, sedangkan Web-Server-1 dan Web-Server-2 yang memiliki 20–25 host menggunakan /27. Sementara itu, jalur antar-router (R1–R5) hanya memerlukan 2 host sehingga setiap link cukup menggunakan blok /30. Hasil pengalokasian ini kemudian dituangkan ke dalam tabel VLSM untuk memastikan setiap subnet memiliki Network ID, Gateway, dan rentang host yang valid.`

  `Tahap akhir adalah menyusun diagram pembagian subnet untuk memvisualisasikan bagaimana blok-blok IP tersebut saling terhubung dalam topologi. Diagram ini memperjelas aliran alamat jaringan mulai dari backbone router, subnet server, hingga subnet klien seperti IT-PC dan HR-PC, sekaligus menampilkan rentang tiap subnet seperti 10.14.0.130–254 untuk A1 atau 10.14.2.2–10.14.3.254 untuk A8. Setiap gateway pada tabel, seperti 10.14.0.129 untuk IT atau 10.14.2.1 untuk HR, kemudian digunakan pada konfigurasi /etc/network/interfaces sesuai pembagian VLSM yang sudah ditentukan.`

  | Subnet | Gateway     | Nama         | Rentang IP                |
  | ------ | ----------- | ------------ | ------------------------- |
  | A1     | 10.21.0.129 | router-1     | 10.21.0.129               |
  |        |             | IT-PC-1      | 10.21.0.130 – 10.21.0.179 |
  |        |             | IT-PC-2      | 10.21.0.180 – 10.21.0.204 |
  |        |             | IT-PC-3      | 10.21.0.205 – 10.21.0.244 |
  | A2     | 10.21.0.1   | router-1     | 10.21.0.1                 |
  |        |             | router-2     | 10.21.0.2                 |
  | A3     | 10.21.0.5   | router-2     | 10.21.0.5                 |
  |        |             | router-3     | 10.21.0.6                 |
  | A4     | 10.21.0.9   | router-2     | 10.21.0.9                 |
  |        |             | router-4     | 10.21.0.10                |
  | A5     | 10.21.0.13  | router-4     | 10.21.0.13                |
  |        |             | router-5     | 10.21.0.14                |
  | A6     | 10.21.0.97  | router-4     | 10.21.0.97                |
  |        |             | Web-Server-1 | 10.21.0.98 – 10.21.0.122  |
  | A7     | 10.21.0.65  | router-4     | 10.21.0.65                |
  |        |             | Web-Server-2 | 10.21.0.66 – 10.21.0.85   |
  | A8     | 10.21.2.1   | router-5     | 10.21.2.1                 |
  |        |             | HR-PC-1      | 10.21.2.2 – 10.21.2.251   |
  |        |             | HR-PC-2      | 10.21.2.252 – 10.21.3.196 |
  | A9     | 10.21.0.17  | router-3     | 10.21.0.17                |
  |        |             | DB-Server-1  | 10.21.0.18 – 10.21.0.29   |
  | A10    | 10.21.0.33  | router-3     | 10.21.0.33                |
  |        |             | DB-Server-2  | 10.21.0.34 – 10.21.0.51   |

  `Kode Configuration Network :`

  `Router-1`

  ```bash
    auto eth0
    iface eth0 inet static
        address 10.14.0.129
        netmask 255.255.255.128
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    auto eth1
    iface eth1 inet static
        address 10.14.0.1
        netmask 255.255.255.252
        gateway 10.14.0.2
        up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `Router-2`

  ```bash
    auto eth0
    iface eth0 inet static
        address 10.14.0.2
        netmask 255.255.255.252
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    auto eth1
    iface eth1 inet static
        address 10.14.0.9
        netmask 255.255.255.252
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    auto eth2
    iface eth2 inet static
        address 10.14.0.5
        netmask 255.255.255.252
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    up ip route add 10.14.0.128/25 via 10.14.0.1
    up ip route add 10.14.0.16/28 via 10.14.0.6
    up ip route add 10.14.0.32/27 via 10.14.0.6
    up ip route add 10.14.0.96/27 via 10.14.0.10
    up ip route add 10.14.0.64/27 via 10.14.0.10
    up ip route add 10.14.2.0/23 via 10.14.0.10
  ```

  `Router-3`

  ```bash
    auto eth0
    iface eth0 inet static
        address 10.14.0.6
        netmask 255.255.255.252
        gateway 10.14.0.5
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    auto eth1
    iface eth1 inet static
        address 10.14.0.17
        netmask 255.255.255.240
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    auto eth2
    iface eth2 inet static
        address 10.14.0.33
        netmask 255.255.255.224
        up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `Router-4`

  ```bash
    auto eth0
    iface eth0 inet static
        address 10.14.0.10
        netmask 255.255.255.252
        gateway 10.14.0.9
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    auto eth1
    iface eth1 inet static
        address 10.14.0.97
        netmask 255.255.255.224
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    auto eth2
    iface eth2 inet static
        address 10.14.0.65
        netmask 255.255.255.224
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    auto eth3
    iface eth3 inet static
        address 10.14.0.13
        netmask 255.255.255.252
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    up ip route add 10.14.2.0/23 via 10.14.0.14
  ```

  `Router-5`

  ```bash
    auto eth0
    iface eth0 inet static
        address 10.14.0.14
        netmask 255.255.255.252
        gateway 10.14.0.13
        up echo nameserver 192.168.122.1 > /etc/resolv.conf

    auto eth1
    iface eth1 inet static
        address 10.14.2.1
        netmask 255.255.254.0
        up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `Web-Server-1`

  ```bash
  auto eth0
  iface eth0 inet static
      address 10.14.0.98
      netmask 255.255.255.224
      gateway 10.14.0.97
      up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `Web-Server-2`

  ```bash
  auto eth0
  iface eth0 inet static
      address 10.14.0.66
      netmask 255.255.255.224
      gateway 10.14.0.65
      up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `DB-Server-1`

  ```bash
  auto eth0
  iface eth0 inet static
      address 10.14.0.18
      netmask 255.255.255.240
      gateway 10.14.0.17
      up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `DB-Server-2`

  ```bash
  auto eth0
  iface eth0 inet static
      address 10.14.0.34
      netmask 255.255.255.224
      gateway 10.14.0.33
      up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `HR-PC-1`

  ```bash
    auto eth0
    iface eth0 inet static
        address 10.14.2.2
        netmask 255.255.254.0
        gateway 10.14.2.1
        up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `HR-PC-2`

  ```
    auto eth0
    iface eth0 inet static
        address 10.14.2.252
        netmask 255.255.254.0
        gateway 10.14.2.1
        up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `IT-PC-1`

  ```
    auto eth0
    iface eth0 inet static
        address 10.14.0.130
        netmask 255.255.255.128
        gateway 10.14.0.129
        up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `IT-PC-2`

  ```
   auto eth0
   iface eth0 inet static
       address 10.14.0.180
       netmask 255.255.255.128
       gateway 10.14.0.129
       up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

  `IT-PC-3`

  ```
  auto eth0
  iface eth0 inet static
      address 10.14.0.205
      netmask 255.255.255.128
      gateway 10.14.0.129
      up echo nameserver 192.168.122.1 > /etc/resolv.conf
  ```

<br>

## Soal 2

> Buatlah agar router-2 dapat melakukan koneksi ke internet. [Dapat menggunakan static routing].

> _Make sure router-2 can connect to the internet. [Can use static routing]._

**Answer:**

- Screenshot

  ![SS](https://i.imgur.com/VMJayDE.png)

- Explanation
  `Pada nomor ini, Router-2 ditambahkan interface baru (eth3) yang menggunakan DHCP untuk mendapatkan IP dari jaringan luar (NAT Libvirt/VirtualBox). Router-2 juga ditambahkan default route menuju internet melalui interface tersebut menggunakan gateway 192.168.122.1. NAT diaktifkan dengan MASQUERADE pada interface keluar (eth3), memungkinkan semua jaringan internal dapat mengakses internet melalui satu IP publik Router-2 dengan catatan harus menginstall IPTABES dahulu agar bisa dilakukan MASQUERADE. IP forwarding juga diaktifkan agar router dapat meneruskan paket. Dengan konfigurasi ini, Router-2 bertindak sebagai NAT gateway bagi seluruh topologi. Static routing tetap digunakan untuk dapat mencapai seluruh subnet internal seperti pada nomor 1.`

  `ROUTER 2`

  ```
  auto eth0
  iface eth0 inet static
      address 10.14.0.2
      netmask 255.255.255.252
      up echo nameserver 192.168.122.1 > /etc/resolv.conf

  auto eth1
  iface eth1 inet static
      address 10.14.0.9
      netmask 255.255.255.252
      up echo nameserver 192.168.122.1 > /etc/resolv.conf

  auto eth2
  iface eth2 inet static
      address 10.14.0.5
      netmask 255.255.255.252
      up echo nameserver 192.168.122.1 > /etc/resolv.conf

  auto eth3
  iface eth3 inet dhcp
      up echo nameserver 8.8.8.8 > /etc/resolv.conf
      up echo nameserver 192.168.122.1 >> /etc/resolv.conf

  up ip route add 10.14.0.128/25 via 10.14.0.1
  up ip route add 10.14.0.16/28 via 10.14.0.6
  up ip route add 10.14.0.32/27 via 10.14.0.6
  up ip route add 10.14.0.96/27 via 10.14.0.10
  up ip route add 10.14.0.64/27 via 10.14.0.10
  up ip route add 10.14.2.0/23 via 10.14.0.10
  up ip route add default via 192.168.122.1 dev eth3
  ```

  `Lalu install iptables`

  ```
  apt update
  apt install iptables
  ```

  `Terakhir, jalankan MASQUERADE dan IP Forwarding`

  ```
  iptables -t nat -A POSTROUTING -o eth3 -j MASQUERADE
  echo 1 > /proc/sys/net/ipv4/ip_forward
  ```

<br>

## Soal 3

> Setelah mengimplementasi subnetting, buatlah agar seluruh topologi dapat terhubung. Lakukan Dynamic Routing pada topologi tersebut.
> _Pastikan seluruh node yang ada dapat mengakses internet_.

> _After implementing subnetting, ensure the entire topology is connected. Perform dynamic routing on the topology._  
> _Ensure all existing nodes can access the internet._

**Answer:**

- Screenshot

  `ROUTER`

  ![SS](https://i.imgur.com/t0yFXWH.png)
  ![SS](https://i.imgur.com/cjJSRs1.png)
  ![SS](https://i.imgur.com/bHqmC7G.png)
  ![SS](https://i.imgur.com/64L8yMT.png)
  ![SS](https://i.imgur.com/NAsvtxA.png)

  `CLIENT`

  ![SS](https://i.imgur.com/NzfCzqF.png)
  ![SS](https://i.imgur.com/EppWtlU.png)
  ![SS](https://i.imgur.com/zOsGIlH.png)
  ![SS](https://i.imgur.com/12SpRDL.png)
  ![SS](https://i.imgur.com/GmBF4RS.png)
  ![SS](https://i.imgur.com/aJWs7Ab.png)
  ![SS](https://i.imgur.com/DaXGXYI.png)

  `PING ANTAR CLIENT (HR-PC-2 ke IT-PC-2)`
  ![SS](https://i.imgur.com/mvATLEI.png)

- Explanation

  `Pada tahap ini, seluruh router terlebih dahulu diaktifkan kemampuan IP forwarding-nya dengan menjalankan perintah :`

  ```
  echo 1 > /proc/sys/net/ipv4/ip_forward.
  ```

  `Langkah ini merupakan fondasi utama agar setiap router dapat meneruskan paket antarsubnet di dalam topologi. Khusus untuk Router-4, dilakukan langkah tambahan berupa konfigurasi NAT menggunakan iptables dengan perintah :`

  ```
  iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
  ```

  `Konfigurasi ini diperlukan agar Router-5 dapat memperoleh akses ke internet, karena jalur keluarnya dilewatkan melalui Router-4. Setelah NAT diaktifkan, Router-4 juga kembali mengaktifkan IP forwarding untuk memastikan aliran paket berjalan normal.`

  `Setelah kemampuan forwarding dan NAT siap, seluruh router kemudian menjalankan FRRouting (FRR) sebagai layanan routing dinamis. Router menjalankan service zebra, ripd, dan mgmtd di dalam direktori /usr/lib/frr, kemudian masuk ke CLI FRR melalui vtysh. Pada CLI inilah proses konfigurasi routing dinamis dilakukan menggunakan protokol RIP. Setiap router mengaktifkan RIP dan memasukkan jaringan-jaringan yang terhubung langsung menggunakan perintah network. Router-1 mengiklankan subnet utama dan subnet point-to-point menuju Router-2. Router-2 mengiklankan seluruh link antar-router yang terhubung padanya. Router-3 dan Router-4 masing-masing memasukkan subnet-subnet LAN serta link antar-router yang mereka miliki. Terakhir, Router-5 mengiklankan link menuju Router-4 serta subnet besar miliknya. Setelah seluruh konfigurasi selesai, perintah show ip rip dan show ip route digunakan untuk memastikan bahwa setiap router telah menerima dan menyebarkan rute-rute RIP dengan benar.`

  `Untuk Semua Router`

  ```
    cd /usr/lib/frr

    ./zebra -d
    ./ripd -d
    ./mgmtd -d

    vtysh
  ```

  `Router-1`

  ```
    conf t
    router rip
    network 10.14.0.128/25
    network 10.14.0.0/30
    exit
    exit
  ```

  `Router-2`

  ```
    conf t
    router rip
    network 10.14.0.0/30
    network 10.14.0.8/30
    network 10.14.0.4/30
    exit
    exit
  ```

  `Router-3`

  ```
    conf t
    router rip
    network 10.14.0.4/30
    network 10.14.0.16/28
    network 10.14.0.32/27
    exit
    exit
  ```

  `Router-4`

  ```
    conf t
    router rip
    network 10.14.0.8/30
    network 10.14.0.96/27
    network 10.14.0.64/27
    network 10.14.0.12/30
    exit
    exit
  ```

  `Router-5`

  ```
    conf t
    router rip
    network 10.14.0.12/30
    network 10.14.2.0/23
    exit
    exit
  ```

  `Testing`

  ```
  show ip rip
  show ip route
  ```

  `Setelah routing dinamis selesai, konfigurasi berpindah ke sisi client. Setiap client diberikan default gateway sesuai router yang menghubungkan subnetnya dengan menambahkan di configuration network. Selanjutnya, setiap node client diberikan DNS resolver dengan menuliskan nameserver 192.168.122.1 ke file /etc/resolv.conf, sehingga mereka dapat melakukan resolusi domain seperti google.com.`

  `IT-PC-1, IT-PC-2, dan IT-PC-3`

  ```
  ip route add default via 10.14.0.129
  ```

  `HR-PC-1 dan HR-PC-2`

  ```
  ip route add default via 10.14.2.1
  ```

  `Web-Server-1`

  ```
  ip route add default via 10.14.0.97
  ```

  `Web-Server-2`

  ```
  ip route add default via 10.14.0.65
  ```

  `DB-Server-1`

  ```
  ip route add default via 10.14.0.17
  ```

  `DB-Server-2`

  ```
  ip route add default via 10.14.0.33
  ```

  `Lalu jalankan DNS Resolver`

  ```
  echo "nameserver 192.168.122.1" > /etc/resolv.conf
  ```

  `Tahap akhir adalah melakukan pengujian konektivitas. Pengujian dilakukan dengan melakukan ping antar-client untuk memastikan bahwa routing dinamis telah berhasil menghubungkan seluruh subnet. Selanjutnya, semua client juga melakukan ping ke google.com untuk memverifikasi bahwa mereka telah memperoleh akses internet secara penuh melalui jalur routing yang telah dikonfigurasi. Jika seluruh pengujian berhasil, maka seluruh topologi telah terhubung secara menyeluruh dan seluruh node berhasil mendapatkan akses internet sesuai kebutuhan.`

<br>

## Soal 4

> Lakukan setup web server dengan file html di attachment berikut: [ Attachment ](https://drive.google.com/file/d/199qwfTNJCkxDV7mdO-MsaDdApkmKsnAG/view?usp=sharing) menggunakan nginx pada “Web-Server-1” dan “Web-Server-2”.  
> _Config dibebaskan kepada praktikkan dengan catatan menggunakan port 80_.

> _Set up a web server with the HTML file in the following attachment: [ Attachment ](https://drive.google.com/file/d/199qwfTNJCkxDV7mdO-MsaDdApkmKsnAG/view?usp=sharing) using nginx on “Web-Server-1” and “Web-Server-2”._
> _Configuration is free to practice, but note that it uses port 80._

**Answer:**

- Screenshot

  ![SS](https://i.imgur.com/tBWZeIn.png)
  ![SS](https://i.imgur.com/tpLDj2d.png)

- Explanation

  `Pada tahap ini, konfigurasi web server dilakukan pada Web-Server-1 dan Web-Server-2 menggunakan Nginx sebagai HTTP server pada port 80. Proses dimulai dengan pembaruan repository menggunakan apt-get update dan instalasi paket nginx melalui perintah apt-get install nginx -y. Setelah instalasi selesai, layanan Nginx diaktifkan dengan menjalankan service nginx start. Direktori utama web server kemudian dipastikan ada pada /var/www/html, dan file halaman utama index.html dibuat secara manual menggunakan editor teks. Isi dari file HTML disesuaikan dengan ketentuan tugas, misalnya memuat konten dari attachment yang diberikan.`

  `Agar seluruh file pada direktori web dapat dibaca oleh server, dilakukan penyesuaian hak akses melalui perintah chmod -R 755 /var/www/html, serta perubahan kepemilikan direktori menjadi user dan group www-data, yaitu user default yang digunakan oleh Nginx. Selanjutnya, file konfigurasi virtual host default di /etc/nginx/sites-available/default diperbarui. Pada konfigurasi tersebut, server diatur untuk mendengarkan pada port 80 untuk IPv4 dan IPv6, menggunakan direktori /var/www/html sebagai document root, serta mendefinisikan index file sebagai index.html. Selain itu, blok konfigurasi optional untuk access_log dan error_log ditambahkan untuk mempermudah proses debugging maupun monitoring akses.`

  `Setelah seluruh konfigurasi selesai, layanan Nginx direstart dengan perintah service nginx restart untuk menerapkan perubahan. Tahap akhir adalah melakukan pengujian konektivitas dengan menggunakan curl ke alamat web server masing-masing. Web-Server-1 diuji melalui curl http://10.14.0.98, sedangkan Web-Server-2 diuji melalui curl http://10.14.0.66. Jika perintah curl berhasil menampilkan isi halaman HTML, maka konfigurasi web server telah berhasil dilakukan pada kedua node sesuai yang diminta.`

  `Pada Web-Server-1 dan Web-Server-2`

  ```
  apt-get update
  apt-get install nginx -y

  service nginx start
  ```

  `Kemuudian, buat file HTML (isi dengan yang ada di attachment)`

  ```
  mkdir -p /var/www/html
  nano /var/www/html/index.html
  ```

  ```
  chmod -R 755 /var/www/html
  chown -R www-data:www-data /var/www/html
  ```

  `Isi file di bawah ini dengan kode di bawahnya`

  ```
  nano /etc/nginx/sites-available/default
  ```

  ```
  server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    index index.html index.htm index.nginx-debian.html;

    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }

    # Optional: Logging
    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;
  }
  ```

  `Kemudian restart NGINX`

  ```
  service nginx restart
  ```

  `Testing :`

  ```
  #Web-Server-1
  curl http://10.14.0.98
  #Web-Server-2
  curl http://10.14.0.66
  ```

<br>

## Soal 5

> Kalian diminta untuk melakukan drop semua paket TCP yang masuk ke subnet HR dengan port 1337 dan 4444. Lakukan testing dengan netcat.

> _You are asked to drop all incoming TCP packets to the HR subnet with ports 1337 and 4444. Test with netcat._

**Answer:**

- Screenshot

  ![SS](https://i.imgur.com/6w6k1cK.png)
  ![SS](https://i.imgur.com/DO20GMo.png)

- Explanation

  `Pada tahap ini dilakukan konfigurasi firewall di Router-5 untuk membatasi akses menuju subnet HR. Tujuan utamanya adalah melakukan drop terhadap seluruh paket TCP yang masuk ke subnet HR (10.14.2.0/23) apabila paket tersebut ditujukan pada port 1337 atau 4444. Pembatasan ini diterapkan pada chain FORWARD karena paket yang menuju HR berasal dari subnet lain dan melewati router ini sebagai perantara. Aturan pertama dijalankan untuk men-drop semua paket TCP dengan destination port 1337, kemudian aturan kedua dilakukan untuk port 4444. Dengan adanya dua aturan ini, setiap percobaan koneksi TCP menuju HR pada port tersebut akan langsung dihentikan oleh router sebelum mencapai perangkat tujuan.`

  `Selanjutnya, dilakukan proses instalasi netcat pada HR-PC-1, HR-PC-2, dan salah satu IT-PC yang digunakan sebagai pengirim. Netcat dipakai sebagai alat pengujian untuk membuat server sederhana yang mendengarkan koneksi pada port tertentu. HR-PC-1 kemudian membuka listener pada port 1337 menggunakan nc -l -p 1337, dan HR-PC-2 membuka listener pada port 4444 menggunakan nc -l -p 4444. Dari IT-PC-1 dilakukan percobaan koneksi ke masing-masing server tersebut. Karena aturan iptables sudah diterapkan di Router-5, koneksi TCP yang diarahkan ke port 1337 dan 4444 di subnet HR akan otomatis ter-drop sehingga tidak pernah sampai ke tujuan. Dengan demikian, pengujian ini membuktikan bahwa firewall telah berfungsi dengan benar dalam memblokir trafik TCP ke port-port yang ditentukan.`

  `Router 5 `

  ```
  apt update
  apt install iptables
  ```

  ```
  iptables -A FORWARD -d 10.14.2.0/23 -p tcp --dport 1337 -j DROP
  iptables -A FORWARD -d 10.14.2.0/23 -p tcp --dport 4444 -j DROP
  ```

  `Client : HR-PC-1, HR-PC-2, dan IT-PC-1`

  ```
  apt-get update
  apt-get install netcat -y
  ```

  `Testing : port 1337 dan 4444 yang menuju HR-PC-1 dan HR-PC-2 gagal (netcat tidak terhubung)`

  ```
  # dari HR-PC-1 dan HR-PC-2
  nc -l -p 1337
  nc -l -p 4444

  # dari IT-PC-1
  nc 10.14.2.252 1337
  nc 10.14.2.252 4444
  ```

<br>

## Soal 6

> Lakukan pembatasan sehingga koneksi SSH pada semua Web Server hanya dapat dilakukan oleh user yang berada pada node IT-PC-1, IT-PC-2, dan IT-PC-3.

> _Implement restrictions so that SSH connections to all Web Servers can only be made by users on nodes IT-PC-1, IT-PC-2, and IT-PC-3._

**Answer:**

- Screenshot

  `Berhasil`

  ![SS](https://i.imgur.com/Fjtk9tF.png)
  ![SS](https://i.imgur.com/j4LTe6L.png)
  ![SS](https://i.imgur.com/8Bmd4qA.png)

  `Gagal`

  ![SS](https://i.imgur.com/HOeyziQ.png)

- Explanation

  `Pada tahap ini, dilakukan konfigurasi keamanan pada Web-Server-1 dan Web-Server-2 untuk membatasi akses SSH sehingga hanya client dari subnet IT, yaitu IT-PC-1, IT-PC-2, dan IT-PC-3, yang diperbolehkan melakukan koneksi. Pertama, setiap web server diinstal paket openssh-server dan layanan SSH dijalankan agar server dapat menerima koneksi remote. Setelah itu, iptables digunakan sebagai firewall untuk membatasi akses. Aturan pertama adalah mengizinkan loopback (lo) agar proses internal sistem tetap berjalan normal. Kemudian diterapkan aturan untuk menerima koneksi bertipe established atau related agar sesi yang sudah berlangsung tidak terputus akibat pemblokiran.`

  `Selanjutnya, aturan utama dibuat untuk memperbolehkan koneksi SSH (port 22) hanya dari tiga alamat IP yang mewakili IT-PC-1, IT-PC-2, dan IT-PC-3. Masing-masing IP diberikan aturan ACCEPT secara spesifik, sehingga hanya ketiga node tersebut yang diizinkan melakukan koneksi SSH. Setelah aturan-aturan pengecualian diberikan, dibuat aturan DROP untuk semua koneksi SSH lain yang datang dari IP di luar subnet IT, sehingga web server menjadi lebih aman dan tidak dapat diakses oleh client dari subnet lain seperti HR atau server lain. Sebagai tambahan, ICMP diizinkan agar proses ping dapat digunakan untuk pengecekan konektivitas tanpa memengaruhi keamanan SSH. Semua aturan firewall kemudian disimpan dengan iptables-save agar tetap berlaku meskipun server direstart.`

  `Untuk memungkinkan login SSH sebagai root, dilakukan perubahan konfigurasi pada /etc/ssh/sshd_config, yaitu dengan mengaktifkan PermitRootLogin yes dan membuka PasswordAuthentication yes. Setelah itu layanan SSH direstart agar perubahan diterapkan. Proses pengujian dilakukan dari sisi client dengan mencoba login SSH ke Web-Server-1 dan Web-Server-2 menggunakan perintah ssh root@10.14.0.98 dan ssh root@10.14.0.66. Jika client dari subnet IT dapat login dan client lain ditolak, maka konfigurasi dianggap berhasil.`

  `Web-Server-1 dan Web-Server-2`

  ```
  apt update
  apt install openssh-server -y

  service ssh start

  apt install iptables-persistent
  ```

  ```
  iptables -A INPUT -i lo -j ACCEPT
  iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
  iptables -A INPUT -p tcp --dport 22 -s 10.14.0.130 -j ACCEPT
  iptables -A INPUT -p tcp --dport 22 -s 10.14.0.180 -j ACCEPT
  iptables -A INPUT -p tcp --dport 22 -s 10.14.0.205 -j ACCEPT
  iptables -A INPUT -p tcp --dport 22 -j DROP
  ```

  ```
  iptables-save > /etc/iptables/rules.v4

  #Ganti Password ke "root"
  passwd
  ```

  ```
  nano /etc/ssh/sshd_config
  # Hapus comment pada PermitRootLogin yes dan PasswordAuthentication yes

  service ssh restart
  ```

  `Testing : IT-PC-1, IT-PC-2, dan IT-PC-3 (berhasil) serta HR-PC-1 (gagal)`

  ```
  nc -v 10.14.0.98 22
  nc -v 10.14.0.66 22
  ```

<br>

## Soal 7

> Semua subnet hanya dapat mengakses semua DB-Server pada port 80 dan 443 (DB-Server-1 dan DB-Server-2) pada hari Senin-Sabtu, pukul 07:00- 22:00.

> _All subnets can only access all DB-Servers on ports 80 and 443 (DB-Server-1 and DB-Server-2) on Monday-Saturday, 07:00-22:00._

**Answer:**

- Screenshot

  `Berhasil`

  ![SS](https://i.imgur.com/CnWT60l.png)

  `Gagal`

  ![SS](https://i.imgur.com/THL9TAC.png)

- Explanation

  `Pada tahap ini, konfigurasi firewall diterapkan pada DB-Server-1 dan DB-Server-2 untuk membatasi akses sehingga seluruh subnet hanya dapat mengakses layanan HTTP dan HTTPS pada waktu tertentu saja, yaitu hari Senin sampai Sabtu pukul 07:00 hingga 22:00. Pertama, server diatur untuk mengizinkan trafik melalui loopback interface serta mengizinkan koneksi yang telah berada dalam keadaan established atau related, sehingga konektivitas internal dan sesi yang sedang berjalan tetap berfungsi dengan normal. Selanjutnya, diterapkan aturan iptables yang secara khusus mengizinkan akses menuju port 80 (HTTP) dan port 443 (HTTPS) tetapi hanya dalam rentang waktu yang ditentukan. Aturan ini menggunakan modul time, sehingga firewall dapat membaca batasan jam dan hari yang berlaku. Setelah aturan akses waktu terbatas tersebut, dibuat aturan tambahan untuk drop seluruh trafik ke port 80 dan 443 di luar waktu yang diizinkan sehingga permintaan yang masuk di luar jam operasional akan sepenuhnya ditolak oleh firewall.`

  `Setelah konfigurasi firewall selesai, layanan web diaktifkan dengan menginstal dan menjalankan nginx pada kedua DB Server untuk memastikan bahwa port 80 dan 443 benar-benar menyediakan layanan yang dapat diuji. Pengujian dilakukan dari sisi client, misalnya IT-PC-1, dengan melakukan curl menuju alamat DB-Server-1 dan DB-Server-2. Ketika pengujian dilakukan dalam rentang waktu yang diizinkan, server merespons dengan benar. Namun, untuk memastikan aturan bekerja, waktu sistem dapat disesuaikan dengan perintah seperti date -s "Sunday 23:00" untuk mensimulasikan waktu di luar jam operasional. Pada kondisi tersebut, akses HTTP/HTTPS seharusnya gagal, menandakan bahwa firewall sudah berhasil membatasi akses sesuai ketentuan. Dengan demikian, aturan iptables telah berhasil memenuhi permintaan soal untuk membatasi akses ke DB Server berdasarkan hari dan jam tertentu.`

  `Pada DB-Server-1 dan DB-Server-2`

  ```
  apt update
  apt install iptables
  ```

  ```
  iptables -A INPUT -i lo -j ACCEPT
  iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

  iptables -A INPUT -p tcp --dport 80 -m time --timestart 07:00 --timestop 22:00 --weekdays Mon,Tue,Wed,Thu,Fri,Sat -j ACCEPT
  iptables -A INPUT -p tcp --dport 443 -m time --timestart 07:00 --timestop 22:00 --weekdays Mon,Tue,Wed,Thu,Fri,Sat -j ACCEPT

  iptables -A INPUT -p tcp --dport 80 -j DROP
  iptables -A INPUT -p tcp --dport 443 -j DROP
  ```

  `Lalu install Nginx`

  ```
  apt-get update
  apt-get install nginx -y

  service nginx start
  ```

  `Testing (dari Client - IT-PC-3)`

  ```
  # DB-Server-1
  curl http://10.14.0.18
  # DB-Server-2
  curl http://10.14.0.34
  ```

  `Testing Simulation (Failed)`

  ```
  date -s "Sunday 23:00"
  ```

<br>

## Soal 8

> Kemudian, buat agar “Web-Server-1” dan “Web-Server-2” hanya memperbolehkan traffic bertipe HTTP.

> _Then, make sure that “Web-Server-1” and “Web-Server-2” only allow HTTP type traffic._

**Answer:**

- Screenshot

  `Berhasil`

  ![SS](https://i.imgur.com/b4PlW4E.png)
  ![SS](https://i.imgur.com/e3zxiWd.png)

  `Gagal`

  ![SS](https://i.imgur.com/yjwtYU5.png)

- Explanation

  `Pada tahap ini, konfigurasi firewall pada Web-Server-1 dan Web-Server-2 dilakukan untuk memastikan bahwa kedua server hanya menerima traffic HTTP, yaitu pada port 80. Proses dimulai dengan melakukan flush terhadap seluruh aturan sebelumnya menggunakan iptables -F INPUT untuk memastikan tidak ada rule lama yang mengganggu. Setelah itu, rule dasar diterapkan, yaitu mengizinkan trafik loopback (lo) serta semua koneksi yang sudah berstatus established atau related, sehingga konektivitas internal dan koneksi yang sudah berjalan tetap aman.`

`Selanjutnya, aturan inti ditambahkan: hanya port 80 (HTTP) yang diizinkan masuk menggunakan iptables -A INPUT -p tcp --dport 80 -j ACCEPT. Aturan ini memastikan bahwa server tetap dapat melayani permintaan web standar. Selain itu, aturan untuk SSH yang sebelumnya telah dibatasi pada soal sebelumnya tetap dipertahankan agar administrator dari node IT-PC-1, IT-PC-2, dan IT-PC-3 tetap dapat mengakses server melalui port 22. Setelah semua izin spesifik ditambahkan, rule terakhir berupa iptables -A INPUT -j DROP diterapkan untuk memblokir seluruh jenis traffic lain yang tidak termasuk dalam whitelist, termasuk HTTPS pada port 443.`

`Setelah iptables dikonfigurasi, layanan nginx dijalankan untuk memastikan server dapat menerima request HTTP. Pengujian dilakukan dari sisi client, misalnya dari IT-PC-1, dengan melakukan curl http://10.14.0.98 dan curl http://10.14.0.66 untuk memastikan kedua web server merespons trafik HTTP. Sebaliknya, ketika dilakukan percobaan akses menggunakan HTTPS seperti curl https://10.14.0.98, koneksi gagal sebagaimana seharusnya karena port 443 telah diblokir. Dengan demikian, konfigurasi berhasil membatasi traffic yang masuk ke Web-Server-1 dan Web-Server-2 hanya pada protokol HTTP sesuai ketentuan soal.`

`Pada Web-Server-1 dan Web-Server-2`

```
iptables -F INPUT

iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -s 10.14.0.130 -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -s 10.14.0.180 -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -s 10.14.0.205 -j ACCEPT

iptables -A INPUT -j DROP

service nginx start
```

`Testing (Berhasil) : IT-PC-2`

```
# Web-Server-1
curl http://10.14.0.98
# Web-Server-2
curl http://10.14.0.66
```

`Testing (Gagal) : IT-PC-2`

```
# Web-Server-1
curl http://10.14.0.98
# Web-Server-2
curl https://10.14.0.66
```

<br>

## Soal 9

> Pilih salah satu Subnet dan lakukan blokir terhadap semua request protokol ICMP (ping) dari luar subnet terhadap subnet tersebut.

> _Select one of the Subnets and block all ICMP protocol requests (ping) from outside the subnet to that subnet._

**Answer:**

- Screenshot

  `Berhasil`

  ![SS](https://i.imgur.com/rMwWmW6.png)

  `Gagal`

  ![SS](https://i.imgur.com/pkHEaOD.png)

- Explanation

  `Pada tahap ini dilakukan konfigurasi firewall untuk membatasi akses ICMP (ping) menuju salah satu subnet tertentu, yaitu subnet IT-PC yang memiliki rentang alamat 10.14.0.128/25. Aturan iptables ditempatkan pada Router-1, karena router tersebut menjadi jalur utama lalu lintas menuju subnet tersebut. Rule yang digunakan adalah:`

  ```
  #Router 1
  apt update
  apt install iptables

  iptables -A FORWARD -d 10.14.0.128/25 -p icmp ! -s 10.14.0.128/25 -j DROP
  ```

  `Perintah ini berarti semua paket ICMP yang ditujukan ke subnet 10.14.0.128/25 akan di-drop jika sumber paket tersebut bukan berasal dari subnet yang sama. Dengan kata lain, hanya perangkat dalam subnet IT-PC yang boleh saling ping, sedangkan semua ping dari subnet lain seperti HR-PC atau subnet mana pun di luar IT-PC akan diblokir.`

  `Testing :`

  ```
  # dari IT-PC-2 (berhasil)
  ping 10.14.0.130
  # dari HR-PC-1 (gagal)
  ping 10.14.0.130
  ```

<br>

## Soal 10

> Konfigurasikan fitur logging untuk melakukan log terhadap seluruh paket yang di-DROP pada lalu lintas setiap node.

> _Configure the logging feature to log all dropped packets on each node's traffic._

**Answer:**

- Screenshot

  ![SS](https://i.imgur.com/7zlOEUb.png)
  ![SS](https://i.imgur.com/Qliz84J.png)
  ![SS](https://i.imgur.com/zl0fr57.png)
  ![SS](https://i.imgur.com/Ssklxm3.png)
  ![SS](https://i.imgur.com/3WguUxI.png)

- Explanation

  `Pada nomor 10 ini, seluruh rule iptables yang sebelumnya dibuat pada nomor 5 sampai 9, khususnya rule yang melakukan DROP terhadap paket perlu ditambahkan fitur logging. Tujuannya agar setiap paket yang terblokir dapat dicatat dan ditampilkan pada log sistem. Dengan menambahkan target -j LOG sebelum rule DROP, kita dapat melihat informasi detail seperti sumber paket, tujuan, protokol, dan waktu terjadinya pemblokiran. Logging ini sangat penting untuk debugging jaringan dan memastikan bahwa rule firewall berfungsi sesuai yang diinginkan. Setelah rule logging dan DROP diterapkan, kita bisa melakukan pengecekan log menggunakan perintah:`

```
iptables -L -v -n
```

`Perintah ini digunakan untuk menampilkan seluruh tabel iptables dengan format numerik (-n), lengkap dengan jumlah paket dan byte yang melewati setiap rule (-v). Dengan cara ini, kita dapat mengetahui apakah rule DROP yang dibuat sebelumnya sudah bekerja. Kolom pkts dan bytes akan bertambah jika memang ada paket yang diblokir sesuai aturan firewall.`

`Hapus semua rule lama `

```
iptables -F FORWARD
```

`Nomor 5 : Router 5`

```
iptables -A FORWARD -d 10.14.2.0/23 -p tcp --dport 1337 -j LOG --log-prefix "DROP-HR-PORT-1337: "
iptables -A FORWARD -d 10.14.2.0/23 -p tcp --dport 1337 -j DROP

iptables -A FORWARD -d 10.14.2.0/23 -p tcp --dport 4444 -j LOG --log-prefix "DROP-HR-PORT-4444: "
iptables -A FORWARD -d 10.14.2.0/23 -p tcp --dport 4444 -j DROP
```

`Nomor 6 dan 8: Web-Server-1 dan Web-Server-2`

```
iptables -P INPUT DROP
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -s 10.14.0.130 -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -s 10.14.0.180 -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -s 10.14.0.205 -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j LOG --log-prefix "DROP-SSH-UNAUTHORIZED: "
iptables -A INPUT -p tcp --dport 22 -j DROP

iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -j LOG --log-prefix "DROP-INPUT-OTHER: "
iptables -A INPUT -j DROP

iptables-save > /etc/iptables/rules.v4
```

`Nomor 7: DB-Server-1 & DB-Server-2`

```
iptables -F INPUT
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

iptables -A INPUT -p tcp --dport 80 -m time --timestart 07:00 --timestop 22:00 --weekdays Mon,Tue,Wed,Thu,Fri,Sat -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -m time --timestart 07:00 --timestop 22:00 --weekdays Mon,Tue,Wed,Thu,Fri,Sat -j ACCEPT

iptables -A INPUT -p tcp --dport 80 -j LOG --log-prefix "DROP-HTTP-OFF-HOURS: "
iptables -A INPUT -p tcp --dport 80 -j DROP

iptables -A INPUT -p tcp --dport 443 -j LOG --log-prefix "DROP-HTTPS-OFF-HOURS: "
iptables -A INPUT -p tcp --dport 443 -j DROP

iptables-save > /etc/iptables/rules.v4
```

`Nomor 9: Router 1`

```
iptables -A FORWARD -d 10.14.0.128/25 -p icmp ! -s 10.14.0.128/25 -j LOG --log-prefix "DROP-ICMP-TO-IT: "
iptables -A FORWARD -d 10.14.0.128/25 -p icmp ! -s 10.14.0.128/25 -j DROP
```

`Testing`

`No 5 : Router-5`

```
# Dari IT-PC-1
nc 10.14.2.2 1337
nc 10.14.2.252 4444
```

`No 6 dan 8: Web-Server-1 dan Web-Server-2`

```
# Dari HR-PC-1
nc -v 10.14.0.98 22
nc -v 10.14.0.66 22

# Dari IT-PC-2
curl https://10.14.0.18
```

`No 7: DB-Server`

```
# Dari IT-PC-3
date -s "Sunday 23:00"
curl http://10.14.0.18
```

`No 9 : Router-1`

```
# Dari HR-PC-1
ping 10.14.0.130
```

<br>
  
## Problems
Saya kesusahan menentukan IP pada awalnya, lalu semakin bingung dalam pengerjaan soal karena banyak yang tiba-tiba kembali ke modul sebelumnya.

## Revisions (if any)
