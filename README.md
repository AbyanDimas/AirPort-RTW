# AirPort-RTW (hp14s-1.3.1b5)

Realtek PCIe Wi-Fi driver for x86_64 Hackintosh systems using the native macOS Wi-Fi menu.

This branch (hp14s-1.3.1b5, tag v1.3.1b5-hp14s.8) carries HP 14s-dq5xxx patches on top of JoMei9019-real/AirPort-RTW 1.3.1-beta.5 (commit 55139a2). Upstream release tags up to v1.3.1 sit on main.

Personal fork branch, no warranty, GPL-2.0 (see [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE)). Issues and PRs are disabled on this fork.

- Build strings reported in IORegistry: CFBundleShortVersionString = 1.3.1, DriverBuild = 1.3.1-beta.5, HP14SBuild = 1.3.1b5-hp14s.8
- Tested hardware: HP Laptop 14s-dq5xxx, Realtek RTL8822CE PCIe (01:00.0, 10ec:c822, subsystem 103c:85f7), macOS Sonoma 14.8.9 (23J631)
- Branch notes and hardware log output: [docs/HP14S_NOTES.md](docs/HP14S_NOTES.md)

## Supported hardware

| Card | PCI vendor:device IDs | Status |
| :--- | :--- | :--- |
| RTL8821CE | 10ec:c821, 10ec:b821 | Supported upstream |
| RTL8822BE | 10ec:b822 | Supported upstream |
| RTL8822CE | 10ec:c822, 10ec:c82f | Supported; tested on HP 14s-dq5xxx |
| RTL8814AE | 10ec:8813 | Experimental; needs hardware testing |

RTL8812AE, USB, and SDIO adapters are not supported.

## Patch summary (hp14s.1 through hp14s.8)

| Build | Summary |
| :--- | :--- |
| hp14s.1 / .2 | Live RX-SNR noise estimate for RTL8822B/8822C; RoamingAssistEnabled / RoamingSwitchEnabled / RoamingAutoEnabled enabled on AirPortRTW_8822CE; keep learned hidden SSID across blank beacons even when beacon_named is 0; replace plaintext ssid=%s logs with ssid_len=%u |
| hp14s.3 | Dynamic regulatory policy in RTW88Regd.hpp (WW, FCC, ETSI-EU, ETSI-APAC, MKK) driven by rtwcc=XX and COUNTRY_CODE requests; HW_SUPPORTED_CHANNELS reports 40/80 MHz, DFS, and ACTIVE flags; RTW88Enterprise.hpp accepts mixed CCMP+TKIP, FT-PSK, and WPA2-Enterprise with TKIP group or MFPC, and detects OWE explicitly |
| hp14s.4 | Skip 8 s background roam scan while connected on 5 GHz with RSSI >= -65 dBm; guard AWDL channel restore in scanDone() when -rtwnoawdlhop is set; filter Block Ack category 3 frames out of handleRoamingAction() |
| hp14s.5 | Reject 802.11v BTM mode 7 steering downgrades from strong 5 GHz (RSSI >= -65 dBm) to 2.4 GHz |
| hp14s.6 | Strict HT40/VHT80 validation in RTW88ChanWidth.hpp, AssocRsp chandef refresh via rtw88_restore_connected_hw(), constant-time EAPOL MIC compare, per-selector suppression for unsupported AWDL VIF logs, and live COEX_* / CHAN_WIDTH_MHZ IORegistry properties |
| hp14s.7 | Upload TX queue tuning for Sonoma IO80211FamilyLegacy: kRTW88TxStallAvail 96 -> 32, kRTW88TxResumeAvail 128 -> 64, kRTW88TxQueueCapacity 1024 -> 2048 (TX_QUEUE_DROPS per 100k packets fell 5,166 -> 1,947 in testing) |
| hp14s.8 | Allow explicit single-SSID ACTIVE/NONE connected directed scans (3 s cooldown) in AirPortRTW::allowConnectedDirectedScan() to discover hidden APs while staying linked |

## How the hp14s patches work

### 1. Dynamic regulatory policy (src/kext/RTW88Regd.hpp)

Without rtwcc, the driver starts on safe worldwide defaults (WW: 2.4 GHz ch 1-11 active, ch 12-13 NoIR passive, ch 14 disabled; 5 GHz ch 36-48 and 149-165 active, 52-144 DFS+NoIR). Passing rtwcc=ID (or another ISO alpha-2 code) or receiving a macOS COUNTRY_CODE request calls RTW88IEEE80211::applyCountryCode(), which replaces only the regulatory bits (RegdFlagMask) and keeps hardware bits such as NO_HT40MINUS intact.

| Domain | Countries (examples) | 2.4 GHz | 5 GHz |
| :--- | :--- | :--- | :--- |
| WW | ZZ, 00, unknown | 1-11 active, 12-13 NoIR, 14 disabled | 36-48 & 149-165 active, 52-144 DFS+NoIR |
| FCC | US, CA, MX, BR | 1-11 active, 12-14 disabled | 36-48 & 149-165 active, 52-144 DFS+NoIR |
| ETSI-EU | EU, GB, DE, FR, AE, SA | 1-13 active, 14 disabled | 36-48 active, 52-144 DFS+NoIR, 149-165 NoIR |
| ETSI-APAC | ID, SG, MY, AU, NZ, KR, TW, CN | 1-13 active, 14 disabled | 36-48 & 149-165 active, 52-144 DFS+NoIR |
| MKK | JP | 1-13 active, 14 NoOFDM | 36-48 active, 52-144 DFS+NoIR, 149-165 disabled |

```cpp
inline uint32_t applyToFlags(Domain d, int freqMhz, uint32_t existingFlags) {
    return (existingFlags & ~RegdFlagMask) | channelRegFlags(d, freqMhz);
}

inline bool parseBootArgAlpha2(const char *arg, char out[2]) {
    if (!arg || !isAlpha2(arg) || arg[2] != '\0') return false;
    const char a = upperAscii(arg[0]), b = upperAscii(arg[1]);
    if (a == 'X' || b == 'X') return false;
    out[0] = a;
    out[1] = b;
    return true;
}
```

In src/kext/AirPortRTW.cpp, handleRequestHW_SUPPORTED_CHANNELS() exposes matching macOS flags instead of hardcoding ACTIVE + 20MHZ:

```cpp
            const uint16_t ch = channels[i].number;
            uint32_t flags = APPLE80211_C_FLAG_20MHZ |
                (ch <= 14 ? APPLE80211_C_FLAG_2GHZ : APPLE80211_C_FLAG_5GHZ);
            if (!channels[i].passive)
                flags |= APPLE80211_C_FLAG_ACTIVE;
            if (channels[i].radar)
                flags |= APPLE80211_C_FLAG_DFS;
            if (ch != 14)
                flags |= APPLE80211_C_FLAG_40MHZ;
            if (ch > 14)
                flags |= APPLE80211_C_FLAG_80MHZ;
```

### 2. HT40/VHT80 validation and AssocRsp refresh (src/kext/RTW88ChanWidth.hpp)

RTW88ChanWidth.hpp parses HT Operation (EID 61) and VHT Operation (EID 192) with bounds checks, validates that a 5 GHz VHT80 center channel (CCFS0) is one of {42, 58, 106, 122, 138, 155} and actually contains the primary channel (stopping channel 165 or malformed beacons from tuning center_freq1 off-band), and rejects invalid HT40 edges (ch 1 below, ch 10-13 above, ch 14, ch 165).

```cpp
static inline bool isValid5gVht80Center(uint16_t primaryChan, uint8_t seg0) {
    if (primaryChan < 36 || primaryChan > 161 || seg0 == 0)
        return false;
    // Standard IEEE 802.11 5 GHz 80 MHz block centers (each covers 4 x 20 MHz).
    static const uint8_t kCenters[] = {42, 58, 106, 122, 138, 155};
    for (unsigned i = 0; i < sizeof(kCenters) / sizeof(kCenters[0]); ++i) {
        const uint8_t c = kCenters[i];
        if (seg0 == c) {
            const int diff = (int)primaryChan - (int)c;
            return diff == -6 || diff == -2 || diff == 2 || diff == 6;
        }
    }
    return false;
}
```

When an Association Response carries HT/VHT Operation IEs that differ from the cached beacon, processAssocResponse() re-runs setConnectedChandef() and applies the change via rtw88_restore_connected_hw():

```cpp
    if ((assocOps.hasHtOp || assocOps.hasVhtOp) && _hw && _hw->conf.chandef.chan) {
        const uint8_t prevW = _connChanWidth;
        const uint32_t prevF1 = _connCenterFreq1;
        setConnectedChandef(_hw->conf.chandef.chan, &assocOps);
        if (_connChanWidth != prevW || _connCenterFreq1 != prevF1) {
            IOLog("rtw88: AssocRsp updated chan width %u->%u MHz center %u->%u\n",
                  prevW, _connChanWidth, prevF1, _connCenterFreq1);
            rtw88_restore_connected_hw(_hw, _vif, _targetBSS.bssid);
        }
    }
```

### 3. Upload TX queue tuning (src/kext/AirPortRTW.cpp)

On Sonoma with IO80211FamilyLegacy, outputStart() can be bypassed so frames hit IOOutputQueue directly. Lowering the BE ring reserve and doubling the queue capacity keeps 223/255 descriptors active instead of stalling at 159/255 and absorbs upload bursts:

```cpp
static constexpr unsigned int kRTW88TxStallAvail  = 32;
static constexpr unsigned int kRTW88TxResumeAvail = 64;

static constexpr UInt32 kRTW88DataQueueDepth = 16;
static constexpr UInt32 kRTW88TxPullAvail   = kRTW88TxStallAvail + 4 * kRTW88DataQueueDepth;
static constexpr UInt32 kRTW88TxQueueHigh    = 128;
static constexpr UInt32 kRTW88TxQueueLow     = 64;
static constexpr UInt32 kRTW88TxQueueCapacity = 2048;
```

### 4. Connected directed scan for hidden SSIDs (AirPortRTW.cpp, RTW88IEEE80211.cpp)

Ordinary background scans while connected still return from the BSS cache. When macOS requests an explicit single-SSID ACTIVE or NONE scan (for example clicking a hidden network while already connected), allowConnectedDirectedScan() permits it with a 3-second cooldown. startScanInternal() skips passive/DFS channels when _scanDirectConnectedAllowed is set (22 active channels in ID, returning home between channels), and txProbeRequest() emits directed probe requests only when scanning disconnected or explicitly allowed:

```cpp
bool AirPortRTW::allowConnectedDirectedScan(uint32_t scanType, uint32_t ssidCount, const char *source)
{
    setProperty("CONNECTED_SCAN_LAST_TYPE", scanType, 32);
    setProperty("CONNECTED_SCAN_LAST_SSIDS", ssidCount, 32);
    if (source) setProperty("CONNECTED_SCAN_LAST_FROM", source);
    if (ssidCount != 1) return false;
    if (scanType != APPLE80211_SCAN_TYPE_ACTIVE &&
        scanType != APPLE80211_SCAN_TYPE_NONE)
        return false;
    uint64_t nowNs = 0;
    absolutetime_to_nanoseconds(mach_absolute_time(), &nowNs);
    static constexpr uint64_t kConnectedDirectedCooldownNs = 3000000000ULL;
    if (_lastConnectedDirectedScanNs &&
        nowNs > _lastConnectedDirectedScanNs &&
        (nowNs - _lastConnectedDirectedScanNs) < kConnectedDirectedCooldownNs)
        return false;
    _lastConnectedDirectedScanNs = nowNs;
    ++_connectedDirectedScans;
    setProperty("CONNECTED_DIRECTED_SCANS", _connectedDirectedScans, 32);
    return true;
}
```

If cmdConnect() does not find the target SSID in the BSS cache and _hiddenProbeAttempted is false, it saves a deferred join and runs a one-shot cmdScanDirected() before failing with kIOReturnNotFound. _hiddenProbeAttempted resets on connect, disconnect, sleep, and power-off. In processScanResult(), blank SSIDs on known BSS records keep the learned SSID even when beacon_named is 0.

### 5. Roaming, BTM, AWDL, and security checks

- Strong 5 GHz auto-roam skip (src/kext/RTW88IEEE80211.cpp, autoRoamTick()): avoids 8-second off-channel scans while linked on 5 GHz at RSSI >= -65 dBm.
- Strong 5 GHz BTM guard (selectBtmTarget() and btmTick()): ignores AP steering candidates on 2.4 GHz and rejects BTM with status 7 (strong-5g-reject-2g) when linked on 5 GHz at RSSI >= -65 dBm.
- Action frame filter (handleRoamingAction()): drops frames shorter than 26 bytes or outside RRM (category 5) and WNM/BTM (category 10), keeping Block Ack (category 3) out of roaming logic.
- AWDL restore guard (scanDone()): checks !_awdlHopsDisabled before calling setAWDLChannel(), eliminating spurious kIOReturnBusy errors when off-channel hopping is disabled.
- Constant-time EAPOL MIC compare (eapol_mic_ok()): replaces memcmp() with XOR accumulation across rx_mic and mic.
- RSN parsing (src/kext/RTW88Enterprise.hpp): selectedDot1x() accepts CCMP pairwise (including mixed CCMP+TKIP), CCMP/TKIP group, optional FT-802.1X (03) or SHA256-802.1X (05), and MFPC (0x0080) with MFPR clear; pskOnly() accepts mixed CCMP+TKIP and WPA2-PSK + FT-PSK; isOweRsn() flags Enhanced Open (AKM 00-0F-AC:18) so handleASSOCIATE() returns kIOReturnUnsupported with STA_ASSOC_STATUS = owe-detected-unsupported.
- Unsupported VIF log throttling (src/kext/AirPortRTWAWDL.cpp): logs each unsupported selector once using a 256-bit atomic bitmap.

```cpp
    // Category 3 (Block Ack) is handled separately; only RRM (5) and WNM/BTM (10) belong here.
    if (length < 26 || (frame[24] != 5 && frame[24] != 10)) return;
```

```cpp
    if(_targetBSS.channel > 14 && _rssi >= -65 && _rssi < 0) {
        _autoNextMs=nowMs+60000;
        _autoStage="signal-strong-skip-scan";
        roamTrace("auto-skip-scan-strong-5g");
        return;
    }
```

### 6. Dual-path RX-SNR and BT coexistence status

In src/compat/rtw88_rx.c, rtw_rx_query_rx_desc() extends PHY-status word 6 RXSNR parsing (0.5 dB/LSB) to RTL8822B and RTL8822C, checking drv_info_sz bounds and averaging valid path A and path B bytes:

```cpp
    if ((dev->chip->id != RTW_CHIP_TYPE_8821C &&
         dev->chip->id != RTW_CHIP_TYPE_8822C &&
         dev->chip->id != RTW_CHIP_TYPE_8822B) || !stat->phy_status ||
        stat->crc_err || stat->icv_err || status->signal >= 0)
        return;

    enum { snr_offset = 6 * sizeof(__le32) };
    if (stat->drv_info_sz <= snr_offset)
        return;
    const u8 *phy = (const u8 *)desc + dev->chip->rx_pkt_desc_sz + stat->shift;
    if ((phy[0] & 0x0f) != 1)
        return;
    const u8 snr_a = phy[snr_offset];
    if (dev->chip->id == RTW_CHIP_TYPE_8822C || dev->chip->id == RTW_CHIP_TYPE_8822B) {
        const int ok_a = snr_a > 0 && snr_a <= 100;
        const int has_b = stat->drv_info_sz > snr_offset + 1;
        const u8 snr_b = has_b ? phy[snr_offset + 1] : 0;
        const int ok_b = has_b && snr_b > 0 && snr_b <= 100;
        if (ok_a && ok_b)
            status->rtw_snr_half_db = (u8)((snr_a + snr_b) / 2);
        else if (ok_a)
            status->rtw_snr_half_db = snr_a;
        else if (ok_b)
            status->rtw_snr_half_db = snr_b;
    } else if (snr_a > 0 && snr_a <= 100) {
        status->rtw_snr_half_db = snr_a;
    }
```

In src/compat/rtw88_compat.c, rtw88_coex_maintenance_worker() copies efuse.btcoex, coex.stat flags, and maint_runs into g_coex_snapshot under g_coex_snap_lock. AirPortRTW::publishLinkAndCoexTelemetry() publishes those values on scan completion, assoc done, disconnect, and handshake completion.

## Boot-args

Put optional arguments in NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> boot-args (see [docs/BOOT-ARGS.txt](docs/BOOT-ARGS.txt); scripts/package-release.py checks all 5 arguments match PE_parse_boot_argn calls in AirPortRTW.cpp).

| Argument | Effect |
| :--- | :--- |
| -rtwnoautoroam | Disable automatic AP roaming (enabled by default on 8822CE on this branch) |
| -rtwsaeswccmp | Use software pairwise CCMP for WPA3 instead of hardware offload |
| -rtwswscan | Force software scanning instead of firmware scan offload |
| -rtwnoawdlhop | Disable AWDL off-channel hopping (default off from 1.3.1 Beta 2; keeps same-channel AWDL) |
| rtwcc=XX | Set ISO alpha-2 country code at start (for example rtwcc=ID, rtwcc=US, rtwcc=JP) |

HP 14s-dq5xxx config uses: rtwcc=ID -rtwnoawdlhop

## IORegistry keys added by hp14s patches

- Build and auth: HP14SBuild, AUTH_CAPS_SUMMARY, STA_ASSOC_STATUS (owe-detected-unsupported when an OWE AP is attempted)
- Regulatory: REGD_ALPHA2, REGD_DOMAIN, REGD_CHANNELS_2G, REGD_CHANNELS_5G, REGD_DFS_COUNT, REGD_ACTIVE_COUNT, REGD_PASSIVE_COUNT
- Link and AP IEs: CHAN_WIDTH_MHZ, CHAN_CENTER_FREQ1_MHZ, PEER_HT_SUPPORTED, PEER_VHT_SUPPORTED, PEER_VHT_RX_MCS_MAP, RADIO_CURRENT_IE_INFO
- BT coex: COEX_EFUSE_ENABLED, COEX_BT_DISABLED, COEX_BT_LINK, COEX_BT_A2DP, COEX_BT_HFP, COEX_BT_HID, COEX_BT_BLE, COEX_BT_INQ_PAGE, COEX_WL_LPS, COEX_WL_IPS, COEX_MAINT_RUNS
- Connected directed scan: CONNECTED_SCAN_LAST_TYPE, CONNECTED_SCAN_LAST_SSIDS, CONNECTED_SCAN_LAST_FROM, CONNECTED_DIRECTED_SCANS

## Diagnostics

```sh
# Check loaded build and hp14s properties
ioreg -r -c AirPortRTW -l | grep -E 'DriverBuild|HP14SBuild|REGD_|CHAN_WIDTH|COEX_|CONNECTED_'

# Filter recent kernel log lines
log show --last 5m --predicate 'eventMessage CONTAINS "AirPortRTW" OR eventMessage CONTAINS "rtw88:"'
```

## Build and tests

See [docs/BUILDING.md](docs/BUILDING.md) and [docs/INSTALLATION.md](docs/INSTALLATION.md) for SDK/firmware setup and OpenCore dependency kexts (IOSkywalkFamily, IO80211FamilyLegacy, AMFIPass on Sonoma+).

```sh
# Build AirPortRTW.kext
make airport

# Run hp14s host tests (ASan/UBSan + source contract checks)
python3 tests/check_regd.py
python3 tests/check_chanwidth.py
python3 tests/check_hp14s_enhancements.py
```

Note: scripts/package-release.py packages AirPortRTW.kext plus docs/BOOT-ARGS.txt and verifies all 5 boot-args. tests/check_scan_rekey.py has a pre-existing mock fixture missing _awdlHopsDisabled.

## Known limitations and open items

- First hidden-SSID join attempt while connected can return cache before the ~3.5 s active scan completes; clicking again connects cleanly.
- Hidden 2.4 GHz uses the same 22-channel active scan path but has not been tested on hardware yet.
- AirDrop and full Continuity are not supported; awdl_hops_performed=1 happens once during boot init with no stalls.
- 802.11r Fast Transition is not implemented. Pure pairwise TKIP, OWE, and WPA3-Enterprise are unsupported; WPA2-Enterprise is experimental.
- Heavy uploads/downloads can still drop packets under congestion (TX_QUEUE_DROPS is lower after hp14s.7 but non-zero).
- Sleep reconnect timing and deep sleep/hibernation vary across laptops.
- RTL8814AE still needs testing on physical hardware.

See [docs/ROAMING.md](docs/ROAMING.md) for upstream roaming diagnostics.

## Credits and notices

Distributed under GPL-2.0 (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md)):

- [JoMei9019-real/AirPort-RTW](https://github.com/JoMei9019-real/AirPort-RTW) (upstream 1.3.1-beta.5 base, commit 55139a2)
- AirPort_RTW88 / RTL88WiFi native IO80211 frontend reference (GPLv2)
- Feixiao and the macOS rtw88 port
- Linux kernel rtw88 driver (GPL-2.0 OR BSD-3-Clause)
- khhv4allmylife AirPort-RTW commit 5902ba3735a2b824d1b2ef162bea768ac59006cf (DMA bounce-buffer pool, physical address index, host tests)
- souissiak1-maker/AirportRTW revision 450fa64d8e758f7180018e5da2f05cab59982fc9 (WPA3/SAE backend in experimental/wpa3/)
