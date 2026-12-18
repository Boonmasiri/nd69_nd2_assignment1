*Note: the links and images in this document may point to external sources. Please review them before opening.*

# **คู่มือเริ่มต้นพัฒนาเว็บแอปพลิเคชันเชื่อมต่ออุปกรณ์ IoT และ Edge Devices ผ่านเบราว์เซอร์ (KMUTT ND69 — ND02: Week 01–03)**

---

## **1\. ชื่อคู่มือและคำอธิบาย**

**ชื่อคู่มือ:** คู่มือเริ่มต้นพัฒนาเว็บแอปพลิเคชันเชื่อมต่ออุปกรณ์ IoT และ Edge Devices ผ่านเบราว์เซอร์ (KMUTT ND69 — ND02: Week 01–03)

* **ข้อมูลจาก Repository:** เอกสารชุดนี้สรุปและเรียบเรียงจากหลักสูตร **KMUTT ND69** สายการเรียนรู้ที่ 2 (**ND02 — Web and Mobile Application Developer for IoT and Edge Devices**) อ้างอิงจากไฟล์ `README.md`, `nd2/README.md` และ `nd2/docs/week02/lessons/01-why-hardware-access.md` เนื้อหามุ่งเน้นให้ผู้พัฒนาซอฟต์แวร์และผู้สนใจทั่วไปสามารถเขียนเว็บแอปพลิเคชันด้วยภาษา TypeScript เพื่อรับค่าและสั่งงานฮาร์ดแวร์ได้โดยตรงผ่านเว็บเบราว์เซอร์ โดยไม่ต้องเขียนเฟิร์มแวร์ระดับล่างเอง  
* **คำอธิบายเสริม:** คำว่า **IoT (Internet of Things)** หมายถึงอุปกรณ์อิเล็กทรอนิกส์ที่เชื่อมต่อและรับส่งข้อมูลระหว่างกันได้ เช่น เซนเซอร์วัดสภาพแวดล้อมหรืออุปกรณ์สมาร์ตโฮม ส่วน **Edge Devices** หมายถึงอุปกรณ์ประมวลผลที่วางอยู่หน้างานใกล้แหล่งกำเนิดข้อมูล เช่น บอร์ดไมโครคอนโทรลเลอร์ที่อ่านค่าเซนเซอร์และตอบสนองได้ทันที คู่มือนี้ปูพื้นฐานตั้งแต่แนวคิดการเชื่อมซอฟต์แวร์เข้ากับโลกกายภาพ ไปจนถึงการสร้างหน้าแดชบอร์ดควบคุมอุปกรณ์จำลองบนคอมพิวเตอร์ส่วนบุคคล

---

## **2\. เป้าหมายการเรียนรู้**

เมื่อศึกษาและฝึกปฏิบัติตามเนื้อหาช่วง Week 01–03 (อ้างอิงจาก `nd2/docs/week02/README.md` และ `nd2/docs/week03/README.md`) ผู้เรียนจะสามารถทำสิ่งต่อไปนี้ได้:

* **ข้อมูลจาก Repository:** อธิบายบทบาทของซอฟต์แวร์ในวงจรรับรู้-ตัดสินใจ-สั่งการ (`Sense -> Decide -> Act`) และการแบ่งหน้าที่ความรับผิดชอบระหว่างแอปพลิเคชันกับอุปกรณ์ฮาร์ดแวร์ขนาดเล็กได้  
* **ข้อมูลจาก Repository:** อธิบายหลักการทำงานและข้อกำหนดด้านความปลอดภัยของ **Browser Hardware APIs** ได้แก่ **Web Serial** และ **Web Bluetooth** รวมถึงเหตุผลที่ใช้งานได้เฉพาะบนเบราว์เซอร์ตระกูล Chromium ภายใต้บริบทที่ปลอดภัย (Secure Context)  
* **ข้อมูลจาก Repository:** เปรียบเทียบข้อดี ข้อจำกัด และเลือกช่องทางสื่อสารระหว่างสายซีเรียล (**Serial**), บลูทูธพลังงานต่ำ (**BLE**) และเครือข่ายไร้สาย (**Wi-Fi** ผ่านบริการตัวกลาง) ให้เหมาะสมกับลักษณะงานจริงได้  
* **ข้อมูลจาก Repository:** ติดตั้งชุดเครื่องมือพัฒนาเว็บสมัยใหม่ (`Node.js`, `Vite+`, `TypeScript`) และสร้างส่วนติดต่อผู้ใช้แบบขับเคลื่อนด้วยเหตุการณ์ (Event-driven UI) โดยไม่พึ่งพาเฟรมเวิร์กภายนอกได้  
* **ข้อมูลจาก Repository:** เชื่อมต่อเว็บเบราว์เซอร์เข้ากับอุปกรณ์จำลองผ่านพอร์ตซีเรียลเสมือนเพื่ออ่านข้อมูลสถานะ (**Telemetry**) ส่งคำสั่งควบคุม (**Command**) ในรูปแบบ **JSON-lines** และเชื่อมต่อสมาร์ตโฟนผ่าน **Web Bluetooth** เพื่ออ่านค่าผ่านโครงสร้าง **GATT** ได้ครบวงจร

---

## **3\. ภาพรวม**

### **3.1 โครงสร้างเนื้อหาช่วง Week 01–03**

**ข้อมูลจาก Repository:** ตารางด้านล่างสรุปแผนการเรียนของสาย ND02 ในช่วง 3 สัปดาห์แรก (รูปแบบเรียนออนไลน์ สัปดาห์ละ 3 ชั่วโมง จากเวลารวมทั้งหลักสูตร 29.5 ชั่วโมง ตามเอกสาร `Schedule/ND2.md` และ `nd2/docs/README.md`):

| สัปดาห์ | หัวข้อหลัก | รูปแบบเนื้อหาใน Repository | ไฟล์อ้างอิงหลัก |
| ----- | ----- | ----- | ----- |
| **Week 01** | แนะนำหลักสูตรและภาพรวมแอปพลิเคชันสำหรับ IoT และ Edge | หน้าดัชนีและลิงก์สไลด์บรรยายภายนอกบน Canva | `nd2/docs/week01/README.md` |
| **Week 02** | การเข้าถึงฮาร์ดแวร์จากเบราว์เซอร์และการออกแบบสถาปัตยกรรมแอป | บทเรียนทฤษฎีภาษาไทย 11 บท พร้อมฉบับภาษาอังกฤษและอินโฟกราฟิก 11 ภาพ | `nd2/docs/week02/README.md` |
| **Week 03** | ปฏิบัติการสร้างเว็บแอปพลิเคชันเชื่อมต่อฮาร์ดแวร์จำลอง | เวิร์กชอปลงมือทำ 7 บท พร้อมโปรเจกต์ Vite \+ TypeScript และสคริปต์ Python จำลองอุปกรณ์ | `nd2/docs/week03/README.md` |

### **3.2 ขอบเขต ข้อจำกัด และส่วนที่ยังยืนยันไม่ได้**

* **ข้อมูลจาก Repository:** ในช่วง Week 01–03 **ยังไม่มีการใช้บอร์ดไมโครคอนโทรลเลอร์จริงและไม่มีการต่อวงจรอิเล็กทรอนิกส์** (อ้างอิง `nd2/docs/week03/README.md` และ `nd2/docs/week03/workshops/07-dashboard.md`) โดยบอร์ดจริงรุ่น **ES3C28P** (ชิป ESP32-S3) จะเริ่มนำมาใช้ในสัปดาห์ถัดไป ซึ่งสื่อสารด้วยสัญญาโปรโตคอล JSON-lines รูปแบบเดียวกับอุปกรณ์จำลองใน Week 03 ทุกประการ  
* **ส่วนที่ไม่พบหรือยังยืนยันไม่ได้:**  
  1. **รายละเอียดเนื้อหาภายในสไลด์ของ Week 01:** ไฟล์ `nd2/docs/week01/README.md` ระบุเฉพาะลิงก์ไปยังสไลด์บนแพลตฟอร์มภายนอก (Canva) ซึ่งไม่สามารถดึงข้อความภายในสไลด์มาตรวจสอบในคลังโค้ดได้ ข้อมูลของสัปดาห์ที่ 1 จึงยืนยันได้เฉพาะหัวข้อและชั่วโมงเรียนจากไฟล์ `Schedule/ND2.md` เท่านั้น  
  2. **เนื้อหาฝั่ง Native Mobile Application:** แม้ชื่อสายการเรียนรู้จะระบุทั้ง Web และ Mobile Application แต่เอกสารในขอบเขต Week 01–03 มุ่งเน้นเฉพาะเว็บแอปพลิเคชันที่ทำงานบนเบราว์เซอร์เท่านั้น (ส่วนสมาร์ตโฟนถูกนำมาใช้เป็นตัวจำลองอุปกรณ์ส่งสัญญาณ BLE ใน Workshop 06\)  
  3. **ไฟล์รูปภาพประกอบในโฟลเดอร์ Week 01 และ Week 03:** ไม่พบไฟล์ภาพนามสกุล `.png` หรือ `.jpg` ในโฟลเดอร์ `nd2/docs/week01/` และ `nd2/docs/week03/` (พบเฉพาะแผนภาพข้อความ ASCII ในคู่มือเวิร์กชอป ส่วนไฟล์ภาพอินโฟกราฟิกมีเฉพาะใน `nd2/docs/week02/lessons/images/`)

---

## **4\. พื้นฐานที่ควรรู้**

คำศัพท์เทคนิคและคำย่อสำคัญที่ผู้เริ่มต้นจะได้พบตลอดบทเรียนและเวิร์กชอป มีรายละเอียดดังนี้:

* **API (Application Programming Interface):**  
  * **คำอธิบายเสริม:** ช่องทางหรือชุดคำสั่งมาตรฐานที่ระบบหนึ่งเปิดไว้ให้อีกระบบเรียกใช้งานได้ เปรียบเหมือน "เมนูอาหาร" ที่ผู้สั่งใช้สื่อสารกับห้องครัวโดยไม่ต้องรู้ขั้นตอนการปรุงอาหารข้างใน  
  * **ข้อมูลจาก Repository:** เว็บเบราว์เซอร์มี **Browser Hardware APIs** ได้แก่ `navigator.serial` และ `navigator.bluetooth` สำหรับให้หน้าเว็บขออนุญาตผู้ใช้เพื่อรับส่งข้อมูลกับฮาร์ดแวร์ภายนอก (อ้างอิง `nd2/docs/week02/lessons/02-browser-hardware-apis.md`)  
* **Sandbox (แซนด์บ็อกซ์) และ Secure Context (บริบทที่ปลอดภัย):**  
  * **ข้อมูลจาก Repository:** โดยปกติหน้าเว็บจะทำงานอยู่ในพื้นที่จำกัดสิทธิ์ (Sandbox) เพื่อป้องกันไม่ให้เว็บไซต์ทั่วไปแอบเข้าถึงไฟล์หรืออุปกรณ์ในเครื่อง การเปิดใช้ Browser Hardware APIs จึงบังคับให้เว็บต้องรันบน **HTTPS** (การเชื่อมต่อแบบเข้ารหัส) หรือรันบนเครื่องตัวเองผ่าน `localhost` / `127.0.0.1` เท่านั้น เพื่อป้องกันการดักแก้ไขคำสั่งระหว่างทาง (**MITM — Man-in-the-Middle**) (อ้างอิง `nd2/docs/week02/lessons/02-browser-hardware-apis.md` และ `nd2/docs/week03/workshops/01-getting-started.md`)  
* **Serial Port (พอร์ตซีเรียล) และ Baud Rate (บอดเรต):**  
  * **ข้อมูลจาก Repository:** ช่องทางสื่อสารผ่านสายที่ส่งข้อมูลเรียงกันไปทีละไบต์แบบสองทิศทางพร้อมกัน (**Full Duplex**) โดยไม่มีตัวคั่นขอบเขตข้อความให้โดยอัตโนมัติ ทั้งฝั่งส่งและฝั่งรับต้องตั้งความเร็วการสื่อสารที่เรียกว่า **Baud Rate** ให้ตรงกัน (ในเวิร์กชอปใช้ค่า `115200`) มิฉะนั้นข้อมูลที่อ่านได้จะเพี้ยนทั้งหมด (อ้างอิง `nd2/docs/week02/lessons/03-web-serial-concept.md`)  
  * **คำอธิบายเสริม:** เปรียบเสมือนท่อส่งลูกปัดตัวอักษรเรียงต่อกันไปเรื่อยๆ ผู้รับจะรู้ว่าจบหนึ่งประโยคเมื่อเจอสัญลักษณ์ตกลงร่วมกัน เช่น เครื่องหมายขึ้นบรรทัดใหม่ (`\n`)  
* **JSON-lines (หรือ NDJSON):**  
  * **ข้อมูลจาก Repository:** รูปแบบข้อความที่ใช้โครงสร้าง **JSON (JavaScript Object Notation)** บรรทัดละ 1 ออบเจกต์คั่นด้วย `\n` เช่น `{"type":"led","r":255,"g":0,"b":0}\n` ช่วยให้อ่านเข้าใจง่ายและแยกข้อความออกจากกระแสไบต์ได้ชัดเจน (อ้างอิง `nd2/docs/week03/workshops/04-serial-read.md`)  
* **BLE (Bluetooth Low Energy), GATT และ UUID:**  
  * **ข้อมูลจาก Repository:** **BLE** คือบลูทูธพลังงานต่ำสำหรับอุปกรณ์เซนเซอร์ขนาดเล็ก (คนละระบบกับ Bluetooth Classic ที่ใช้ส่งเสียงเพลงเข้าหูฟัง) ข้อมูลภายใน BLE จัดเก็บแบบลำดับชั้นตามมาตรฐาน **GATT (Generic Attribute Profile)** แบ่งเป็น **Service** (หมวดหมู่บริการ เช่น บริการแบตเตอรี่) \-\> **Characteristic** (จุดข้อมูลย่อย เช่น ระดับแบตเตอรี่) \-\> การกระทำ ได้แก่ อ่านค่า (`read`), เขียนค่า (`write`) และรับแจ้งเตือนเมื่อค่าเปลี่ยน (`notify`) (อ้างอิง `nd2/docs/week02/lessons/05-web-bluetooth-concept.md`)  
  * **คำอธิบายเสริม:** เปรียบ GATT เหมือนตู้เอกสารที่มี "แฟ้มหมวดงาน" (Service) และข้างในมี "ใบรายการข้อมูล" (Characteristic) โดยแต่ละแฟ้มและใบรายการจะมีรหัสประจำตัวไม่ซ้ำกันเรียกว่า **UUID (Universally Unique Identifier)** เช่น `battery_service` (`0x180F`)  
* **Telemetry, Command และ Event:**  
  * **ข้อมูลจาก Repository:** ทิศทางการไหลของข้อมูลระหว่างอุปกรณ์กับแอป แบ่งเป็น **Telemetry** (ข้อมูลสถานะหรือค่าเซนเซอร์ที่อุปกรณ์ส่งออกมาอย่างสม่ำเสมอ), **Command** (คำสั่งที่แอปส่งไปสั่งงานอุปกรณ์ เช่น เปลี่ยนสีไฟ LED), และ **Event** (เหตุการณ์เฉพาะกิจที่เกิดขึ้นเป็นครั้งคราว เช่น การแตะหน้าจอ) (อ้างอิง `nd2/docs/week02/lessons/01-why-hardware-access.md`)  
* **DOM, TypeScript, Vite+ และ HMR:**  
  * **ข้อมูลจาก Repository:** **DOM (Document Object Model)** คือโครงสร้างองค์ประกอบบนหน้าเว็บที่โค้ดสั่งแก้ไขข้อความหรือรับค่าการกดปุ่มได้, **TypeScript** คือภาษา JavaScript ที่เพิ่มการตรวจสอบชนิดข้อมูล (Type/Interface) ช่วยป้องกันการส่งฟิลด์คำสั่งผิดพลาด, ส่วน **Vite+** (เรียกผ่านคำสั่ง `vp`) คือเครื่องมือรันเซิร์ฟเวอร์พัฒนาเว็บที่มีระบบ **HMR (Hot Module Replacement)** ช่วยอัปเดตหน้าเว็บทันทีที่บันทึกโค้ดโดยไม่ต้องกดรีเฟรชเอง (อ้างอิง `nd2/docs/week02/lessons/11-toolchain-setup.md` และ `nd2/docs/week03/workshops/02-dom-basics.md`)

---

## **5\. อุปกรณ์และองค์ประกอบสำคัญ**

### **5.1 อุปกรณ์และซอฟต์แวร์ที่ใช้ทดลองจริงใน Week 03**

**ข้อมูลจาก Repository:** ตามเอกสาร `nd2/docs/week03/README.md` และ `nd2/docs/week03/workshops/README.md` ผู้เรียนใช้เพียงคอมพิวเตอร์และสมาร์ตโฟนร่วมกับซอฟต์แวร์ต่อไปนี้:

| รายการองค์ประกอบ | บทบาทหน้าที่ในระบบ | ข้อกำหนดและการติดตั้งตามเอกสาร Repository |
| ----- | ----- | ----- |
| **Google Chrome หรือ Microsoft Edge** | รันเว็บแอปพลิเคชันและใช้งาน Web Serial / Web Bluetooth | ต้องใช้เบราว์เซอร์ตระกูล Chromium เท่านั้น (Firefox และ Safari ไม่รองรับ API เหล่านี้) |
| **Vite+ (`vp`) หรือ Node.js (LTS) \+ npm** | รันเซิร์ฟเวอร์พัฒนาบน [http\://localhost](http://localhost):5173 และแปลโค้ด TypeScript | ติดตั้ง Vite+ CLI หรือใช้ Node.js รุ่น LTS (แนะนำ v22.x ขึ้นไป) |
| **Python 3.10+ และแพ็กเกจ `pyserial`** | รันสคริปต์ `device/fake_device.py` เพื่อจำลองการทำงานของบอร์ดฮาร์ดแวร์ | ติดตั้งไลบรารีซีเรียลด้วยคำสั่ง `pip install pyserial` |
| **`socat` (macOS/Linux) หรือ `com0com` (Windows)** | สร้างคู่พอร์ตซีเรียลเสมือน (Virtual Serial Port Pair) เชื่อมหากันภายในเครื่อง | ติดตั้งผ่าน `brew install socat`, `apt install socat` หรือ `com0com 3.0.0.0 signed` บน Windows |
| **สมาร์ตโฟนพร้อมแอป nRF Connect** | จำลองเป็นอุปกรณ์กระจายสัญญาณ BLE (GATT Server) ใน Workshop 06 | ติดตั้งแอป nRF Connect ฟรีจาก App Store (iOS) หรือ Google Play Store (Android) |

### **5.2 ฮาร์ดแวร์เป้าหมายของหลักสูตร (กล่าวถึงเชิงแนวคิดใน Week 02\)**

* **ข้อมูลจาก Repository:** บทเรียน `nd2/docs/week02/lessons/01-why-hardware-access.md` และ `README.md` หลักของโครงการระบุว่า ในสัปดาห์ถัดไปผู้เรียนจะได้เชื่อมต่อกับบอร์ดจริงรุ่น **ES3C28P** (ใช้ไมโครคอนโทรลเลอร์ **ESP32-S3** พร้อมหน้าจอสัมผัสขนาด 2.8 นิ้ว) ซึ่งมีส่วนประกอบ ได้แก่ เซนเซอร์วัดความเร่งและการหมุน (IMU), ไมโครโฟน, ลำโพง/ช่องเสียง, ไฟ RGB LED, วงจรรายงานสถานะแบตเตอรี่ และรองรับการเชื่อมต่อทั้ง USB Serial, BLE และ Wi-Fi

---

## **6\. หลักการทำงาน**

เนื้อหาทฤษฎีทั้ง 11 บทใน `nd2/docs/week02/lessons/` และซอร์สโค้ดใน `nd2/docs/week03/workshops/week03-app/` วางหลักการทำงานสำคัญไว้ 4 ส่วน ดังนี้:

### **6.1 วงจร Sense \-\> Decide \-\> Act และการออกแบบการทำงานร่วมกัน**

* **ข้อมูลจาก Repository:** แอปพลิเคชันสำหรับอุปกรณ์กายภาพทำงานเป็นวงจรต่อเนื่อง เริ่มจาก **Sense** (อุปกรณ์วัดค่าจากโลกจริงแล้วส่งเป็น Telemetry หรือ Event) \-\> **Decide** (แอปพลิเคชันนำข้อมูลมาคำนวณหรือรับการตัดสินใจจากผู้ใช้) \-\> **Act** (แอปส่ง Command กลับไปเปลี่ยนการทำงานของอุปกรณ์) (อ้างอิง `nd2/docs/week02/lessons/01-why-hardware-access.md`)  
* **ข้อมูลจาก Repository:** หลักการออกแบบที่สำคัญจาก `nd2/docs/week02/lessons/07-cooperation-design.md` คือ **"ถนอมทรัพยากรฝั่งอุปกรณ์เล็ก" (Be kind to the small side)** เพราะไมโครคอนโทรลเลอร์มีหน่วยความจำและพลังงานจำกัด แอปพลิเคชันควรรับข้อมูลแบบรอรับการแจ้งเตือน (**Subscribe / Event-driven**) แทนการวนถามซ้ำๆ (**Polling**) และต้องยึดหลักว่า **อุปกรณ์คือผู้ถือสถานะจริง (State Owner)** ส่วนหน้าเว็บแสดงเพียงสำเนาสถานะล่าสุด (**Shadow State**) หากการเชื่อมต่อหลุด หน้าเว็บต้องแจ้งเตือนผู้ใช้ทันทีว่าข้อมูลไม่อัปเดต (Stale)

### **6.2 กฎความปลอดภัย 3 ข้อของ Browser Hardware APIs**

**ข้อมูลจาก Repository:** จากบทเรียน `nd2/docs/week02/lessons/02-browser-hardware-apis.md` และ `03-web-serial-concept.md` การเข้าถึงฮาร์ดแวร์ผ่านเว็บอยู่ภายใต้เงื่อนไขบังคับ 3 ข้อ:

1. **ต้องอยู่บน Secure Context เท่านั้น:** เปิดใช้งานได้เฉพาะบน [https\://](https://) หรือ [http\://localhost](http://localhost) เท่านั้น  
2. **ต้องเริ่มจากการกระทำของผู้ใช้ (User Gesture) ผ่านหน้าต่างเลือกของเบราว์เซอร์ (Picker):** โค้ดต้องเรียก `requestPort()` หรือ `requestDevice()` ภายในเหตุการณ์คลิกปุ่มของผู้ใช้เท่านั้น เว็บเพจไม่สามารถแอบกวาดรายชื่อพอร์ตหรือเชื่อมต่ออุปกรณ์เองโดยที่ผู้ใช้ไม่เห็นหน้าต่างยืนยันได้  
3. **เพิกถอนสิทธิ์ได้และถือครองพอร์ตแบบจำกัดผู้เดียว (Exclusive Claim):** ผู้ใช้ยกเลิกสิทธิ์ได้ตลอดเวลา และสำหรับพอร์ตซีเรียล หนึ่งพอร์ตสามารถเปิดใช้งานได้เพียงโปรแกรมเดียวในเวลาเดียวกัน

### **6.3 เกณฑ์การเลือกช่องทางสื่อสาร (Serial vs BLE vs Wi-Fi)**

**ข้อมูลจาก Repository:** บทเรียน `nd2/docs/week02/lessons/04-web-serial-in-the-wild.md`, `06-choosing-the-channel.md` และ `09-beyond-one-device.md` สรุปการเปรียบเทียบช่องทางสื่อสารจากคำถามหลัก 3 ข้อ (อยู่ไกลแค่ไหน / เคลื่อนที่หรือไม่ / ใช้พลังงานจากแบตเตอรี่หรือไม่) ดังตารางต่อไปนี้:

| ประเด็นเปรียบเทียบ | Serial (สาย USB) | BLE (บลูทูธพลังงานต่ำ) | Wi-Fi (ผ่านเครือข่ายและบริการตัวกลาง) |
| ----- | ----- | ----- | ----- |
| **ลักษณะการเชื่อมต่อ** | ต่อสายตรงแบบจุดต่อจุด (Point-to-Point) | ไร้สายระยะสั้น อ้างอิงโครงสร้าง GATT | เชื่อมต่อผ่านเราเตอร์และเซิร์ฟเวอร์/เกตเวย์ตัวกลาง |
| **ระยะทำการ** | จำกัดตามความยาวสาย (ระดับเมตร) | ประมาณ 10 เมตร (สิ่งกีดขวางและผนังลดทอนสัญญาณ) | ทุกที่ที่เครือข่ายหรืออินเทอร์เน็ตเข้าถึง (ควบคุมระยะไกลได้) |
| **ความจุข้อมูล (Bandwidth)** | สูง เพียงพอสำหรับส่งข้อมูลต่อเนื่องหรือเสียงดิบ | ต่ำ เหมาะกับข้อมูลสั้นๆ เป็นก้อนเล็ก (ส่งเสียงดิบไม่ได้) | สูงสุด รองรับการสตรีมและเชื่อมต่อหลายอุปกรณ์พร้อมกัน |
| **การใช้พลังงานฝั่งอุปกรณ์** | ไม่เป็นปัญหา (ได้รับไฟเลี้ยงผ่านสาย USB) | ประหยัดพลังงานสูงสุด เหมาะกับอุปกรณ์ใช้แบตเตอรี่ก้อนเล็ก | ใช้พลังงานสูงสุด |
| **สถานการณ์ที่เหมาะสม** | พัฒนาและดีบักบนโต๊ะทำงาน, ตั้งค่าหน้างาน, แฟลชเฟิร์มแวร์ | อุปกรณ์สวมใส่หรืออุปกรณ์พกพาที่เคลื่อนไหวอยู่ใกล้ผู้ใช้ | ระบบเฝ้าระวังหลายจุดทั่วอาคาร, ระบบบันทึกข้อมูลตลอดเวลา |

### **6.4 สถาปัตยกรรม 4 ชั้นของแอปพลิเคชันและไปป์ไลน์การอ่านข้อมูล**

* **ข้อมูลจาก Repository:** บทเรียน `nd2/docs/week02/lessons/08-app-anatomy.md` และ `10-first-app-led-and-audio.md` แนะนำให้แยกโครงสร้างแอปออกเป็น 4 ชั้น เพื่อให้ง่ายต่อการดูแลและเปลี่ยนช่องทางสื่อสารในอนาคต ได้แก่:  
  1. **Transport:** จัดการรับส่งไบต์ดิบผ่าน Web Serial หรือ Web Bluetooth  
  2. **Connection Manager:** ดูแลวงจรชีวิตการเชื่อมต่อ (ยังไม่เชื่อม \-\> กำลังเชื่อม \-\> เชื่อมต่อแล้ว \-\> สายหลุด)  
  3. **Telemetry Binding & Command Dispatcher:** แปลงไบต์เป็นข้อมูลที่มีความหมาย และจัดรูปแบบคำสั่งก่อนส่งออก  
  4. **UI & Application State:** แสดงผลเกจวัดค่า ปุ่มควบคุม และบันทึกเหตุการณ์บนหน้าจอ  
* **ข้อมูลจาก Repository:** ในโปรเจกต์ `week03-app` (อ้างอิง `nd2/docs/week03/workshops/04-serial-read.md`) ข้อมูลขาอ่านจากพอร์ตซีเรียลจะไหลผ่านไปป์ไลน์ 4 ขั้นตอนย่อย คือ:  
  `ไบต์ดิบ (Uint8Array)` \-\> `แปลงเป็นข้อความด้วย TextDecoderStream และตัดบรรทัดที่เครื่องหมาย \n` \-\> `แปลงเป็นออบเจกต์ผ่าน parseTelemetry() พร้อมคัดกรองข้อมูลผิดรูปแบบทิ้ง` \-\> `อัปเดตแถบวัดระดับและช่อง Log บนหน้าจอ`

---

## **7\. ขั้นตอนทดลอง**

การทดลองปฏิบัติการทั้งหมดอยู่ในโฟลเดอร์ `nd2/docs/week03/workshops/week03-app/` (อ้างอิง `nd2/docs/week03/workshops/README.md` และ `week03-app/README.md`) โดยผู้เรียนสามารถสลับบทปฏิบัติการได้ด้วยการเปิดคอมเมนต์ (Uncomment) บรรทัด `import` ที่ต้องการเพียงบรรทัดเดียวในไฟล์ `src/main.ts`

### **การทดลองที่ 1: ติดตั้งชุดเครื่องมือและตรวจสอบความพร้อมของเบราว์เซอร์ (Workshop 01–02)**

อ้างอิงจากไฟล์ `nd2/docs/week03/workshops/01-getting-started.md` และ `02-dom-basics.md`:

* **อุปกรณ์ที่ใช้:** คอมพิวเตอร์ 1 เครื่อง พร้อมเบราว์เซอร์ Google Chrome หรือ Microsoft Edge  
* **ขั้นตอนปฏิบัติ:**  
  1. ติดตั้งเครื่องมือ `Vite+` (หรือใช้ `Node.js` \+ `npm` ที่มีในเครื่อง) แล้วปิด-เปิดเทอร์มินัลใหม่:

```sh
# สำหรับ macOS และ Linux
curl -fsSL https://vite.plus | bash

# สำหรับ Windows (รันบน PowerShell)
irm https://vite.plus/ps1 | iex
```

  2. เข้าไปยังโฟลเดอร์โปรเจกต์ `week03-app` ติดตั้งแพ็กเกจและสั่งรันเซิร์ฟเวอร์พัฒนา:

```sh
cd nd2/docs/week03/workshops/week03-app
npm install      # หรือใช้คำสั่ง: vp install
npm run dev      # หรือใช้คำสั่ง: vp dev
```

  3. เปิดเบราว์เซอร์ Chrome หรือ Edge เข้าไปที่ [http\://localhost](http://localhost):5173 จะพบหน้าจอแผงควบคุมโทนสีเข้มของ Workshop 02 (`w02_dom_basics` ซึ่งเป็นค่าเริ่มต้น) ทดลองเลื่อนสไลเดอร์ความถี่และกดเลือกสีเพื่อสังเกตการเปลี่ยนแปลงของ UI และข้อความในกล่อง Log  
  4. เปิดไฟล์ `src/main.ts` แก้ไขให้เปิดใช้งานเฉพาะบรรทัด `import "./workshops/w01_env_check";` แล้วกดบันทึกไฟล์  
* **ข้อควรระวัง:** ต้องเปิดผ่าน [http\://localhost](http://localhost):5173 บน Chrome หรือ Edge เท่านั้น หากเปิดผ่าน Safari, Firefox หรือเปิดผ่าน IP เครือข่ายที่ไม่ได้เข้ารหัส HTTPS การตรวจสอบความพร้อมจะล้มเหลว  
* **ผลลัพธ์ที่ได้:** หน้าเว็บอัปเดตอัตโนมัติและแสดงป้ายสถานะสีเขียว (`yes` / `ready`) ครบทั้ง 4 รายการ ได้แก่ **Web Serial**, **Web Bluetooth**, **Secure context** และ **Streams API**

### **การทดลองที่ 2: เชื่อมต่ออุปกรณ์จำลองและรับส่งข้อมูลสองทิศทางผ่าน Web Serial (Workshop 03–05 และ 07\)**

อ้างอิงจากไฟล์ `nd2/docs/week03/workshops/03-serial-plumbing.md`, `04-serial-read.md`, `05-serial-cmd.md` และ `07-dashboard.md`:

* **อุปกรณ์ที่ใช้:** คอมพิวเตอร์ที่รันเซิร์ฟเวอร์จากการทดลองที่ 1 พร้อมติดตั้ง Python 3.10+, ไลบรารี `pyserial` และโปรแกรมสร้างพอร์ตเสมือน (`socat` หรือ `com0com`)  
* **ขั้นตอนปฏิบัติ:**  
  1. **สร้างคู่สายซีเรียลเสมือน:**  
     * **บน macOS / Linux:** เปิดเทอร์มินัลหน้าต่างใหม่แล้วรันคำสั่งด้านล่างค้างไว้ตลอดการทดลอง จากนั้นจดชื่อพอร์ตทั้งสองปลายที่ปรากฏขึ้นมา (เช่น `/dev/ttys002` และ `/dev/ttys003`):

```sh
socat -d -d pty,raw,echo=0 pty,raw,echo=0
```

     * **บน Windows:** ติดตั้งไดรเวอร์ `com0com 3.0.0.0 signed` เปิดโปรแกรม Setup Command Prompt ของ com0com แล้วสร้างคู่พอร์ตเสมือน:

```
install PortName=COM5 PortName=COM6
```

  2. **รันสคริปต์จำลองอุปกรณ์ฮาร์ดแวร์:** เปิดเทอร์มินัลอีกหน้าต่างในโฟลเดอร์ `week03-app` ติดตั้ง `pyserial` และรันสคริปต์ `fake_device.py` โดยผูกเข้ากับ **ปลายพอร์ตด้านที่ 1**:

```sh
pip install pyserial
python3 device/fake_device.py /dev/ttys002   # บน Windows เปลี่ยนชื่อพอร์ต เช่น COM5
```

  3. **ทดสอบการทำงานตามลำดับเวิร์กชอปใน `src/main.ts`:**  
     * สลับเป็น `./workshops/w03_raw_console` \-\> คลิกปุ่ม **Connect** บนหน้าเว็บ \-\> เลือก **ปลายพอร์ตด้านที่ 2** (เช่น `/dev/ttys003` หรือ `COM6`) เพื่อดูข้อความ JSON ดิบไหลเข้าสู่ช่อง Log  
     * สลับเป็น `./workshops/w04_serial_read` \-\> กด **Connect** อีกครั้งเพื่อดูการแปลงค่า `level` มาแสดงเป็นแถบเกจเคลื่อนไหวแบบเรียลไทม์  
     * สลับเป็น `./workshops/w05_serial_cmd` และ `./workshops/w07_dashboard` \-\> กด **Connect** แล้วทดลองเลือกสีในช่อง **LED color** และปรับสไลเดอร์ **Rate Hz** (ช่วง 1–20 Hz) จากนั้นใน Workshop 07 ทดลองกดปุ่ม **Disconnect** แล้วกด **Connect** ซ้ำอีกครั้ง  
* **ข้อควรระวัง:** ห้ามเลือกพอร์ตปลายเดียวกับที่ `fake_device.py` กำลังใช้งานอยู่โดยเด็ดขาด เพราะพอร์ตซีเรียลอนุญาตให้โปรแกรมเปิดถือครองได้ทีละหนึ่งตัวเท่านั้น ต้องเลือกพอร์ตคู่ตรงข้ามเสมอ  
* **ผลลัพธ์ที่ได้:** หน้าต่างเทอร์มินัลของ Python แสดงข้อความตอบรับคำสั่ง เช่น `[fake_device] led -> rgb(...)` เมื่อเปลี่ยนสี และแสดง `[fake_device] rate -> ... Hz` พร้อมความถี่การขยับของเกจบนหน้าเว็บที่เร็วขึ้นหรือช้าลงตามจริง และเมื่อกด Disconnect ใน Workshop 07 พอร์ตจะถูกปล่อยล็อกอย่างสมบูรณ์ทำให้กดเชื่อมต่อใหม่ได้ทันที

### **การทดลองที่ 3: อ่านค่าไร้สายจากสมาร์ตโฟนผ่าน Web Bluetooth (Workshop 06\)**

อ้างอิงจากไฟล์ `nd2/docs/week03/workshops/06-web-bluetooth.md`:

* **อุปกรณ์ที่ใช้:** คอมพิวเตอร์ที่เปิดใช้งาน Bluetooth และสมาร์ตโฟนที่ติดตั้งแอป **nRF Connect**  
* **ขั้นตอนปฏิบัติ:**  
  1. เปิดแอป **nRF Connect** บนสมาร์ตโฟน ไปที่ส่วนตั้งค่า **GATT Server** เพิ่มบริการมาตรฐาน **Battery Service** (`0x180F`) แล้วเปิดโหมดกระจายสัญญาณ (**Advertiser**) โดยเปิดหน้าจอแอปค้างไว้ด้านหน้าสุด  
  2. เปิดไฟล์ `src/main.ts` สลับไปใช้งาน `import "./workshops/w06_web_bluetooth";` แล้วบันทึกไฟล์  
  3. บนหน้าเว็บคลิกปุ่ม **Scan & connect** เลือกชื่อสมาร์ตโฟนที่ปรากฏในหน้าต่างของเบราว์เซอร์ แล้วกดจับคู่เชื่อมต่อ  
* **ข้อควรระวัง:** ต้องเปิดหน้าจอแอป nRF Connect ค้างไว้ตลอดการทดสอบ หากสลับแอปไปทำงานเบื้องหลังหรือปล่อยหน้าจอมือถือดับ ระบบปฏิบัติการบนมือถือจะหยุดกระจายสัญญาณ BLE ทันที และผู้ใช้งาน macOS ต้องตรวจสอบว่าเปิดสิทธิ์ Bluetooth ให้ Google Chrome ในเมนู System Settings \-\> Privacy & Security \-\> Bluetooth เรียบร้อยแล้ว  
* **ผลลัพธ์ที่ได้:** ป้ายสถานะบนหน้าเว็บเปลี่ยนเป็นสีเขียวพร้อมชื่ออุปกรณ์ และช่อง Log แสดงค่าเปอร์เซ็นต์แบตเตอรี่ `battery_level = ...%` ที่อ่านผ่านลำดับชั้น GATT สำเร็จ

---

## **8\. ตัวอย่างโค้ดและการตั้งค่า**

ตัวอย่างด้านล่างคัดลอกจากซอร์สโค้ดจริงในโฟลเดอร์ `nd2/docs/week03/workshops/week03-app/` เพื่อแสดงโครงสร้างการตั้งค่าและกลไกหลักของการสื่อสาร:

### **8.1 การตั้งค่าโปรเจกต์ TypeScript สำหรับ Hardware APIs**

ไฟล์ `nd2/docs/week03/workshops/week03-app/package.json` ติดตั้งแพ็กเกจ `@types/w3c-web-serial` และ `@types/web-bluetooth` เพื่อให้ตัวแปลภาษา TypeScript รู้จักชนิดข้อมูลของ API ฮาร์ดแวร์บนเบราว์เซอร์โดยไม่ต้องใช้เฟรมเวิร์กเสริม:

```json
{
  "name": "week03-app",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "check": "tsc --noEmit"
  },
  "devDependencies": {
    "@types/w3c-web-serial": "^1.0.8",
    "@types/web-bluetooth": "^0.0.21",
    "typescript": "^5.6.0",
    "vite": "^7.0.0"
  }
}
```

### **8.2 การนิยามสัญญาโปรโตคอล JSON-lines**

ไฟล์ `nd2/docs/week03/workshops/week03-app/src/lib/protocol.ts` กำหนดรูปแบบข้อความที่ใช้สื่อสารระหว่างเว็บแอปกับอุปกรณ์ พร้อมฟังก์ชันแปลงข้อความที่ดักจับกรณีข้อมูลเสียหายโดยไม่ทำให้แอปหยุดทำงาน:

```ts
// ข้อมูลสถานะจากอุปกรณ์ส่งมายังแอป (device -> app)
export interface Telemetry {
  type: "telemetry";
  seq: number;
  level: number; // ค่าระดับสัญญาณในช่วง 0..1
  ts_ms: number;
}

// คำสั่งควบคุมจากแอปส่งไปยังอุปกรณ์ (app -> device)
export interface LedCommand {
  type: "led";
  r: number;
  g: number;
  b: number;
}

export interface RateCommand {
  type: "rate";
  hz: number;
}

export type Command = LedCommand | RateCommand;

export function parseTelemetry(line: string): Telemetry | null {
  try {
    const o = JSON.parse(line);
    return o && o.type === "telemetry" ? (o as Telemetry) : null;
  } catch {
    return null;
  }
}

export function encodeCommand(cmd: Command): string {
  return JSON.stringify(cmd) + "\n";
}
```

### **8.3 การจัดการสตรีมและตัดแบ่งบรรทัดข้อมูลจาก Web Serial**

ไฟล์ `nd2/docs/week03/workshops/week03-app/src/lib/serial.ts` เชื่อมต่อพอร์ตด้วย Baud Rate `115200` ใช้ `TextDecoderStream` และ `TextEncoderStream` แปลงไบต์เป็นข้อความ สะสมข้อความลงตัวแปรพัก (`buffer`) เพื่อตัดแบ่งทีละบรรทัดเมื่อพบ `\n` และจัดการยกเลิกล็อกสตรีมก่อนสั่งปิดพอร์ต:

```ts
export async function connect(baudRate = 115200): Promise<SerialDevice> {
  if (!("serial" in navigator)) {
    throw new Error("Web Serial unsupported — use Chrome or Edge");
  }
  const port = await navigator.serial.requestPort();
  await port.open({ baudRate });

  const decoder = new TextDecoderStream();
  const writer = new TextEncoderStream();

  void port.readable!.pipeTo(decoder.writable as WritableStream);
  const reader = decoder.readable.getReader();
  void writer.readable.pipeTo(port.writable!);
  const w = writer.writable.getWriter();

  let buffer = "";
  const listeners: ((line: string) => void)[] = [];
  (async () => {
    try {
      while (true) {
        const { value, done } = await reader.read();
        if (done) break;
        buffer += value;
        let i: number;
        while ((i = buffer.indexOf("\n")) >= 0) {
          const line = buffer.slice(0, i).trim();
          buffer = buffer.slice(i + 1);
          if (line) listeners.forEach((cb) => cb(line));
        }
      }
    } catch {
      /* พอร์ตถูกปิดการทำงาน */
    }
  })();

  return {
    async write(text: string) {
      await w.write(text.endsWith("\n") ? text : text + "\n");
    },
    onLine(cb) {
      listeners.push(cb);
    },
    async close() {
      try { await w.close(); } catch { /* ปิดไปแล้ว */ }
      try { reader.cancel(); } catch { /* ยกเลิกไปแล้ว */ }
      await port.close();
    },
  };
}
```

### **8.4 การอ่านค่าแบตเตอรี่ผ่านโครงสร้าง GATT ของ Web Bluetooth**

ไฟล์ `nd2/docs/week03/workshops/week03-app/src/workshops/w06_web_bluetooth.ts` แสดงขั้นตอนมาตรฐานในการขอสิทธิ์เลือกอุปกรณ์ เชื่อมต่อ GATT Server แล้วเข้าถึง `Service` \-\> `Characteristic` เพื่ออ่านค่าไบต์ออกมา:

```ts
const device = await navigator.bluetooth.requestDevice({
  acceptAllDevices: true,
  optionalServices: ["battery_service", "device_information"],
});
const server = await device.gatt!.connect();

const svc = await server.getPrimaryService("battery_service");
const ch = await svc.getCharacteristic("battery_level");
const v = await ch.readValue();
console.log(`battery_level = ${v.getUint8(0)}%`);
```

---

## **9\. ภาพหรือแผนภาพประกอบ**

### **9.1 ภาพอินโฟกราฟิกจาก Repository (อ้างอิงแบบ Relative Path)**

**ข้อมูลจาก Repository:** โฟลเดอร์ `nd2/docs/week02/lessons/images/` บรรจุภาพอินโฟกราฟิกสรุปบทเรียนภาษาไทยสัดส่วน 16:9 จำนวน 11 ภาพ (หากนำไฟล์คู่มือนี้ไปวางไว้ในโฟลเดอร์ `nd2/docs/` ของ Repository ภาพด้านล่างจะแสดงผลบน GitHub ทันทีผ่าน Relative Path):

1. **วงจร Sense \-\> Decide \-\> Act และเหตุผลที่นักพัฒนาต้องเข้าถึงฮาร์ดแวร์:**  
   (./week02/lessons/images/01-why-hardware-access.png) ทำไมนักพัฒนาซอฟต์แวร์ต้องเข้าถึงฮาร์ดแวร์  
2. **ภาพรวมและเงื่อนไขความปลอดภัยของ Browser Hardware APIs:**  
   (./week02/lessons/images/02-browser-hardware-apis.png) Browser Hardware APIs  
3. **แนวคิดท่อรับส่งไบต์ของ Web Serial:**  
   (./week02/lessons/images/03-web-serial-concept.png) หลักการ Web Serial  
4. **แนวคิดและลำดับชั้น GATT ของ Web Bluetooth:**  
   (./week02/lessons/images/05-web-bluetooth-concept.png) หลักการ Web Bluetooth  
5. **การเปรียบเทียบเลือกช่องทางสื่อสาร Serial vs BLE vs Wi-Fi:**  
   (./week02/lessons/images/06-choosing-the-channel.png) การเลือกช่องทางสื่อสาร  
6. **โครงสร้างสถาปัตยกรรม 4 ชั้นของแอปพลิเคชันควบคุมอุปกรณ์:**  
   (./week02/lessons/images/08-app-anatomy.png) โครงสร้างสถาปัตยกรรมของแอปพลิเคชัน

*(ภาพอินโฟกราฟิกบทที่เหลือในโฟลเดอร์เดียวกัน ได้แก่ `./week02/lessons/images/04-web-serial-in-the-wild.png`, `07-cooperation-design.png`, `09-beyond-one-device.png`, `10-first-app-led-and-audio.png` และ `11-toolchain-setup.png`)*

### **9.2 แผนภาพสถาปัตยกรรมการทดลองใน Week 03 (Mermaid Diagram)**

เนื่องจากโฟลเดอร์ `nd2/docs/week03/` ไม่มีไฟล์รูปภาพประกอบ จึงจัดทำแผนภาพ Mermaid สรุปเส้นทางการเชื่อมต่อของโปรเจกต์ `week03-app` อ้างอิงตามโครงสร้างจริงในคู่มือเวิร์กชอปดังนี้:

```
flowchart LR
    subgraph Browser["Chromium Browser (http://localhost:5173)"]
        UI["Dashboard UI (src/lib/ui.ts)"]
        Proto["Protocol Codec (src/lib/protocol.ts)"]
        SerialLib["Web Serial Stream (src/lib/serial.ts)"]
        BLE["Web Bluetooth API (w06_web_bluetooth.ts)"]
        UI <--> Proto
        Proto <--> SerialLib
        UI <--> BLE
    end

    subgraph VirtualCable["Virtual Serial Pair (socat / com0com)"]
        PortB["พอร์ตฝั่งเบราว์เซอร์ (/dev/ttys003 หรือ COM6)"]
        PortA["พอร์ตฝั่งอุปกรณ์ (/dev/ttys002 หรือ COM5)"]
        PortB <-->|"JSON-lines (@115200 baud)"| PortA
    end

    FakeDev["Python Simulator (device/fake_device.py)"]
    Phone["สมาร์ตโฟน + nRF Connect (GATT Server)"]

    SerialLib <-->|"requestPort()"| PortB
    PortA <--> FakeDev
    BLE <-->|"BLE Radio (GATT: battery_service)"| Phone
```

### **9.3 ข้อเสนอภาพประกอบที่ควรจัดทำเพิ่มเติมสำหรับ Week 03**

เพื่อให้ผู้เริ่มต้นตรวจสอบขั้นตอนปฏิบัติการได้แม่นยำยิ่งขึ้น แนะนำให้จัดทำภาพจับหน้าจอ (Screenshot) เพิ่มเติมในอนาคตอีก 3 ภาพ:

1. **ภาพเปรียบเทียบการเลือกพอร์ตคู่ตรงข้าม:** แสดงหน้าจอเทอร์มินัลที่รัน `socat` และ `fake_device.py` คู่กับหน้าต่างเลือกพอร์ต (Port Picker) บนเบราว์เซอร์ Chrome เพื่อชี้ให้เห็นชัดเจนว่าต้องเลือกพอร์ตคนละชื่อกัน  
2. **ภาพการตั้งค่าแอป nRF Connect บนสมาร์ตโฟน:** แสดงหน้าจอการเพิ่ม `Battery Service` ในแท็บ GATT Server และการเปิดสวิตช์ Advertiser สำหรับ Workshop 06  
3. **ภาพหน้าจอแดชบอร์ด Workshop 07 ขณะทำงานสมบูรณ์:** แสดงแถบเกจขยับตามสัญญาณจริงและกล่อง Log ที่มีข้อความส่งคำสั่ง (`tx`) สลับกับข้อความรับค่า (`rx`)

---

## **10\. ปัญหาที่พบบ่อยและวิธีตรวจสอบ**

**ข้อมูลจาก Repository:** ตารางด้านล่างรวบรวมปัญหาที่พบบ่อยพร้อมวิธีแก้ไขจากหัวข้อ Troubleshooting ของเอกสารบทเรียน Week 02 และเวิร์กชอป Week 03:

| อาการผิดปกติที่พบ | สาเหตุที่เป็นไปได้ | วิธีตรวจสอบและแก้ไข |
| ----- | ----- | ----- |
| พิมพ์คำสั่ง `vp` ในเทอร์มินัลแล้วขึ้น `command not found` | เทอร์มินัลหน้าต่างเดิมยังไม่ได้โหลดค่าตัวแปร `PATH` ใหม่หลังติดตั้ง | ปิดและเปิดเทอร์มินัลหน้าต่างใหม่ หรือสลับไปใช้คำสั่งมาตรฐาน `npm install` และ `npm run dev` |
| หน้าตรวจสอบ `w01` ขึ้นป้ายสีแดง หรือเรียก `requestPort()` แล้วเกิดข้อผิดพลาดทันที | เปิดเว็บด้วยเบราว์เซอร์ที่ไม่รองรับ (เช่น Safari, Firefox) หรือเข้าผ่าน IP เครือข่ายที่เป็น HTTP ธรรมดา | เปลี่ยนมาเปิดด้วย **Google Chrome** หรือ **Microsoft Edge** ผ่าน URL [http\://localhost](http://localhost):5173 เท่านั้น |
| มองเห็นพอร์ตในหน้าต่างเลือก แต่กดเปิดพอร์ตแล้วล้มเหลว (`Open fails`) | เลือกพอร์ตปลายเดียวกับที่ `fake_device.py` หรือโปรแกรม Serial Monitor อื่นเปิดจองอยู่ | กด Connect ใหม่แล้วเลือกพอร์ตคู่ตรงข้ามที่ `socat` / `com0com` สร้างไว้ และปิดโปรแกรมอื่นที่แย่งใช้พอร์ต |
| หน้าต่างเลือกพอร์ตของ Chrome บน Linux ไม่แสดงพอร์ตจำลอง `/dev/pts/*` | Chrome บางรุ่นบน Linux กรองเฉพาะอุปกรณ์ฮาร์ดแวร์ผ่าน `sysfs` และไม่แสดงพอร์ตเสมือน | เป็นข้อจำกัดของเบราว์เซอร์บน Linux บางดิสโทร แนะนำให้ทดสอบบน macOS/Windows หรือรอทดสอบกับพอร์ต USB จริง (`/dev/ttyUSB*`) |
| เชื่อมต่อสำเร็จแต่ไม่มีข้อมูลขึ้นในช่อง Log หรือแถบเกจนิ่งสนิท | สคริปต์จำลองหยุดทำงาน, ตั้ง Baud Rate ไม่ตรงกัน, ข้อความไม่มี `\n` ปิดท้าย หรือฟิลด์ `type` ไม่ตรงกับ `"telemetry"` | ตรวจสอบว่าเทอร์มินัลของ `socat` และ `fake_device.py` ยังทำงานอยู่ ตรวจค่า Baud Rate ให้ตรงกันที่ `115200` และสลับไปดูข้อความดิบด้วย `w03_raw_console` |
| ติดตั้งไดรเวอร์ `com0com` บน Windows 10 หรือ Windows 11 ไม่สำเร็จ | ดาวน์โหลดไฟล์ติดตั้งรุ่นเก่าที่ไม่ได้ลงลายเซ็นดิจิทัล (Unsigned Driver) | เลือกดาวน์โหลดรุ่น `com0com 3.0.0.0 signed` เพื่อให้ระบบปฏิบัติการอนุญาตให้ติดตั้งได้ |
| สแกนไม่พบสมาร์ตโฟนใน Workshop 06 หรือเชื่อมต่อแล้วหลุดทันที | ยังไม่เปิดโหมด Advertiser, พับแอป nRF Connect ไปอยู่เบื้องหลัง, วางห่างเกินไป หรือไม่ได้อนุญาตสิทธิ์ Bluetooth ให้เบราว์เซอร์ | เปิดหน้าจอแอป nRF Connect ค้างไว้ด้านหน้า ขยับสมาร์ตโฟนเข้าใกล้คอมพิวเตอร์ และเปิดสิทธิ์ Bluetooth ให้ Chrome ในตั้งค่าระบบ |
| กด Disconnect แล้วกด Connect รอบใหม่ไม่ได้ | ตัวอ่านหรือตัวเขียนสตรีม (`reader` / `writer`) ยังถือล็อกพอร์ตค้างไว้ก่อนสั่ง `port.close()` | ตรวจสอบให้แน่ใจว่าโค้ดเรียก `w.close()` และ `reader.cancel()` ก่อนสั่ง `await port.close()` ตามแบบใน `src/lib/serial.ts` |

---

## **11\. ข้อควรระวัง**

อ้างอิงจากบทเรียน `nd2/docs/week02/lessons/02-browser-hardware-apis.md`, `07-cooperation-design.md` และเวิร์กชอป `nd2/docs/week03/workshops/05-serial-cmd.md`:

* **ห้ามเรียกคำสั่งขอเชื่อมต่อฮาร์ดแวร์อัตโนมัติเมื่อเปิดหน้าเว็บ:** คำสั่ง `navigator.serial.requestPort()` และ `navigator.bluetooth.requestDevice()` ต้องทำงานภายในฟังก์ชันตอบสนองการคลิกปุ่มของผู้ใช้ (เช่น `onclick`) เท่านั้น หากสั่งรันทันทีที่โหลดสคริปต์ เบราว์เซอร์จะบล็อกการทำงานทันที  
* **การเขียนข้อมูลลงพอร์ตสำเร็จไม่ได้แปลว่าอุปกรณ์ทำงานสำเร็จ:** คำสั่ง `write()` ยืนยันเพียงว่าเบราว์เซอร์ส่งไบต์ออกไปแล้วเท่านั้น ไม่ได้รับประกันว่าอุปกรณ์ปลายทางได้รับคำสั่งหรือเปลี่ยนสถานะจริง การออกแบบแอปที่ถูกต้องจึงต้องรอตรวจสอบผลจากข้อมูล Telemetry ที่อุปกรณ์ส่งกลับมาเสมอ  
* **อุปกรณ์ปลายทางต้องตรวจสอบความถูกต้องของข้อมูลขาเข้าเองเสมอ:** ช่องทางซีเรียลถือเป็นช่องทางที่ใครก็ส่งข้อความผิดรูปแบบเข้ามาได้ ตัวอย่างใน `device/fake_device.py` จึงมีการจำกัดขอบเขตค่าความถี่ (`0.1` ถึง `100.0 Hz`) และดักจับ JSON ที่ผิดพลาดในตัวอุปกรณ์เองโดยไม่พึ่งพาการจำกัดค่าบนหน้าเว็บเพียงอย่างเดียว  
* **ระวังการส่งคำสั่งถี่เกินไปจากการลากเมาส์ (Rate Limiting):** อินพุตประเภทตัวเลือกสีหรือสไลเดอร์ (`oninput`) จะยิงเหตุการณ์ถี่มากทุกครั้งที่ขยับเมาส์ เมื่อนำไปใช้กับไมโครคอนโทรลเลอร์จริงหรือช่องทางที่มีแบนด์วิดท์จำกัดอย่าง BLE ควรหน่วงเวลาส่งคำสั่ง (Throttle/Debounce) หรือส่งเมื่อปล่อยเมาส์ (`onchange`) เพื่อป้องกันบัฟเฟอร์ของอุปกรณ์ล้น  
* **ข้อจำกัดด้านข้อมูลเสียงบน Web Bluetooth:** มาตรฐาน Web Bluetooth รองรับเฉพาะการรับส่งข้อมูลโครงสร้าง GATT ก้อนเล็กๆ เท่านั้น ไม่รองรับการสตรีมเสียงดิบความละเอียดสูง หากต้องการรับส่งสัญญาณเสียงดิบต้องเลือกใช้ USB Serial หรือ Wi-Fi แทน

---

## **12\. สรุป**

เนื้อหาช่วง **Week 01–03** ของหลักสูตร **KMUTT ND69 (สาย ND02)** ปูรากฐานสำคัญในการพัฒนาเว็บแอปพลิเคชันยุคใหม่ที่สื่อสารกับฮาร์ดแวร์ได้โดยตรงจากเบราว์เซอร์ตามวงจร **Sense \-\> Decide \-\> Act** โดยไม่ต้องติดตั้งโปรแกรมเพิ่มเติมลงบนเครื่องของผู้ใช้งาน (Zero-install)

บทเรียนสำคัญที่สุดจากการปฏิบัติการในโปรเจกต์ `week03-app` คือ **การแยกชั้นสถาปัตยกรรมและการกำหนดสัญญาโปรโตคอลที่ชัดเจน** เมื่อโค้ดแยกส่วนจัดการท่อสื่อสาร (`serial.ts`), ส่วนแปลความหมาย JSON-lines (`protocol.ts`) และส่วนแสดงผล (`ui.ts`) ออกจากกันอย่างเป็นระบบ แม้ในสัปดาห์ที่ 3 ผู้เรียนจะฝึกฝนผ่านพอร์ตเสมือนและสคริปต์จำลอง `fake_device.py` แต่เมื่อเปลี่ยนไปเสียบสายเข้ากับบอร์ดไมโครคอนโทรลเลอร์จริงในสัปดาห์ถัดไป เว็บแอปพลิเคชันชุดเดิมนี้จะสามารถอ่านค่าเซนเซอร์และสั่งงานฮาร์ดแวร์จริงได้ทันทีโดยไม่ต้องรื้อโครงสร้างโค้ดใหม่

---

## **13\. แหล่งข้อมูลและอ่านเพิ่มเติม**

### **13.1 รายการไฟล์และลิงก์ต้นฉบับจาก Repository**

สามารถคลิกตรวจสอบเอกสาร ตารางเรียน และซอร์สโค้ดต้นฉบับทุกไฟล์ที่ใช้อ้างอิงในคู่มือนี้ได้จากรายการด้านล่าง:

* **ภาพรวมโครงการและแผนการเรียน:**  
  * หน้าหลักโครงการ KMUTT ND69 (`README.md`): [GitHub \- drsanti/kmutt-nd69 · GitHub](https://github.com/drsanti/kmutt-nd69)  
  * ภาพรวมสายการเรียนรู้ ND02 (`nd2/README.md`): [kmutt-nd69/nd2/README.md at main · drsanti/kmutt-nd69 · GitHub](https://github.com/drsanti/kmutt-nd69/blob/main/nd2/README.md)  
  * ตารางเรียนตลอดหลักสูตรของสาย ND02 (`Schedule/ND2.md`): [kmutt-nd69/Schedule/ND2.md at main · drsanti/kmutt-nd69 · GitHub](https://github.com/drsanti/kmutt-nd69/blob/main/Schedule/ND2.md)  
  * สารบัญเอกสารการสอนทั้งหมดของ ND02 (`nd2/docs/README.md`): [kmutt-nd69/nd2/docs/README.md at main · drsanti/kmutt-nd69 · GitHub](https://github.com/drsanti/kmutt-nd69/blob/main/nd2/docs/README.md)  
* **เอกสารประจำสัปดาห์ที่ 1 และสัปดาห์ที่ 2:**  
  * หน้าดัชนีสัปดาห์ที่ 1 (`nd2/docs/week01/README.md`): [kmutt-nd69/nd2/docs/week01/README.md at main · drsanti/kmutt-nd69 · GitHub](https://github.com/drsanti/kmutt-nd69/blob/main/nd2/docs/week01/README.md)  
  * หน้าดัชนีสัปดาห์ที่ 2 (`nd2/docs/week02/README.md`): [kmutt-nd69/nd2/docs/week02/README.md at main · drsanti/kmutt-nd69 · GitHub](https://github.com/drsanti/kmutt-nd69/blob/main/nd2/docs/week02/README.md)  
  * คำอธิบายชุดภาพอินโฟกราฟิกสัปดาห์ที่ 2 (`nd2/docs/week02/lessons/images/README.md`): [kmutt-nd69/nd2/docs/week02/lessons/images/README.md at main · drsanti/kmutt-nd69 · GitHub](https://github.com/drsanti/kmutt-nd69/blob/main/nd2/docs/week02/lessons/images/README.md)  
  * บทที่ 1 ทำไมนักพัฒนาต้องเข้าถึงฮาร์ดแวร์ (`01-why-hardware-access.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/01-why-hardware-access.md)  
  * บทที่ 2 ภาพรวม Browser Hardware APIs (`02-browser-hardware-apis.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/02-browser-hardware-apis.md)  
  * บทที่ 3 แนวคิดของ Web Serial (`03-web-serial-concept.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/03-web-serial-concept.md)  
  * บทที่ 4 ตัวอย่างการใช้งาน Web Serial ในงานจริง (`04-web-serial-in-the-wild.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/04-web-serial-in-the-wild.md)  
  * บทที่ 5 แนวคิดของ Web Bluetooth (`05-web-bluetooth-concept.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/05-web-bluetooth-concept.md)  
  * บทที่ 6 การเลือกช่องทางสื่อสาร (`06-choosing-the-channel.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/06-choosing-the-channel.md)  
  * บทที่ 7 การออกแบบการทำงานร่วมกัน (`07-cooperation-design.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/07-cooperation-design.md)  
  * บทที่ 8 โครงสร้างแอปพลิเคชัน (`08-app-anatomy.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/08-app-anatomy.md)  
  * บทที่ 9 เมื่อมีมากกว่าหนึ่งอุปกรณ์ (`09-beyond-one-device.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/09-beyond-one-device.md)  
  * บทที่ 10 แอปแรกสำหรับควบคุมไฟ LED และดูระดับเสียง (`10-first-app-led-and-audio.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/10-first-app-led-and-audio.md)  
  * บทที่ 11 การเตรียมเครื่องมือพัฒนา (`11-toolchain-setup.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week02/lessons/11-toolchain-setup.md)  
* **เอกสารเวิร์กชอปและซอร์สโค้ดสัปดาห์ที่ 3:**  
  * หน้าดัชนีสัปดาห์ที่ 3 (`nd2/docs/week03/README.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/README.md)  
  * สารบัญเวิร์กชอปทั้ง 7 บท (`nd2/docs/week03/workshops/README.md`): [kmutt-nd69/nd2/docs/week03/workshops/README.md at main · drsanti/kmutt-nd69 · GitHub](https://github.com/drsanti/kmutt-nd69/blob/main/nd2/docs/week03/workshops/README.md)  
  * Workshop 01 เริ่มต้นและตรวจสภาพแวดล้อม (`01-getting-started.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/01-getting-started.md)  
  * Workshop 02 พื้นฐาน DOM และ TypeScript (`02-dom-basics.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/02-dom-basics.md)  
  * Workshop 03 การสร้างพอร์ตเสมือนและคอนโซลซีเรียล (`03-serial-plumbing.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/03-serial-plumbing.md)  
  * Workshop 04 การอ่านค่า Telemetry (`04-serial-read.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/04-serial-read.md)  
  * Workshop 05 การส่งคำสั่งควบคุม (`05-serial-cmd.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/05-serial-cmd.md)  
  * Workshop 06 การเชื่อมต่อไร้สายด้วย Web Bluetooth (`06-web-bluetooth.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/06-web-bluetooth.md)  
  * Workshop 07 แดชบอร์ดรวมครบวงจร (`07-dashboard.md`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/07-dashboard.md)  
  * คู่มือโปรเจกต์ `week03-app` (`week03-app/README.md`): [kmutt-nd69/nd2/docs/week03/workshops/week03-app/README.md at main · drsanti/kmutt-nd69 · GitHub](https://github.com/drsanti/kmutt-nd69/blob/main/nd2/docs/week03/workshops/week03-app/README.md)  
  * ไฟล์จุดเริ่มต้นสลับเวิร์กชอป (`src/main.ts`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/week03-app/src/main.ts)  
  * ไฟล์นิยามสัญญาโปรโตคอล (`src/lib/protocol.ts`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/week03-app/src/lib/protocol.ts)  
  * ไฟล์จัดการสตรีม Web Serial (`src/lib/serial.ts`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/week03-app/src/lib/serial.ts)  
  * สคริปต์จำลองอุปกรณ์ด้วย Python (`device/fake_device.py`): [raw.githubusercontent.com](https://raw.githubusercontent.com/drsanti/kmutt-nd69/main/nd2/docs/week03/workshops/week03-app/device/fake_device.py)  
* **แหล่งศึกษาเพิ่มเติมที่แนะนำในเอกสารบทเรียน:**  
  * คู่มือฝึกปฏิบัติ Git และ GitHub เบื้องต้น: `drsanti/github-hands-on` (*GitHub Hands-On: A Practical Guide for Beginners*)  
  * เอกสารทางการของภาษา TypeScript หัวข้อ *TypeScript for JavaScript Programmers* สำหรับทบทวนเรื่อง Interface, Union Types และการทำงานแบบ Asynchronous (`async/await`)  
  * เอกสารมาตรฐาน MDN Web Docs ในหมวด *Web Serial API*, *Web Bluetooth API* และ *Streams API*

### **13.2 Checklist ตรวจสอบความพร้อมก่อนเริ่มทดลองจริง**

* \[ \] ติดตั้งเว็บเบราว์เซอร์ **Google Chrome** หรือ **Microsoft Edge** บนเครื่องที่ใช้พัฒนาเรียบร้อยแล้ว  
* \[ \] เปิดเทอร์มินัลและรันคำสั่งตรวจสอบเวอร์ชัน `vp --version` หรือ `node --version` คู่กับ `npm --version` ได้โดยไม่ติดข้อผิดพลาด  
* \[ \] ดาวน์โหลด (Clone) คลังโค้ด `kmutt-nd69` ลงเครื่อง และสั่งรันเซิร์ฟเวอร์พัฒนาในโฟลเดอร์ `nd2/docs/week03/workshops/week03-app` ได้สำเร็จ  
* \[ \] เปิดหน้าเว็บที่ [http\://localhost](http://localhost):5173 สลับไปรัน `w01_env_check` แล้วเห็นสถานะสีเขียวพร้อมใช้งานครบทั้ง 4 รายการ  
* \[ \] ติดตั้ง **Python 3.10 ขึ้นไป** พร้อมรัน `pip install pyserial` เสร็จสมบูรณ์  
* \[ \] ติดตั้งโปรแกรมสร้างพอร์ตซีเรียลเสมือน (`socat` บน macOS/Linux หรือ `com0com 3.0.0.0 signed` บน Windows) และสร้างคู่พอร์ตได้สำเร็จ 2 ชื่อชัดเจน  
* \[ \] จดจำชื่อพอร์ตทั้งสองฝั่งแยกกันชัดเจน (พอร์ตที่ 1 สำหรับรัน `fake_device.py` และพอร์ตที่ 2 สำหรับกดเลือกบนเบราว์เซอร์)  
* \[ \] ติดตั้งแอป **nRF Connect** บนสมาร์ตโฟน พร้อมเปิดใช้งาน Bluetooth ทั้งบนคอมพิวเตอร์และสมาร์ตโฟนสำหรับการทดสอบ Workshop 06

