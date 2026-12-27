# Playbook Setup Lab ARTEX (Ubuntu + Docker + Tailscale + Windscribe + Gluetun)

Panduan *end-to-end* untuk membangun lab **ARTEX** di VM Ubuntu Server dengan remote access privat (**Tailscale**) dan *fail-closed* VPN proxy (**Gluetun + Windscribe WireGuard**) agar trafik *egress* ARTEX tidak pernah bocor ke IP ISP asli.

**Placeholder yang perlu diganti** sesuai environment kamu:
* `<USER>` — username Linux non-root di VM (contoh: `labuser`)
* `<HOST_VM>` — hostname VM Ubuntu (contoh: `artex-vm`)
* `<IP_TAILSCALE_VM>` — IP Tailscale VM `100.x.y.z` (didapat di Bagian 3)
* `<TAILNET_FQDN>` — domain MagicDNS VM `artex-vm.tailxxxx.ts.net` (didapat di Bagian 3)
* `<SUBNET_ARTEX>` — CIDR subnet `artex_default`, contoh `172.20.0.0/16` (didapat di Bagian 2)
* `<IP_VM_VMWARE>` — IP lokal VMware pada interface VM, contoh `192.168.x.x` (hanya untuk tunnel opsional)
* `<ENDPOINT_HOST_WG>` — hostname endpoint WireGuard sebelum `:443`, contoh `sin-xxx-wg.whiskergalaxy.com` (didapat di Bagian 4)

---

## 1. Setup Host OS & VM Ubuntu Server

1. Buat VM baru di VMware (atau hypervisor lain) menggunakan image **Ubuntu Server**, network adapter mode **NAT**, hostname `<HOST_VM>`, dan user non-root `<USER>`. Pastikan alokasi CPU, RAM, dan disk masih punya ruang lega saat seluruh container berjalan.
2. Di laptop Host OS (Windows), jika lab akan ditinggalkan menyala (*unattended*), buka **Power Settings** lalu atur **Sleep = Never** dan aksi *lid close* ke **Do nothing** saat tersambung ke *charger*.
3. Masuk ke terminal VM Ubuntu, lalu update sistem, install package dasar, dan aktifkan SSH:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ca-certificates curl git nano openssh-server
sudo systemctl enable --now ssh
```
4. Install Docker Engine resmi untuk Ubuntu beserta Docker Compose plugin:
```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL [https://download.docker.com/linux/ubuntu/gpg](https://download.docker.com/linux/ubuntu/gpg) -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] [https://download.docker.com/linux/ubuntu](https://download.docker.com/linux/ubuntu) \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
5. Masukkan user saat ini ke grup `docker` agar bisa menjalankan command `docker` tanpa `sudo` (jika setelah command ini masih muncul *permission denied*, logout lalu login ulang ke terminal):
```bash
sudo usermod -aG docker "$USER"
newgrp docker
```
6. Verify instalasi Docker dan cek kapasitas resource VM:
```bash
docker --version && docker compose version
nproc && free -h && df -h /
```

---

## 2. Setup ARTEX

1. Clone repository ARTEX ke `~/ARTEX` dan cek isi foldernya:
```bash
git clone [https://github.com/baarai/artex.git](https://github.com/baarai/artex.git) ~/ARTEX
cd ~/ARTEX
ls -la
```
2. Jika ada file `.env.example` dan belum ada `.env`, copy menjadi `.env` lalu edit sesuai petunjuk di `README.md` (di `nano`, save dengan `Ctrl + O` → `Enter`, lalu exit dengan `Ctrl + X`; lewati langkah ini jika file `.env` sudah tersedia atau tidak diperlukan):
```bash
cp .env.example .env
nano .env
```
3. Jalankan seluruh container ARTEX di background:
```bash
cd ~/ARTEX && docker compose up -d
```
4. Cek status dan port binding container (pastikan `artex-artex-1`, `artex-postgres-1`, dan `artex-artex-runner-1` berstatus `Up`, Web UI bind ke `127.0.0.1:8787` bukan `0.0.0.0`, dan recording proxy di port `8788`):
```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```
5. Cek subnet network `artex_default` lalu catat hasilnya sebagai `<SUBNET_ARTEX>` untuk dipakai di konfigurasi Gluetun (tiap mesin bisa dapat subnet berbeda, misalnya `172.20.0.0/16`):
```bash
docker network inspect artex_default --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'
```
6. Lakukan initial config berikut di Web UI ARTEX setelah akses Tailscale aktif pada Bagian 3:
   * **AI & Tools → LLM:** pilih **DeepSeek Direct** (Base URL `https://api.deepseek.com/v1`, model `deepseek-flash`, top-up di `https://platform.deepseek.com`, cek jadwal off-peak dan pricing terbaru di `https://api-docs.deepseek.com/quick_start/pricing`) atau **OpenRouter** (Base URL `https://openrouter.ai/api/v1`, disarankan pasang *Spend Limit* per API key).
   * **Guardrails → Asset Interception & Interception Rules:** kunci *scope* hanya ke target lab atau target yang punya izin resmi, dan aktifkan manual approval untuk aksi berisiko tinggi.
   * **System Settings:** pastikan **`Traffic capture`** = **`On`** dan **`Web search`** = **`Off`** (jalur *web search* terpisah dari *Global proxy*). Saat membuat task baru, pasang **`Task timeout`** awal 30–45 menit sebagai *safety net* saldo API.

---

## 3. Setup Tailscale (Remote Web UI HTTPS + SSH + ACL)

1. Install Tailscale di VM Ubuntu:
```bash
curl -fsSL [https://tailscale.com/install.sh](https://tailscale.com/install.sh) | sh
```
2. Connect VM ke akun Tailscale (copy URL login yang muncul di terminal, buka di browser, lalu selesaikan autentikasi):
```bash
sudo tailscale up
```
3. Cek IP Tailscale VM (catat IP `100.x.y.z` sebagai `<IP_TAILSCALE_VM>`) dan status koneksi:
```bash
tailscale ip -4
tailscale status
```
4. Buka `https://login.tailscale.com/admin/dns`, lalu pastikan **MagicDNS** dan **HTTPS Certificates** dalam kondisi aktif.
5. Buka `https://login.tailscale.com/admin/machines`, klik ikon `...` di sebelah kanan baris `<HOST_VM>`, lalu pilih **Disable key expiry** supaya VM tidak disconnect otomatis saat masa key habis.
6. Aktifkan **Tailscale Serve** secara privat untuk meneruskan port `8787` (jika muncul link aktivasi di terminal, buka di browser lalu klik Enable — **jangan centang `Tailscale Funnel`** karena Funnel membuka Web UI ke internet publik):
```bash
sudo tailscale serve --bg 8787
```
7. Aktifkan fitur **Tailscale SSH**:
```bash
sudo tailscale set --ssh
```
8. Verify status Tailscale Serve (catat URL `https://<TAILNET_FQDN>/` yang muncul dan pastikan mengarah ke `http://127.0.0.1:8787`):
```bash
tailscale serve status
```
9. *(Opsional, disarankan)* Kunci akses dengan ACL *least privilege*. Buka `https://login.tailscale.com/admin/acls`, ganti `<IP_TAILSCALE_VM>` dan `<USER>` pada JSON berikut, paste ke editor, lalu klik **Save** (ubah `"check"` menjadi `"accept"` jika ingin SSH langsung masuk tanpa verifikasi browser berkala):
```json
{
  "acls": [
    {
      "action": "accept",
      "src": ["autogroup:member"],
      "dst": ["<IP_TAILSCALE_VM>:443", "<IP_TAILSCALE_VM>:22"]
    }
  ],
  "ssh": [
    {
      "action": "check",
      "src": ["autogroup:member"],
      "dst": ["autogroup:self"],
      "users": ["<USER>"]
    }
  ]
}
```
10. Install aplikasi **Tailscale** di HP atau laptop lain, login pakai akun yang sama, nyalakan toggle VPN Tailscale, lalu tes buka `https://<TAILNET_FQDN>/` di browser dan tes remote terminal via `ssh <USER>@<HOST_VM>`.

---

## 4. Setup Windscribe (Plan, WireGuard Config & R.O.B.E.R.T.)

1. Buka `https://windscribe.com/upgrade`, lalu pilih paket **Build-A-Plan** (`$1`/lokasi/bulan dengan syarat minimum `$3`/bulan).
2. Pilih **2 Pro locations** (misalnya `Indonesia` dan `Singapore`), lalu centang **`Unlimited Data + R.O.B.E.R.T.`** — total biaya tetap `$3`/bulan, dan kedua slot lokasi bisa ditukar manual kapan saja lewat dashboard tanpa biaya tambahan.
3. Buka **My Account → Config Generator → WireGuard**, pilih lokasi (misalnya **Singapore**) dan port **`443`** (lebih ramah terhadap firewall jaringan), lalu klik **Generate / Download** untuk mengunduh file `.conf`.
4. Buka file `.conf` hasil download pakai text editor, lalu catat 5 value ini:
   * `PrivateKey` (dari blok `[Interface]`)
   * `Address` — **ambil IPv4 beserta `/32`-nya saja** (contoh `100.x.x.x/32`), buang bagian IPv6 (`/128`) karena network `artex_default` tidak memakai IPv6
   * `PublicKey` (dari blok `[Peer]`)
   * `PresharedKey` (dari blok `[Peer]`)
   * Hostname `Endpoint` (bagian sebelum `:443`, contoh `sin-235-wg.whiskergalaxy.com`) — catat sebagai `<ENDPOINT_HOST_WG>`
5. *(Opsional)* Ulangi langkah 3 dan 4 untuk lokasi kedua (misalnya **Indonesia**) jika ingin langsung menyiapkan profile `.env.id` untuk switch region cepat.
6. Cek setting **R.O.B.E.R.T.** di **Security → Blocking Categories**. Setting default **`Malware` = `BLOCKING`**, **`Ads + Trackers` = `BLOCKING`**, dan kategori lain (termasuk **`Other VPNs`**) = **`ALLOWED`** sudah aman dipertahankan agar HP Android tetap terlindungi. Karena R.O.B.E.R.T. berlaku di level akun, gunakan **Custom Rules** (whitelist) hanya jika ada domain target yang terblokir saat memakai app Windscribe atau `.conf` mentah di device lain.
7. Jika ingin dipakai di **VM lain**, generate file `.conf` WireGuard **terpisah** agar tidak bentrok session dengan VM ARTEX. Jika tidak ingin DNS VM tersebut melewati R.O.B.E.R.T., ubah baris `DNS = 10.255.255.3` menjadi `DNS = 1.1.1.1`.
8. Jika ingin dipakai di **HP Android**, install aplikasi resmi Windscribe dari Play Store. Karena Android umumnya hanya menjalankan satu VPN aktif dalam satu waktu, matikan Windscribe sejenak saat ingin membuka `https://<TAILNET_FQDN>/` lewat Tailscale.

---

## 5. Setup Gluetun (Kill Switch & Fail-Closed Proxy)

1. Cek apakah device `/dev/net/tun` sudah aktif di VM (output normal menunjukkan `crw-rw-rw-`):
```bash
ls -l /dev/net/tun
```
2. *(Hanya jika langkah 1 menghasilkan `No such file or directory`)* Load kernel module `tun` lalu cek kembali:
```bash
sudo modprobe tun && ls -l /dev/net/tun
```
3. Resolve hostname endpoint WireGuard Windscribe menjadi alamat IPv4 (ganti `<ENDPOINT_HOST_WG>` dengan hostname dari Bagian 4 langkah 4, lalu catat IPv4 yang muncul sebagai `<VPN_ENDPOINT_IP>`):
```bash
getent ahostsv4 <ENDPOINT_HOST_WG> | awk '{print $1; exit}'
```
4. Buat folder `~/gluetun` dan masuk ke dalamnya:
```bash
mkdir -p ~/gluetun && cd ~/gluetun
```
5. Buat file `~/gluetun/docker-compose.yml` (sebelum atau sesudah copy-paste, **ganti `<SUBNET_ARTEX>`** sesuai hasil Bagian 2 langkah 5; baris `- BLOCK_MALICIOUS=off` bersifat opsional untuk mematikan DNS blocklist internal Gluetun agar tidak *false-positive* ke target lab — hapus baris itu jika ingin filter bawaan Gluetun tetap aktif):
```bash
cat <<'EOF' > ~/gluetun/docker-compose.yml
services:
  gluetun:
    image: qmcgaw/gluetun:latest
    container_name: artex-vpn-gateway
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    env_file:
      - .env
    environment:
      - TZ=Asia/Jakarta
      - HTTPPROXY=on
      - HTTPPROXY_LISTENING_ADDRESS=:8888
      - FIREWALL_OUTBOUND_SUBNETS=<SUBNET_ARTEX>
      - BLOCK_MALICIOUS=off
    ports:
      - "127.0.0.1:8888:8888/tcp"
    networks:
      - artex_default
    restart: unless-stopped

networks:
  artex_default:
    external: true
EOF
```
6. Buka editor `nano` untuk membuat file `~/gluetun/.env` (kita memakai mode `custom` WireGuard karena daftar server bawaan Windscribe di Gluetun tidak memuat entri WireGuard):
```bash
nano ~/gluetun/.env
```
7. Paste blok berikut ke dalam `nano`, ganti seluruh value `ISI_...` sesuai catatan dari Bagian 4 langkah 4 dan hasil langkah 3 (tanpa tanda kutip dan tanpa spasi di sekitar `=`), lalu save (`Ctrl + O` → `Enter`) dan exit (`Ctrl + X`):
```env
VPN_SERVICE_PROVIDER=custom
VPN_TYPE=wireguard
WIREGUARD_PRIVATE_KEY=ISI_PRIVATE_KEY_ASLI
WIREGUARD_PUBLIC_KEY=ISI_PUBLIC_KEY_ASLI
WIREGUARD_PRESHARED_KEY=ISI_PRESHARED_KEY_ASLI
WIREGUARD_ADDRESSES=ISI_IPV4_DARI_ADDRESS/32
VPN_ENDPOINT_IP=ISI_VPN_ENDPOINT_IP
VPN_ENDPOINT_PORT=443
```
8. Amankan file permission `.env` ke `600` lalu jalankan container Gluetun:
```bash
chmod 600 ~/gluetun/.env
cd ~/gluetun && docker compose up -d
```
9. Tunggu sekitar 10–20 detik agar handshake WireGuard selesai, lalu cek log container (pastikan muncul `[wireguard] Connecting to ...:443` dan IP publik VPN, tanpa pesan `ERROR` atau `Shutdown successful`):
```bash
docker logs --tail 30 artex-vpn-gateway
```
10. Cek DNS config internal Gluetun (pastikan `Upstream resolver type: dot` ke `Cloudflare`, dan `Block malicious: no` jika tadi memasang `BLOCK_MALICIOUS=off`):
```bash
docker logs artex-vpn-gateway | grep -i -A 15 'DNS settings'
```
11. Test egress IP lewat proxy Gluetun dari terminal host VM (output harus berupa IP publik VPN, bukan IP ISP asli):
```bash
curl -x [http://127.0.0.1:8888](http://127.0.0.1:8888) -s --max-time 15 [https://api.ipify.org](https://api.ipify.org) && echo ""
```
12. Test egress IP lewat proxy Gluetun dari dalam Docker network `artex_default` (output harus sama persis dengan langkah 11; jika langkah 11 berhasil tetapi langkah 12 ditolak firewall, tambahkan `- FIREWALL_INPUT_PORTS=8888` di bawah `environment:` pada `~/gluetun/docker-compose.yml`, lalu recreate container dengan `cd ~/gluetun && docker compose down && docker compose up -d`):
```bash
docker run --rm --network artex_default curlimages/curl -x http://artex-vpn-gateway:8888 -s --max-time 15 [https://api.ipify.org](https://api.ipify.org) && echo ""
```
13. Hubungkan ke **Global proxy** di Web UI ARTEX: buka `https://<TAILNET_FQDN>/system/settings`, pause dulu task yang masih aktif (jika ada), pastikan **`Traffic capture`** = **`On`**, isi **`Proxy address`** dengan `http://artex-vpn-gateway:8888`, klik **`Test connection`** (pastikan muncul `Proxy test succeeded` dengan egress IP VPN), lalu klik **`Save`**.
14. Buat backup profile Singapura ke `~/gluetun/.env.sg` (flag `-p` menjaga file permission `600` tetap utuh):
```bash
cp -p ~/gluetun/.env ~/gluetun/.env.sg
```
15. **Test Kill Switch #1 (simulasi container mati):** matikan container Gluetun:
```bash
docker stop artex-vpn-gateway
```
16. Buka lagi menu **Global proxy** di `https://<TAILNET_FQDN>/system/settings`, lalu klik **`Test connection`**. Pastikan hasilnya **gagal** (tidak *fallback* ke koneksi *direct*). Setelah terkonfirmasi gagal, nyalakan lagi Gluetun lalu tunggu ~15 detik:
```bash
docker start artex-vpn-gateway
```
17. **Test Kill Switch #2 (simulasi tunnel WireGuard putus):** buka file `~/gluetun/.env` di `nano`, lalu **hapus atau ubah 1 karakter** pada value `WIREGUARD_PRIVATE_KEY` agar key-nya sengaja invalid. Save (`Ctrl + O` → `Enter`) dan exit (`Ctrl + X`):
```bash
nano ~/gluetun/.env
```
18. Recreate container Gluetun supaya file `.env` yang baru diedit benar-benar terbaca (jangan pakai `docker restart` karena tidak memuat ulang `.env`):
```bash
cd ~/gluetun && docker compose down && docker compose up -d
```
19. Test egress IP lewat proxy Gluetun saat key invalid (tunggu ~5 detik setelah langkah 18, lalu jalankan command ini; **expected result:** command harus **gagal / timeout** dengan output kosong atau error dan **tidak boleh** menampilkan IP ISP asli, sementara `https://<TAILNET_FQDN>/` dari HP tetap bisa dibuka normal):
```bash
curl -x [http://127.0.0.1:8888](http://127.0.0.1:8888) -s --max-time 10 [https://api.ipify.org](https://api.ipify.org) && echo ""
```
20. Restore config Singapura yang valid dari file backup `.env.sg`, lalu recreate container:
```bash
cp -p ~/gluetun/.env.sg ~/gluetun/.env && cd ~/gluetun && docker compose down && docker compose up -d
```
21. Tunggu 15 detik lalu verify egress IP sudah kembali ke IP publik VPN Singapura:
```bash
sleep 15 && curl -x [http://127.0.0.1:8888](http://127.0.0.1:8888) -s --max-time 15 [https://api.ipify.org](https://api.ipify.org) && echo ""
```
22. *(Jika sebelumnya memakai VPN di Host OS)* Setelah kedua test kill switch lolos, matikan VPN di Host OS, coba tutup *lid* laptop selama beberapa menit lalu buka kembali, dan ulangi command pada langkah 12 untuk memastikan egress IP tetap IP VPN sementara akses Tailscale tetap normal.

---

## 6. Command Operasional Harian 

1. Switch region ke **Indonesia** (syarat: sudah membuat file `~/gluetun/.env.id` dengan format yang sama seperti Bagian 5 langkah 7 menggunakan data WireGuard Indonesia, lalu set permission `chmod 600 ~/gluetun/.env.id`):
```bash
cp -p ~/gluetun/.env.id ~/gluetun/.env && cd ~/gluetun && docker compose down && docker compose up -d
```
2. Switch region kembali ke **Singapura**:
```bash
cp -p ~/gluetun/.env.sg ~/gluetun/.env && cd ~/gluetun && docker compose down && docker compose up -d
```
3. Startup & health check 1 baris setelah VM Ubuntu reboot (menyalakan ARTEX + Gluetun, cek container status, Tailscale Serve, dan egress IP):
```bash
cd ~/ARTEX && docker compose up -d && cd ~/gluetun && docker compose up -d && docker ps --format "table {{.Names}}\t{{.Status}}" && tailscale serve status && echo -n "Gluetun IP: " && curl -x [http://127.0.0.1:8888](http://127.0.0.1:8888) -s --max-time 15 [https://api.ipify.org](https://api.ipify.org) && echo ""
```
4. Quick debug untuk membedakan blokir DNS/Gluetun vs WAF target (ganti `DOMAIN_TARGET` dengan domain yang ingin dicek; gagal resolve atau reset sebelum TLS menandakan blokir DNS/firewall Gluetun, sedangkan balasan HTTP `403`, `418`, atau `429` dengan header CDN/WAF berasal dari target):
```bash
curl -x [http://127.0.0.1:8888](http://127.0.0.1:8888) -v --max-time 15 https://DOMAIN_TARGET 2>&1 | head -n 30
```
5. *(Opsional)* Simpan script berikut sebagai `ARTEX-Tunnel.bat` di Desktop Windows untuk akses Web UI ARTEX lewat SSH local port forwarding tanpa aplikasi Tailscale Client (ganti `<USER>` dan `<IP_VM_VMWARE>`, double-click file `.bat`, lalu biarkan jendela CMD tetap terbuka selama mengakses `http://127.0.0.1:8787`):
```bat
@echo off
title ARTEX SSH Tunnel (Biarkan Terbuka)
echo Membuka tunnel ke ARTEX: [http://127.0.0.1:8787](http://127.0.0.1:8787)
ssh -N -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -L 8787:127.0.0.1:8787 -L 8788:127.0.0.1:8788 <USER>@<IP_VM_VMWARE>
pause
```

**Catatan keamanan saat VPN Host OS dimatikan:** `Global proxy` hanya me-route trafik HTTP/HTTPS melalui proxy ARTEX — *raw scanner* (seperti `nmap`), script yang mem-*bypass* proxy, serta fitur `Web search` bila dinyalakan umumnya tetap keluar melalui IP host VM.
