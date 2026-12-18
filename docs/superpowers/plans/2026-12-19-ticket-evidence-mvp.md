# Ticket Evidence MVP Implementation Plan

> ใช้ `executing-plans` เมื่อเริ่มลงมือ ทำตามลำดับและตรวจผลท้ายแต่ละช่วง

**Goal** ทำเดโมครบวงจรที่ปิด Ticket จากการยืนยัน, GitHub merge และผลตรวจข้อมูลจาก pipeline รอบที่ถูกต้อง

**Architecture** FastAPI เป็นแหล่งข้อมูลและกติกาเปลี่ยนสถานะสำหรับเว็บและ MCP เก็บหลักฐานพร้อมประวัติใน PostgreSQL ใช้ GitHub webhook รับหลักฐาน merge และ Python CLI รันการตรวจข้อมูลแล้วส่งผลเข้าระบบ

**Tech Stack** React + TypeScript, Python + FastAPI, PostgreSQL, Alembic, pytest และ MCP Python SDK

**Spec** [Ticket Evidence MVP](../../mvp-spec.md)

## Global Constraints

- หนึ่งโปรเจกต์ หนึ่ง repository สาขาปลายทาง `main` หนึ่ง PR ต่อ Ticket หนึ่ง pipeline และกฎตรวจข้อมูลหนึ่งข้อ
- ทุกเส้นทางเขียนหลักฐานใช้กฎเปลี่ยนสถานะเดียวกัน พร้อมบันทึกผลและประวัติใน transaction เดียว
- MCP อ่านอย่างเดียว ใช้ข้อมูล Ticket ตามสิทธิ์สมาชิก ข้อมูลเดโมเป็นข้อมูลสังเคราะห์ทั้งหมด
- GitHub และ ChatGPT จริงเป็นการตรวจ integration เพิ่มเติมหลัง flow ในเครื่องผ่าน ระบุแยกใน README หากยังทดสอบจริงไม่ได้

## Review Focus

- การยืนยันมาหลัง merge และผลตรวจ ต้องให้ผลสุดท้ายเหมือนกัน ตรวจช่วง 1
- webhook เดิมส่งซ้ำพร้อมกัน ต้องเกิดหลักฐานและการปิดงานครั้งเดียว ตรวจช่วง 3
- ส่งผลจากคนละ SHA หรือจากรอบเก่าทีหลัง ต้องไม่ใช้ตัดสินปิดงาน ตรวจช่วง 4
- pipeline ล้มเหลวหรือชุดข้อมูลว่าง ต้องไม่ตีความเป็นออเดอร์ซ้ำ 0 ตรวจช่วง 4
- สมาชิกที่ไม่มีสิทธิ์ต้องอ่านผ่านเว็บและ MCP ไม่ได้ ตรวจช่วง 2 และ 5

## 1. กติกาของ Ticket

**ไฟล์** `backend/app/domain/ticket.py`, `backend/tests/test_ticket_state.py`, `backend/pyproject.toml`

**สัญญา** `evaluate_ticket(evidence: TicketEvidence) -> TicketDecision` คืน `status` และ `missing_requirements` เรียงเป็น `confirmation`, `merge`, `verification` ตามสิ่งที่ยังขาด คำนวณจากหลักฐานที่บันทึกไว้แล้ว

- [ ] กำหนดเทสต์สถานะทั้งสี่และกรณีผลตรวจ 7 กับ 0 รวมถึงการยืนยันหลัง merge และหลังผลตรวจ
- [ ] รัน `python -m pytest backend/tests/test_ticket_state.py -q` เพื่อยืนยันว่าเทสต์ตรวจพบการขาดกติกา
- [ ] เขียนฟังก์ชันตัดสินสถานะจากหลักฐานโดยไม่เรียกฐานข้อมูลหรือเครือข่าย
- [ ] รันคำสั่งเดิมให้ผ่าน จุดตรวจคือผลลัพธ์เหมือนกันเมื่อมีหลักฐานครบแต่รับเหตุการณ์คนละลำดับ

## 2. บอร์ดและฐานข้อมูล

**ไฟล์** `backend/app/db/models.py`, `backend/alembic/`, `backend/app/api/tickets.py`, `backend/app/services/tickets.py`, `backend/tests/test_ticket_api.py`, `web/src/TicketBoard.tsx`, `web/src/TicketDetail.tsx`, `web/src/api/tickets.ts`, `compose.yaml`

**สัญญา** `GET /tickets`, `POST /tickets`, `GET /tickets/{key}`, `PATCH /tickets/{key}`, `POST /tickets/{key}/confirm` โดย Ticket detail คืน `status`, `missing_requirements`, `linked_pr` และ `activity` สมาชิกใช้บัญชีและ token สำหรับเดโมที่ Backend ตรวจตามโปรเจกต์ PR ที่ผูกแล้วล็อกเมื่อเริ่มบันทึกหลักฐาน merge

- [ ] เขียนเทสต์สร้าง แก้ ผูก PR ยืนยัน และอ่านกลับด้วยเลข Ticket รวมถึงกรณีผู้ไม่มีสิทธิ์อ่านหรือแก้ และกรณีส่งสถานะ `Done` มาใน PATCH โดยตรง
- [ ] สร้าง migration สำหรับ Ticket, สมาชิก, PR ที่ผูก และประวัติ แล้วเชื่อม endpoint กับกติกาช่วง 1
- [ ] ทำบอร์ดสี่สถานะ ฟอร์ม Ticket และหน้ารายละเอียดที่อ่านเหตุผลจาก Backend
- [ ] รัน `python -m pytest backend/tests/test_ticket_api.py -q` และ `npm --prefix web run build` แล้วลองสร้าง Ticket ผูก PR และกดยืนยันบนเว็บ ต้องเห็น `Awaiting merge` หลังรีเฟรชหน้า

## 3. รับหลักฐาน merge จาก GitHub

**ไฟล์** `backend/app/api/github.py`, `backend/app/services/github_events.py`, `backend/tests/test_github_webhook.py` และ migration สำหรับ delivery ID กับหลักฐาน merge

**สัญญา** `POST /webhooks/github` รับ `pull_request` ที่ `action=closed`, `merged=true`, `base.ref=main`, repo และ PR ตรงกับ Ticket เก็บ `merge_commit_sha`, ลิงก์ PR และเวลา merge

- [ ] เขียนเทสต์ payload ที่ถูกต้อง ปิด PR โดยไม่ merge, branch/repo ผิด, signature ผิด และ webhook ซ้ำพร้อมกัน
- [ ] ตรวจ HMAC ของ raw payload ก่อนใช้ข้อมูล และใช้ unique delivery ID กับการล็อก Ticket ใน transaction เพื่อกันการประมวลผลซ้ำ
- [ ] รัน `python -m pytest backend/tests/test_github_webhook.py -q` จุดตรวจคือหลัง merge ที่ถูกต้อง Ticket ต้องขึ้น `Awaiting verification` พร้อมลิงก์ PR และยังเปิดอยู่

## 4. Pipeline ตรวจออเดอร์ซ้ำ

**ไฟล์** `pipeline/check_orders.py`, `pipeline/fixtures/`, `backend/app/api/verification.py`, `backend/app/services/verification.py`, `backend/tests/test_verification.py` และ migration สำหรับผลตรวจ

**สัญญา** `POST /tickets/{key}/verification-runs` ใช้ service credential แยกจากสมาชิก รับ `run_number`, `commit_sha`, `pipeline_status`, `order_count`, `duplicate_order_ids` และ `run_url` นับจำนวน `order_id` ที่ปรากฏเกินหนึ่งแถว เก็บผลรอบที่อ้างกลับได้ และใช้ `run_number` ใหม่สุดของ merge SHA นั้นในการตัดสิน

- [ ] เขียนเทสต์ให้ fixture แรกมี 7 รหัสซ้ำ และ fixture ถัดไปมี 0 รหัสซ้ำ ทดสอบผลรันล้มเหลว ตารางว่าง คนละ SHA รอบเก่ามาทีหลัง และการส่งรอบเดิมซ้ำ
- [ ] เขียน SQL ตรวจข้อมูลและ Python CLI รับชุดข้อมูลเดโมกับ meta ของรอบ แล้วส่งผลหลังตรวจเสร็จ เก็บแต่ละรอบด้วย unique key จาก Ticket, SHA และ `run_number`
- [ ] ใช้กฎช่วง 1 ประเมินใหม่หลังบันทึกผลใน transaction เดียวกับประวัติ
- [ ] รัน `python -m pytest backend/tests/test_verification.py -q` แล้วลองสอง fixture ผ่าน CLI รอบแรกต้องค้างพร้อมเหตุผล รอบที่สองต้องปิด Ticket ครั้งเดียว

## 5. MCP และเดโม

**ไฟล์** `backend/app/mcp/server.py`, `backend/tests/test_mcp_read.py`, `README.md`, `docs/demo.md`

**สัญญา** `list_open_tickets(project_key: str)` และ `get_ticket_evidence(ticket_key: str)` ใช้บริการอ่านเดียวกับ API และ identity ของสมาชิก คืนหลักฐานพร้อมลิงก์สำหรับอ้างอิง

- [ ] เขียนเทสต์ตรวจว่า MCP อ่านผลรอบที่ผิดได้, ผู้ไม่มีสิทธิ์เรียกดูไม่ได้ และ Ticket หายจากรายการค้างหลัง `Done` แต่ยังอ่านประวัติได้
- [ ] เปิดเครื่องมืออ่านสองตัวผ่าน MCP และทดสอบด้วย MCP Inspector
- [ ] รัน `python -m pytest backend/tests -q` และ `npm --prefix web run build` จากนั้นเดินเดโมใน [สเปก](../../mvp-spec.md) ผ่านทั้งหน้าเว็บและ MCP
- [ ] บันทึกคำสั่งเปิดระบบ ขั้นตอนสาธิต และผลที่ตรวจแล้วใน README หากมี repo กับ Workspace ที่รองรับ ให้ยืนยัน webhook จริงและ ChatGPT Web เพิ่มโดยใช้ข้อมูลเดโม

หลังแต่ละช่วงให้ตรวจ diff และผลทดสอบของช่วงนั้นก่อนรวมงาน แล้วจึงเริ่มช่วงถัดไป
