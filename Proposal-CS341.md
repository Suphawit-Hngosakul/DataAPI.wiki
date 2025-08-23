# Problem Statement

ในปัจจุบัน ข้อมูลงานวิจัยต่าง ๆ ของมหาวิทยาลัยหลายโครงการถูกจัดเก็บแบบกระจัดกระจายอยู่ในรูปแบบที่หลากหลาย ทั้ง Google Sheets, ไฟล์ Excel, หรือฐานข้อมูลเฉพาะของแต่ละ Project ทำให้เกิดความท้าทายในการค้นหา, เข้าถึง, และนำข้อมูลไปใช้ประโยชน์ต่อยอดร่วมกัน
โครงการ DataApi จึงถูกสร้างขึ้นเพื่อแก้ไขปัญหานี้ โดยมีเป้าหมายหลักในการรวบรวมข้อมูลงานวิจัยที่แตกต่างกันจากหลายแหล่ง มาจัดเก็บไว้ในที่เดียวในรูปแบบที่พร้อมใช้งาน โดยเฉพาะอย่างยิ่งข้อมูลจากProjectการบันทึกเสียงต่าง ๆ ทุกข้อมูลจะถูกรวมเข้าด้วยกันอย่างเป็นหมวดหมู่ ทำให้ง่ายต่อการสืบค้นและนำไปวิเคราะห์ในมุมมองที่กว้างขึ้นต่อไป

ผู้ใช้และผู้มีส่วนเกี่ยวข้อง (Stakeholders)
- นักวิจัย : ผู้สร้างและนำเข้าข้อมูลจากโครงการวิจัยต่าง ๆ
- อาจารย์/นักวิชาการ : ผู้ที่ต้องการใช้ข้อมูลเพื่อการวิเคราะห์และอ้างอิงในการทำงานวิจัย
- นักศึกษา : ผู้ที่อาจเข้ามาใช้งานข้อมูลเพื่อทำวิจัย หรือนำไปใช้ในโครงการวิชาเรียน	

# Objectivets 

สร้างต้นแบบแพลตฟอร์มศูนย์กลางสำหรับรวบรวมข้อมูลเสียงงานวิจัยจากหลายแหล่งมาเก็บในที่เดียว
พัฒนาระบบที่สามารถจัดรูปแบบข้อมูล (Data Standardization) เพื่อให้ข้อมูลจากหลายโครงการมีมาตรฐานเดียวกันและพร้อมใช้งาน
ออกแบบอินเทอร์เฟซที่ใช้งานง่าย ช่วยให้นักวิจัยสามารถค้นหาและเข้าถึงข้อมูลได้สะดวก
ลดความซ้ำซ้อนในการจัดเก็บข้อมูล และเพิ่มความน่าเชื่อถือในการเข้าถึงข้อมูล
ส่งเสริมการนำข้อมูลที่มีอยู่ไปใช้ซ้ำ (Data Reusability) เพื่อรองรับการทำวิจัยใหม่และการพัฒนาองค์ความรู้ต่อยอด



# Data Sources

N'Sound
https://docs.google.com/spreadsheets/d/1L5WGaMN_Ox_-9_wXpjDoLxPWWqZjKcXDKEf4MP5CyHU/edit?usp=sharing

Bird IOT
https://wy0vrlpu67.execute-api.us-east-1.amazonaws.com/data?mode=latest

Noise station demo
https://github.com/tonkitcstu/noise-station-demo

Sound box
https://drive.google.com/drive/folders/16hReCf-G9NB0tAwM1YiPDjxJkNROdYJF

# 5V Snapshot Analysis

Volume	จะต้องมีการเก็บไฟล์เสียงซึ่งมีขนาดใหญ่กว่าไฟล์ 
text ทั่วไป
Velocity  	ข้อมูลมีการส่งเข้ามาเรื่อย ๆ จาก อุปกรณ์ IoT
Variety      	มีProjectที่จะเข้าร่วมอย่างน้อย 4 Project(ณ ตอนนี้) 
ซึ่งแต่ละProjectมีวิธีการเก็บข้อมูลไม่เหมือนกัน บาง
Projectใช้ Google sheet บางProjectใช้ excel หรือมี 
database ของตัวเอง
Veracity  	ต้องมี data validation เช่น ตรวจสอบว่าไฟล์เสียงไม่
เสีย, metadata มี field สำคัญครบ
Value         นักวิจัยสามารถใช้ข้อมูลที่รวมศูนย์ไปทำ งานวิจัยเชิง
วิทยาศาสตร์, การอนุรักษ์ป่า, การวิเคราะห์สิ่งแวดล้อม
, AI/ML ด้านเสียง

# Initial Planning

## Checkpoint #1
Data Ingestion
- เชื่อมต่อกับแหล่งข้อมูลที่เป็น Google Sheets (N’Sound) และ Noise Station demo
- เขียนสคริปต์เบื้องต้นเพื่อดึงไฟล์เสียง + metadata จาก Bird IoT (API)

Data Storage
- เก็บ metadata ไว้ในฐานข้อมูลเบื้องต้น เช่น SQLite หรือ PostgreSQL
- เก็บไฟล์เสียงบน Cloud Storage (เช่น S3 bucket)

Data Tranformation
- เริ่มต้นสร้าง data schema สำหรับ metadata (เช่น Date, Device, Location, Species, Temp, Humidity ฯลฯ)
- เขียน script ทำ Data Cleaning เบื้องต้น เช่น จัด format เวลา, ตรวจสอบค่าที่หายไป

Data Serving
- ทำ dashboard prototype ง่าย ๆ (เช่น Google Data Studio หรือ Grafana)

Data Governance
- กำหนดสิทธิ์การเข้าถึง (role: researcher, admin)
- ระบุ standard naming convention สำหรับไฟล์และmetadata

## Checkpoint #2

Data Ingestion
- เพิ่ม ingestion จาก Sound box 
- ทำ pipeline กึ่งอัตโนมัติ (ใช้ Airflow หรือ cron jobs)

Data Storage
- ย้าย metadata เข้าสู่ database กลาง (เช่น PostgreSQL หรือ DynamoDB)
- ปรับโครงสร้างการเก็บไฟล์เสียงให้เป็น folder structure ตามโครงการ/วันที่

Data Tranformation
- สร้าง standardized schema ที่รวมทุกProjectเข้าด้วยกัน
- ทำ validation rule (ไฟล์เสียงต้องเปิดได้, metadata ต้องมี field ที่จำเป็นครบ)

Data Serving
- สร้าง API เบื้องต้นเพื่อ query ข้อมูล metadata
- ปรับปรุง dashboard ให้มี filter ตาม project, date, location

Data Governance
- กำหนด Data Retention Policy (เช่น เก็บ raw data ไว้ 5 ปี)
- ทำ audit log เบื้องต้น (ใครเข้าถึงข้อมูลบ้าง)

## Checkpoint #3

Data Ingestion
- ทำ automation เต็มรูปแบบ (เช่น ใช้ Airflow schedule + auto download)
- รองรับการ push data จาก IoT device โดยตรงเข้าสู่ระบบ

Data Storage
- ย้าย storage ไปยัง Cloud Data Lake (เช่น AWS S3 + Glue Catalog)
- Metadata บริหารจัดการผ่าน Lambda

Data Tranformation
- ทำ standardized ETL pipeline (Extract → Validate → Transform → Load)
- รองรับ variety ของ format (CSV, Excel, JSON, WAV, MP3)

Data Serving
- จัดทำ portal prototype ที่นักวิจัยเข้ามาค้นหา/ดาวน์โหลดข้อมูลเองได้
- API รองรับการเชื่อมกับระบบภายนอก (เช่น ML model สำหรับเสียง)

Data Governance
- จัดทำนโยบายการจัดการสิทธิ์ละเอียดขึ้น (Project-based Access)
- เพิ่มระบบ Data Quality Check อัตโนมัติ

## Final

Data Ingestion
- รองรับ ingestion แบบ real-time สำหรับ IoT streaming
- มี queue system (เช่น Kafka, Kinesis)

Data Storage
- ระบบ Data Lake + Data Warehouse สำหรับงานวิเคราะห์ขั้นสูง
- Backup และ Disaster Recovery ครบถ้วน

Data Tranformation
- สร้าง standardized dataset ที่พร้อมสำหรับงาน ML/AI
- Data catalog พร้อม metadata documentation

Data Serving
- User portal ที่เสถียร ใช้งานจริง
- API พร้อม documentation สำหรับนักวิจัยภายนอก

Data Governance
- ระบบ role-based access control (RBAC) สมบูรณ์
- ทำ compliance (GDPR/PDPA) สำหรับข้อมูลที่อาจมีผู้ใช้เกี่ยวข้อง
- Monitoring & Alerting สำหรับ data pipeline


# Suscees Criteria

### Data Ingestion 
- ดึงข้อมูลจาก ทุกแหล่งที่กำหนด (N’Sound, Bird IoT, Noise Station, Noise Station 2) ได้สำเร็จอย่างน้อย 90% ของ dataset
- รองรับทั้งข้อมูล ไฟล์เสียง และ metadata โดยไม่เกิดความเสียหายของไฟล์
### Data Storage
- มี ระบบเก็บข้อมูลเสียงและ metadata แบบรวมศูนย์ ที่ค้นหาได้
- Storage สามารถรองรับข้อมูลเสียง ≥ 1 TB และขยายเพิ่มได้โดยไม่กระทบระบบ
### Data Transformation & Standardization
- มี data schema กลาง ที่เชื่อมข้อมูลจากทุกProjectได้
- Validation ตรวจสอบว่า metadata field สำคัญ (เช่น Date, Device, Location) ครบ ≥ 95%
### Data Serving 
- นักวิจัยสามารถค้นหาข้อมูลจาก web portal / dashboard / API ได้ภายใน ≤ 5 วินาทีต่อ query
- มีอย่างน้อย 3 งานวิจัยหรือผู้ใช้จริง ทดลองใช้ระบบและยืนยันว่าค้นหา/ดาวน์โหลดข้อมูลได้สะดวก
### Data Governance & Reliability
- มีระบบสิทธิ์การเข้าถึง (Role-based access) ทำงานได้ครบ 100%
- ระบบมี uptime ≥ 99% ในช่วงทดสอบ
- มี audit log และ data quality check ใช้งานจริง
### Value / Impact
- นักวิจัยสามารถนำข้อมูลที่รวมศูนย์ไปใช้ ทำการวิเคราะห์ใหม่หรือ ML model ได้สำเร็จ อย่างน้อย 1 use case
- ลดเวลาในการค้นหาข้อมูลจากหลายProjectลงอย่างน้อย 50% เมื่อเทียบกับการค้นหาแบบเดิม
