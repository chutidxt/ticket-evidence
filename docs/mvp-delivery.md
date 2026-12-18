# แผนทำงานร่วมกันจนจบ MVP

อ่าน [สเปก MVP](mvp-spec.md) และ [แผนเทสต์รายช่วง](superpowers/plans/2026-12-19-ticket-evidence-mvp.md) คู่กับเอกสารนี้ เอกสารนี้กำหนดลำดับรวมงาน สัญญาข้อมูล และขอบเขตที่แต่ละคนแก้ได้

## 1. แบ่งงานตามสิ่งที่ทำพร้อมกันได้

| ช่วง | Codex | Antigravity | เกณฑ์จบช่วง |
|---|---|---|---|
| A | `codex/ticket-core` ทำ Type ของหลักฐาน กฎสถานะ และเทสต์หน่วย | `antigravity/ticket-board` ทำหน้า Board, ฟอร์ม และรายละเอียดด้วย fixture ตามสัญญาด้านล่าง | เทสต์กฎหลักผ่าน และบอร์ดแสดงตัวอย่างทั้งสี่สถานะได้ |
| B | ทำ PostgreSQL, migration, REST API และสิทธิ์สมาชิก ใน branch ถัดจากแกนหลัก | เพิ่ม loading, empty, error และทดสอบ flow ของบอร์ดจาก fixture | ทั้งสองฝั่งเห็นข้อมูล key และรูปแบบเดียวกัน แล้วเปิด UI ด้วย API จริงในเครื่องได้ |
| C | ทำ GitHub webhook, การตรวจ signature, การกันเหตุการณ์ซ้ำ และจุดรับผล pipeline | หลังส่งบอร์ด ทำ `antigravity/order-checker` สำหรับ Python CLI, SQL และ fixture ตรวจซ้ำ พร้อมทดสอบผล 7 และ 0 | Webhook จริงหรือจำลองอัปเดตหลักฐาน merge ได้ และ CLI ส่งหลักฐานตามสัญญาเดียวกัน |
| D | รวม webhook และ CLI แล้วเพิ่ม MCP แบบอ่านอย่างเดียว | ช่วยทดสอบกรณีข้อมูลไม่ผ่าน ผู้ใช้ไม่มีสิทธิ์ และหน้ารายละเอียดหลังปิดงาน | เว็บและ MCP อ่านคำตอบเดียวกันก่อนและหลังปิดงาน |
| E | ตรวจ integration จริงเท่าที่มีสิทธิ์ และบันทึกผลใน README | รันเดโมจาก checkout สะอาด แล้วแจ้งจุดที่ทำซ้ำไม่ได้ | สาธิตครบตั้งแต่สร้าง Ticket จนถาม ChatGPT หรือ MCP Inspector ได้ และมีคำสั่งทำซ้ำ |

ใช้คนละ checkout หรือ worktree และเปิด PR จาก branch ของตัวเอง เริ่มแก้สัญญากลางผ่าน PR ที่ทั้งสองฝั่งอ่านได้ก่อนนำไปใช้ Codex ดูแล `backend/`, `compose.yaml` และเอกสารสัญญา ส่วน Antigravity ดูแล `web/` และ `pipeline/` ตามใบงานคนละช่วง ให้ Codex เชื่อม API จริงหลังสัญญาทั้งสองฝั่งผ่านและ Antigravity ส่งงานหน้าเว็บแล้ว งานทุก branch ใช้ข้อมูลสังเคราะห์

## 2. สัญญารุ่นแรกสำหรับการทำงานขนาน

### API และบอร์ด

ใช้สถานะใน API เป็น `open`, `awaiting_merge`, `awaiting_verification`, `done` โดย UI แสดง Open, Awaiting merge, Awaiting verification, Done ตามลำดับ `GET /tickets` คืน array ของข้อมูลเดียวกับ Ticket detail เพื่อให้ UI ใช้ type เดียว ทั้ง REST และ MCP ตรวจสิทธิ์บนเซิร์ฟเวอร์

| ฟิลด์ Ticket | ชนิด / ตัวอย่าง |
|---|---|
| `key`, `title`, `description` | string เช่น `DATA-42` |
| `assignee_id` | string หรือ `null` |
| `status` | enum ตามด้านบน |
| `missing_requirements` | array ของ `confirmation`, `merge`, `verification` ตามลำดับที่ยังขาด |
| `linked_pr` | `null` หรือ `{ "repo": "owner/repo", "number": 81, "url": "https://github.com/owner/repo/pull/81", "merged_sha": null }` โดย SHA เป็น string หลัง merge |
| `latest_verification` | `null` หรือข้อมูลรอบล่าสุดตามสัญญาด้านล่าง เพิ่ม `run_url` เพื่อเปิดหลักฐาน |
| `activity` | array ของ `{ "type": "pr_merged", "occurred_at": "2026-12-19T03:00:00Z", "summary": "PR #81 merged into main" }` เรียงจากเก่าไปใหม่ |

`POST /tickets` รับ `title`, `description`, `assignee_id` โดยเซิร์ฟเวอร์ออก key ให้ `PATCH /tickets/{key}` รับฟิลด์ที่แก้และ `linked_pr` เมื่อผูก PR ตัวอย่าง fixture ควรมี Ticket อย่างละหนึ่งใบต่อสถานะ และมีใบ `DATA-42` ตัวอย่างการตรวจไม่ผ่าน `POST /tickets/{key}/confirm` บันทึกการยืนยันโดยผู้ใช้และคืน Ticket ล่าสุด API ที่อ่านได้คืน 200 การสร้างคืน 201 token ใช้ `Authorization: Bearer <token>` ให้ `401` เมื่อไม่มี credential ที่ใช้ได้ และ `404` เมื่อหา Ticket ที่ผู้ใช้มีสิทธิ์มองเห็นไม่เจอ

### หลักฐานผลตรวจข้อมูล

CLI รับ `--ticket`, `--commit-sha`, `--run-number`, `--run-url` และอ่าน `DATABASE_URL`, `TICKET_API_URL`, `VERIFICATION_TOKEN` จาก environment ส่ง `POST /tickets/{key}/verification-runs` ด้วย header Bearer และ body ตัวอย่าง

```json
{
  "run_number": 1,
  "commit_sha": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
  "pipeline_status": "succeeded",
  "order_count": 14,
  "duplicate_order_ids": 7,
  "run_url": "http://localhost:8000/demo/runs/1"
}
```

`pipeline_status` เป็น `succeeded` หรือ `failed` `run_number` เป็นจำนวนเต็มบวกที่เพิ่มขึ้นตามรอบของ pipeline และจะส่งซ้ำด้วยเลขเดิมเมื่อ retry นับจำนวน **รหัสออเดอร์** ที่มีมากกว่าหนึ่งแถว ข้อมูลว่างส่ง `order_count = 0` และ Backend ต้องถือว่ายังไม่ผ่าน หาก pipeline ล้มเหลวให้ `order_count` และ `duplicate_order_ids` เป็น `null` เมื่อไม่มีผลตรวจ เซิร์ฟเวอร์ใช้ `(ticket, commit_sha, run_number)` เป็น key สำหรับ dedupe และตอบ `409` ถ้ารับ key เดิมพร้อมผลที่ขัดกัน

ชุดเดโมรอบแรกใช้รหัสออเดอร์ 7 รหัสที่ซ้ำอย่างละสองแถว รอบสองใช้รหัสไม่ซ้ำ 14 รหัส ให้ทั้งสองรอบชี้ไปที่ merge SHA เดียวกัน หากผลมาก่อน webhook ให้บันทึกไว้และประเมินใหม่เมื่อหลักฐานครบ หาก SHA ไม่ตรงให้เก็บเพื่อสืบย้อนหลังและใช้เฉพาะ SHA ที่ผูกกับ PR สำหรับตัดสิน

## 3. ใบงานพร้อมให้ Antigravity เริ่ม

### งานแรก — `antigravity/ticket-board`

สร้าง React + TypeScript ใน `web/` เท่านั้น ใช้สัญญา API ด้านบนทำ type, fixtures และ client interface แสดงบอร์ดสี่สถานะ ฟอร์มสร้าง/แก้ หน้ารายละเอียด และปุ่มยืนยันงานเสร็จ ทดสอบด้วย fixture ก่อน ใช้ UI ของโปรเจกต์เอง ส่งคำสั่งติดตั้งและ build พร้อมภาพหรือรายการขั้นตอน 4 ขั้นที่ใช้ตรวจได้ ใน PR ให้ระบุว่าจุดไหนยังเป็น fixture

### งานถัดไป — `antigravity/order-checker`

สร้างใน `pipeline/` เท่านั้น ให้ CLI ตรวจตาราง `orders` ของชุดข้อมูลเดโมและส่งผลตามสัญญา ใช้ fixture CSV สองชุดและกรณีตารางว่าง เพิ่มเทสต์สำหรับผล `7`, `0` และกรณี query ล้มเหลว ใช้ mock HTTP ในเทสต์ของ CLI เพื่อเริ่มได้ก่อน FastAPI พร้อม แจ้งคำสั่งรัน CLI และชุดทดสอบใน PR

## 4. ลำดับประกบงานและเช็กก่อนส่ง

1. รวมแกน Ticket ก่อน จากนั้นรวม REST และบอร์ดเมื่อ `pytest` กับ `npm run build` ผ่าน สลับจาก fixture ไป API แล้วลองยืนยันงานบนเว็บจริงในเครื่อง
2. รวม webhook และ checker ทดสอบ webhook ซ้ำ การปิด PR โดยไม่ merge และ merge เข้า branch อื่น จากนั้นส่งผลรอบ 1 ที่พบซ้ำ 7 รหัส และรอบ 2 ที่ผ่าน 0 รหัสให้ Ticket เดียวกัน ตรวจว่าบันทึก `Done` เกิดครั้งเดียว
3. ต่อ MCP ด้วย `list_open_tickets` และ `get_ticket_evidence` ทดสอบว่าระบบตอบเหตุผลพร้อมหลักฐานก่อนปิด และรายการงานค้างเปลี่ยนหลังปิด รวมถึง credential ที่อ่าน Ticket ไม่ได้
4. ทำเดโมซ้ำจาก checkout สะอาด บันทึกคำสั่งตั้งแต่เตรียมฐานข้อมูลถึงรันเดโม ระบุผลทดสอบ webhook กับ GitHub จริงและ ChatGPT Web แยกจากการจำลองในเครื่อง หาก Workspace ยังไม่มีสิทธิ์ให้บันทึกผล MCP Inspector และสิ่งที่ยังไม่ได้ทดสอบตามจริง
