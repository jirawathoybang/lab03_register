# Lab L3 · answers.md (TH)

ชื่อ-สกุล: จิรวัฒน์ หอยบาง
รหัสนักศึกษา: 67125740
ลิงก์ repo: https://github.com/jirawathoybang/lab03_register

## Q1 · Requirement → โค้ด
ผมเลือก **AC3** (Student ID “66a2345” → “Digits only” และ “661234” → “Must be 7–10 digits”)

บรรทัดใน `validators.dart` ที่ทำให้ AC3 ผ่านอยู่ในฟังก์ชัน `validateStudentId()`:
- `if (!_digits.hasMatch(text)) return 'Digits only';` โดย `_digits = RegExp(r'^\d+$')` ยอมรับเฉพาะข้อความที่เป็นตัวเลขล้วน “66a2345” มีตัว a จึงไม่ match และได้ “Digits only”
- `if (text.length < 7 || text.length > 10) return 'Must be 7–10 digits';` “661234” มี 6 หลักซึ่งน้อยกว่า 7 จึงได้ “Must be 7–10 digits”

test ที่ตรวจ AC3:
- ใน `test/validators_test.dart` มี test ชื่อ `AC3: student ID with a letter is Digits only` และ `AC3: 6 and 11 digits are rejected, 7 and 10 are OK`
- ใน `test/register_page_test.dart` มี test ชื่อ `AC3: student ID errors` ที่กรอกผ่านหน้าจอจริงแล้วหาข้อความ error
- ในตารางทดสอบด้านล่างคือแถว AC3 สองแถว

ถ้า requirement เปลี่ยนเป็น “รหัส 8 หลักพอดี” ต้องแก้บรรทัดเช็กความยาวใน `validateStudentId()` เป็น `if (text.length != 8) return 'Must be 8 digits';` แล้วแก้ข้อความ AC3 ในใบงาน และแก้ test ที่คาดหวัง 'Must be 7–10 digits' ให้เป็นข้อความใหม่ รวมถึงเปลี่ยนค่าที่ทดสอบเป็น 7 และ 9 หลัก (ต้องไม่ผ่าน) กับ 8 หลัก (ต้องผ่าน)

## Q2 · Event flow
เมื่อกดปุ่ม Register สิ่งที่ทำงานตามลำดับคือ:
1. `FilledButton` เรียก `onPressed: _register`
2. `_register()` เรียก `_formKey.currentState!.validate()` ซึ่งทำให้ Form เรียก validator ของทั้ง 4 ช่อง (`validateName`, `validateStudentId`, `validateEmail`, `validateYear`)
3. ถ้ามีช่องไหนคืนข้อความ error, `validate()` จะได้ false ข้อความสีแดงขึ้นใต้ช่องนั้น และ `_register()` จะ `return` ทันที
4. ถ้าทุกช่องคืน null, อ่านชื่อและรหัสด้วย `_name.text.trim()` และ `_id.text.trim()`
5. `setState(() => _count++)` เพิ่มตัวนับและบอก Flutter ให้เรียก `build()` ใหม่ ข้อความ “Registered: n” จึงเปลี่ยน
6. `ScaffoldMessenger.of(context).showSnackBar(...)` แสดง SnackBar “Registered: ชื่อ (รหัส)”
7. วน `c.clear()` ล้างทั้ง 4 ช่อง

`_count++` ต้องอยู่ใน `setState` เพราะ `_count` เป็น state ที่ `build()` ใช้แสดง “Registered: $_count” ถ้าไม่เรียก setState ค่าจะเพิ่มแต่หน้าจอไม่ถูกวาดใหม่ ส่วน SnackBar ไม่ต้องใช้ setState เพราะไม่ได้เป็นข้อมูลใน State ของเรา `ScaffoldMessenger` จัดการแสดงและซ่อน SnackBar เอง ส่วนการล้างช่องด้วย `clear()` ก็ไม่ต้องใช้ setState เพราะ controller แจ้ง TextFormField ให้อัปเดตเอง

## Q3 · ลำดับการตรวจและค่าขอบ
`validateStudentId` ตรวจ ว่าง → ตัวเลข → ความยาว เพราะแต่ละขั้นถือว่าขั้นก่อนหน้าผ่านแล้ว ผู้ใช้จึงได้ข้อความที่ตรงกับปัญหาจริงที่สุด
- ถ้าไม่ตรวจว่างก่อน ช่องว่างจะไป fail ที่ RegExp ตัวเลขและได้ “Digits only” ซึ่งทำให้ผู้ใช้งง ควรได้ “Required”
- ต้องตรวจตัวเลขก่อนความยาว เพราะ “66a2345” ยาว 7 ตัวซึ่งผ่านเงื่อนไขความยาว ถ้าตรวจความยาวอย่างเดียวจะหลุดไป การตรวจตัวเลขก่อนทำให้ได้ “Digits only” และการนับความยาวจะมีความหมายก็ต่อเมื่อรู้แล้วว่าเป็นตัวเลขล้วน

ค่าขอบที่ผมทดสอบ:
- **Year 0 และ 9:** อยู่ติดขอบช่วง 1–8 ด้านนอก ทั้งสองค่าขึ้น “Must be 1–8” ถ้าเขียนเงื่อนไขผิด เช่น `year <= 1` หรือ `year > 9` ค่าเหล่านี้จะจับได้
- **Year 1:** อยู่ติดขอบด้านใน กดแล้วลงทะเบียนผ่าน ยืนยันว่า 1 ถูกนับว่าอยู่ในช่วง (ใน unit test ยังเช็ก 8 ผ่านด้วย)
- **Student ID “661234” (6 หลัก):** น้อยกว่าขั้นต่ำ 1 หลัก ได้ “Must be 7–10 digits”
- **Student ID “6612345” (7 หลัก):** ขั้นต่ำพอดี ใช้เป็นรหัสที่ถูกในทุกแถวที่ทดสอบช่องอื่น และผ่าน

เลือกค่าเหล่านี้เพราะ bug ส่วนใหญ่เกิดที่ขอบ เช่นใช้ `<` แทน `<=` การทดสอบทั้งสองฝั่งของแต่ละขอบ (ค่าที่ต้องไม่ผ่านกับค่าที่ต้องผ่าน) จะจับความผิดพลาดแบบนี้ได้

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| AC1 | ทุกช่องว่าง กด Register | “Required” 4 ช่อง ไม่มี SnackBar | “Required” ขึ้นใต้ทั้ง 4 ช่อง ไม่มี SnackBar ตัวนับไม่เปลี่ยน (Registered: 2 เท่าเดิม) |
| AC2 | Name “ Nok ” ช่องอื่นถูก | SnackBar “Registered: Nok (6612345)” | SnackBar “Registered: Nok (6612345)” ช่องว่างหน้าชื่อถูกตัดออก |
| AC3 | Student ID “66a2345” | “Digits only” | ใต้ช่อง Student ID ขึ้น “Digits only” ตัวนับยังเป็น 0 |
| AC3 | Student ID “661234” (6 หลัก) | “Must be 7–10 digits” | ใต้ช่อง Student ID ขึ้น “Must be 7–10 digits” |
| AC4 | Email “nok@mail” | “Invalid email” | ใต้ช่อง Email ขึ้น “Invalid email” |
| AC5 | Year 0 แล้ว 9 | “Must be 1–8” ทั้งสองค่า | ทั้ง 0 และ 9 ขึ้น “Must be 1–8” |
| AC5 | Year 1 แล้ว 8 | ผ่าน ไม่มี error | Year 1 ไม่มี error ลงทะเบียนสำเร็จ ตัวนับเป็น 1 · Year 8 ไม่มี error ลงทะเบียนสำเร็จ |
| AC6 | กรอกถูกทุกช่อง กด Register | SnackBar ช่องว่างหมด “Registered: 1” | SnackBar “Registered: Jirawat Hoybang (67125740)” ทุกช่องถูกล้าง ตัวนับเพิ่มขึ้น 1 (ภาพ S2) |

`flutter test`: All tests passed!

## การใช้ AI
ใช้ Claude ช่วยอธิบายขั้นตอนตามสไลด์ ช่วยแก้จุดที่ปุ่ม Register เสียตอนแก้ onPressed และช่วยร่างคำตอบในไฟล์นี้ ผมพิมพ์โค้ดใน validators.dart และ main.dart เอง ทดลอง AC1–AC6 บน emulator เอง และตรวจว่าคำตอบตรงกับโค้ดและผลที่เห็นจริง
