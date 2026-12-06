# Hybrid BLE–LoRa Disaster Communication Monorepo (`aloyaloy`)

Monorepo pengembangan end-to-end sistem komunikasi darurat luring (*off-grid*) berbasis **Bluetooth Low Energy (BLE)** dan **LoRa Mesh (AS923-2, 920–923 MHz)** — mencakup aplikasi mobile Kotlin Multiplatform (Android/iOS/Web), firmware node ESP32 + SX1276, model *Super-Resolution* TensorFlow Lite, analisis log lapangan, serta riset navigasi medan SAR.

---

## Struktur Monorepo

```text
aloyaloy/
├── apps/
│   ├── nusamesh/                 # Aplikasi klien utama (Kotlin Multiplatform + Compose)
│   └── geofence-prototype/       # Prototipe web navigasi medan SAR (Vite / JS)
├── firmware/
│   ├── NusaNode/                 # Firmware utama node relay (ESP32 + SX1276)
│   ├── NusaRxCompanion/          # Firmware radio pendamping (quasi-duplex UART v3)
│   ├── sf-variants/              # 6 varian firmware terkunci SF7–SF12 (auto-generated)
│   ├── experiments/              # Sketch uji lab (dual-radio, radio-stress, OLED, uji-laptop)
│   ├── tests/                    # 11 suite unit/integration test host C++
│   ├── scripts/                  # sync-radio-modules.ps1 & make-sf-variants.sh
│   ├── tools/                    # Utilitas bantu firmware
│   └── docs/                     # Dokumentasi teknis firmware (STRUCTURE, DUPLEX, QoS, dll.)
├── ml/
│   └── models/                   # Model TFLite INT8 (Real-ESRGAN x4v3 fine-tuned)
├── analysis/
│   ├── notebooks/                # Jupyter Notebook pengolahan log uji lapangan
│   └── logs/                     # Dataset log CSV transmisi BLE–LoRa
├── research/
│   └── nusasurvey/               # Riset & referensi routing medan SAR (DEM/OSRM/GRASS)
├── docs/
│   ├── capstone/                 # Dokumen CD-3 & diagram sistem
│   └── design-mockups/           # Mockup UI awal (PNG & SVG)
├── release/                      # Artefak build APK / AAB
└── archive/                      # Arsip lama (firmware-legacy.rar)
```

---

## Peta Cepat: Di Mana Semua File `.kt` (Kotlin)?

Seluruh kode aplikasi mobile berada di **`apps/nusamesh/composeApp/src/`**, dibagi menjadi kode lintas-platform (`commonMain`) dan kode khusus Android (`androidMain`):

### 1. Kode Inti & UI Bersama (`apps/nusamesh/composeApp/src/commonMain/kotlin/id/nusamesh/app/`)
| Folder / File | Isi & Tanggung Jawab |
|---|---|
| `NusaMeshApp.kt`, `AppController.kt`, `AppContainer.kt`, `AppRuntime.kt` | Entry point UI, state management (`StateFlow`), dan Dependency Injection manual. |
| `ui/` | Semua layar Jetpack Compose: `HomeScreen.kt`, `ChatScreen.kt`, `MapScreen.kt`, `TransmissionMonitorScreen.kt`, `QosScreen.kt`, `CombinedQosPlot.kt`, `NodeSheet.kt`, `VoiceTransferCard.kt`, `ImageViewer.kt`. |
| `mesh/engine/` | Mesin mesh utama: `MeshEngine.kt`, `BleLink.kt`, `NodeDirectory.kt`, `TransmissionDiagnostics.kt`. |
| `mesh/core/` | Antrean & fragmentasi: `NodeQueue.kt` (512 slot, duty 4%, pacing), `Fragmenter.kt` (`FRAGMENT_NACK`), `Hcma.kt`, `PacketGuard.kt`, `Routing.kt`. |
| `mesh/protocol/` | Format paket wire & telemetri: `WireProtocol.kt`, `LoraRxMeta.kt`, `NodeLiveStats.kt`, `NodeAdmission.kt`, `EmergencyTelemetry.kt`, `LocationTelemetry.kt`, `FilePacket.kt`. |
| `mesh/mobility/` | Algoritma *handover* otomatis: `Handover.kt` (A3/A2, EWMA, TTT 12 s, cooldown 30 s). |
| `media/` | Format Codec 2 (`Codec2Format.kt`, `VoiceStream.kt`), profil gambar (`ChatMediaActions.kt`), tensor & tiling SR (`SrTensors.kt`). |
| `security/` | Kriptografi murni Kotlin: `Crypto.kt` (SHA-256, HMAC-SHA256, ChaCha20-Poly1305) & `OperationSecurity.kt`. |
| `routing/` | Routing & navigasi medan SAR: `SarNavigation.kt`, `RoadRouter.kt`. |
| `data/` | Repositori, histori chat, dan ekspor CSV: `MeshRepository.kt`, `ChatHistory.kt`, `TransmissionLogRecorder.kt`, `DiagnosticRecords.kt`, `GpxCodec.kt`. |

### 2. Implementasi Khusus Android (`apps/nusamesh/composeApp/src/androidMain/kotlin/id/nusamesh/app/`)
| File | Fungsi Khusus Android |
|---|---|
| `MainActivity.kt`, `NusaMeshProcess.kt` | Activity utama Android & lifecycle aplikasi. |
| `mesh/engine/AndroidBleLink.kt` | BLE GATT Client + GATT Server simultan (MTU 517, mutex per perangkat). |
| `media/AndroidCodec2.kt`, `AndroidVoiceCapture.kt`, `AndroidVoicePlayer.kt` | Bridge JNI native C Codec 2 (1.200 bit/s), rekam, dan putar audio. |
| `media/LoraImageCodec.kt`, `SuperResolution.kt` | Kompresi WebP pengirim & inferensi TFLite INT8 ×4 (`assets/sr/`). |
| `ui/LeafletMap.android.kt`, `OfflineTileStore.kt` | Peta luring Leaflet & penyimpanan tile lokal. |
| `emergency/SosForegroundService.kt`, `location/AndroidLocationSource.kt` | Layanan SOS latar belakang & GPS Android. |

> **Unit Tests Kotlin:** `apps/nusamesh/composeApp/src/commonTest/kotlin/id/nusamesh/app/`  
> **Native C/JNI Codec 2:** `apps/nusamesh/composeApp/src/androidMain/cpp/`  
> **Model TFLite Bundled di APK:** `apps/nusamesh/composeApp/src/androidMain/assets/sr/`  
> **Notebook Fine-Tuning SR:** `apps/nusamesh/tools/sr-training/`

---

## Peta Cepat: Di Mana Kode Firmware (`.ino`, `.cpp`, `.h`)?

Seluruh sumber utama berada di **`firmware/NusaNode/`** (JANGAN edit manual `sf-variants/` — jalankan skrip sinkronisasi):

| Path | Tanggung Jawab |
|---|---|
| `firmware/NusaNode/NusaNode.ino` & `config.h` | Entry point `setup()`/`loop()` dan konfigurasi radio/BLE/mobility. |
| `firmware/NusaNode/src/ble/nusa_ble.*` | NimBLE GATT Server (maks. 3 HP, MTU 517, rate limit). |
| `firmware/NusaNode/src/lora/nusa_radio.*` | RadioLib SX1276, antrean prioritas 6 kelas, CAD, token bucket duty cycle. |
| `firmware/NusaNode/src/lora/nusa_fragment.*` & `nusa_linkack.*` | Fragmentasi 243 B + 12 B header, reassembly 6 slot, Link-ACK per hop. |
| `firmware/NusaNode/src/lora/nusa_receiver.*` | Koordinasi radio kedua (*quasi-duplex* UART v3 / SPI). |
| `firmware/NusaNode/src/routing/nusa_mobility.*` | Direktori user, TAU, HCMA, *directed delivery* (`0xD1`), Hold Queue. |
| `firmware/NusaNode/src/protocol/` | Format frame, FNV-1a 64-bit dedup, `LORA_HEALTH` v4, `RX_META`, admission P1. |
| `firmware/NusaNode/src/ui/nusa_ui.*` | OLED I²C, pembacaan baterai ADC GPIO 35. |

---

## Perintah Umum (Quick Start)

### Aplikasi Mobile (`apps/nusamesh`)
```powershell
cd apps/nusamesh
# Jalankan unit test Kotlin common
.\gradlew.bat :composeApp:testDebugUnitTest
# Build & deploy APK debug ke HP Android
.\scripts\deploy-android.ps1
# Preview UI lewat browser (WasmJS)
powershell -ExecutionPolicy Bypass -File .\scripts\preview-web.ps1
```

### Firmware (`firmware`)
```powershell
# Sinkronisasi modul src/ ke NusaRxCompanion & semua sf-variants/
powershell -ExecutionPolicy Bypass -File .\firmware\scripts\sync-radio-modules.ps1

# Jalankan 11 suite uji host C++ (membutuhkan g++ atau zig)
powershell -ExecutionPolicy Bypass -File .\firmware\tests\run_duplex_tests.ps1
```
