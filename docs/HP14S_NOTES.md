# HP 14s-dq5xxx Patch Notes (v1.3.1b5-hp14s.8)

Branch: hp14s-1.3.1b5 (based on JoMei9019-real/AirPort-RTW 1.3.1-beta.5, commit 55139a2).
Target: HP Laptop 14s-dq5xxx, Realtek RTL8822CE PCIe (01:00.0, 10ec:c822, subsys 103c:85f7), macOS Sonoma 14.8.9 (23J631).

## Summary of hp14s patches (hp14s.1 through hp14s.8)

- hp14s.1 / .2: Live RX-SNR noise estimation for RTL8822B/C with drv_info bounds check; RoamingAssistEnabled / RoamingSwitchEnabled / RoamingAutoEnabled enabled for 8822CE (-rtwnoautoroam opt-out); preserve learned hidden SSID across blank beacons (beacon_named == 0); removed plaintext SSID logging (logs ssid_len only).
- hp14s.3: Added RTW88Regd.hpp with 5 regulatory domains (WW, FCC, ETSI-EU, ETSI-APAC incl. ID, MKK) applied via boot-arg rtwcc=XX and COUNTRY_CODE requests. Fixed HW_SUPPORTED_CHANNELS flags (40/80 MHz, DFS, ACTIVE). Extended RTW88Enterprise.hpp for mixed CCMP+TKIP, FT-PSK paired AKM, WPA2-Enterprise TKIP group / MFPC / paired FT-802.1X or SHA256-802.1X, and honest OWE detection (owe-detected-unsupported).
- hp14s.4: Skip 8 s background roam scan when connected on 5 GHz at RSSI >= -65 dBm; guard AWDL channel restore when -rtwnoawdlhop is set (stops false kIOReturnBusy logs); filter Block Ack category 3 frames out of handleRoamingAction.
- hp14s.5: Reject 802.11v BTM mode 7 downgrades from 5 GHz (RSSI >= -65 dBm) to 2.4 GHz (eliminated 5.1 s offline disconnects).
- hp14s.6: Added RTW88ChanWidth.hpp (IEEE 802.11-2020 HT40/VHT80 validation, rejects ch 165 off-band center 155 and truncated IEs), AssocRsp chandef refresh, constant-time EAPOL MIC check, rate-limited unsupported VIF selector logging, and live COEX_* / CHAN_WIDTH_MHZ IORegistry telemetry.
- hp14s.7: Upload TX tuning for Sonoma IO80211FamilyLegacy (which bypasses outputStart() and feeds IOOutputQueue directly): kRTW88TxStallAvail 96 -> 32, kRTW88TxResumeAvail 128 -> 64, kRTW88TxQueueCapacity 1024 -> 2048. Reduced TX_QUEUE_DROPS per 100k packets by 62.3% (5,166 -> 1,947) with zero leaks.
- hp14s.8: Added AirPortRTW::allowConnectedDirectedScan() so joining a hidden SSID while connected scans single-SSID ACTIVE/NONE across active regulatory channels (22 channels in ID, ~3.5 s, 3 s cooldown, returning home + null-func between channels).

## Redacted live verification logs (2026-12-24, SSID/BSSID/MAC redacted)

Hidden 5 GHz join and upload TX proof:
```text
connected directed scan from=single type=1 ssid_len=11 channels=22
RADIO_SCAN_SW_VISITED_2GHZ=13 RADIO_SCAN_SW_VISITED_5GHZ=9
RADIO_SCAN_CACHE_COUNT: 7 -> 8
scan blank SSID from known BSS <REDACTED> stype=0x80 beacon_named=0; kept known SSID
handleASSOCIATE wpa2-psk ssid_len=11 -> auth-response-ok -> assoc-response-ok (AID=4)
EAPOL M1->M2->M3->M4 (ACK) -> WPA2 connected! (ch 149, 20 MHz, RSSI -55 dBm)
TX_BE_POSTED=268173 == TX_BE_RECLAIMED=268173 (0 leak)
TX_QUEUE_CAPACITY=2048 TX_QUEUE_DROPS=5220 Ierrs=0 Oerrs=0
TX_RING_FULL=0 TX_DROP_DMA_MAP=0 TX_DROP_HCI=0 TX_DROP_ENCAP=0
```

Internal EFI post-sleep with BT earbuds connected (13:26):
```text
status=active REGD_ALPHA2=ID CHAN_WIDTH_MHZ=20 PEER_HT=Yes PEER_VHT=Yes
COEX_EFUSE_ENABLED=Yes COEX_BT_LINK=Yes COEX_MAINT_RUNS=201
TX_BE_POSTED=13272 == TX_BE_RECLAIMED=13272 TX_QUEUE_DROPS=76 (unchanged across wake)
TX_STALL_RING=0 TX_STALL_SCAN=0 TX_STALL_AWDL=0 RX_ALLOC_DROPS=0 DMA_RX_SYNC_DROPS=0
awdl_hops_disabled=1 awdl_hops_blocked=11189 awdl_hops_performed=1 wake_generation=1
```

Production boot-args used: rtwcc=ID -rtwnoawdlhop
Binary SHA-256: a103f681f3a2f77146d6beae3517d2894c3adfa1ebdaa2b3b358f2525a2e21eb
Info.plist SHA-256: f51b713aad55bc2b8c87d00384fedeea8680b96973fdb9893b10d90eeb05870b

## Known notes and open items

- First hidden-SSID join attempt while connected can return cache before the ~3.5 s scan completes; the next click connects cleanly.
- Hidden 2.4 GHz uses the same 22-channel active scan path but has not yet been live-tested.
- awdl_hops_performed = 1 during boot init (no stalls). Full AirDrop/Continuity AWDL requires dropping -rtwnoawdlhop.
- tests/check_scan_rekey.py mock fixture has a pre-existing missing _awdlHopsDisabled field.
