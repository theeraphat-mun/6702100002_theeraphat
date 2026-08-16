# เอกสารกฎบัตรโครงการ (Project Charter)
## โครงการระบบจำหน่ายและจัดการตั๋วดิจิทัล (Digital Ticketing System - MVP 1.0)

---

### 1. ข้อมูลภาพรวมโครงการ (Project Overview)

| หัวข้อ | รายละเอียด |
| :--- | :--- |
| **ชื่อโครงการ (Project Name)** | ระบบจำหน่ายและจัดการตั๋วดิจิทัล (Digital Ticketing MVP) |
| **รหัสโครงการ (Project Code)** | DT-MVP-01 |
| **เวอร์ชันเอกสาร (Document Version)** | 1.0.0 |
| **สถานะโครงการ (Project Status)** | อยู่ในขั้นตอนเริ่มต้นพัฒนา (Initiation / Planning) |
| **กลุ่มเป้าหมาย (Target Audience)** | ผู้โดยสาร/ผู้ใช้บริการทั่วไป และเจ้าหน้าที่ฝ่ายบริการลูกค้า/ตรวจสอบตั๋ว |

#### 1.1 ที่มาและความสำคัญ (Background)
ในยุคดิจิทัล การเดินทางและการเข้าใช้บริการสถานที่ต่างๆ ต้องการความสะดวกรวดเร็ว ไร้สัมผัส (Contactless) และลดการใช้กระดาษ (Paperless) การซื้อตั๋วแบบดั้งเดิมที่เคาน์เตอร์มักก่อให้เกิดปัญหาความล่าช้า การต่อคิวแออัด และต้นทุนการพิมพ์ตั๋วกระดาษ โครงการนี้จึงจัดทำระบบ **Digital Ticketing (MVP 1.0)** เพื่อเป็นแพลตฟอร์มให้บริการค้นหาเส้นทาง ซื้อตั๋ว ชำระเงิน และแสดงตั๋ว QR Code บนมือถือได้อย่างสะดวกรวดเร็วในขั้นตอนเดียว

---

### 2. วัตถุประสงค์และตัวชี้วัดความสำเร็จ (Project Objectives & KPIs)

#### 2.1 วัตถุประสงค์หลัก (Objectives)
1. เพื่อพัฒนาระบบซื้อตั๋วดิจิทัลที่ใช้งานง่าย ลดขั้นตอนการเดินทางไปซื้อตั๋วที่สถานี/จุดจำหน่าย
2. เพื่อรองรับการชำระเงินออนไลน์ที่หลากหลาย ปลอดภัย และรวดเร็ว
3. เพื่อลดปริมาณการใช้ตั๋วกระดาษและลดภาระงานของเจ้าหน้าที่หน้าเคาน์เตอร์
4. เพื่อสร้างช่องทางช่วยเหลือและให้บริการลูกค้าผ่านระบบออนไลน์อย่างทั่วถึง

#### 2.2 ตัวชี้วัดความสำเร็จ (Key Performance Indicators - KPIs)
* **User Adoption:** อัตราการทำรายการสำเร็จ (Transaction Success Rate) มากกว่า **95%**
* **Speed to Ticket:** ระยะเวลาเฉลี่ยในการเลือกสถานีจนถึงออกตั๋วสำเร็จน้อยกว่า **60 วินาที**
* **Uptime & Reliability:** ความพร้อมใช้งานของระบบตั๋วและ QR Code Validation ไม่ต่ำกว่า **99.5%**
* **Customer Satisfaction:** คะแนนความพึงพอใจการใช้งาน (CSAT) ไม่ต่ำกว่า **4.2 / 5.0**

---

### 3. ขอบเขตของโครงการ (Project Scope - MVP 1.0)

โครงการในระยะ MVP 1.0 มุ่งเน้นการส่งมอบคุณค่าหลัก 6 ฟังก์ชันการทำงาน ดังนี้:

```mermaid
flowchart LR
    A[1. สมัคร / เข้าสู่ระบบ] --> B[2. เลือกต้นทาง - ปลายทาง]
    B --> C[3. ซื้อตั๋ว & แสดงราคา]
    C --> D[4. ชำระเงินออนไลน์]
    D --> E[5. Digital Ticket / QR Code]
    E -.-> F[6. Help / ติดต่อเจ้าหน้าที่]
```

#### 3.1 ฟังก์ชันการทำงานหลัก (Core Features - In Scope)

| ลำดับ | โมดูล / ฟังก์ชัน | รายละเอียดการทำงาน (Feature Breakdown) |
| :---: | :--- | :--- |
| **1** | **ระบบสมัคร / เข้าสู่ระบบ (Auth & User Profile)** | • สมัครสมาชิกด้วยเบอร์โทรศัพท์ (OTP) หรือ อีเมล<br>• เข้าสู่ระบบ (Login / Auto-login)<br>• บันทึกประวัติและข้อมูลส่วนตัวเบื้องต้น<br>• รองรับระบบ Forgot / Reset Password |
| **2** | **ระบบเลือกต้นทาง – ปลายทาง (Route & Station Selection)** | • ค้นหาและเลือกสถานีต้นทาง (Origin) และสถานีปลายทาง (Destination)<br>• แสดงเส้นทางการเดินทาง และจำนวนสถานี/ระยะทางโดยประมาณ<br>• แสดงสถานะความพร้อมของสถานีหรือเส้นทางแบบ Real-time |
| **3** | **ระบบซื้อตั๋วดิจิทัล - แสดงราคาตั๋ว (Fare Calculation & Ticket Selection)** | • คำนวณอัตราค่าโดยสารอัตโนมัติตามระยะทาง/โซนที่เลือก<br>• รองรับการเลือกประเภทตั๋ว (เช่น บุคคลทั่วไป / เด็ก / ผู้สูงอายุ)<br>• สรุปรายละเอียดการเดินทาง จำนวนที่นั่ง/จำนวนใบ และยอดเงินสุทธิก่อนชำระ |
| **4** | **ระบบชำระเงินออนไลน์ (Online Payment Gateway)** | • เชื่อมต่อช่องทางชำระเงินดิจิทัล (เช่น PromptPay QR, บัตรเครดิต/เดบิต, E-Wallet)<br>• ระบบตรวจสอบและยืนยันการชำระเงินอัตโนมัติ (Instant Webhook / Polling)<br>• แสดงใบเสร็จรับเงินอิเล็กทรอนิกส์ (E-Receipt) |
| **5** | **ระบบตั๋วดิจิทัล / QR Code (Digital Ticket & QR Code Validation)** | • ออกตั๋วดิจิทัลพร้อม Dynamic / Signed QR Code เมื่อชำระเงินสำเร็จ<br>• แสดงรายละเอียดตั๋ว (สถานีต้นทาง-ปลายทาง, วันหมดอายุ, รหัสตั๋ว)<br>• รองรับระบบสแกนตรวจสอบสถานะตั๋ว (Valid / Used / Expired)<br>• เมนู "ตั๋วของฉัน" (My Tickets) สำหรับดูตั๋วที่ใช้งานได้และประวัติย้อนหลัง |
| **6** | **ระบบช่วยเหลือ / ติดต่อเจ้าหน้าที่ (Help & Support Center)** | • ศูนย์รวมคำถามที่พบบ่อย (FAQs) เกี่ยวกับการซื้อตั๋วและการใช้งาน QR Code<br>• แบบฟอร์มแจ้งปัญหาการใช้งาน / แจ้งปัญหาการชำระเงิน<br>• ช่องทางติดต่อเจ้าหน้าที่โดยตรง (เช่น Hotline, Line Official, Live Chat หรือ Email) |

#### 3.2 ขอบเขตที่ยังไม่รวมใน MVP (Out of Scope)
* ตั๋วแบบรายเดือน / บัตรเหมารายปี (Pass / Subscription)
* ระบบจองล่วงหน้าข้ามเดือนแบบระบุที่นั่งซับซ้อน (Advanced Seat Reservation)
* ระบบ Refund อัตโนมัติเต็มรูปแบบ (ใน MVP ให้ติดต่อผ่านระบบ Help Center)
* ระบบสะสมคะแนนและ Loyalty Program

---

### 4. บทบาทและความรับผิดชอบ (Roles & Responsibilities)

| บทบาท (Role) | ความรับผิดชอบหลัก (Key Responsibilities) |
| :--- | :--- |
| **Product Owner / Project Manager** | วางแผนขอบเขตงาน ติดตาม Milestone และประสานงานทีมเพื่อส่งมอบงานตรงเวลา |
| **UX/UI Designer** | ออกแบบ User Journey, Wireframe, Prototype และ UI Design System ที่ใช้งานง่าย |
| **Frontend Developer** | พัฒนาส่วนแสดงผล Web/Mobile Responsive รองรับ Flow การซื้อตั๋วและการแสดง QR Code |
| **Backend Developer** | พัฒนาระบบ API, Business Logic, Payment Webhook และระบบออกตั๋ว/ความปลอดภัย QR |
| **QA / Tester** | ทดสอบระบบแบบ End-to-End, ทดสอบ Payment Flow, ความถูกต้องของราคา และความปลอดภัย |
| **DevOps / Infrastructure Engineer** | จัดการ Server, Database, Cloud Deployment, CI/CD และระบบ Monitoring |

---

### 5. สถาปัตยกรรมและเทคโนโลยีเบื้องต้น (Technical Stack Concept)

```
[ Client: Web / Mobile App ]
           │ (HTTPS / REST API)
           ▼
[ API Gateway / Backend Service ]
   ├── Auth Service (JWT / OAuth2)
   ├── Routing & Fare Engine
   ├── Payment Service ───▶ [ Payment Gateway (PromptPay / Cards) ]
   ├── Ticket & QR Generator (Encrypted / Time-based QR)
   └── Support Service
           │
     [ Database & Cache (PostgreSQL / Redis) ]
```

* **Frontend:** Modern Web Framework (Responsive for Mobile & Desktop)
* **Backend:** REST API Architecture / Microservices
* **Database:** Relational Database (Transaction-safe) & Cache for quick ticket retrieval
* **Security:** HTTPS/TLS, JWT Auth, Signature-secured QR Code เพื่อป้องกันการปลอมแปลง

---

### 6. แผนการดำเนินงานและเป้าหมาย (Milestones & Timeline)

| ระยะเวลา (Phase) | กิจกรรมหลัก (Key Activities) | ผลลัพธ์ที่ส่งมอบ (Deliverables) |
| :--- | :--- | :--- |
| **Sprint 1: Initiation & Design** | • สรุป User Stories และ Requirement Specification<br>• ออกแบบ UX/UI Wireframe & Design System ทุกหน้าจอ | UX/UI Prototype & Database Schema Design |
| **Sprint 2: Core Development (Part 1)** | • พัฒนาระบบ Auth (สมัคร/เข้าสู่ระบบ)<br>• พัฒนาระบบเลือกต้นทาง-ปลายทาง และคำนวณราคา | Auth API & Station/Fare Calculation API |
| **Sprint 3: Core Development (Part 2)** | • พัฒนาระบบ Payment Gateway Integration<br>• พัฒนาระบบออก Digital Ticket และ QR Code Generation | Payment Flow & My Ticket Interface |
| **Sprint 4: Help Center & Integration** | • พัฒนาระบบ Help Center / Contact Support<br>• รวมระบบแบบ End-to-End | Complete Integrated MVP |
| **Sprint 5: Testing & Deployment** | • ทดสอบ UAT, Security & Stress Test<br>• Deploy ขึ้น Production พร้อมเปิดใช้งานจริง | Production Launch & Launch Report |

---

### 7. การบริหารความเสี่ยง (Risk Management)

| ความเสี่ยง (Risk) | ผลกระทบ | โอกาสเกิด | มาตรการป้องกันและแก้ไข (Mitigation Strategy) |
| :--- | :---: | :---: | :--- |
| **1. Payment Gateway ตอบสนองช้า หรือ Timeout** | สูง | ปานกลาง | ทำระบบ Re-check / Webhook และแจ้งสถานะผู้ใช้ชัดเจน พร้อมระบบตรวจสอบย้อนหลัง |
| **2. การแชร์ภาพหน้าจอ QR Code (Ticket Fraud)** | สูง | ปานกลาง | ใช้ Dynamic QR Code ที่มีการ Refresh ทุกระยะเวลาสั้นๆ หรือตรวจสอบสถานะ Real-time บนระบบสแกน |
| **3. สัญญาณอินเทอร์เน็ตผู้ใช้ขัดข้องขณะแสดงตั๋ว** | ปานกลาง | สูง | มีระบบ Local Cache ตั๋วที่ใช้งานได้บนเครื่องของผู้ใช้ และการแสดงรหัสตั๋วสำรอง (Reference Code) |
| **4. ข้อกำหนดคุ้มครองข้อมูลส่วนบุคคล (PDPA)** | สูง | ต่ำ | เข้ารหัสข้อมูลสำคัญ (Data Encryption), มี Consent Banner และ Privacy Policy ชัดเจน |

---

### 8. เกณฑ์การอนุมัติและลงนาม (Sign-off & Approvals)

| ชื่อ-นามสกุล | ตำแหน่ง | ลายมือชื่อ | วันที่ |
| :--- | :--- | :--- | :--- |
| __________________________ | Project Sponsor | ____________________ | ______/______/______ |
| __________________________ | Product Owner | ____________________ | ______/______/______ |
| __________________________ | Lead Technical Architect | ____________________ | ______/______/______ |
