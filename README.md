# SDU Check In Camera Bridge

หน้า QR Scanner แยกจาก Google Apps Script เพื่อให้ Chrome เปิดกล้องผ่าน HTTPS ได้โดยตรง

## เปิดใช้งาน GitHub Pages

1. เปิด Repository Settings
2. ไปที่ Pages
3. ในส่วน Build and deployment เลือก Deploy from a branch
4. เลือก Branch: `main` และ Folder: `/ (root)`
5. กด Save
6. รอให้ GitHub Pages เผยแพร่ แล้วเปิด URL:
   `https://itsupportarhh.github.io/sdu-checkin-camera/scanner.html`

## เชื่อมกับ Google Apps Script

ใน `index.html` ของ Apps Script ให้เพิ่มโค้ดนี้ภายใน `<script>` เดิม โดยแทนที่ฟังก์ชัน `startScan()` เดิม และเพิ่ม message listener หนึ่งครั้ง:

```javascript
const SDU_SCANNER_URL =
  "https://itsupportarhh.github.io/sdu-checkin-camera/scanner.html";

let sduScannerWindow = null;

window.addEventListener("message", function (event) {
  // Accept messages only from this exact GitHub Pages origin
  // and only from the scanner window opened by this page.
  if (event.origin !== "https://itsupportarhh.github.io") return;
  if (!sduScannerWindow || event.source !== sduScannerWindow) return;

  const message = event.data;
  if (!message || message.type !== "SDU_QR_SCAN_RESULT") return;
  if (typeof message.value !== "string") return;

  const qrValue = message.value.trim();
  if (!qrValue || qrValue.length > 500) return;

  sduScannerWindow = null;
  onScanSuccess(qrValue); // ใช้การตรวจสอบ GPS และบันทึกชีตของระบบเดิม
});

function startScan() {
  const name = document.getElementById("nameInput").value.trim();
  const studentId = document.getElementById("studentIdInput").value.trim();

  if (!name || !studentId) {
    alert("กรุณากรอกชื่อและรหัสนักศึกษาก่อน Check-In");
    return;
  }

  // เปิดหน้าต่างทันทีจากการคลิก เพื่อไม่ให้ Chrome บล็อก popup
  const returnOrigin = window.location.origin;
  const scannerUrl =
    SDU_SCANNER_URL + "?returnOrigin=" + encodeURIComponent(returnOrigin);

  sduScannerWindow = window.open(scannerUrl, "_blank");

  if (!sduScannerWindow) {
    alert("Chrome บล็อกหน้าต่าง Scanner กรุณาอนุญาต Pop-ups สำหรับเว็บไซต์ SDU Check In");
  }
}
```

ข้อควรทราบ:
- อย่าใส่ URL Web App หรือ Deployment ID ลงในไฟล์ Scanner
- ตัว Scanner ส่งกลับเฉพาะข้อความ QR; การตรวจสอบตำแหน่ง, ระยะทาง, Location ID และการบันทึกยังทำใน Apps Script
- Parent page ตรวจสอบทั้ง `event.origin` และ `event.source` ก่อนรับค่า
- หลังแก้ `index.html` ใน Apps Script ให้ Deploy เป็น New version
- URL ของ GitHub Pages จะใช้งานได้หลังเปิด Pages สำเร็จเท่านั้น
