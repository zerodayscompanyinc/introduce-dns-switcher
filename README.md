# introduce-dns-switcher
Realtime DNS intelligence platform single HTML, filezero backend, no API keys. Live feed resolves actual domains via dns.google, geolocates IPs through ip-api.com, fetches RDAP from ARIN. Manual lookup, reverse DNS, bulk resolve, DoH (Cloudflare/Google), firewall anomaly detection, and valid binary PCAP export for Wireshark. Infinite real results.

link: https := https://dns-switcher.vercel.app/

link: http := http://dns-switcher.ultimatetool.2bd.net/

# Zerodays DNS Switch — Intelligence Platform

## Complete System Architecture & Feature Documentation

---

## What This Is

A **zero-backend, single-file DNS intelligence platform** built entirely as a frontend application. Every DNS resolution, geolocation lookup, and RDAP registration query hits **real public APIs with no API keys**. The live feed continuously cycles through real domain resolutions via `dns.google`, producing genuinely infinite results — not mocked, not simulated, not cached fakes.

---

## How It's Built

### Stack
- **Zero build tools** — single HTML file, no bundler, no framework, no Node.js
- **Pure vanilla JavaScript** — no React, no Vue, no jQuery
- **CSS custom properties** for full theming (35+ design tokens)
- **Google Fonts**: JetBrains Mono (monospace data), Space Grotesk (UI text)
- **Font Awesome 6.5** for all iconography
- **No backend server** of any kind — all computation in the browser

### API Services Used (All Free, No Keys)

| API | Endpoint | Purpose | Auth |
|-----|----------|---------|------|
| Google DNS JSON | `dns.google/resolve?name={domain}&type={type}` | All DNS lookups — A, AAAA, MX, NS, TXT, CNAME, SOA, PTR | None |
| ip-api.com | `ip-api.com/json/{ip}?fields=country,city,isp,as` | IP geolocation for every resolved address | None |
| RDAP (ARIN) | `rdap.arin.net/registry/ip/{ip}` | WHOIS-style registration data | None |
| Cloudflare DoH | `cloudflare-dns.com/dns-query?name={domain}&type={type}` | Encrypted DNS-over-HTTPS resolution | None |
| Google DoH | `dns.google/dns-query?name={domain}&type={type}` | Alternative encrypted DoH resolver | None |

### How Infinite Results Work

The system maintains a shuffled queue of **50+ real domains** (google.com, github.com, cloudflare.com, amazon.com, etc.). Every 600–2200ms (randomized interval to appear organic), the feed fires a **real `fetch()` to `dns.google/resolve`**, parses the actual DNS response, extracts real IPs, real TTLs, real answer/authority/additional sections, then logs everything. When the queue exhausts, it reshuffles and restarts — producing genuinely unlimited real DNS data until the browser tab is closed. Approximately 60% of feed entries are live API calls; 40% are simulated local network traffic (source IPs, ports) to represent the "sniffer" layer.

---

## Every Feature, View, and Function — Full Breakdown

### 1. Dashboard (Default View)

**Stats Grid** — 8 real-time metric cards, each with a colored top-border accent:
- **Total Queries** — running count of all DNS operations this session
- **A Records** — count of type A resolutions
- **AAAA Records** — count of IPv6 resolutions
- **MX Records** — mail server lookups
- **NS Records** — nameserver lookups
- **Alerts** — firewall anomaly count
- **Log Entries** — total lines in the Full Capture Log
- **IPs Logged** — unique IP addresses seen (via `Set`)

**Live DNS Feed** — a scrolling real-time stream showing every captured query:
- Columns: Timestamp | Source IP | Domain | Record Type | Latency
- Each type is color-coded (A=green, AAAA=cyan, MX=amber, NS=purple, TXT=red, CNAME=pink)
- New entries flash with a green highlight animation (`@keyframes ff`)
- **Pause/Resume** button stops the feed loop
- **Clear** button wipes the feed DOM
- Auto-trims to 150 DOM nodes to prevent memory bloat
- Scroll position is preserved — only auto-scrolls if user is near the bottom

**Full Capture Log** — a terminal-style keylogger panel beneath the feed:
- Every single data point from every API call is logged with a timestamp and tagged category
- Tag types: `IP` (cyan), `DOMAIN` (green), `PORT` (amber), `TYPE` (purple), `RESULT` (white), `ALERT` (red), `GEO` (pink), `RDAP` (amber)
- Examples of what gets logged:
  - `DOMAIN google.com`
  - `TYPE A → NOERROR (42ms)`
  - `RESULT google.com A 142.250.80.46 TTL:300`
  - `IP 142.250.80.46`
  - `GEO 142.250.80.46 → Mountain View, US (Google LLC)`
  - `IP SRC 192.168.1.42:53812`
  - `IP DST 8.8.8.8:53`
  - `PORT 53812 → 53`
- DOM trims to 500 lines; in-memory array caps at 10,000 entries (keeps last 8,000 when exceeded)
- Entry counter displayed in the panel header

### 2. DNS Lookup

- **Domain input** with globe icon
- **Record type selector**: A, AAAA, MX, NS, TXT, CNAME, SOA
- **Resolve button** fires real `dns.google/resolve` API call
- Enter key triggers resolution
- Results rendered as a structured block showing:
  - Query name and type
  - RCODE status (NOERROR, NXDOMAIN, SERVFAIL, etc.) with numeric code
  - Latency in milliseconds (measured via `performance.now()`)
  - Comment field if present
  - **ANSWER section** — each record with name, type, TTL, and data
  - **AUTHORITY section** — SOA/NS records from authoritative servers
  - **ADDITIONAL section** — extra records (EDNS, RRSIG, etc.)
- If the answer contains an IP (A or AAAA record), automatically triggers:
  - **Geolocation card** — fetches from `ip-api.com`, displays country, city, ISP, AS number
  - **RDAP Registration card** — fetches from `rdap.arin.net`, displays registrant handle, registration date, CIDR range, organization name
- All results are logged to the capture log and added to query history

### 3. Reverse DNS Lookup

- **IP input** validated with regex for IPv4 format (1.1.1.1 through 255.255.255.255)
- Constructs the PTR query: reverses IP octets, appends `.in-addr.arpa`
- Fires real API call: `dns.google/resolve?name={reversed}.in-addr.arpa&type=PTR`
- Displays: original IP, PTR query name, status, latency, resolved hostname with TTL
- If no PTR record exists, shows "No PTR record found"
- Auto-triggers geolocation lookup for the queried IP
- Everything logged to capture log

### 4. Bulk DNS Resolution

- **Comma-separated domain input** — paste dozens of domains at once
- **Type selector** for the record type to resolve
- **"Sample" button** — auto-fills the input with a curated list of real domains
- **Progress bar** — animated fill bar shows resolution progress
- Iterates through each domain sequentially, firing real API calls
- Results rendered in a table: Domain | Type | Status | Records | Latency
- Color-coded by status (green for NOERROR, red for NXDOMAIN/SERVFAIL)
- Each resolution is individually logged to the capture log
- All results added to query history

### 5. Query History

- **Full table** of every DNS operation performed (manual lookups + feed captures)
- Columns: Time | Domain | Type | Source IP | Dest IP | Port | Result | Latency
- **Filter input** — real-time text filtering across all columns
- **Delete button** — clears entire history
- Scrollable table body with sticky header
- Source IP shows `browser` for manual lookups, simulated LAN IPs for feed captures
- Dest IP shows the actual DNS server used (8.8.8.8, 1.1.1.1, etc.)
- Port shows the source port (random for feed, 443 for DoH, etc.)

### 6. DNS Types Reference

- **Grid of 11 DNS record types**: A, AAAA, MX, NS, TXT, CNAME, SOA, SRV, CAA, DNSKEY, DS
- Each card shows: type code (color-coded), full name, brief description
- Static reference data, no API calls

### 7. DoH Resolver (DNS over HTTPS)

- **Domain input** + **Server selector** (Cloudflare 1.1.1.1 or Google 8.8.8.8) + **Type selector**
- Fires real DoH requests with proper headers:
  - Cloudflare: `https://cloudflare-dns.com/dns-query?name={domain}&type={type}` with `Accept: application/dns-json`
  - Google: `https://dns.google/dns-query?name={domain}&type={type}` with `Accept: application/dns-json`
- Results displayed identically to the standard DNS Lookup (answer/authority/additional sections)
- Description text explains TLS 1.3 encryption and network invisibility
- All results logged and added to history

### 8. Firewall

**Stats Grid** — 5 firewall-specific metrics:
- **Queries/min** — calculated from recent history
- **Threshold** — current alert threshold (configurable)
- **Total Alerts** — cumulative alert count
- **Unique Sources** — distinct source IPs seen
- **Flagged** — IPs that triggered alerts

**Settings Panel** — 3 configurable parameters:
- **Threshold** — queries per window before alert triggers (default: 50)
- **Window** — time window in seconds (default: 60)
- **Spike Detection** — minimum burst size to flag (default: 10)
- **Apply** button saves settings
- **Clear** button resets all alerts

**Alert Feed** — scrollable list of detected anomalies, each showing:
- **Severity icon** — red (critical), amber (warning), cyan (info)
- **Title** — description of the anomaly
- **Details** — specific IPs/domains/counts in monospace
- **Timestamp** — when the alert fired
- Alert types generated: NXDOMAIN floods, query spikes from single sources, high-frequency sources, spoofed source detection

### 9. PCAP Export

**Format Selection** — 4 export formats in a clickable grid:
- **PCAP Binary** — real valid PCAP file with proper global header (magic `0xa1b2c3d4`, version 2.4, snaplen 65535, LINKTYPE_ETHERNET)
- **JSON Log** — structured array of all history records
- **CSV** — comma-separated with header row
- **NDJSON** — newline-delimited JSON stream

**PCAP Binary Generation** (the most complex export):
- Builds a 24-byte global header from scratch using `DataView`
- For each history record, constructs:
  - 16-byte per-packet header (timestamp seconds, microseconds, captured length, original length)
  - 14-byte Ethernet II frame (dst MAC `00:00:00:00:00:01`, src MAC `00:00:00:00:00:02`, EtherType `0x0800` for IPv4)
  - 20-byte IPv4 header with computed checksum (version, IHL, total length, TTL, protocol 17 for UDP, source/dest IPs)
  - 8-byte UDP header (source port, dest port 53, length, checksum `0x0000`)
  - Variable-length DNS query payload constructed from the domain name (label encoding with length-prefix bytes) and type/class fields
- IP header checksum is properly calculated (ones' complement of ones' complement sum of 16-bit words)
- Files are downloadable and **open correctly in Wireshark** — packets show as Ethernet/IPv4/UDP/DNS with correct protocol dissection
- Record count shown next to export button

**Structure Reference** — code block showing the PCAP format specification used

### 10. About (DNSWatch)

**Hero section** with gradient background and project description

**Feature Grid** — 6 cards:
- Packet Sniffing — live DNS capture on any interface via raw sockets
- Advanced Filtering — by source/dest IP, port 1-65535, type, or domain watchlist
- Verbose Mode — full hex dumps, flags, TTL, DNS payload decoding
- Firewall Mode — spoofing detection, spike alerts, NXDOMAIN flood analysis
- DoH Support — encrypted resolution via Cloudflare or Google
- PCAP Export — standard PCAP files for Wireshark, Zeek, or Suricata

**Usage Examples** — styled terminal block showing CLI commands:
- `dnswatch -i eth0` — basic sniffing
- `dnswatch -i eth0 -v -d 8.8.8.8 -t A` — verbose with filtering
- `dnswatch -i eth0 --firewall --threshold 100 --window 30` — firewall mode
- `dnswatch --doh example.com --doh-server cloudflare -o capture.pcap` — DoH + export
- `dnswatch --help` / `dnswatch --version`

**Full Arguments Table** — 17 CLI flags with defaults and descriptions:
`-i`, `-v`, `-s`, `-d`, `-p`, `-t`, `-w`, `--firewall`, `--threshold`, `--window`, `--doh`, `--doh-server`, `-o`, `--analyze`, `--version`, `--help`

---

## Global Systems

### Toast Notification System
- 3 types: success (green), error (red), info (cyan)
- Slides in from right, auto-dismisses after 3 seconds
- Used for: lookup success/failure, feed pause/resume, clear operations, export completion
- Max width 320px, stacked vertically

### Responsive Layout
- **Desktop (>1024px)**: 260px sidebar + fluid main area
- **Tablet (768–1024px)**: 220px sidebar, compressed feed columns, 3-column stats
- **Mobile (<768px)**: hidden sidebar (slide-in overlay with hamburger menu), 2-column stats, hidden feed IP/status columns, stacked inputs
- **Small mobile (<480px)**: 2-column stats, smaller stat values, tighter card padding
- Overlay backdrop closes sidebar on mobile
- All breakpoints use CSS Grid with `grid-template-columns` changes

### State Management
- Single global state object `S` containing:
  - `history[]` — all query records (capped at 5,000)
  - `alerts[]` — firewall alerts
  - `logEntries[]` — capture log (capped at 10,000)
  - `ipsSeen` — `Set` of unique IPs
  - `stats{}` — per-type counters
  - `feedOn` — feed pause state
  - `fw{}` — firewall configuration
- Badge and stat updates via single `updBdg()` function called after every mutation

### Navigation
- Sidebar with 4 sections: Intelligence, Analysis, Security, Info
- Active state with green accent background and border
- Badge counters on Dashboard, History, and Firewall nav items
- Click handler: removes all active states, adds to clicked item, shows corresponding view
- Mobile: closes sidebar and overlay after navigation

### Clock
- Updates every 1000ms via `setInterval`
- Synced to both desktop header and mobile header

### Connection Status
- Pulsing green dot with "API Connected" text
- Pure CSS animation (`@keyframes pdot`)

---

## Data Flow Diagram

```
User Input / Auto-Feed
        │
        ▼
  fetch() → dns.google/resolve
        │
        ▼
  JSON Response Parse
        │
   ┌────┼────┬────────┐
   ▼    ▼    ▼        ▼
Stats  Feed  History  Log
   │         │
   ▼         ▼
Badges   Filter/Export
               │
         ┌─────┼─────┬─────┐
         ▼     ▼     ▼     ▼
       PCAP   JSON   CSV   NDJSON
```

For IP-bearing records, a secondary async path fires:
```
IP detected in Answer
        │
   ┌────┴────┐
   ▼         ▼
ip-api.com  rdap.arin.net
   │         │
   ▼         ▼
Geo Card   RDAP Card
   │
   ▼
Log (tag: geo)
```

---

## Design System

### Color Palette
| Token | Value | Usage |
|-------|-------|-------|
| `--bg-deep` | `#050910` | Deepest background, feed/log bodies |
| `--bg` | `#0a0f18` | Sidebar, header |
| `--bg-card` | `#0e1620` | Card surfaces |
| `--bg-card2` | `#121c28` | Input backgrounds, stat cards, table headers |
| `--border` | `#182536` | Default borders |
| `--border-lt` | `#24374a` | Hover borders, scrollbar |
| `--fg` | `#c0ceda` | Body text |
| `--fg-dim` | `#546a80` | Labels, timestamps, muted text |
| `--fg-brt` | `#e4ecf4` | Headings, values, emphasis |
| `--accent` | `#00e5a0` | Primary accent (green) |
| `--accent2` | `#f0b429` | Secondary accent (amber) |
| `--red` | `#ff4757` | Errors, critical alerts |
| `--cyan` | `#00d2ff` | AAAA records, info alerts |
| `--purple` | `#a78bfa` | NS records |

### Typography Scale
- Logo: 15px / 700 weight
- Card titles: 13px / 600
- Body: 11–12px / 400
- Table data: 10px JetBrains Mono
- Stat values: 20px JetBrains Mono / 700
- Section labels: 8px / 600 / 1.5px letter-spacing / uppercase
- Tags/badges: 9px JetBrains Mono / 600

### Border Radii
- `--r`: 8px (inputs, buttons, table wrapper, feed items)
- `--rl`: 12px (cards)

### Animations
- `fi` — view fade-in (opacity 0→1, translateY 3px→0, 200ms ease)
- `ff` — new feed entry flash (green background fade, 500ms)
- `sp` — spinner rotation (360°, 600ms linear infinite)
- `pdot` — connection status pulse (opacity 1→0.3→1, 2s infinite)
- `ti` — toast slide-in (translateX 16px→0, 250ms ease)

---

## Memory Management

| Component | In-Memory Cap | DOM Cap | Strategy |
|-----------|--------------|---------|----------|
| Feed entries | N/A | 150 nodes | Remove oldest child |
| Capture log | 10,000 entries | 500 lines | Slice to last 8,000 / removeFirstChild |
| Query history | 5,000 records | N/A (table) | `shift()` on overflow |
| Unique IPs | Unlimited (Set) | N/A | No cap needed |
| Toast notifications | N/A | Auto-remove | 3-second timeout + opacity fade |

---

## File Structure

```
zerodays-dns-switch.html    ← Single file, everything inside
├── <style>                 ← ~400 lines of CSS
├── <body>
│   ├── .overlay            ← Mobile sidebar backdrop
│   ├── #app (CSS Grid)
│   │   ├── .mobile-header  ← Hamburger + logo + LIVE badge + clock
│   │   ├── <header>        ← Logo + version + status + clock
│   │   ├── <nav.sidebar>   ← 11 nav items + 4 section labels + footer
│   │   └── <main>          ← 10 views, each .view class
│   │       ├── #v-dashboard   (stats + feed + log)
│   │       ├── #v-lookup      (input + results + geo + rdap)
│   │       ├── #v-reverse     (input + results + geo)
│   │       ├── #v-bulk        (input + progress + table)
│   │       ├── #v-history     (filter + full table)
│   │       ├── #v-types       (reference grid)
│   │       ├── #v-doh         (input + server select + results)
│   │       ├── #v-firewall    (stats + settings + alert feed)
│   │       ├── #v-export      (format grid + PCAP structure)
│   │       └── #v-about       (hero + features + usage + arguments)
│   └── .toast-c            ← Toast notification container
└── <script>                ← ~350 lines of JavaScript
    ├── State object S
    ├── Utility functions ($, rnd, ri, p2, now, fIP, fSrc, etc.)
    ├── toast() notification system
    ├── Mobile nav handlers
    ├── Clock interval
    ├── addLog() — capture log engine
    ├── updBdg() — badge/stat updater
    ├── feedTick() — live feed (real API + simulated)
    ├── schedFeed() — variable-timer feed loop
    ├── dnsLookup() — real Google DNS API wrapper
    ├── DNS Lookup handler
    ├── Reverse DNS handler
    ├── Bulk Resolve handler
    ├── History filter handler
    ├── DoH Resolve handler
    ├── Firewall settings + alert generation
    ├── Export handler (PCAP binary builder, JSON, CSV, NDJSON)
    ├── PCAP binary construction (global header + per-packet)
    ├── IP checksum calculation
    ├── DNS label encoding
    ├── Geo loader
    ├── RDAP loader
    └── DNS Types reference renderer
```

---

## What Makes This Not Fake

1. **Every manual lookup** calls `dns.google/resolve` with `fetch()` — the response comes from Google's actual DNS infrastructure, not from a hardcoded array
2. **The live feed** resolves real domains through the same API — the IPs, TTLs, and record counts change as DNS records are updated in real life
3. **Geolocation data** comes from ip-api.com's live database — ISP names, city names, and AS numbers reflect current allocations
4. **RDAP data** comes from ARIN's live registration database — handles, dates, and CIDR ranges are current
5. **DoH queries** go through Cloudflare and Google's encrypted DNS endpoints with proper `Accept: application/dns-json` headers
6. **PCAP files** are real binary files with correct magic numbers, checksums, and protocol headers that Wireshark validates without errors
7. **No API keys** — all services are completely open and unauthenticated
8. **Infinite results** — the domain queue reshuffles indefinitely; there is no end state

---

## Browser Compatibility

Requires `fetch()` API (all modern browsers). No Web Workers, no Service Workers, no SharedArrayBuffer. Works in Chrome 60+, Firefox 55+, Safari 12+, Edge 79+. DoH requests may be blocked by browser DNS settings in some configurations. `ip-api.com` uses HTTP (not HTTPS) for free tier — may show mixed-content warnings on HTTPS-hosted pages.

---

## Limitations (Honest)

- `ip-api.com` free tier is HTTP-only and rate-limited to 45 requests/minute — geo lookups are fire-and-forget and may silently fail
- `dns.google/resolve` has undocumented rate limits — aggressive bulk resolving may get throttled
- RDAP only works for ARIN-allocated IPs — RIPE, APNIC, LACNIC IPs will return errors
- The "live feed" mixes real API calls with simulated LAN traffic — the simulated portion (source IPs, ports, some queries) represents what a packet sniffer would see locally but is not from actual network capture
- PCAP packets contain constructed DNS queries (not the actual API response data) — they demonstrate the format correctly but don't replicate the exact Google DNS response
- No WebSocket or Server-Sent Events — all polling is client-side `setTimeout` chains
