<img width="824" height="1011" alt="Untitled Diagram-Copy of Page-1 drawio" src="https://github.com/user-attachments/assets/2d1e9614-8bff-4f13-854c-a2b369c06706" />
ระบุ อย่างน้อย 6 endpoints (ตัวอย่าง)
1,/api/v1/queue-tickets,POST,รับคิว (Queue),หากร้านอาหารไม่รับคิว (เช่น ร้านไม่ยุ่ง) ให้ตอบกลับ 409 Conflict
2,/api/v1/queue-tickets/{id},GET,คิว,ตรวจสอบสถานะคิวปัจจุบันของผู้ใช้
3,/api/v1/tables,GET,โต๊ะ,(พนักงานเท่านั้น) ดึงสถานะโต๊ะทั้งหมด เพื่อจัดลูกค้าเข้าโต๊ะ
4,/api/v1/orders,POST,สั่งอาหาร (Order),ต้องรับ table_id และ user_id หากโต๊ะไม่ว่าง/ไม่มีอยู่จริง ให้ตอบกลับ 400 Bad Request
5,/api/v1/orders/{id}/items,POST,สั่งอาหาร (Add Items),เพิ่มหรือแก้ไขรายการอาหารใน Order ที่เปิดอยู่
6,/api/v1/payments,POST,ชำระเงิน (Payment),ต้องรับ X-Idempotency-Key ใน Header
1. Request Structure
Header (Auth),Authorization,Bearer <JWT_Token>,ยืนยันตัวตนลูกค้า/ระบบ
Header (Idempotency),X-Idempotency-Key,b8a7c6d5-a4b3...,Required! ต้องเป็น Unique ID สำหรับทุกคำขอ
Body,order_id,1234,
Body,payment_method,"PromptPay" / "CreditCard",
Body,amount,750.00,ต้องตรงกับยอดรวม Order

2. Idempotency Rule
Rule: Server จะทำการประมวลผลคำขอ POST /payments เพียงครั้งเดียวสำหรับ X-Idempotency-Key หนึ่งชุด
Success Response (Key ซ้ำ): หาก Key นี้เคยถูกประมวลผลสำเร็จไปแล้ว Server จะไม่ทำซ้ำ แต่จะส่ง Response เดิม (201/200) กลับไปทันที
Error Response (Key ซ้ำ): หาก Key นี้เคยถูกประมวลผลล้มเหลว Server อาจส่ง 409 Conflict หรือ Response เดิมกลับไป เพื่อให้ Client ทราบสถานะ
3. Response & Error Handling
201 Created	Payment Request ถูกสร้างสำเร็จ (Key ใหม่)	{"payment_id": 50, "status": "PENDING", "amount": 750}
200 OK	Key ซ้ำ (Idempotent Hit): การจ่ายเงินเคยสำเร็จแล้ว	{"payment_id": 50, "status": "SUCCESS", "message": "Transaction already processed."}
