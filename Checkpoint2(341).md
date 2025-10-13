<img width="1200" height="800" alt="DataAPI drawio_2" src="https://github.com/user-attachments/assets/d44806ab-49ac-4043-af3b-c023e871ca10" />

# Workflow
ในส่วน lambda pull data
- สร้าง thing 
- สร้าง sensor
- สร้าง ObservedProperty
- สร้าง Datastream โดยยึดจาก thing  sensor ObservedProperty ก่อนหน้า
- เช็ค FeatureOfInterest  ถ้าเคยมีใช้อันที่เคยมี
- สร้าง Observation  ที่เชื่อม Datastreamและ FeatureOfInterest ที่ถูกต้อง
# Challengs 
- โครงสร้างข้อมูลไม่สอดคล้องกัน ข้อมูลจากหลายแหล่งมี schema และชนิดข้อมูลที่แตกต่างกัน เช่น บางชุดข้อมูลอยู่ในรูปแบบ CSV, JSON หรือ GeoJSON ทำให้ไม่สามารถส่งเข้าระบบ FROST-Server ได้โดยตรง 
- ข้อมูลบางชุดไม่มีพิกัด หรือมีในรูปแบบที่ไม่ถูกต้อง (เช่น ใช้ UTM แทน Lat/Long) ทำให้
# Solution
- ต้องมีการเขียนสคริปต์แปลงข้อมูลให้สอดคล้องกับโครงสร้างของ SensorThings API (เช่น การจัดรูปแบบ Thing, Datastream, Observation, FeatureOfInterest)
- ต้องมีขั้นตอนการแปลงพิกัดเพิ่มเติมก่อนบันทึกเข้า FROST-Server
# แผนดําเนินการขั้นต่อไป
- นําตําแหน่งของข้อมูลไปแสดงบนแผนที่ในหน้า Front end
- ทํา dash board สําหรับแสดงค่าต่างๆ