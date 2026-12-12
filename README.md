<div align="center">

# 🌐 SubnetIQ

### Unified IPv4 & IPv6 subnet calculator with a game-style 3D interface

Automatic protocol detection · prefix calculation · ISP/ASN lookup · MikroTik RouterOS CLI export

![HTML5](https://img.shields.io/badge/HTML5-single_file-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![IPv4](https://img.shields.io/badge/IPv4-supported-red)
![IPv6](https://img.shields.io/badge/IPv6-supported-green)
![Backend](https://img.shields.io/badge/backend-none-lightgrey)

[Features](#-features) · [Screenshots](#-screenshots) · [Quick start](#-quick-start) · [3D controls](#-3d-scene-controls) · [MikroTik export](#-mikrotik-export) · [Privacy](#-privacy)

<br>

<img src="docs/screenshots/hero-3d-scene.png" alt="SubnetIQ 3D scene showing the calculator with ISP lookup" width="900">

</div>

---

## 📖 Overview

**SubnetIQ** is a fast network tool that lives in a single `index.html`. Type any IPv4 or IPv6 address (optionally with `/prefix`) and it detects the protocol, calculates the subnet, looks up the owning ISP/ASN, visualises the address bits in 3D, and generates ready-to-paste **MikroTik RouterOS** pool commands.

It also shows **your own public IP and ISP** right under the tagline, and starts with an empty search field, so nothing is pre-filled.

## ✨ Features

### 🧮 Subnet calculator
- **Auto-detects IPv4 and IPv6**: no mode switch needed
- Accepts `ip/prefix` typed syntax, a CIDR slider and a subnet-mask dropdown
- **IPv4 results:** network address, broadcast address, first/last usable host, total usable hosts, subnet mask, wildcard mask, IP class, IP type
- **IPv6 results:** canonical and expanded form, prefix length, network prefix, usable host range, total addresses, IP type/scope, reverse DNS (PTR)
- **Subnet table:** lists all possible `/X` subnets inside the network (IPv6 is capped at 64 rows) with per-row **CLI** and **Pool** copy buttons

### 🎮 3D visuals
- **Full game-like 3D scene**: five stations (*Calculate, Results, Bit map, Subnets, More*) arranged on a ring around the camera, with a floor grid, glow pads and stars
- **Address bit map**: every bit of the address as a 3D cube. Network bits are red and raised, host bits are green and low (32 bits for IPv4, 128 for IPv6)
- **Flat view** fallback for a classic two-column layout, with light and dark themes

### 🔍 IP insight
For the searched address, a detail card shows:
- Binary with network/host bits coloured, plus decimal and hex forms
- Position inside the subnet (a progress bar) and neighbouring addresses
- Adjacent subnets and reverse DNS name
- **IPv6:** network prefix vs. interface ID, integer value, solicited-node multicast address, EUI-64 → MAC detection, embedded IPv4 for IPv4-mapped and 6to4 addresses
- Click any value to copy it

### 🌍 Network lookups
- Your own **public IP + ISP + ASN + location**, shown under the tagline
- **ISP / ASN card** for any searched public IP (organisation, ASN, prefix, location, link to [bgp.he.net](https://bgp.he.net))

### 🧩 MikroTik RouterOS export
- One-click **IP Pool export** modal: choose the pool name and subnet, copy the generated `/ip pool` or `/ipv6 pool` command

### 🛠️ Everyday conveniences
- **Shareable links** that restore a calculation
- **Keyboard shortcuts** and a built-in help dialog
- Light / dark theme, remembered between visits
- Copy results in one click

## 📸 Screenshots

> Screenshots use demo data (the visitor IP shown is a documentation address).

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/bitmap-insight.png" alt="3D address bit map and IP insight card"><br><sub><b>Address bit map + IP insight</b></sub></td>
    <td width="50%"><img src="docs/screenshots/subnet-table.png" alt="Subnet table station in the 3D scene"><br><sub><b>Subnet table with CLI / Pool buttons</b></sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/flat-light-ipv6.png" alt="Flat light theme with an IPv6 calculation"><br><sub><b>Flat view, light theme, IPv6</b></sub></td>
    <td width="50%"><img src="docs/screenshots/mikrotik-export.png" alt="MikroTik IP pool export dialog"><br><sub><b>MikroTik IP pool export</b></sub></td>
  </tr>
</table>

## 🚀 Quick start

No build step and no install. It is one static file.

```bash
git clone https://github.com/jahidhasanemon2211/SubnetIQ.git
cd SubnetIQ

# Option 1: just open the file
open index.html            # macOS  (Linux: xdg-open · Windows: start)

# Option 2: serve it locally
python3 -m http.server 8080
# then visit http://localhost:8080
```

**Deploy:** upload `index.html` to any static host: Cloudflare Pages, GitHub Pages, Netlify, or plain Nginx.

> The page loads Tailwind CSS and fonts from CDNs, so an internet connection is needed for full styling.

## 🎮 3D scene controls

On desktop (≥ 900 px wide, without reduced-motion) SubnetIQ opens in 3D mode. Phones open in the flat view by default. Your choice is remembered.

| Action | How |
| --- | --- |
| Look around | Drag with the mouse |
| Change station | Scroll wheel, `←` / `→`, or keys `1`–`5` |
| Jump to a station | Click the HUD navigation or a neighbouring panel |
| Switch 3D ↔ flat | `F`, or the **Flat view / Enter 3D** button |

## ⌨️ Keyboard shortcuts

| Key | Action |
| --- | --- |
| `/` | Focus the IP search field |
| `F` | Toggle 3D scene / flat view |
| `←` `→` | Previous / next station (3D) |
| `1` – `5` | Jump to a station (3D) |
| `?` | Show the shortcuts dialog |
| `Esc` | Close dialogs |

## 🔗 Shareable links

The address bar stays in sync with your calculation, so any result can be shared or bookmarked:

```text
index.html?ip=192.168.1.50&p=24
index.html?ip=2001:db8:abcd:12::1&p=64
```

Use the **Copy link** button, or copy the URL directly.

## 🧩 MikroTik export

Open **IP Pool Export**, set a pool name, pick a subnet, and copy the command.

```routeros
/ip pool
add name=Customers ranges=8.8.1.2-8.8.1.254
```

- For IPv4 the pool starts at the **second usable address**, leaving the first usable address (typically the gateway) out. `/31` and `/32` produce no pool range.
- IPv6 networks generate an `/ipv6 pool` command.
- The default pool name is `5Mbps`. Change it to anything.

## 🛠️ Tech stack

| Layer | Details |
| --- | --- |
| Markup / logic | One `index.html`, vanilla JavaScript (IPv6 maths uses `BigInt`) |
| Styling | Tailwind CSS Play CDN (v3.4.17) + CSS variables for light/dark themes |
| 3D | Pure CSS 3D transforms, with no WebGL and no 3D library |
| Fonts | IBM Plex via Google Fonts |
| Lookups | [ipwho.is](https://ipwho.is), [ipify](https://www.ipify.org), [RIPEstat](https://stat.ripe.net), [ipapi.co](https://ipapi.co) |

## 🔒 Privacy

- **No analytics, no tracking scripts, no backend.** All subnet maths runs in your browser.
- To show your public IP and ISP/ASN details, the page makes requests to the third-party services listed above. Those services see the request like any normal website visit.
- `localStorage` is used only for two preferences: the theme (`subnetiq-theme`) and the 3D/flat choice (`subnetiq3d`).

## 🗂️ Project structure

```text
SubnetIQ/
├── index.html          # the whole app (UI, styles, logic)
├── README.md
└── docs/
    └── screenshots/    # images used in this README
```

## 🤝 Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you would like to change.

## 👤 Author

**Md Jahid Hasan Emon**

[🌐 Portfolio](https://jahidhasanemon.pro.bd/) · [🐙 GitHub](https://github.com/jahidhasanemon2211) · [💼 LinkedIn](https://www.linkedin.com/in/jahidhasanemon/)

Also try **[Prefixly](https://prefixly.pages.dev/)**, a related subnet tool.

---

<div align="center">
<sub>If SubnetIQ helps you, consider giving the repo a ⭐</sub>
</div>
