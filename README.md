# AUN-QA P1–P2 Management System (aunqa-p1p2)

ระบบช่วยกรรมการหลักสูตรและผู้รับผิดชอบงานประกันคุณภาพ จัดเก็บและตรวจทานหลักฐาน AUN-QA และทำผังเชื่อมโยง PLO–CLO พร้อมวิเคราะห์ความครอบคลุมของหลักสูตร ในระบบเดียว

## 1. ภาพรวมโครงงาน

- รหัสทีม ENGSE601: T01
- ระบบทำอะไร: เว็บแอปรวมศูนย์สำหรับงานประกันคุณภาพระดับหลักสูตรตามเกณฑ์ AUN-QA ฉบับ 4.0 เฉพาะ Criterion 1 และ 2 แบ่งเป็น 2 โมดูล **P1** คลังหลักฐาน การตรวจทาน (Draft → Submitted → Reviewed → Approved / Revision) Evidence Gap และ CQI Action และ **P2** รุ่นหลักสูตร PLO / Sub-PLO / CLO ผัง Mapping ระดับ I/R/M การวิเคราะห์ Coverage และ Mapping Gap ทั้งสองโมดูลใช้บัญชีผู้ใช้ สิทธิ์ตามบทบาท audit log และรายงาน CSV/PDF ร่วมกัน
- ผู้ใช้หลัก: ผู้ดูแลระบบ กรรมการหลักสูตร อาจารย์ เจ้าหน้าที่ QA และผู้ตรวจทาน
- หน่วยงานหรือผู้ใช้จริงที่ร่วมโครงงาน: หลักสูตรวิศวกรรมซอฟต์แวร์ มหาวิทยาลัยเทคโนโลยีราชมงคลล้านนา (ข้อมูลหลักสูตรตั้งต้นจาก มคอ.2 ฉบับ พ.ศ. 2566)
- สถานะตอนนี้: ช่วงเอกสารก่อนเริ่ม Sprint 1 — SRS ฉบับ 1.0, เอกสารออกแบบฉบับ 1.0 และ V&V Strategy เสร็จแล้ว ยังไม่มีโค้ดใน repo
- ระบบที่ deploy แล้ว: ยังไม่มี

## 2. ทีมและหน้าที่

| สมาชิก | GitHub | บทบาทในโครงงาน | ฟีเจอร์หรือโมดูลที่รับผิดชอบ | งาน V&V ที่รับผิดชอบ |
|---|---|---|---|---|
| ธาวัน ทิพคุณ | @tawan230666 | หัวหน้าโครงงาน · Backend และฐานข้อมูลส่วนกลาง | บริการส่วนกลาง: บัญชีผู้ใช้และสิทธิ์ (F-01), audit log, รายงาน · ประสาน P1–P2 | Integration / API test, เมทริกซ์สิทธิ์ (NFR), ประสาน UAT |
| เบญจศรายุทธ น้อยอุบล | @Benjasarayut | นักพัฒนา P1 | คลังหลักฐาน (F-02), การตรวจทาน (F-03), Evidence Gap และ CQI (F-04) | Unit test ของ P1, System / E2E test ของ UC ทั้งหมด |
| ชนสรณ์ บุตรถา | @Chanasorn179 | นักพัฒนา P2 | ข้อมูลหลักสูตร (F-05), ผัง Mapping และ I/R/M (F-06), Coverage และ Mapping Gap (F-07), การเชื่อม P1–P2 (F-08) | Unit / Component test ของ P2, รายงาน coverage, ผู้บันทึกการทบทวน SRS |

- อาจารย์ที่ปรึกษาโครงงาน: อาจารย์ธนิต เกตุแก้ว

## 3. เทคโนโลยีและการรันระบบ

- ภาษา เฟรมเวิร์ก และฐานข้อมูล: Next.js + TypeScript + Tailwind CSS (Frontend), Node.js 20 LTS + Express (REST API), PostgreSQL 16 · สถาปัตยกรรม Modular Monolith แยกโมดูล P1, P2 และบริการส่วนกลาง (SRS CON-01, CON-02)
- บริการภายนอกที่ระบบใช้: ไม่มีในฉบับนี้ (ไม่เชื่อมระบบสารสนเทศอื่นของมหาวิทยาลัยแบบอัตโนมัติ นำเข้าข้อมูลด้วยไฟล์ CSV)
- สิ่งที่ต้องติดตั้งก่อน: Node.js 20 LTS, Docker และ Docker Compose v2, Git

ติดตั้งและรันบนเครื่องตัวเอง

```bash
# ยังไม่มีโค้ดใน repo — คำสั่งด้านล่างคือขั้นตอนที่จะใช้เมื่อเริ่ม Sprint 1
git clone https://github.com/Chanasorn179/aunqa-p1p2.git
cd aunqa-p1p2
cp .env.example .env
docker compose up -d db
npm install
npm run dev
```

## 4. เอกสารของโครงงาน

| เอกสาร | ไฟล์ใน repo | ฉบับหรือสถานะ |
|---|---|---|
| แบบเสนอโครงงาน | [docs/srs/proposal.pdf](docs/srs/proposal.pdf) | SE02 ฉบับส่งรายวิชา |
| SRS และ RTM | [docs/srs/](docs/srs/) | 1.0 (tag `srs-v1.0`) · ฉบับ 1.1 กำลังแก้ตามผลทบทวน CP1 (tag `srs-v1.1`) |
| เอกสารออกแบบ | [docs/design/](docs/design/) | 1.0 (tag `sdd-v1.0`) · มี `openapi.yaml` |
| V&V Profile | [docs/vv/00-vv-profile.md](docs/vv/00-vv-profile.md) | ส่งแล้ว (D02) |
| ใบงานครั้งที่ 1 | [docs/vv/01-case-analysis.pdf](docs/vv/01-case-analysis.pdf) | ส่งแล้ว (D03) |
| V&V Strategy | [docs/vv/02-vv-strategy.md](docs/vv/02-vv-strategy.md) | 1.1 |
| จุดตรวจ CP1–CP5 | [docs/vv/](docs/vv/) | CP1 กำลังทำ ครบกำหนด 13 ธ.ค. 2569 · CP2–CP5 ยังไม่ถึงกำหนด |

## 5. การทำงานร่วมกันและการแจ้งข้อบกพร่อง

- branch หลัก: `main`
- วิธีรวมโค้ด: ทำงานใน branch แยกตามฟีเจอร์ (`feature/<โมดูล>-<เรื่อง>`) เปิด pull request ให้สมาชิกอีกคนรีวิวอย่างน้อย 1 คนก่อน merge เข้า `main` ส่วนที่มีความเสี่ยงสูง (สิทธิ์ ลำดับสถานะ การคำนวณ Coverage audit log) ใช้ผู้รีวิว 2 คน
- CI ที่รันทุก pull request: ยังไม่มี (จะตั้ง linter และ static analysis ใน `.github/workflows/` ภายใน 22 ธ.ค. 2569 ตาม D09)
- แจ้งข้อบกพร่อง: เปิด issue ติดป้าย `type:defect` กับป้ายความรุนแรงหนึ่งป้าย `severity:critical`, `severity:major` หรือ `severity:minor`
- รุ่นของเอกสาร: ใช้ git tag เช่น `srs-v1.0`, `srs-v1.1`, `sdd-v1.0`