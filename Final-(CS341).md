<img width="1200" height="1000" alt="Final DataAPI drawio" src="https://github.com/user-attachments/assets/73b20f84-9ab9-4910-ba66-0cf7aab9f62e" />

# Overall Pipline

## (A) Data Ingestion จาก Sensor → MQTT Broker → FROST Server
1. อุปกรณ์ Sensor ส่งข้อมูลผ่าน MQTT ไปยัง Topic ที่กำหนด
2. FROST Server (รันบน ECS Fargate) ทำหน้าที่รับ, validate และบันทึกข้อมูล IoT
3. FROST Server บันทึกข้อมูลลง RDS

เหตุผลของการออกแบบ
* ECS Fargate ไม่ต้องดูแลเซิร์ฟเวอร์ ลดภาระการ manage
* MQTT ช่วยรับข้อมูล real-time
* FROST Server รองรับมาตรฐาน SensorThings API

## (B) Data Ingestion จาก User อัพโหลดจากหน้า Front End → API Gateway → GeoServer
1. Web App เรียก API Gateway
2. API Gateway → Lambda 
3. Lambda ทําการ transform ข้อมูล(JSON) ให้อยู่ในรูปแบบที่ GeoServer รองรับ(XML) และส่งไปให้ GeoServer
3. GeoServer (รันบน ECS Fargate) ทำหน้าที่รับ, validate และบันทึกข้อมูล
4. GeoServer บันทึกข้อมูลลง RDS

 เหตุผลของการออกแบบ
* ECS Fargate ไม่ต้องดูแลเซิร์ฟเวอร์ ลดภาระการ manage
* GeoServer รองรับมาตรฐาน OGC (WMS, WFS, WCS)
* GeoServer เหมาะสำหรับข้อมูล geospatial layers

## (C) Data Ingestion จากโปรเจค BirdMicIoT S3 Bucket → Glue ETL → RDS, GeoServer
1. Glue อ่าน raw data จาก S3 (DynamoDB export)
2. Transform และ load เข้า RDS/PostGIS
3. สร้าง Entry ใน GeoServer เพื่อให้สามารถนําไปแสดงในหน้า Front End ได้

เหตุผลของการออกแบบ
* ลดความซับซ้อนของการจัดการ data schema
* Glue PySpark เหมาะกับข้อมูลที่มีจํานวนมาก

# Lessons Learned
### ด้านเทคนิค
* การทำงานกับ ECS Fargate ต้องออกแบบ networking และ security groups ให้ดี
* Glue ETL แม้จะเร็ว แต่ถ้า schema ผิดเพียงเล็กน้อย job จะ fail ต้องเช็ค scehma บ่อย ๆ
* การใช้ API Gateway + Cognito ลด logic ฝั่ง backend มาก แต่ต้องเข้าใจ flow token ดี ๆ
* FROST กับ GeoServer ควรแยก ECS กัน จะได้ scale ตาม workload เฉพาะด้าน

### ด้านการทํางานเป็นทีม 
* การแบ่งงานแบบแยก frontend / backend / data pipeline ทำให้งานจบเร็วขึ้น
* การจัดประชุมสั้น ๆ ทุกวันช่วยให้ทุกคนเข้าใจงานกัน

# Impact

* รองรับการเก็บข้อมูล sensor real-time และ historical
* AWS ช่วยให้ระบบ scale ได้อัตโนมัติ รองรับเซนเซอร์เพิ่มได้ไม่จำกัด
* มีระบบ authentication และ authorization ให้
* รองรับมาตรฐาน OGC ทำให้ข้อมูลที่มาจากหลายๆแหล่งมี schema เดียวกัน นําไปใช้งานต่อได้ง่าย

# Next Steps
* ทำ CI/CD (GitHub Actions + CodePipeline)
* เพิ่ม Autoscaling สำหรับ ECS ตามโหลดเพื่อเพิ่ม reliability
* มีการนํา cache มาใช้ เช่น redis เพื่อลด response time 
* ทําให้ระบบรองรับข้อมูลได้หลากหลายมากกว่านี้