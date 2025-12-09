# 🚀 TWISTP-10000 (TwiStation PRO Launcher)

ขออภัยเนื่องจาก TWISTP-10000 กำลังพัฒนานอก GitHub ไฟล์ที่แสดงใน Repository นี้อาจไม่ได้รับการอัปเดตเป็นไฟล์ล่าสุด ณ เวลานั้น กรุณาตรวจสอบวันที่ commit ล่าสุด

คุณสามารถรอจนกว่าจะมี **Binary** (Firmware/Launcher) ที่อัปเดตกลางคืนออกมาได้ที่ [Releases](https://github.com/Hanakohiraki/TWISTP-10000/releases) ของ Repository นี้

---

## ✨ Overview & Core Technologies

TWISTP-10000 คือ Game Console Launcher ที่พัฒนาบน **Arch Linux** โดยใช้สถาปัตยกรรมระดับต่ำเพื่อประสิทธิภาพสูงสุด:

* **Language:** C++ (C++17+)
* **Graphics API:** BGFX (Hardware Agnostic Rendering)
* **Windowing/Input:** SDL2
* **UI:** ImGui (สำหรับการวาด Menu/Text)
* **3D Assets:** Assimp (สำหรับการโหลด .OBJ, .FBX)
* **OS Base:** Arch Linux (แนะนำ Linux-zen Kernel เพื่อลด Latency)

---

## 🔧 Features

* **💿 Optical Disc Support:** รองรับการอ่านแผ่น **CD, DVD, BD** ทุกชั้น รวมถึงการเล่นไฟล์วิดีโอ/เสียงมาตรฐานบนแผ่น (ผ่าน Kernel UDF/ISO 9660 drivers)
* **📂 Standardized File:** ใช้มาตรฐานไฟล์ **`.apftw` (Application File for TWI Station)** สำหรับการจัดการข้อมูล Metadata และวิธีการรันแอปพลิเคชัน (Native, Wine, Waydroid)
* **🎮 Cross-Platform Execution:** สามารถรันเกม/แอปพลิเคชันจากหลากหลายแพลตฟอร์มผ่าน `exec_type` ในไฟล์ `.apftw`:
    * Native Linux Binary
    * Windows Apps (ผ่าน Wine)
    * Android Apps (ผ่าน **Waydroid** ใน Wayland Session)
* **📥 Installation Methods:** รองรับการติดตั้งและรันเกมผ่าน:
    * LAN / Ethernet (Server/Local Network)
    * Internet (Web/Server Download)
    * USB และ Optical Discs (CD-ROM, DVD-ROM, BD-ROM)
* **💻 System Integration:** รันอัตโนมัติผ่าน **Systemd service** (โดยมุ่งเน้นการรันบน Wayland Compositor แบบ Minimal)
* **🎨 UI/UX:** Fullscreen Launcher UI ที่เรนเดอร์ด้วย **BGFX** (เน้นประสิทธิภาพสูงและ High FPS)

---

## 💾 Installation

โครงการยังอยู่ระหว่างการพัฒนา ฟีเจอร์บางส่วนอาจไม่พร้อมใช้งานสำหรับผู้ใช้ทั่วไป

### สำหรับผู้ใช้งาน (End-User)
- ยังไม่พร้อมใช้งาน

### สำหรับนักพัฒนา (Developer)
โปรดดูที่ไฟล์ `CMakeLists.txt` เพื่อดู Dependencies ทั้งหมด (SDL2, BGFX, Assimp, nlohmann/json)

1.  Clone Repository: `git clone [repository URL]`
2.  Build: ใช้ **CMake** เพื่อ build โปรแกรมจากโค้ดในโฟลเดอร์ `src/`
3.  Install: ติดตั้งไฟล์ Executable และ Service File ผ่าน `make install` หรือ `cmake --install`

---

## 💻 System Requirements

เพื่อให้ TWISTP-10000 ทำงานได้อย่างราบรื่นและใช้ประโยชน์จากการเรนเดอร์ 3D (BGFX) ได้เต็มที่:

| ระดับ | CPU | GPU | RAM | OS Base |
| :--- | :--- | :--- | :--- | :--- |
| **แนะนำ** | Intel Core i5-12400F | NVIDIA RTX 4060 Low Profile | 32 GB | Arch Linux (Linux-zen) |
| **ต่ำสุด** | Intel Core i7-3770 | NVIDIA GT 1030 GDDR5 | 8 GB | Arch Linux (Linux-zen) |

**Other:** HDMI/Display Output, Optical Disc Player (CD/DVD/BD), USB/Bluetooth Controller.

---

## 📜 Acknowledgements & Licenses

TWISTP-10000 เป็นโครงการที่สร้างขึ้นโดยใช้ประโยชน์จากซอฟต์แวร์และ Library Open Source จำนวนมาก เราขอแสดงความขอบคุณต่อผู้พัฒนาทุกท่านสำหรับการสนับสนุนเครื่องมือเหล่านี้

| ลำดับ | เทคโนโลยี | ผู้พัฒนาหลัก/องค์กร | License |
| :--- | :--- | :--- | :--- |
| **1.** | **BGFX & BX** | Branimir Karadžić | **BSD 2-Clause** |
| **2.** | **SDL2** | Stephen M. Smith | **zlib License** |
| **3.** | **Linux Kernel** | The Linux Foundation | **GPLv2** |
| **4.** | **Arch Linux** | Arch Linux Project | **Free Software** |
| **5.** | **Dear ImGui** | Omar Cornut | **MIT License** |
| **6.** | **Assimp (Open Asset Importer)** | Assimp Team | **BSD 3-Clause** |
| **7.** | **Wine** | WineHQ Developers | **LGPL** |
| **8.** | **Waydroid** | Waydroid Community | **LGPL / GPL** |
| **9.** | **nlohmann/json** | Niels Lohmann | **MIT License** |

---

## 📄 Notes
- โปรเจกต์ยังอยู่ระหว่างการพัฒนา ฟีเจอร์บางส่วนอาจไม่เสถียร
- กรุณาเช็กเวอร์ชัน firmware ก่อนใช้งาน
- การใช้งานบน hardware จริงควรทดสอบใน environment ปลอดภัยก่อน

---

## 📌 Contact
- GitHub: [Hanakohiraki/TWISTP-10000](https://github.com/Hanakohiraki/TWISTP-10000)
- สำหรับคำถามหรือ issue ให้เปิดใน [Issues](https://github.com/Hanakohiraki/TWISTP-10000/issues)
