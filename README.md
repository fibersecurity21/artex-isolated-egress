# ARTEX Isolated Egress Lab

Playbook *end-to-end* untuk deployment lab **ARTEX** (*self-hosted autonomous pentesting*) di Ubuntu Server dengan **remote management privat (Tailscale)** dan **fail-closed VPN egress gateway (Gluetun + WireGuard)**.

## Kenapa Arsitektur Ini?

Menjalankan lab *autonomous AI pentesting* langsung dari jaringan rumah atau laptop pribadi punya dua risiko operasional utama: Web UI terekspos ke LAN/internet, dan IP ISP asli bocor ketika VPN di Host OS tiba-tiba disconnect.

Setup ini menyelesaikan keduanya dengan memisahkan trafik ke dua jalur yang benar-benar terisolasi:

- **Management Plane (Inbound):** Web UI ARTEX tetap terkunci di `127.0.0.1:8787` dan hanya bisa diakses secara privat lewat HTTPS menggunakan **Tailscale Serve** + **Tailscale SSH** dengan ACL *least-privilege*.
- **Egress Plane (Outbound):** Seluruh trafik target HTTP/HTTPS dari ARTEX di-route melalui container **Gluetun** terpisah (`artex-vpn-gateway:8888`) via **WireGuard** yang dilengkapi `iptables` *kill switch* internal dan DNS terenkripsi Cloudflare DoT. Jika tunnel VPN putus, trafik otomatis *fail-closed* (diblokir/*timeout*) tanpa pernah *fallback* ke IP ISP asli.

## Arsitektur

```text
[HP / Remote Device]
         │
         │ Tailscale (WireGuard + MagicDNS + HTTPS)
         ▼
┌──────────────────────────────────────────────────────────┐
│ Ubuntu Server VM (NAT Mode)                              │
│                                                          │
│  Tailscale Serve (:443) ──► 127.0.0.1:8787 (ARTEX UI)    │
│                                                          │
│  ┌──────────────────────┐    ┌────────────────────────┐  │
│  │ artex-artex-1        │    │ artex-vpn-gateway      │  │
│  │ (Recording Proxy)    ├───►│ (Gluetun + WireGuard)  │  │
│  └──────────────────────┘    │ HTTP Proxy :8888       │  │
│        artex_default         │ iptables Kill Switch   │  │
│                              │ Cloudflare DoT DNS     │  │
│                              └───────────┬────────────┘  │
└──────────────────────────────────────────┼───────────────┘
                                           │ Encrypted WireGuard Tunnel
                                           ▼
                                  [VPN Exit Server]
                                           │
                                           ▼
                                  [Authorized Target]
```

## Tech Stack

- **Hypervisor / OS:** VMware (NAT Mode) + Ubuntu Server
- **Lab Platform:** ARTEX (Docker Compose)
- **Remote Access:** Tailscale (MagicDNS, Tailscale Serve, Tailscale SSH, ACLs)
- **VPN Egress Gateway:** Gluetun (`qmcgaw/gluetun`) + Windscribe WireGuard (`custom` provider mode)

## Struktur Repository

- `playbook.md` — Panduan setup *step-by-step* siap *copy-paste*, skenario uji *kill switch*, dan command operasional harian.
- `gluetun/docker-compose.yml` — Konfigurasi Docker Compose standalone untuk Gluetun VPN proxy gateway.
- `gluetun/.env.example` — Template environment variabel untuk kredensial WireGuard mode `custom` (tanpa secret asli).

## Quick Start

Ikuti panduan lengkapnya di [playbook.md](./playbook.md).

## Catatan Keamanan & Operasional

- **Scope Global proxy:** Fitur `Global proxy` di ARTEX hanya me-route trafik target HTTP/HTTPS lewat Gluetun. Pastikan `Web search` tetap `Off`, dan hindari menjalankan *raw scanner* (seperti `nmap`) atau script yang mem-*bypass* proxy jika tidak ingin trafik keluar lewat IP host VM.
- **Jangan commit secret:** Jangan pernah mengunggah file `.env` asli, private key WireGuard, API key LLM, maupun domain Tailnet pribadi ke repository publik.
- **Khusus penggunaan berizin:** Gunakan lab ini hanya pada environment lab lokal atau target yang memiliki izin tertulis secara resmi.
