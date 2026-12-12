<!--
  แม่แบบ README.md ของ repo ทีม · ENGSE601 · ฉบับ 1.0 · 1 ธ.ค. 2569
  คงเลขหัวข้อ ## 1 ถึง ## 5 ไว้ ระบบตรวจการส่งใช้เลขนี้
-->

# ระบบอ่านมาตรวัดและออกใบเสร็จค่าน้ำประปา (Prapavillage)

ระบบนี้ช่วยเจ้าหน้าที่ประปาหมู่บ้านจดมิเตอร์ด้วยการถ่ายภาพให้ AI อ่านตัวเลข ออกบิลพร้อม QR พร้อมเพย์ รับเงิน และส่งยอดให้คณะกรรมการตรวจสอบได้

## 1. ภาพรวมโครงงาน

- รหัสทีม ENGSE601: T06
- ระบบทำอะไร:
  - เจ้าหน้าที่ถ่ายภาพมาตรวัดน้ำด้วยแอปบนมือถือ AI (YOLOv11 + PaddleOCR) อ่านตัวเลขให้ แล้วระบบออกใบแจ้งค่าน้ำพร้อม PromptPay QR
  - เจ้าหน้าที่เข้าสู่ระบบและดาวน์โหลดข้อมูลรอบบิลก่อนออกพื้นที่ จุดที่ไม่มีอินเทอร์เน็ตยังกรอกเลขเอง ออกบิล รับเงินสด และพิมพ์เอกสารได้ แล้วระบบซิงค์เมื่อกลับมาออนไลน์
  - เลขมิเตอร์ที่น้อยกว่าครั้งก่อนต้องให้ผู้ดูแลระบบตรวจก่อนออกบิล (แก้เลข เปลี่ยนมาตรวัด หรือมิเตอร์หมุนครบรอบ)
  - เจ้าหน้าที่พิมพ์ใบแจ้งหรือใบเสร็จเงินสดผ่านเครื่องพิมพ์ Bluetooth ทุกครั้งพิมพ์ต้นฉบับให้ลูกบ้านและสำเนาให้คณะกรรมการ ถ้าสำเนาพิมพ์ไม่ออก บ้านนั้นขึ้นสถานะสำเนาค้างจนกว่าจะพิมพ์ได้
  - สิ้นเดือนเจ้าหน้าที่พิมพ์ใบสรุปรายรับ (พิมพ์ได้เมื่อสำเนาครบทุกใบ) แล้วนำส่งเงินกับสำเนาให้คณะกรรมการ
- ผู้ใช้หลัก: เจ้าหน้าที่ลงพื้นที่จดค่าน้ำ (แอป Android) ผู้ดูแลระบบ (เว็บ จัดการบัญชีผู้ใช้ ข้อมูลลูกบ้าน มาตรวัด และตรวจเลขผิดปกติ) และคณะกรรมการประปา (เว็บ ดูอย่างเดียว)
- หน่วยงานหรือผู้ใช้จริงที่ร่วมโครงงาน: กิจการประปาหมู่บ้านแม่กวง (ประมาณ 150 หลังคาเรือน)
- สถานะตอนนี้: ช่วงออกแบบ มี SRS ฉบับ 1.1 (แก้ตามผล inspection CP1 ครบ 12 ข้อแล้ว), SDD ฉบับ 0.1 และฐานข้อมูล schema v1.6 ที่ทดสอบสถานการณ์ครบเดือนแล้ว ยังไม่เริ่มเขียนแอปและ API
- ระบบที่ deploy แล้ว: ยังไม่มี

## 2. ทีมและหน้าที่

| สมาชิก | GitHub | บทบาทในโครงงาน | ฟีเจอร์หรือโมดูลที่รับผิดชอบ | งาน V&V ที่รับผิดชอบ |
|---|---|---|---|---|
| รัฐจิกาลณ์ กวงคำ | @ | Business analyst, UI/UX Design | รวบรวมและวิเคราะห์ความต้องการของผู้ใช้,ออกแบบส่วนติดต่อผู้ใช้งานบนแอปพลิเคชัน | unit test และ integration test ฝั่งแอป ทดสอบการพิมพ์ด้วยเครื่องจริง ประสานงาน UAT |
| ธนมินทร์ เปลี่ยนพร้อม | @ | Backend developer | API (FastAPI) โมดูล OCR ฐานข้อมูล PostgreSQL และเว็บผู้ดูแลระบบ (Next.js) | unit test และ integration test ฝั่ง API และฐานข้อมูล ทดสอบ NFR-01 และ NFR-02 ดูแล CI |

- อาจารย์ที่ปรึกษาโครงงาน: ผศ.ดร. รุจิพันธุ์ โกษารัตน์ (อาจารย์ที่ปรึกษาร่วม: อาจารย์นุรักษ์ ไชยศรี)

## 3. เทคโนโลยีและการรันระบบ

- ภาษา เฟรมเวิร์ก และฐานข้อมูล:
  - แอป: Flutter (Dart) บน Android 8.0+ ฐานข้อมูลในเครื่องเป็น SQLite
  - API: Python 3.12 กับ FastAPI ใช้ OpenCV, YOLOv11 และ PaddleOCR อ่านตัวเลขมิเตอร์
  - เว็บผู้ดูแลระบบ: Next.js (React, TypeScript)
  - ฐานข้อมูลกลาง: PostgreSQL 16
- บริการภายนอกที่ระบบใช้:
  - เครื่องพิมพ์ความร้อน 58 มม. ผ่าน Bluetooth (ESC/POS)
  - PromptPay Dynamic QR ซึ่งแอปสร้างเองตามมาตรฐาน EMVCo ไม่เชื่อมธนาคาร
  - Railway สำหรับ deploy, PostgreSQL และที่เก็บไฟล์ภาพ
- สิ่งที่ต้องติดตั้งก่อน: Docker, PostgreSQL client (`psql`), Python 3.12, Flutter SDK 3.x, Node.js 22

ติดตั้งและรันบนเครื่องตัวเอง (ตอนนี้มีเฉพาะฐานข้อมูล แอปและ API จะเพิ่มคำสั่งเมื่อเริ่ม Sprint 1)

```bash
cp .env.example .env          # ตั้ง POSTGRES_PASSWORD, APP_DB_PASSWORD, READONLY_DB_PASSWORD
set -a && . ./.env && set +a

docker run -d --name maekuang-db -e POSTGRES_PASSWORD="$POSTGRES_PASSWORD" -p 5432:5432 postgres:16
export PGHOST=localhost PGUSER=postgres PGPASSWORD="$POSTGRES_PASSWORD"
psql -c "CREATE DATABASE maekuang_water;"
psql -d maekuang_water -v ON_ERROR_STOP=1 -f db/maekuang_water_db_v1.6.sql
sed -e "s/CHANGE_ME_APP_PASSWORD/$APP_DB_PASSWORD/" \
    -e "s/CHANGE_ME_READONLY_PASSWORD/$READONLY_DB_PASSWORD/" \
    db/maekuang_db_roles.sql | psql -d maekuang_water -v ON_ERROR_STOP=1
```

รันชุดทดสอบ: ยังไม่มี

<!-- ค่าลับ เช่น รหัสผ่าน token API key เก็บใน .env ที่ไม่ commit และบอกเฉพาะชื่อตัวแปรใน .env.example -->

## 4. เอกสารของโครงงาน

| เอกสาร | ไฟล์ใน repo | ฉบับหรือสถานะ |
|---|---|---|
| แบบเสนอโครงงาน | [docs/srs/proposal.pdf](docs/srs/proposal.pdf) | SE02-2 |
| SRS และ RTM | [docs/srs/](docs/srs/) | 1.1 (12 ธ.ค. 2569) tag `srs-v1.1` แก้ตามผล inspection ของทีม T05 |
| เอกสารออกแบบ | [docs/design/](docs/design/) | SDD 0.1 (8 ธ.ค. 2569) ร่าง รอทบทวนครั้งที่ 4 |
| ฐานข้อมูล | [db/](db/) | schema v1.6 และ roles |
| V&V Profile | [docs/vv/00-vv-profile.md](docs/vv/00-vv-profile.md) | ส่งแล้ว |
| V&V Strategy | [docs/vv/02-vv-strategy.md](docs/vv/02-vv-strategy.md) | 1.0 (8 ธ.ค. 2569) |
| จุดตรวจ CP1–CP5 | [docs/vv/](docs/vv/) | CP1 ส่งแล้ว 12 ธ.ค. 2569 (review-given, review-received, README ของ CP1) · CP2–CP5 ยังไม่ถึงกำหนด |

## 5. การทำงานร่วมกันและการแจ้งข้อบกพร่อง

- branch หลัก: `main`
- วิธีรวมโค้ด:
  - ทำงานใน branch แยกชื่อ `feature/<เรื่อง>` หรือ `fix/<เรื่อง>` แล้วเปิด pull request ให้เพื่อนในทีมรีวิว 1 คนก่อน merge
  - โมดูล `payment`, `report`, `auth` และไฟล์ SQL ต้องมีผู้รีวิว 2 คน คือเพื่อนในทีมและคู่จากครั้งที่ 3 (ตาม V&V Strategy ข้อ 1)
- CI ที่รันทุก pull request: ยังไม่มี (แผน: GitHub Actions รัน `flutter analyze`, `flutter test`, ruff, pytest กับ PostgreSQL 16 และ ESLint)
- แจ้งข้อบกพร่อง: เปิด issue ติดป้าย `type:defect` กับป้ายความรุนแรงหนึ่งป้าย `severity:critical`, `severity:major` หรือ `severity:minor`
- รุ่นของเอกสาร: ใช้ git tag เช่น `srs-v0.3`, `sdd-v0.1` ฉบับที่ส่งตรวจ CP1 ใช้ `srs-v1.0` และฉบับที่แก้ตามผลตรวจใช้ `srs-v1.1`
