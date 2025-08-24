# Proposal

## Problem Statement

ในปัจจุบัน ข้อมูลงานวิจัยต่าง ๆ ของมหาวิทยาลัยหลายโครงการถูกจัดเก็บแบบกระจัดกระจายอยู่ในรูปแบบที่หลากหลาย ทั้ง Google Sheets, ไฟล์ Excel, หรือฐานข้อมูลเฉพาะของแต่ละ Project ทำให้เกิดความท้าทายในการค้นหา, เข้าถึง, และนำข้อมูลไปใช้ประโยชน์ต่อยอดร่วมกันโครงการ 
DataAPI จึงถูกสร้างขึ้นเพื่อแก้ไขปัญหานี้ โดยมีเป้หมายหลักในการรวบรวมข้อมูลงานวิจัยที่แตกต่างกันจากหลายแหล่ง มาจัดเก็บไว้ในที่เดียวในรูปแบบที่ง่ายต่อการใช้งานและพร้อมใช้งาน โดยเฉพาะอย่างยิ่งข้อมูลจาก Project การบันทึกเสียงต่างๆ ทุกข้อมูลจะถูกรวมเข้าด้วยกันอย่างเป็นหมวดหมู่ ทำให้ง่ายต่อการสืบค้นและนำไปวิเคราะห์ในมุมมองที่กว้างขึ้นต่อไป
	
ผู้ใช้และผู้มีส่วนเกี่ยวข้อง (Stakeholders)
- นักวิจัย 
- อาจารย์/นักวิชาการ 
- นักศึกษา 	
- บุคภายนอกที่ได้รับอนุญาติให้เข้าถึงข้อมูลได้
## Objectivets 

สร้างต้นแบบแพลตฟอร์มศูนย์กลางสำหรับรวบรวมข้อมูลเสียงงานวิจัยจากหลายแหล่งมาเก็บในที่เดียว
พัฒนาระบบที่สามารถจัดรูปแบบข้อมูล (Data Standardization) เพื่อให้ข้อมูลจากหลายโครงการมีมาตรฐานเดียวกันและพร้อมใช้งาน
ออกแบบอินเทอร์เฟซที่ใช้งานง่าย ช่วยให้นักวิจัยสามารถค้นหาและเข้าถึงข้อมูลได้สะดวก
ลดความซ้ำซ้อนในการจัดเก็บข้อมูล และเพิ่มความน่าเชื่อถือในการเข้าถึงข้อมูล
ส่งเสริมการนำข้อมูลที่มีอยู่ไปใช้ซ้ำ (Data Reusability) เพื่อรองรับการทำวิจัยใหม่และการพัฒนาองค์ความรู้ต่อยอด


## Initial Architecture Diagram
<img width="1152" height="731" alt="Untitled Diagram drawio (13)" src="https://github.com/user-attachments/assets/a60c4504-9925-43ba-bac3-1e2a72c07669" />


## Assumption & Constraints
Assumption & Constraints:

Assumption:

A-01 Creditใช้งาน : มี credit $50 -> ไม่มีข้อจำกัดด้านค่าใช้จ่ายใน Project
impact ถ้าหมดcredit: ต้องมี plan คุมcost

A-02 เส้นทาง API Gateway ใช้กับ "ไฟล์เล็ก/metadata" : จะให้ผ่านเฉพาะ JSON เล็ก ๆ ไม่รอบรับไฟล์ใหญ่

เหตุผล: API Gateway มี payload limit 10 MB และ integration timeout default ที่ 29 s (ขยายเวลาได้หากมีเงื่อนไข) เพราะฉะนั้นจึงไม่เหมาะกับอัปโหลดไฟล์ใหญ่โดยตรง

A-03 เส้นทางตรง (Direct-to-Storage) เสถียรสำหรับไฟล์ใหญ่: อนุญาตให้อัปโหลดไฟล์ใหญ่ได้ถึง 1 TB โดยไม่ตกหล่น

A-04 การส่งไฟล์ซ้ำหากไฟล์หล่นหาย
impact: เสี่ยงไฟล์ซ้ำ / หน่วงเวลา

Constraints:

C-01 แยก Control plane / Data plane

API Gateway = Control plane เท่านั้นรับ JSON metadata และ น้อยหรือเท่ากับ 10 MB

Data plane = Direct-to-S3: อัปโหลดไฟล์ทุกชนิด/เกิน 5-10 MB ต้องใช้ S3 pre-signed URL + Multipart Upload (รอบรับ pause/resume, ส่งเฉพาะพาร์ตที่พังซ้ำได้)

C-02 เพดานขนาดไฟล์ของระบบ รับสูงสุด 1TB/file

C-03 ความถูกต้องของข้อมูล upload ผ่าน pre-signed แนบ content-MD5 เพื่อตรวจหลังอัปโหลด

## Well-Architected Analysis
### 1.Operational Excellence
ข้อดี
- Auto Scaling ช่วยปรับขนาดระบบอัตโนมัติ

- เมื่อเก็บข้อมูลมาสามารถปรับformatให้ถูกต้องได้ก่อนจัดเก็บ

ข้อเสีย
- ค่าใช้จ่ายด้านMonitoring และ Loggingอาจเพิ่มขึ้นมากหากระบบใหญ่ขึ้น
- การตั้งค่าautomationซับซ้อนในช่วงแรกอาจทำให้เกิดhuman errorทำให้ทราบสาเหตุได้อยากว่าเกิดจากอะไร

### 2.Security
ข้อดี
- สามารถดึงข้อมูลได้เฉพาะที่ต้องการเท่านั้น(Least Privilege)
- การตรวจเช็คระบุผู้ใช้ได้

ข้อเสีย
- ถ้าขอหรือเรียกใช้ไม่ครบก็ต้องขอใหม่เรียกอีกรอบ
- การกำหนด Policy ซับซ้อน อาจผิดพลาดทำให้สิทธิ์กว้างเกินไป

### 3.Reliability
ข้อดี
- เก็บสำรองข้อมูลในs3 ไม่ต้องกังวลเรื่องข้อมูลสูญหายเพราะเราจะมีข้อมูลสำรองเสมอ
- มีAuto Scaling ปรับจำนวนเครื่องอัตโนมัติเพื่อรองรับโหลดที่มากขึ้น

ข้อเสีย
- การทำDR(Disaster Recovery)หรือการฟื้นฟูระบบอาจใช้เวลาและค่าใช้จ่ายสูงขึ้น
- ยิ่งมีการสำรองข้อมูลหลายregionค่าใช้จ่ายก็ยิ่งสูงขึ้น

### 4.Performance Efficiency
ข้อดี
- แยกการจัดเก็บข้อมูลได้ เช่น ถ้าเก็บเป็นmeta dataจะเก็บในDynamo DBแต่ถ้าเป็นไฟล์อื่นๆด้วย เช่น ไฟล์เสียง จะเก็บในs3
- ใช้ Automation เช่น Lambdaเพื่อลดhuman error

ข้อเสีย
- การใช้บริการขั้นสูง เช่น GPU instance(งานวิเคราะห์เสียงขั้นสูง)มีค่าใช้จ่ายสูง
- การเพิ่มประสิทธิภาพการทำงานที่มากเกินบางครั้งทำให้ซับซ้อนและอาจจะไม่ได้ใช้จริงทุกหน้าที่

### 5.Cost Optimization
ข้อดี
- จ่ายตามการใช้งานจริง (Pay-as-you-go)
- ไม่ต้องลงทุนซื้อฮาร์ดแวร์เอง

ข้อเสีย
- การเพิ่มประสิทธิ์ภาพค่าใช้จ่ายต้องใช้ความรู้และเวลาค่อนข้างมาก
- ไม่ได้monitorค่าใช้จ่ายอย่างใกล้ชิดอาจบานปลายโดยไม่รู้ตัว

### 6.Sustainability
ข้อดี
- ไม่ต้องลงทุนซื้อฮาร์ดแวร์ เพราะทุกอย่างจัดเก็บบนระบบcloud
- AWS ใช้พลังงานหมุนเวียนและมีการจัดการ Data Center ที่ประหยัดพลังงาน

ข้อเสีย
- ยิ่งระบบใช้resourceมาก ก็ยังคงใช้พลังงานสูง
- ถ้าออกแบบระบบไม่ดี เช่น เก็บข้อมูลที่ไม่จำเป็นไว้จำนวนมาก ทำให้สิ้นเปลืองพลังงานและstorageโดยไม่ก่อให้เกิดประโยชน์




## Development/Improvement Plan

### Checkpoint #1
System Architecture Design
- ออกแบบ Cloud Architecture Diagram (AWS-based) → S3 + DynamoDB + Lambda + API Gateway
- กำหนด Data Schema (metadata: Date, Device, Location, Species, Temp, Humidity ฯลฯ)

Data Storage & Access
- สร้าง Amazon S3 Bucket สำหรับเก็บไฟล์เสียง
- ตั้งโครงสร้างการเก็บข้อมูล เช่น project/date/device/file.wav
- สร้าง DynamoDB table สำหรับ metadata

API Development
- พัฒนา REST API เบื้องต้นผ่าน API Gateway + Lambda
- Endpoint หลัก:
- - /upload → upload metadata + save file to S3
- - /query → query metadata จาก DynamoDB

Prototype Testing
- ทดลอง upload ไฟล์เสียง + metadata เล็ก ๆ
- Query metadata ด้วย API

### Checkpoint #2
Data Standardization
- กำหนด Unified Metadata Schema
- เพิ่ม Lambda function สำหรับ validate ข้อมูลก่อนบันทึก (ตรวจ field: Date, Device, Location, Species ฯลฯ)

API Enhancement
- เพิ่ม API endpoint:
- - /search → ค้นหาตามเงื่อนไข (project, date range, location)
- - /download → ดาวน์โหลดไฟล์เสียงจาก S3

Search & Indexing
- ใช้ Amazon OpenSearch Service (Elasticsearch) เพื่อทำ full-text search/query ที่เร็วขึ้น

Access Control
- ใช้ Amazon Cognito สำหรับจัดการ user authentication (Researcher, Admin)

### Final
System Integration
- เชื่อมต่อ S3 + DynamoDB + OpenSearch + API Gateway + Lambda + Amplify ครบวงจร

Scalability & Performance
- เปิดใช้ DynamoDB Global Secondary Index (GSI) สำหรับ query หลายมิติ
- ใช้ CloudFront Caching สำหรับไฟล์เสียงที่ถูกเรียกบ่อย
- ทำ Load Testing กับ API (เช่น JMeter)

Security & Reliability
- ใช้ IAM Roles/Policies ควบคุมการเข้าถึง
- เปิด S3 Versioning และ DynamoDB Backup


## Success Criteria
### Operational Excellence
* มี Logging & Monitoring เช่น API logs, Error logs
* ใช้ระบบจัดการ Secret (เช่น AWS Secrets Manager) แทนการ Hardcode จะต้องไม่มี Secret ใน Source Code
### Security
* เข้ารหัสข้อมูลทั้งขณะพักและระหว่างส่ง
* ไม่มีผู้ใช้ที่มีสิทธิ์เกินความจำเป็น
### Reliability
* Uptime ≥ 99%
* ระบบสามารถ Recover จาก Failure ภายใน ≤ 5 นาที
### Performance Efficiency
* Query ข้อมูลจากหมวดหมู่เสียง ≤ 3 วินาที
* API Response Time เฉลี่ย ≤ 1 วินาที สำหรับ Query มาตรฐาน
### Cost Optimization
* ใช้ Auto Scaling เพื่อลด Cost ช่วงโหลดต่ำ
* มีการรายงานต้นทุนรายเดือนแบบอัตโนมัติ
### Sustainability
* รองรับการเพิ่มแหล่งข้อมูลใหม่โดยไม่ต้องแก้สถาปัตยกรรมหลัก
* ใช้ Serverless (เช่น AWS Lambda) หรือ Containerization แทนการใช้ VM ขนาดใหญ่