<img width="1385" height="1561" alt="DataAPI drawio (6)" src="https://github.com/user-attachments/assets/19b9a642-f217-4f06-b8fc-614b971141b5" />

### อธิบาย Architecture Diagrams

1. Dev ทำการ Push image Docker ไปเก็บไว้ยัง ECR และสร้าง ECS ให้ทำการ pull image นั้นมาใช้
2. ใช้ Cognito ในการ authentication User ที่เข้ามาใช้งาน มีการส่ง Token คืนมาที่ User และจะส่งแนบ Header เมื่อทำการเรียกใช้ API
3. ระบบ FROST-Server มี Lambda ทั้งหมด 2Function ได้แก่ CreateThings, QueryData ให้ User เรียกใช้ และใช้ระบบ MQTT ในการ ส่งข้อมูลละหว่าง Sensor ไปยัง FROST
4. ระบบ Geoserver มี Lambda ทั้งหมด 7Function ได้แก่ createDataset, createLayer, getDatasets, getFeatures, getLayersByDatasetID, insertFeatures, processCloudwatchLogs การใช้งาน เชื่อมต่อกับทาง Frontend ในการสร้าง
5. สามารถดึงข้อมูลจาก Database ของ Project ที่ต้องการ Pull ไปยัง Geoserver ได้

## Situation
* ระบบ FROST-Server มีการทำงานได้ จากการส่งข้อมูลจาก Sensor ผ่าน MQTT และสามารถดู ข้อมูลSensor ผ่าน หน้า Web ได้ ข้อมูลที่แสดงจะเป็นข้อมูลแบบ RealTime (Timeseries) แต่การจะเพิ่ม Things(Device)ใหม่นั้น จะต้องเข้าไปยัง FROST-Server โดยตรง ยังไม่สามารถสร้างได้ผ่านหน้า Web และยังไม่สามารถ ดูตาม User_id ได้
* ระบบ Geoserver ใช้ในการเก็บข้อมูลทั่วไปนอกเหนือจาก Sensor มีระบบ สร้าง Dataset, Layer, การดึงค่า Datasetและ Layer แสดงได้ แต่ยังไม่มีหน้า Web และยังไม่สามารถบันทึกและตรวจสอบ User_id ได้ อีกทั้ง ยังไม่สามารถ Pull Dataจาก Project ที่ต้องการมาใช้งานได้
* ระบบ N' Sound ปัญหาที่พบในการหน้านี้ เนื่องจากระบบเก่า ไม่สามารถใช้งานได้ จึงมีการนำระบบกลับมา ปรับปรุงให้กลับมาใช้งานได้อีกครั้ง
* ยังไม่ได้นําข้อมูลของ BirdMicIoT เข้ามาในระบบ

ปัญหาหลักที่พบคือ ระบบโดยรวมใกล้จะเสร็จแล้ว แต่ยังไม่สามารถระบบตัวผู้ใช้ได้ ว่าคนที่สร้างนั้น user_id ใด จึงไม่สามารถที่จะบันทึกไปยัง Geoserver และ ระบุตัวตนใน FROST-Server ได้ จึงได้มีการนำ Cognito มาปรับปรุงใช้กับระบบในการ authentication User และเพิ่มความปลอดภัยให้กับระบบอีกด้วย

## Task
1. สร้าง Lambda Function สำหรับ CreateThings เพื่อให้ User สามารถ เพิ่ม Things(Device) ได้ง่ายผ่านหน้า Web
2. สร้าง Cognito ใช้ในการ authentication User และเพิ่มความปลอดภัยให้แก่หน้า Web
3. สร้าง หน้า Frontend สำหรับระบบ (หน้า CreateThings, หน้า Geoserver, หน้า CreateDataset, หน้า CreateLayer)
4. สร้าง Lambda Function สำหรับ N' Sound (จำลองอีกระบบที่ต้องการมาใช้)
5. สร้าง RDS สำหรับ เก็บข้อมูล N' Sound (จำลองอีกระบบที่ต้องการมาใช้)
6. สร้างเส้นทางสําหรับดึงข้อมูลจาก BirdMicIoT มาเข้าในระบบของ DataAPI
7. ทดสอบการใช้งาน ระบบ

## Action
* Lambda Function สำหรับ CreateThings เพื่อให้ User สามารถ เพิ่ม Things(Device) ได้ง่ายผ่านหน้า Web โดยสร้างสร้าง Lambda เพิ่มขึ้นมา ใส่ endpoint ของ FROST_Server ไปเพื่อให้ Lambda สามารถเชื่อมต่อได้ และ ใช้ Node.js
* สร้าง Cognito ใช้ในการ authentication User และเพิ่มความปลอดภัยให้แก่หน้า Web โดยสร้าง User Pool และ User Client จากนั้นเชื่อมต่อกับ API Gateway ให้แนบ Token มาด้วย และการนำ AuthProvider มาคลุมระบบ Frontend เพื่อเพิ่มความปลอดภัยคือ หากไม่ได้login จะไม่สามาระเข้าระบบได้ ไม่สามารถเรียกใช้ API ได้
* สร้างหน้า Frontend ของระบบ โดยมีการนำ Cognito มาปรับใช้ มีการส่งค่า Token แนบไปด้วย เมื่อเรียก API และสร้างหน้า หน้า CreateThings, หน้า Geoserver, หน้า CreateDataset, หน้า CreateLayer ขึ้นมา มีการส่ง user_id เข้าไปด้วย ที่ได้จาก Cognito เพื่อให้สามารถระบุตัวตนได้ว่าใครคนสร้าง
* การทดสอบของระบบจะทำโดยการทดสอบการทำงานตั้งแต่ต้นและ Flow ตามการทำงานของระบบ โดยมีดังนี้
* ศึกษาการทำงานของน้องซาวระบบเก่า และ ทำจำลองใหม่ในระบบAWS โดยใช้ gg sheet -> RDS(ข้อมูลที่ผู้ใช้ส่งมา) ,S3(ไฟล์เสียง) , App Script -> Lambda  
* สร้าง Glue ETL Job สําหรับดึงข้อมูลจาก BirdMic

| การทดสอบ  | ผลการทดสอบ |
| ------------- | ------------- |
| การเข้าสู่ระบบ Login ด้วย Cognito  | -  |
| การเข้าหน้า Web หาก Login แล้ว  | -  |
| การเข้าหน้า Web หากยังไม่ Login   | -  |
| ทดสอบ CreateThing ผ่านหน้า Web  | -  |
| ทดสอบ QueryDataของ Sensor  | -  |
| ทดสอบ CreateDataset ผ่านหน้า Web  | -  |
| ทดสอบ CreateLayer ผ่านหน้า Web  | -  |
| ทดสอบ QueryDataของ Geoserver  | -  |
| ทดสอบ ดึงข้อมูล BirdMicIoT ด้วย Glue ETL Job | -  |
| ทดสอบ ตรวจสอบว่าข้อมูลที่เข้ามาจาก BirdMic เข้ามาครบหรือไม่  | -  |
| ทดสอบ Line ChatBot N' Sound  | -  |


## Result
| การทดสอบ  | ผลการทดสอบ |
| ------------- | ------------- |
| การเข้าสู่ระบบ Login ด้วย Cognito  | ระบบสามารถ Login ผ่าน Cognito ได้ปกติ  |
| การเข้าหน้า Web หาก Login แล้ว  | เมื่อ Login แล้วสามารถเข้าใช้งานหน้า Web ได้ปกติ  |
| การเข้าหน้า Web หากยังไม่ Login   | ไม่สามารถเข้าหน้า Web หลักได้ และจะเด้งมาหน้า Login  |
| ทดสอบ CreateThing ผ่านหน้า Web  | สามารถสร้างThing ได้  |
| ทดสอบ QueryDataของ Sensor  | สามารถดึงข้อมูลของ Sensor ที่บุลคลนั้นสร้างได้ และดูข้อมูลแบบ RealTime (Timeseries) ได้  |
| ทดสอบ CreateDataset ผ่านหน้า Web  | สามารถสร้างDatasetได้  |
| ทดสอบ CreateLayer ผ่านหน้า Web  | สามารถสร้างLayerได้  |
| ทดสอบ ดึงข้อมูล BirdMicIoT ด้วย Glue ETL Job | สามารถดึงและนํามา intregate กับระบบของเราได้ |
| ทดสอบ ตรวจสอบว่าข้อมูลที่เข้ามาจาก BirdMic เข้ามาครบหรือไม่  | ข้อมูลเข้ามาครบทุก record |
| ทดสอบ QueryDataของ Geoserver  | สามารถดึงข้อมูลของ Dataset ได้  |
| ทดสอบ Line ChatBot N' Sound  | ผู้ใช้สามารถกรอกแบบฟอร์มผ่านไลน์แชทบอทและข้อมูลถูกบันทึกลงฐานข้อมูลได้ |

ผลที่ได้คือ ระบบมีการยืนยันตัวตนด้วย Cognito และมีการป้องกันหน้า Web ให้มีความปลอดภัยยิ่งขึ้น จากการส่ง Token ยืนยัน ในส่วนของ Sensor(FROST-Server) สามารถสร้าง Things(Device) และดูข้อมูลได้ สามารถนําข้อมูลจากโปรเจคอื่น ๆ เข้ามาในระบบได้