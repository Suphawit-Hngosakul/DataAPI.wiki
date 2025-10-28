<img width="1270" height="1431" alt="DataAPI drawio (4)" src="https://github.com/user-attachments/assets/ce2d8a92-6879-44b5-add2-0057dd907613" />
อธิบาย

1. Developer ทำการ Push image Docker ของตัว FROST-SERVER และ Geo-Server จาก เครื่องของ Developer ไปยัง ECR AWS เพื่อเก็บ image Docker

2. สร้าง ECS ให้ใช้ ECR ที่ ใส่ไว้ และทำการ Deploy เป็น Fargate และใช้ให้อ่าน .env ที่เก็บไว้ใน S3

3. FROST-SERVER เปิด PORT:1883 คือ MQTT เพื่อรับค่าจาก Sensor

4. สร้าง Lambda Query ข้อมูลจาก FROST-SERVER, และ Lambda Query/Update ของ Geo-Server

***
5. สร้าง API Gateway เพื่อให้เรียกใช้ API ได้

## Situation
ทางฝั่ง Cognito ได้มีการสร้างหน้าLog-inในการเข้าใช้ ซึ่งจะเข้าได้เฉพาะสมาชิกในโปรเจค และ ในcheckpoint1 เราได้มีการใช้ Forest-Server ผิดวัตถุประสงค์ คือ ไม่ได้ใช้ตามหลัก Geoserver sensor thing  จึงได้มีการมาใช้Forest-Server ร่วมกับ Geoserver ซึ่งมีความยืดหยุ่นในการเก็บข้อมูลมากกว่า เพราะเก็บได้ทั้งข้อมูลทั่วไป และข้อมูลบนอุปกรณ์IOT

## Task
1.ลองทดสอบ Cognito ก่อนมาใช้งานจริง

2.ปรับปรุง Frost-Server ให้เหมาะสมกับการใช้งาน

3.การปรับปรุงให้ Frost-Server สามารถรับค่าจาก Sensor ได้

4.คิด Schema ของ Geo Server เพื่อนำมาใช้ 

5.การ Deploy Geo Server ไปยัง AWS

6.ปรับ Geo Server ให้สามารถรับข้อมูลได้

7.ดึงข้อมูลออกมาจาก Frost-server และ Geo Server


## Action
ปรับแก้ FROST-Server ให้ใช้สําหรับอุปกรณ์เซนเซอร์ ตามหลัก OGC Sensor Things โดยใช้ MQTT PORT:1883 ของ FROST-Server เป็นเส้นทางในการรับข้อมูล

สร้าง geoserver สําหรับรับข้อมูลจากแหล่งอื่น ๆ ที่ไม่ใช่เซนเซอร์ 

ออกแบบ schema กลางที่จะต้องรองรับข้อมูลจากหลาย ๆ แหล่งและมี schema ไม่เหมือนกัน โดยใช้ PostgreSQL และ PostGIS

สร้าง lambda function สําหรับ insert/query จาก  geoserver และ FROST-Server

และได้มีการใช้ Cognito ในการจำแนกผู้เข้าใช้งานเฉพาะผู้ที่มีรายชื่อใน Cognito Groups เท่านั้น


## Result
จากการดำเนินงานใน Checkpoint 2 ทีมสามารถปรับระบบให้ใช้งานได้ตามวัตถุประสงค์ โดยแยกหน้าที่ของ FROST-Server สำหรับรับข้อมูลจากอุปกรณ์ IoT ผ่าน MQTT และใช้ GeoServer สำหรับจัดเก็บข้อมูลทั่วไปที่ไม่ใช่จากเซนเซอร์ได้สำเร็จ ระบบใหม่มีความยืดหยุ่นมากขึ้นในการจัดเก็บและเรียกใช้ข้อมูลจากหลายแหล่ง ลดข้อจำกัดที่พบใน FROST-Server เดิม และสามารถดึงข้อมูลจากทั้งสองระบบมาใช้ร่วมกันผ่าน Lambda Function ได้อย่างมีประสิทธิภาพ พร้อมทั้งเพิ่มความปลอดภัยด้วยการควบคุมสิทธิ์ผู้ใช้งานผ่าน Cognito Groups ซึ่งช่วยลดข้อผิดพลาดในการเข้าถึงและป้องกันการใช้ระบบโดยผู้ที่ไม่ได้รับอนุญาต