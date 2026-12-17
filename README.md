# เอกสารขาย ป. เจริญ — ตัวติดตั้งโปรแกรม

ที่นี่เก็บเฉพาะไฟล์ติดตั้งโปรแกรมเอกสารขายของ ป. เจริญวัสดุภัณฑ์ (Windows)

## ติดตั้งครั้งแรก

1. เปิดหน้า [Releases ล่าสุด](https://github.com/CLuang/pcharoen-docs-releases/releases/latest)
2. ดาวน์โหลดไฟล์ `PCharoen-Docs-Setup-x.y.z.exe`
3. ดับเบิลคลิกไฟล์ แล้วทำตามขั้นตอน
   - ถ้า Windows ขึ้นว่า "Windows protected your PC" ให้กด **More info** แล้วกด **Run anyway**

## อัปเดต

ไม่ต้องดาวน์โหลดเอง เมื่อมีเวอร์ชันใหม่ โปรแกรมจะถามเองหลังเปิดโปรแกรม กด **ติดตั้ง** ได้เลย
โปรแกรมจะสำรองข้อมูลให้ก่อนอัปเดตทุกครั้ง

---

This repository only holds the Windows installers. The source code is kept in a
separate private repository, whose release workflow publishes here. The installed
app checks this repository's Releases for updates, so it must stay **public**, and
the files attached to each release (`latest.yml`, the `.exe` and its `.blockmap`)
must not be renamed or removed.
