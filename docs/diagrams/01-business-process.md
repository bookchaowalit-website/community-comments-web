# 01 — Business process (As-Is / To-Be)

Comments Review Desk คือเดโมคิวดูแลคอมเมนต์ในเบราว์เซอร์: กรองตามสถานะ (Pending, Approved, Spam) ค้นหา เพิ่ม และลบ โดยเก็บใน localStorage เริ่มจากตัวอย่าง 2 รายการ ไม่มีระบบคอมเมนต์จริง การป้องกันสแปม หรือบัญชี และ `/api/mcp` อ่านได้เฉพาะตัวอย่าง

Last reviewed: 2026-11-28 · commit `6fcf232`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  PUSH["push to main"] --> CI["CI: shared Node workflow + security scan"]
  PUSH -->|"Vercel Git link builds main, production updates when the build succeeds, verified 2026-11-28"| VERCEL["Vercel project"]
  VERCEL -->|"production = main HEAD b40375c, latest deploy a Vercel CLI redeploy of main, verified 2026-11-28"| SITE["live site"]
  SITE --> PAGE["app/page.tsx client page, as in main"]
  PAGE --> LOAD{"localStorage comments-v1 readable and a JSON list?"}
  LOAD -->|"no: nothing saved, bad JSON or not a list"| SEED["2 sample comments"]
  LOAD -->|yes| LIST["saved queue via parseComments, malformed dropped; none valid shows an empty queue"]
  SEED --> VIEW["filter All, Pending, Approved, Spam with counts; search author and text"]
  LIST --> VIEW
  VIEW --> ADD{"author filled?"}
  ADD -->|no| NOOP["same list returned, nothing written"]
  ADD -->|yes| ADDN["addComment: new comment first, empty text becomes No note added."]
  ADDN --> WRITE["save queue"]
  VIEW --> RM["Delete, toast with Undo: restoreComment"]
  RM --> DEL["remove: saved queue minus this comment"]
  DEL --> WRITE
  DEL --> UNDO["Undo in toast: restoreComment puts it back"]
  UNDO --> WRITE
  WRITE -->|"localStorage write ok"| TABS["storage event refreshes other tabs"]
  WRITE -->|"storage blocked or full"| MEM["kept in memory for this tab only, no storage event"]
  SRV["server request error: instrumentation onRequestError"] -. "only if DSN set, same scrub" .-> SENTRY
  PAGE -. "error, only if NEXT_PUBLIC_SENTRY_DSN set" .-> SENTRY["Sentry, errors only: beforeSend drops request, user, breadcrumbs, extra, stack vars and URL queries"]
  MCPCALL["MCP client POST /api/mcp"] --> MCP{"method"}
  MCP -->|"initialize, tools/list, tools/call list_comments or count_by_status"| TOOLS["list_comments and count_by_status over the 2 samples"]
  MCP -->|"unknown tool or status, unknown method, bad JSON"| RPCERR["JSON-RPC error, HTTP 400"]
```

Sources: `app/page.tsx`, `lib/comments.ts`, `lib/use-stored-state.ts`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `PRODUCT.md`

ข้อเท็จจริงสำคัญจากโค้ด:

- แก้สถานะหลังเพิ่ม ตอบกลับ และบัญชี ไม่มี (`PRODUCT.md`)
- known limit: สองแท็บบันทึกพร้อมกันอาจเสียหนึ่งครั้ง และ Undo อาจวางที่ท้ายคิว; app frozen ไม่แก้ (`PRODUCT.md` §Known limits)
- ข้อยกเว้นของ "อยู่ในเบราว์เซอร์เท่านั้น": ถ้าตั้ง `NEXT_PUBLIC_SENTRY_DSN` รายงานข้อผิดพลาดที่ผ่าน `scrubEvent` ใน `lib/sentry.ts` จะถูกส่งไป Sentry; ไม่ส่ง tracing หรือ replay

## To-Be

ไม่มี To-Be ที่เขียนไว้ สำหรับกระบวนการของแอป (`PRODUCT.md` ระบุเฉพาะสิ่งที่ไม่ทำ และเป้าหมาย deploy ผ่าน Vercel Git ซึ่งทำแล้ว ดูตาราง Gap)

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | push ไป main ไม่ deploy (Vercel link ชี้ repo เดิม deploy ด้วย CLI) → Vercel Git เชื่อม repo นี้ push แล้ว deploy | done | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9, เขียนไว้ 2026-10-23); Vercel API 2026-11-28: project `bookchaowalit-comments-frontend` Git link → `bookchaowalit-website/community-comments-web`, production branch `main` |
| G2 | ไม่มี To-Be ของกระบวนการ (ฟีเจอร์ใหม่ เช่น เก็บข้อมูลฝั่ง server) → owner กำหนดหรือยืนยันว่าคงเป็นเดโมในเบราว์เซอร์ | decide | owner | ไม่มีใน `PRODUCT.md` ส่วน What does not work |

## Open questions

- เรื่อง deploy ไม่มีคำถามค้าง: Vercel Git link ชี้ repo นี้ branch `main` (ตรวจ 2026-11-28) production = main HEAD b40375c
- ข้อจำกัดข้ามแท็บที่บันทึกไว้ใน `PRODUCT.md` §Known limits ยังไม่มี To-Be ว่าจะแก้หรือไม่
