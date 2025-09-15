## Workflow
<img width="1014" height="611" alt="แบบแผนที่ยังไม่ได้ตั้งชื่อ drawio (3)" src="https://github.com/user-attachments/assets/ce0b767b-b3f9-48f1-8f92-85eb8dee8126" />
ผู้ใช้จะอัปโปลดข้อมูล ซึ่งจะไปยัง Randing Zone บน S3 จากนั้นจะทริกเกอร์ให้ lambda ตัวแรกทำการจัดเก็บข้อมูลให้ถูกจากนั้น lambda ตัวที่สองจะทำการ transform ข้อมูลให้เหมาะกับ Frost Server เพื่อบันทึกลง RDS




## EDA
- ข้อมูลบาง field ของ Bird IoT มีค่าเป็น 0 เช่น อุณหภูมิ, ความชื้นหรือแสง

## Challenges & Solutions
-
-

## Tranfromation Phase Plan
- เขียน script ทำ Data Cleaning เบื้องต้น เช่น จัด format เวลา, ตรวจสอบค่าที่หายไป
- ทำ validation rule (ไฟล์เสียงต้องเปิดได้, metadata ต้องมี field ที่จำเป็นครบ)