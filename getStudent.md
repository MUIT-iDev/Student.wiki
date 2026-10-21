**Description**: to get a student profile

**URL**: **[+{domain}/student/v1/getStudent+]**

**Method**: POST

**Header**: Authorization = **[+{AccessToken}+]**

**Body**:  **[+"data": muitpasswaf2025{base64(object)}+]**

**object**
```json
{
    "studentCode": {string}
}
```

**Return**: `json object`

  - **idCard**: รหัสบัตรประชาชน
  - **personId**: รหัสข้อมูลประจำตัว
  - **email**: อีเมล
  - **studentCode**: รหัสนักศึกษา
  - **studentId**: ID นักศึกษา
  - **thTitleFullName**: คำนำหน้าเต็มภาษาไทย
  - **thTitleInitials**: คำนำหน้าย่อภาษาไทย
  - **firstName**: ชื่อภาษาไทย
  - **middleName**: ชื่อกลางภาษาไทย
  - **lastName**: นามสกุลภาษาไทย
  - **enTitleFullName**: คำนำหน้าเต็มภาษาอังกฤษ
  - **enTitleInitials**: คำนำหน้าย่อภาษาอังกฤษ
  - **enFirstName**: ชื่อภาษาอังกฤษ
  - **enMiddleName**: ชื่อกลางภาษาอังกฤษ
  - **enLastName**: นามสกุลภาษาอังกฤษ
  - **birthDate**: วันเกิด
  - **nationNameTh**: สัญชาติภาษาไทย
  - **nationNameEn**: สัญชาติภาษาอังกฤษ
  - **originNameTh**: เชื้อชาติภาษาไทย
  - **originNameEn**: เชื้อชาติภาษาอังกฤษ
  - **maritalTh**: สถานะภาพภาษาไทย
  - **maritalEn**: สถานะภาพภาษาอังกฤษ
  - **religionTh**: ศาสนาภาษาไทย
  - **religionEn**: ศาสนาภาษาอังกฤษ
  - **eduBackgroundTh**: วุฒิการศึกษาภาษาไทย
  - **eduBackgroundEn**: วุฒิการศึกษาภาษาอังกฤษ
  - **facultyId**: ID คณะ
  - **facultyCode**: รหัสคณะ
  - **facNameTh**: ชื่อคณะภาษาไทย
  - **facNameEn**: ชื่อคณะภาษาอังกฤษ
  - **programId**: ID หลักสูตร
  - **programCode**: รหัสหลักสูตร
  - **majorCode**: รหัสสาขาวิชา
  - **groupNum**: เลขกลุ่ม
  - **progNameTh**: ชื่อหลักสูตรภาษาไทย
  - **progNameEn**: ชื่อหลักสูตรภาษาอังกฤษ
  - **class**: ระดับชั้น
  - **yearEntry**: ปีที่เข้าศึกษา
  - **stdStatus**: รหัสสถานะการศึกษา
  - **stsNameTh**: ชื่อสถานะการศึกษาภาษาไทย
  - **stsNameEn**: ชื่อสถานะการศึกษาภาษาอังกฤษ
  - **brotherhoodNumber**: จำนวนพี่น้องทั้งหมด
  - **childhoodNumber**: นักศึกษาเป็นบุตรคนที่
  - **studyhoodNumber**: จำนวนพี่น้องที่กำลังศึกษาอยู่ (รวมตัวเอง)
  - **phoneNumberCurrent**: เบอร์โทรศัพท์
  - **mobileNumberCurrent**: เบอร์มือถือ
  - **faxNumberCurrent**: เบอร์แฟกซ์


```json
{
    "processId": {string},
    "status": {boolean},
    "context": [
        {
                "idCard": {string},
                "personId": {string},
                "email": {string},
                "studentCode": {string},
                "studentId": {string},
                "thTitleFullName": {string},
                "thTitleInitials": {string},
                "firstName": {string},
                "middleName": {string},
                "lastName": {string},
                "enTitleFullName": {string},
                "enTitleInitials": {string},
                "enFirstName": {string},
                "enMiddleName": {string},
                "enLastName": {string},
                "birthDate": {string},
                "nationNameTh": {string},
                "nationNameEn": {string},
                "originNameTh": {string},
                "originNameEn": {string},
                "maritalTh": {string},
                "maritalEn": {string},
                "religionTh": {string},
                "religionEn": {string},
                "eduBackgroundTh": {string},
                "eduBackgroundEn": {string},
                "facultyId": {string},
                "facultyCode": {string},
                "facNameTh": {string},
                "facNameEn": {string},
                "programId": {string},
                "programCode": {string},
                "majorCode": {string},
                "groupNum": {string},
                "progNameTh": {string},
                "progNameEn": {string},
                "class": {int},
                "yearEntry": {string},
                "stdStatus": {string},
                "stsNameTh": {string},
                "stsNameEn": {string},
                "brotherhoodNumber": {string},
                "childhoodNumber": {string},
                "studyhoodNumber": {string},
                "phoneNumberCurrent": {string},
                "mobileNumberCurrent": {string},
                "faxNumberCurrent": {string}
       }
    ],
    "message": {string|null},
    "exception": {object|null},
    "processDetail": [],
    "processTime": {string}
}
```
----------------------
**Body Example**
```json
{
    "studentCode": "6xxxxxx"
}
```
**Return Example**
```json
{
    "processId": "15ae53eb-xxxx-xxxx-xxxx-6c5ce1bd7ad4",
    "status": true,
    "context": [
        {
            "student": {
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