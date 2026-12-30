# อนุบาลหลานเจม (Gemmhouse) - GMM Character Fandom

ชุดไฟล์สำหรับ GitHub Pages (`gmmfandom-collab/Gmmfandom`) แบบแยกหน้า **ผู้ใช้งานทั่วไป (`index.html`)** และ **แอดมิน (`admin.html`)**

## ไฟล์ในชุดนี้
* `index.html` — หน้าตารางงานสำหรับแฟนคลับ (อ่านอย่างเดียว + ซิงก์ Google Sheets)
* `admin.html` — หน้าจัดการคิวงานสำหรับแอดมิน (เพิ่ม / แก้ไข / ลบงานผ่าน `doPost` พร้อมตรวจ `ADMIN_PASSCODE`)
* `Code.gs` — โค้ด Google Apps Script ฝั่งเซิร์ฟเวอร์ (นำไปวางใน Apps Script แล้วตั้งค่า `ADMIN_PASSCODE` ใน Script Properties)
* `README.md` — คู่มือการติดตั้ง

## ขั้นตอนอัปโหลดขึ้น GitHub
1. แตกไฟล์ ZIP นี้ จะได้ `index.html`, `admin.html`, `Code.gs`, `README.md`
2. อัปโหลดขึ้นที่ Repository `gmmfandom-collab/Gmmfandom` (Branch `main`, โฟลเดอร์ `/`)
3. หน้าเว็บผู้ใช้: `https://gmmfandom-collab.github.io/Gmmfandom/`
4. หน้าเว็บแอดมิน: `https://gmmfandom-collab.github.io/Gmmfandom/admin.html`
