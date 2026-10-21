# Student Profile API

ดึงข้อมูลประวัตินักศึกษาจากรหัสนักศึกษา

## Endpoint

| รายการ | รายละเอียด |
| --- | --- |
| Method | `POST` |
| URL | `{domain}/student/v1/getStudent` |
| Response | JSON object |

## Request

### Header

| Header | ค่า |
| --- | --- |
| `Authorization` | `{AccessToken}` |

### Body

นำ object ไปเข้ารหัส Base64 แล้วเติม `muitpasswaf2025` ไว้ด้านหน้า ตามรูปแบบต้นฉบับ

```text
muitpasswaf2025{base64(object)}
```

```json
{
  "data": "muitpasswaf2025{base64(object)}"
}
```

> ค่าภายใน `{...}` เป็น placeholder ต้องแทนด้วยค่าจริงก่อนใช้งาน

### Object ก่อนเข้ารหัส

| Field | Type | คำอธิบาย |
| --- | --- | --- |
| `studentCode` | `string` | รหัสนักศึกษา |

```json
{
  "studentCode": "6xxxxxx"
}
```

## Response

### โครงสร้างหลัก

| Field | Type | คำอธิบาย |
| --- | --- | --- |
| `processId` | `string` | รหัสอ้างอิงการประมวลผล |
| `status` | `boolean` | สถานะผลการทำงาน |
| `context` | `array<object>` | รายการข้อมูลที่ส่งกลับ |
| `message` | string &#124; null | ข้อความจากระบบ |
| `exception` | object &#124; null | รายละเอียดข้อผิดพลาด |
| `processDetail` | `array` | รายละเอียดขั้นตอนการประมวลผล |
| `processTime` | `string` | ระยะเวลาที่ใช้ประมวลผล |

> **จุดที่ต้องยืนยัน:** โครงสร้างต้นฉบับวางข้อมูลไว้ที่ `context[]` โดยตรง แต่ตัวอย่างใช้ `context[].student` เอกสารนี้คงตัวอย่างแบบ `context[].student` ควรตรวจสอบกับ Response จริงก่อนพัฒนา

### ฟิลด์ข้อมูลนักศึกษา

ชนิดข้อมูลยึดตามโครงสร้างต้นฉบับ โดยเพิ่ม `null` เฉพาะฟิลด์ที่พบในตัวอย่าง ยังไม่ใช่ข้อกำหนด nullability ที่ยืนยันครบทุกฟิลด์


#### ข้อมูลระบุตัวตน

| Field | Type | คำอธิบาย |
| --- | --- | --- |
| `idCard` | string | รหัสบัตรประชาชน |
| `personId` | string | รหัสข้อมูลประจำตัว |
| `email` | string | อีเมล |
| `studentCode` | string | รหัสนักศึกษา |
| `studentId` | string | ID นักศึกษา |

#### ชื่อภาษาไทยและภาษาอังกฤษ

| Field | Type | คำอธิบาย |
| --- | --- | --- |
| `thTitleFullName` | string | คำนำหน้าเต็มภาษาไทย |
| `thTitleInitials` | string | คำนำหน้าย่อภาษาไทย |
| `firstName` | string | ชื่อภาษาไทย |
| `middleName` | string &#124; null | ชื่อกลางภาษาไทย |
| `lastName` | string | นามสกุลภาษาไทย |
| `enTitleFullName` | string | คำนำหน้าเต็มภาษาอังกฤษ |
| `enTitleInitials` | string | คำนำหน้าย่อภาษาอังกฤษ |
| `enFirstName` | string | ชื่อภาษาอังกฤษ |
| `enMiddleName` | string &#124; null | ชื่อกลางภาษาอังกฤษ |
| `enLastName` | string | นามสกุลภาษาอังกฤษ |

#### ข้อมูลส่วนบุคคล

| Field | Type | คำอธิบาย |
| --- | --- | --- |
| `birthDate` | string | วันเกิด |
| `nationNameTh` | string | สัญชาติภาษาไทย |
| `nationNameEn` | string | สัญชาติภาษาอังกฤษ |
| `originNameTh` | string &#124; null | เชื้อชาติภาษาไทย |
| `originNameEn` | string &#124; null | เชื้อชาติภาษาอังกฤษ |
| `maritalTh` | string | สถานภาพภาษาไทย |
| `maritalEn` | string | สถานภาพภาษาอังกฤษ |
| `religionTh` | string &#124; null | ศาสนาภาษาไทย |
| `religionEn` | string &#124; null | ศาสนาภาษาอังกฤษ |

#### ข้อมูลการศึกษา

| Field | Type | คำอธิบาย |
| --- | --- | --- |
| `eduBackgroundTh` | string | วุฒิการศึกษาภาษาไทย |
| `eduBackgroundEn` | string | วุฒิการศึกษาภาษาอังกฤษ |
| `facultyId` | string | ID คณะ |
| `facultyCode` | string | รหัสคณะ |
| `facNameTh` | string | ชื่อคณะภาษาไทย |
| `facNameEn` | string | ชื่อคณะภาษาอังกฤษ |
| `programId` | string | ID หลักสูตร |
| `programCode` | string | รหัสหลักสูตร |
| `majorCode` | string | รหัสสาขาวิชา |
| `groupNum` | string | เลขกลุ่ม |
| `progLevel` | string | ชื่อย่อระดับการศึกษา |
| `dLevelTh` | string | ชื่อระดับการศึกษาภาษาไทย |
| `dLevelEn` | string | ชื่อระดับการศึกษาภาษาอังกฤษ |
| `progNameTh` | string | ชื่อหลักสูตรภาษาไทย |
| `progNameEn` | string | ชื่อหลักสูตรภาษาอังกฤษ |
| `class` | integer | ระดับชั้น |
| `yearEntry` | string | ปีที่เข้าศึกษา |
| `stdStatus` | string | รหัสสถานะการศึกษา |
| `stsNameTh` | string | ชื่อสถานะการศึกษาภาษาไทย |
| `stsNameEn` | string | ชื่อสถานะการศึกษาภาษาอังกฤษ |

#### ข้อมูลครอบครัวและการติดต่อ

| Field | Type | คำอธิบาย |
| --- | --- | --- |
| `brotherhoodNumber` | string | จำนวนพี่น้องทั้งหมด |
| `childhoodNumber` | string | นักศึกษาเป็นบุตรคนที่ |
| `studyhoodNumber` | string &#124; null | จำนวนพี่น้องที่กำลังศึกษาอยู่ (รวมตัวเอง) |
| `phoneNumberCurrent` | string &#124; null | เบอร์โทรศัพท์ |
| `mobileNumberCurrent` | string | เบอร์มือถือ |
| `faxNumberCurrent` | string &#124; null | เบอร์แฟกซ์ |

## ตัวอย่าง Response

ตัวอย่างจากต้นฉบับ ปรับวงเล็บและการเยื้องให้เป็น JSON ที่ถูกต้อง

```json
{
  "processId": "15ae53eb-xxxx-xxxx-xxxx-6c5ce1bd7ad4",
  "status": true,
  "context": [
    {
        "idCard": "11xxxxxxxxx61",
        "personId": "25xxxxxxx7",
        "email": "texxxxxxx@gmail.com",
        "studentCode": "6xxxxx0",
        "studentId": "STD25xxxxxx1",
        "thTitleFullName": "นาย",
        "thTitleInitials": "นาย",
        "firstName": "ธีร์",
        "middleName": null,
        "lastName": "ธีระอนุวัฒน์",
        "enTitleFullName": "Mister",
        "enTitleInitials": "Mr.",
        "enFirstName": "TEE",
        "enMiddleName": null,
        "enLastName": "TEERAANUWAT",
        "birthDate": "2006-xx-xxT00:00:00",
        "nationNameTh": "ไทย",
        "nationNameEn": "THAI",
        "originNameTh": null,
        "originNameEn": null,
        "maritalTh": "โสด",
        "maritalEn": "Single",
        "religionTh": null,
        "religionEn": null,
        "eduBackgroundTh": "ประกาศนียบัตรมัธยมศึกษาตอนปลาย (ม.6)",
        "eduBackgroundEn": "High School Certificate (Mathayom Suksa 6)",
        "facultyId": "RA-01",
        "facultyCode": "RA",
        "facNameTh": "คณะแพทยศาสตร์โรงพยาบาลรามาธิบดี",
        "facNameEn": "FACULTY OF MEDICINE RAMATHIBODI HOSPITAL",
        "programId": "RANSB-001-B",
        "programCode": "RANSB",
        "majorCode": "-",
        "groupNum": "0",
        "progLevel": "B",
        "dLevelTh": "ปริญญาตรี",
        "dLevelEn": "Bachelor",
        "progNameTh": "พยาบาลศาสตรบัณฑิต",
        "progNameEn": "NURSING SCIENCE",
        "class": 1,
        "yearEntry": "2568",
        "stdStatus": "000",
        "stsNameTh": "กำลังศึกษาอยู่",
        "stsNameEn": "Student",
        "brotherhoodNumber": "1",
        "childhoodNumber": "1",
        "studyhoodNumber": null,
        "phoneNumberCurrent": null,
        "mobileNumberCurrent": "0xxxxxxxxx",
        "faxNumberCurrent": null
      
    }
  ],
  "message": null,
  "exception": null,
  "processDetail": [
    "2026-02-25 10:38:24.479: RateLimit Success",
    "2026-02-25 10:38:25.517: Authen Success",
    "2026-02-25 10:38:29.960: call student:v1_getStudent",
    "2026-02-25 10:38:29.960: v1_getStudent"
  ],
  "processTime": "00:00:01.1593385"
}
```
