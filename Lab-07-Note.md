เก็บ View ของ xml ที่สร้างใหม่ใน adapter (class ที่สร้างขึ้นใหม่)
จัด Layout ของ RecyclerView ได้ใน .setLayoutManager

ทำ adapter จับ xml ใหม่ กับ data เอามาใส่ ใน xml ใหม่ (เช่นรูป ก็เอามาจับกับ id ใน xml ใหม่) ทำเสร็จก็ไปเขียน main_activity เพื่อเอา adapter (RecycleView) มาใช้กับ xml หลักของเรา (match กับ id ใน xml หลัก)

ใช้ glide เพื่อใส่ url แล้วจะไปดึงรูปมาแสดง

ใช้ Retrofit ช่วยดึงข้อมูลจาก JSON โดยใช้การสร้าง class ช่วยเพื่อมาจับกับตัวข้อมูลของ JSON
เราสร้าง xml สำหรับ 1 post เพื่อที่จะเอามาใช้ใน recyclerview โดยเมื่อรวม ๆ กันหลาย ๆ post เราก็จะนำก้อนนี้ไป match กับ id ในหน้า main activity xml สำหรับการจัดการในตัว recyclerview เช่นการแสดงหลาย ๆ post จะใช้ adapter ในการจัดการ เป็นตัวกลางระหว่างสองอัน

oncreateviewholder ใน adapter จะทำงานเมื่อต้องเรียกข้อมูลใหม่ เช่นมีการเลื่อนจอไปทำให้ต้องโหลด post เพิ่ม เช่นเดียวกับ position ที่จะเลื่อนไปเรื่อย ๆ แต่หากไม่ได้มีการเลื่อนจอไป หรือไม่ต้องโหลดเพิ่ม position จะวิ่งไปถึงตำแหน่งที่จำเป็นเท่านั้น