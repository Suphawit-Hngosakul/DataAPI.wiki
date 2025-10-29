# Proposal

## Problem Statement

ในปัจจุบัน ข้อมูลงานวิจัยต่าง ๆ ของมหาวิทยาลัยหลายโครงการถูกจัดเก็บแบบกระจัดกระจายอยู่ในรูปแบบที่หลากหลาย ทั้ง Google Sheets, ไฟล์ Excel, หรือฐานข้อมูลเฉพาะของแต่ละ Project ทำให้เกิดความยากในการค้นหา, เข้าถึง, และนำข้อมูลไปใช้ประโยชน์ต่อยอดร่วมกันโครงการ DataAPI จึงถูกสร้างขึ้นเพื่อแก้ไขปัญหานี้ โดยมีเป้าหมายหลักในการรวบรวมข้อมูลงานวิจัยที่แตกต่างกันจากหลายแหล่ง มาจัดเก็บไว้ในที่เดียวในรูปแบบที่ง่ายต่อการใช้งานและพร้อมใช้งาน ทุกข้อมูลจะถูกรวมเข้าด้วยกันอย่างเป็นหมวดหมู่ ทำให้ง่ายต่อการสืบค้นและนำไปวิเคราะห์ในมุมมองที่กว้างขึ้นต่อไป

ผู้ใช้และผู้มีส่วนเกี่ยวข้อง (Stakeholders)

- นักวิจัย
- อาจารย์/นักวิชาการ
- นักศึกษา
- บุคภายนอกที่ได้รับอนุญาติให้เข้าถึงข้อมูลได้

## **Objectivets**

### นักวิจัย/อาจารย์/นักวิชาการ/นักศึกษา

- สามารถขอเส้น API เพื่อ Upload Data ต่างๆมาเก็บไว้
- สามารถขอเส้น API เพื่อ ดึง Data ต่างๆ ของ Project นั้นๆ ตามสิทธิของผู้ใช้

### บุลคลภายนอก

- สามารถสมัครเข้าใช้ เพื่อดู Data หรือ นำ Data บางส่วนที่เปิดเผยไปใช้ได้

## **Initial Architecture Diagram**
<img width="1270" height="1431" alt="DataAPI" src="https://github.com/user-attachments/assets/fda71892-8533-4e95-8180-bf0d6cd12596" />

 1. Developer ทำการ Push image Docker ของตัว FROST-SERVER และ Geo-Server จาก เครื่องของ Developer ไปยัง ECR AWS เพื่อเก็บ image Docker
 2. สร้าง ECS ให้ใช้ ECR ที่ ใส่ไว้ และทำการ Deploy เป็น Fargate และใช้ให้อ่าน .env ที่เก็บไว้ใน S3
 3. FROST-SERVER เปิด PORT:1883 คือ MQTT เพื่อรับค่าจาก Sensor
 4. สร้าง Lambda Query ข้อมูลจาก FROST-SERVER, และ Lambda Query/Update ของ Geo-Server
 5. สร้าง API Gateway เพื่อให้เรียกใช้ API ได้
 
## **Assumption & Constraints**

### Assumption

1. Credit ใช้งาน : Credit ที่มีให้คือ 50$ ต้องควบคุม cost ให้ดี
2. เส้นทาง API Gateway ไม่รองรับการการส่ง file ที่มีขนาดใหญ่ เนื่องจากAPI Gateway มี payload limit 10 MB และ integration timeout default ที่ 29s ควรใช้ส่ง Metadata/json หรือ file ขนาดเล็ก
3. เส้นทางตรง (Direct-to-Storage) เหมาะสำหรับไฟล์ใหญ่ สามารถอัปโหลดไฟล์ใหญ่ได้ถึง 1 TB
4. การส่งไฟล์ซ้ำหากไฟล์หล่นหาย impact เสี่ยงไฟล์ซ้ำ / หน่วงเวลา

### Constraints

1. แยก Control plane / Data plane 
API Gateway = Control plane เท่านั้นรับ JSON metadata และ น้อยหรือเท่ากับ 10 MB
Data plane = Direct-to-S3 อัปโหลดไฟล์ทุกชนิด/เกิน 5-10 MB ต้องใช้ S3 pre-signed URL + Multipart Upload (รอบรับ pause/resume, ส่งเฉพาะพาร์ตที่พังซ้ำได้)
2. เพดานขนาดไฟล์ของระบบ รับสูงสุด 1TB/file
3. ความถูกต้องของข้อมูล upload ผ่าน pre-signed แนบ content-MD5 เพื่อตรวจหลังอัปโหลด

## **Well-Architected Analysis**

### Operational Excellence

- ใช้ Lambda แยกฟังก์ชัน (Query, Upload, New Projects, Pull Data) เพื่อให้ง่ายต่อการปรับปรุงและขยาย
- API Gateway สามารถตรวจสอบ Log ผ่าน CloudWatch ได้

### Security

- ใช้ Cognito ในการตรวจสอบ User ว่าเป็นใคร
- การให้สิทธิในการเข้าถึงของข้อมูลและการใช้งานตาม บทบาท ของ User
- การปกป้องข้อมูล โดยการนำ RDs เก็บไว้ยัง Private Subnet

### Reliability

- การ Backup Data ทั้งหมดอีก Region เพื่อให้สามารถกู้คืนได้เมื่อเหตุขัดข้อง
- ป้องกันความผิดพลาดจากผู้ใช้ โดยแจ้งเตือนและตรวจสอบค่าที่ส่งมาว่าตรงตามรูปแบบหรือไม่

### Performance Efficiency

- การอัปโหลดไฟล์ไปยัง **S3** โดยตรงช่วยลดโหลดของ API Gateway และ Lambda
- Lambda ใช้ในฟังก์ชันย่อย ECS ใช้ในระบบประมวลผลหลัก

### Cost Optimization

- ใช้ **Serverless (Lambda)** สำหรับ workload ที่ไม่ต้องรันตลอดเวลา
- **ECS Fargate** จ่ายตามเวลารันจริง

### Sustainability

- ออกแบบให้โหลดเฉพาะส่วนที่จำเป็น เช่น query เฉพาะ dataset ที่ต้องใช้
- ลด traffic ที่ไม่จำเป็นด้วย caching และ direct upload

## **Development/Improvement Plan**

### Chackpoint #1

- ออกแบบ Schema สำหรับ Database RDS,และโครงสร้างของการเก็บ file ใน S3
- สร้างระบบดึง Data จาก Project ต่างๆมาปรับ format ให้ตรงกับ ที่ตั้งไว้ในระบบ และเก็บยัง database ได้
- สร้างระบบการเพิ่ม Project ใหม่ไปยังระบบได้
- สร้างระบบการ Upload Data ไปยัง Project ที่มีในระบบได้
- สร้างระบบ Query Data จาก database เมื่อผู้ใช้เรียก

### Chackpoint #2

- เพิ่มการตรวจสอบสิทธิและกำหนด Role ในการเข้าถึง Data หรือระบบต่างๆที่มี
- เพิ่มระบบในการตรวจสอบความถูกต้องของระบบทั้งหมด
- ระบบสามารถรับ Data มาจาก Sensor และนำไปจัดเก็บได้
- ระบบรับ Data แบบ Realtime ได้

### Final

- สร้างความปลอดภัยให้กับระบบ
- สร้างระบบแจ้งเตือนหากมีความผิดปกติ หรือพบปัญหา
- ระบบยืนยัน Token จาก User ก่อนทำการต่างๆที่ User ขอมา
- สร้างระบบ สำรอง ข้อมูลใน Database เพื่อป้องกันปัญหาขัดข้อง
- ระบบสามารถส่งออกข้อมูลแบบ Realtime ได้ เช่นการส่งค่า Sensor ให้ Web ไปแสดง แบบ Realtime ได้

## **Success Criteria**

### Operational Excellence

- มี CloudWatch Logs
- ใช้ระบบจัดการ Secret (เช่น AWS Secrets Manager) แทนการ Hardcode จะต้องไม่มี Secret ใน Source Code

### Security

- ผู้ใช้เข้าระบบได้เฉพาะผ่าน Cognito และ Token ถูกตรวจสอบทุกครั้ง
- ไม่มีผู้ใช้ที่ไม่ได้รับสิทธิ์เข้าถึง S3 หรือ RDS โดยตรง
- ข้อมูลใน S3 และ RDS ถูกเข้ารหัส

### Reliability

- Availability ≥ 99% จาก CloudWatch uptime metrics
- ระบบสามารถ Recover จาก Failure ภายใน ≤ 5 นาที

### Performance Efficiency

- ≤ 5 วินาทีต่อไฟล์ขนาด ≤10 MB ผ่านเส้นทาง S3 direct upload
- API Response Time เฉลี่ย ≤ 1 วินาที สำหรับ Query มาตรฐาน

### Cost Optimization

- ใช้ Auto Scaling เพื่อลด Cost ช่วงโหลดต่ำ
- มีการรายงานต้นทุนรายเดือนแบบอัตโนมัติ

### Sustainability

- รองรับการเพิ่มแหล่งข้อมูลใหม่โดยไม่ต้องแก้สถาปัตยกรรมหลัก
- ใช้ Serverless (เช่น AWS Lambda) หรือ Containerization แทนการใช้ VM ขนาดใหญ่