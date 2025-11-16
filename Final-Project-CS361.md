<img width="1385" height="1561" alt="DataAPI drawio (6)" src="https://github.com/user-attachments/assets/19b9a642-f217-4f06-b8fc-614b971141b5" />

### อธิบาย Architecture Diagrams

1. Dev ทำการ Push image Docker ไปเก็บไว้ยัง ECR และสร้าง ECS ให้ทำการ pull image นั้นมาใช้
2. ใช้ Cognito ในการ authentication User ที่เข้ามาใช้งาน มีการส่ง Token คืนมาที่ User และจะส่งแนบ Header เมื่อทำการเรียกใช้ API
3. ระบบ FROST-Server มี Lambda ทั้งหมด 2Function ได้แก่ CreateThings, QueryData ให้ User เรียกใช้ และใช้ระบบ MQTT ในการ ส่งข้อมูลละหว่าง Sensor ไปยัง FROST
4. ระบบ Geoserver มี Lambda ทั้งหมด 7Function ได้แก่ createDataset, createLayer, getDatasets, getFeatures, getLayersByDatasetID, insertFeatures, processCloudwatchLogs การใช้งาน เชื่อมต่อกับทาง Frontend ในการสร้าง
5. สามารถดึงข้อมูลจาก Database ของ Project ที่ต้องการ Pull ไปยัง Geoserver ได้

