# home shop — เว็บสั่งขนมผ่าน QR Code (ธีมสีส้ม)

ชุดไฟล์พร้อมอัปโหลดขึ้น **GitHub Pages** และเชื่อมต่อกับฐานข้อมูล **Google Sheet (`home shop`)** + **Google Drive**

## ไฟล์ในชุดนี้
- `index.html` — หน้าเว็บหลัก (ฝั่งลูกค้า + ฝั่งเจ้าของร้าน รหัส `112233`)
- `Code.gs` — โค้ด Backend สำหรับนำไปวางใน Google Apps Script

## ขั้นตอนการติดตั้ง
1. **ตั้งค่า Google Apps Script (Backend)**
   - เปิด Google Sheet `home shop`
   - ไปที่เมนู **ส่วนขยาย (Extensions) → Apps Script**
   - ลบโค้ดเดิม แล้วคัดลอกโค้ดทั้งหมดจากไฟล์ `Code.gs` ไปวาง กด **Save**
   - กด **Deploy → New deployment** เลือกประเภท **Web app**
     - Execute as: **Me**
     - Who has access: **Anyone**
   - กด **Deploy** แล้วคัดลอก **Web app URL** (`https://script.google.com/macros/s/.../exec`)

2. **เชื่อมหน้าเว็บ `index.html`**
   - เปิดไฟล์ `index.html` แล้วนำ Web app URL ไปวางที่บรรทัด:
     ```js
     const SCRIPT_URL = 'วาง_URL_ที่นี่';
     ```

3. **อัปโหลดขึ้น GitHub Pages**
   - สร้าง Repository ใหม่บน GitHub
   - อัปโหลดไฟล์ `index.html` (และ `README.md`) ขึ้น Branch `main`
   - ไปที่ **Settings → Pages → Branch: `main` / `(root)`** กด Save
   - รอประมาณ 1 นาที จะได้ลิงก์เว็บไซต์สำหรับนำไปสร้าง QR Code ให้ลูกค้าสแกนครับ

## ข้อมูลเริ่มต้น
- รหัสผ่าน Admin: `112233` (แก้ไขได้ในแท็บ `Settings` ของ Google Sheet)
