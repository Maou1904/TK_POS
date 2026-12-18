# ลดการเรียก Neon ที่ไม่จำเป็น

ปรับและทดสอบในเครื่องวันที่ 12 ธันวาคม 2026 ยังไม่ได้ commit, push หรือ deploy และไม่มีการเปลี่ยนข้อมูล production

## พฤติกรรมที่เปลี่ยน

- `/health` ตอบสถานะ process โดยไม่ยิง SQL; startup ยัง initialize schema ก่อนเปิดรับ HTTP ตามเดิม
- เพิ่ม `/api/shop-updates` แบบ authenticated SSE ส่งเพียงสัญญาณว่าข้อมูลเปลี่ยน ไม่มีข้อมูลธุรกิจหรือ token ใน URL
- หลัง API เขียนข้อมูลสำเร็จ เครื่องอื่นจะรับสัญญาณแล้วโหลดข้อมูลที่เกี่ยวข้องกับหน้าที่เปิดอยู่ แทนการดึงทุก 1–5 วินาทีตลอดเวลา
- Heartbeat ของ stream ทุก 25 วินาทีใช้ memory/HTTP เท่านั้น ไม่ query DB; token หมดอายุจะปิด stream และการเปลี่ยนบัญชี/รหัสผ่าน/logout จะบังคับเชื่อมต่อและตรวจสิทธิ์ใหม่
- หาก stream หลุดจะเชื่อมใหม่โดยเพิ่มระยะรอสูงสุด 5 นาที และโหลดข้อมูลชดเชยเมื่อเชื่อมสำเร็จ มี watchdog 70 วินาทีสำหรับ connection ที่เงียบค้าง
- หากใช้ stream ไม่ได้ มี polling สำรองเฉพาะแท็บที่มองเห็นและเพิ่งใช้งาน ภายใน 60 วินาทีหลังไม่มีการกด/พิมพ์จะหยุด; กลับมาใช้งาน เปลี่ยนแท็บ หรือกลับมา online จะ refresh
- เครื่องรับใบเสร็จยังรับสัญญาณได้เมื่อซ่อนแท็บ/idle และมี polling สำรอง 15 วินาทีหาก stream ใช้ไม่ได้ เพื่อไม่ทิ้งคิวพิมพ์
- หน้า POS/หวยซิงก์ตะกร้าจาก event; fallback ทุก 3 วินาทีเฉพาะช่วงใช้งาน ส่วนแก๊ส/เติมเงิน/ประวัติไม่โหลดจากหน้าที่ไม่ได้ใช้
- Voice readiness ยังเช็กทุก 3 วินาทีขณะใช้งานเพื่อสลับ AI/rules ได้ และหยุดเมื่อแท็บซ่อนหรือ idle 60 วินาที
- Dashboard โหลดเมื่อเปิดหน้า เปลี่ยน filter กลับมาดู หรือมี event ข้อมูลเปลี่ยน แทนรอบ 5 วินาที
- สรุปวันก่อนเก็บตาม session/closedAt และ invalidate เมื่อมีการเปลี่ยนข้อมูล แทนคำนวณใหม่ตาม timer
- ทุก API ยังตรวจ session/สิทธิ์กับ DB ตามเดิม แต่เขียน `last_seen_at` เมื่อเก่าอย่างน้อย 5 นาทีเท่านั้น
- GET ของตะกร้าไม่สร้าง/อัปเดต cart session; การอ่านรอบร้านที่มีอยู่ใช้ SELECT แทน timestamp UPSERT และคง `FOR UPDATE` สำหรับ transaction clients เพื่อรักษาการล็อกของงานขาย

## ผลตรวจ

| รายการ | ก่อน | หลัง |
|---|---:|---:|
| SQL ต่อ routine health check | 1 | 0 |
| SQL ต่อ GET ตะกร้าที่มีรอบร้านและ auth activity ยังใหม่ | 5 | 3 |
| คำสั่งเขียนต่อ GET ตะกร้ากรณีเดียวกัน | 3 | 0 |
| API polling เมื่อ stream ปกติและแท็บ idle | หลาย timer ต่อเนื่อง | 0 ในการทดสอบ |

ผลนี้เป็นการตรวจโค้ด, mock pool, ฐานข้อมูล PostgreSQL ชั่วคราวในเครื่อง และ Chrome ที่จำลอง business APIs ไม่ใช่ตัวเลขค่าใช้จ่ายที่ลดจริงใน production

- Backend lint และ 23 unit/architecture tests ผ่าน รวม health, GET reads, SSE auth/change/re-auth และ heartbeat ที่ไม่ใช้ SQL
- PostgreSQL integration เดิม 7 suites ผ่าน พร้อม suite ใหม่ที่ตรวจการสร้าง session พร้อมกัน, timestamps ที่ไม่เปลี่ยนจาก GET และรอบ last_seen
- Frontend lint/format/build และ 37 tests ผ่าน รวม idle, visibility, fallback, coalescing, cleanup และ voice timer ที่ไม่ถูก reconnect รบกวน
- Browser suites เดิม 5 ชุดผ่าน พร้อมชุดใหม่ที่ตรวจสองเครื่อง, ไม่อ่านฟีเจอร์ที่ไม่ได้ใช้, ไม่มี polling ตอน idle, reconnect catch-up และคิวพิมพ์ขณะซ่อนแท็บ
- Build ยังแจ้งเตือน bundle ใหญ่ตามเดิม

## การนำขึ้นใช้ภายหลัง

ต้องอัปเดต backend และ frontend คู่กัน โดย backend ก่อน frontend ไม่มี schema migration หรือค่าบริการใหม่สำหรับงานนี้ ส่วน stream ใช้ hub ใน Node process เดียวตามโครงสร้างใน repo; หากใช้หลาย processes/instances ต้องเพิ่ม shared invalidation ก่อน

เมื่อ stream ปกติ ฐานข้อมูลมีโอกาสพักหลังหยุดใช้งานและไม่มี SQL ครบช่วง idle ของ Neon แต่ stream heartbeat ยังมี HTTP traffic ทำให้ Render Free อาจไม่พักขณะมีเครื่องเปิดเว็บค้างอยู่ หาก stream เสียและเครื่องรับใบเสร็จใช้ polling สำรอง ฐานข้อมูลอาจยังทำงานต่อ ควรตรวจเส้นทาง streaming และ proxy ใน production เมื่อได้รับคำสั่ง deploy

การนอนของแท็บจริงบน iPad/ระบบปฏิบัติการยังอาจตัด connection; เมื่อกลับมาเปิดจะเชื่อมใหม่และโหลดข้อมูลล่าสุด ต้องตรวจเครื่องจริงและเทียบ Neon Monitoring หลัง deploy ก่อนสรุปยอดประหยัดรายเดือน
