# สิ่งที่ต้องการ

- node

# 🧩 1. เปิดใช้งาน IIS (Internet Information Services)

## ขั้นตอนเปิด IIS บน Windows 10 / 11

1. เปิด **Control Panel** → ไปที่  
   **Programs → Programs and Features**
2. คลิก **Turn Windows features on or off**
3. ติ๊กเปิด

   - ✅ **Internet Information Services**
   - ✅ **Web Management Tools**
   - ✅ **World Wide Web Services**
     - Application Development Features
       - ASP.NET (ทั้ง 3.x และ 4.x)
     - Common HTTP Features
       - Static Content
       - Default Document
       - HTTP Errors

4. กด **OK** และรอให้ระบบติดตั้งเสร็จ
5. ทดสอบโดยเปิดเบราว์เซอร์ http://localhost
6. ถ้าเห็นหน้า “**IIS Windows**” แสดงว่าใช้งานได้แล้ว ✅

# 🧩 2. สร้าง Virtual directory สำหรับเปิดทดสอบ http://localhost/demo-react

- เปิด "Internet Information Services (IIS) Manager"
- สร้าง folder "D:/iis/demo-react"
- Sites -> คลิ๊กขวา "Default Web Site" -> เลือก "Add Virtual Directory..."
- กำหนดค่า
  - Alias: demo-react
  - Physical path: D:/iis/demo-react
- Sites -> "Default Web Site" -> คลิ๊กขวา demo-react -> เลือก "Convert to Application"

# 🧩 3. build + วางไฟล์ใน folder iis Virtual directory demo-react + web.config

- cd demo-react
- npm i
- npm run build
- copy file ใน dist ไปวางไว้ใน "D:/iis/demo-react"
- copy file web.config ไปวางไว้ใน "D:/iis/demo-react" // ส่วนนี้ไม่มีก็ได้ แต่หากต้องการ config ภายหลังสามารถเพิ่มได้

\*\* หากต้องการใช้คำสั่ง rewrite (tag rewrite ใน web.config) ต้องติดตั้ง https://www.iis.net/downloads/microsoft/url-rewrite เพิ่ม (มีโหลดใน web.config แบบที่ 2)
