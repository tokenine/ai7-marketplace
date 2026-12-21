---
name: inkstone-upload
description: อัปโหลดเอกสาร (PDF/DOCX/XLSX/PPTX/TXT/MD) ขึ้นคลังความรู้ Inkstone "brain" ขององค์กร เช่น https://brain.ai7.work — แปลงเป็น Markdown ที่ค้นได้ (FTS ไทย/จีน/อังกฤษ), จัดหมวด (folder), ใส่ tags, แนบไฟล์ต้นฉบับ แล้วค้นยืนยัน เรียกใช้เมื่อผู้ใช้พูด "อัปโหลดขึ้น brain", "เก็บเอกสารนี้ลง inkstone", "เก็บเข้าคลังความรู้", "upload to brain"
---

# inkstone-upload — เก็บเอกสารขึ้นคลังความรู้ (Inkstone brain)

เปลี่ยนไฟล์เอกสารให้เป็น note ที่ค้นหาได้ จัดหมวดใน folder ใส่ tags และแนบไฟล์ต้นฉบับไว้ทุกครั้ง เชื่อมผ่าน MCP API ของ Inkstone ด้วย key `ink_...`

## Bootstrap (ใช้ครั้งแรกเท่านั้น)

แพลตฟอร์มบางตัวไม่ยอมให้แพ็กมีไฟล์ script ติดมา ดังนั้นให้ agent สร้างเองครั้งแรก:

1. สร้างโฟลเดอร์ `scripts/` ข้าง ๆ ไฟล์ SKILL.md นี้
2. เขียนไฟล์ `scripts/brain.mjs` ด้วยเนื้อหา**ทั้งหมด**จากบล็อก `### brain.mjs (source)` ด้านล่างสุดของเอกสารนี้ (เก็บตรงตัว ห้ามแก้โค้ด)
3. ตรวจ: `node scripts/brain.mjs folders` — ถ้ารันได้ (แม้ผลว่าง) = bootstrap สำเร็จ

## ตั้งค่าการเชื่อมต่อ (ครั้งเดียวต่อเครื่องบอท)

1. สร้าง API key บน brain instance: เว็บ Inkstone → **Settings → MCP → API keys** → ได้ `ink_...` (แสดงครั้งเดียว ให้จดไว้)
2. ให้ script รู้จัก key ด้วยวิธีใดวิธีหนึ่ง:
   - env var: `INKSTONE_API_KEY=ink_...` (และ `INKSTONE_URL` ถ้าไม่ใช่ https://brain.ai7.work)
   - หรือ `config.json` ข้าง ๆ `scripts/brain.mjs`: `{"url":"https://brain.ai7.work","key":"ink_..."}`
3. เครื่องต้องมี `node >= 18` และเครื่องมือแปลง: `pdftotext` (poppler) สำหรับ PDF, `markitdown` (pip install markitdown) สำหรับ DOCX/XLSX/PPTX

## ขั้นตอนอัปโหลด (ทำตามลำดับเสมอ)

### 1) แปลงไฟล์
```bash
node <skill-dir>/scripts/brain.mjs convert "<ไฟล์ผู้ใช้>"
```
ผลเป็น JSON `{out, chars, preview}` — อ่าน `preview` เพื่อเข้าใจเนื้อหา
ถ้า error "no text extracted" → เป็น PDF สแกน ต้อง OCR ก่อน (Google Drive OCR / Gemini / tesseract `tha`) แล้วหยุด แนะนำผู้ใช้

### 2) เดาเองก่อน แล้วเสนอให้ผู้ใช้ยืนยัน ⭐ ห้ามข้าม
จาก preview เสนอ 3 อย่าง: **ชื่อเรื่อง** (สั้น กระชับ), **หมวด folder** (ดูก่อนด้วย `node scripts/brain.mjs folders`), **tags** 2–5 ตัว
แล้วถามในแชต: *"จะเก็บเป็นเรื่อง X หมวด Y tags Z ถูกไหมครับ?"* — รอยืนยันก่อนขึ้นจริงเสมอ

### 3) สร้าง folder ถ้ายังไม่มี
```bash
node scripts/brain.mjs new-folder "<ชื่อหมวด>"
node scripts/brain.mjs new-folder "<ชื่อ>" --parent "<หมวดแม่>"
```

### 4) อัปโหลด + แนบต้นฉบับ (แนบต้นฉบับทุกครั้ง)
```bash
node scripts/brain.mjs upload "<ไฟล์ที่ convert แล้ว.md>" \
  --title "<ชื่อที่ยืนยันแล้ว>" \
  --folder "<ชื่อหมวด>" \
  --tags "tag1,tag2" \
  --attach "<ไฟล์ต้นฉบับ.pdf>"
```
script ใส่ YAML front matter (title/tags/source) ให้เอง — tags กับ properties จับอัตโนมัติใน Inkstone และ `--attach` เก็บไฟล์ต้นฉบับไว้ใน note

### 5) ตรวจและรายงาน
```bash
node scripts/brain.mjs search "<คำสำคัญ>" --mode lexical
```
รายงาน: ชื่อเรื่อง / หมวด / tags / URL (`<url>/n/<id>`)

## กติกา

- **ถามยืนยันก่อนอัปโหลดทุกครั้ง** — ห้ามเดาเงียบ ๆ แล้วขึ้นเอง
- ไฟล์ที่อาจมีข้อมูลลับ (เงินเดือน ข้อมูลส่วนบุคคล token) → เตือนผู้ใช้ก่อนขึ้น
- แปลงแล้ว > 300k ตัวอักษร → เสนอแบ่งหลาย note (ต่อบท/หัวข้อ)
- ชื่อ folder ซ้ำหลายอัน → script จะ error พร้อมรายการ path ให้ผู้ใช้เลือก
- เก็บเฉพาะเอกสารที่ได้รับอนุญาตเท่านั้น

## คำสั่งทั้งหมด

```
brain.mjs folders                                   รายการหมวด
brain.mjs new-folder <ชื่อ> [--parent <ชื่อ|id>]
brain.mjs convert <ไฟล์> [--out <md>]               PDF/DOCX/XLSX/PPTX → markdown
brain.mjs upload <md> --title <t> [--folder <ชื่อ>] [--folder-id <id>]
                  [--tags a,b] [--attach <ต้นฉบับ>] [--source <label>]
brain.mjs attach <noteId> <ไฟล์>
brain.mjs search <query> [--mode lexical|semantic|hybrid|auto]
brain.mjs get <noteId>
```

## brain.mjs (source)

ตอน bootstrap ให้เขียนเนื้อหาด้านล่างนี้ลง `scripts/brain.mjs` ข้าง ๆ SKILL.md (node >= 18, ไม่มี dependency)

````js
#!/usr/bin/env node
// brain.mjs — standard-skill CLI to convert and upload documents to an Inkstone
// "brain" instance (https://brain.ai7.work) over its remote MCP server.
// Zero dependencies; requires Node >= 18.
//
// Config resolution (first wins):
//   1. env INKSTONE_API_KEY (+ optional INKSTONE_URL, default https://brain.ai7.work)
//   2. config.json next to this script: { "url": "...", "key": "ink_..." }
//
// Commands:
//   brain.mjs folders
//   brain.mjs new-folder <name> [--parent <folderNameOrId>]
//   brain.mjs convert <file> [--out <file.md>]
//   brain.mjs upload <file.md> --title <t> [--folder <name>] [--folder-id <id>]
//                     [--tags a,b] [--attach <originalFile>] [--source <label>]
//   brain.mjs attach <noteId> <file>
//   brain.mjs search <query> [--mode lexical|semantic|hybrid|auto]
//   brain.mjs get <noteId>

import { readFileSync, writeFileSync, existsSync, mkdirSync } from 'node:fs'
import { spawnSync } from 'node:child_process'
import { dirname, join, resolve, basename, extname } from 'node:path'
import { fileURLToPath } from 'node:url'

const SCRIPT_DIR = dirname(fileURLToPath(import.meta.url))
const DEFAULT_URL = 'https://brain.ai7.work'
const PDF_TEXT_LIMIT = 400_000 // guard against runaway extractions

const MIME = {
  '.pdf': 'application/pdf', '.docx': 'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
  '.doc': 'application/msword', '.xlsx': 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
  '.pptx': 'application/vnd.openxmlformats-officedocument.presentationml.presentation',
  '.txt': 'text/plain', '.md': 'text/markdown', '.png': 'image/png', '.jpg': 'image/jpeg', '.jpeg': 'image/jpeg',
}

function loadConfig() {
  const url = process.env.INKSTONE_URL ?? DEFAULT_URL
  const key = process.env.INKSTONE_API_KEY
  if (key) return { url: url.replace(/\/$/, ''), key }
  const configPath = join(SCRIPT_DIR, 'config.json')
  if (existsSync(configPath)) {
    const cfg = JSON.parse(readFileSync(configPath, 'utf8'))
    if (cfg.key) return { url: (cfg.url ?? DEFAULT_URL).replace(/\/$/, ''), key: cfg.key }
  }
  console.error(`Missing INKSTONE_API_KEY.
  Option A: export INKSTONE_API_KEY=ink_...   (create the key on the brain instance: Settings -> MCP -> API keys)
  Option B: create ${configPath} with {"url":"https://brain.ai7.work","key":"ink_..."}`)
  process.exit(1)
}

const cfg = loadConfig()
let nextId = 1
let sessionId = null

function headers() {
  return {
    Authorization: `Bearer ${cfg.key}`,
    'Content-Type': 'application/json',
    Accept: 'application/json, text/event-stream',
    ...(sessionId ? { 'mcp-session-id': sessionId } : {}),
  }
}

async function rpc(method, params) {
  const res = await fetch(`${cfg.url}/mcp`, {
    method: 'POST', headers: headers(),
    body: JSON.stringify({ jsonrpc: '2.0', id: nextId++, method, params }),
  })
  sessionId = res.headers.get('mcp-session-id') ?? sessionId
  const text = await res.text()
  let payload = null
  if (text.includes('data:')) {
    for (const line of text.split('\n')) if (line.startsWith('data:')) { payload = JSON.parse(line.slice(5).trim()); break }
  } else if (text.trim()) payload = JSON.parse(text)
  if (!res.ok || payload?.error) {
    throw new Error(`${method} failed (HTTP ${res.status}): ${JSON.stringify(payload?.error ?? text.slice(0, 300))}`)
  }
  return payload?.result
}

async function call(name, args = {}) {
  const r = await rpc('tools/call', { name, arguments: { operation_id: crypto.randomUUID(), ...args } })
  const text = (r?.content ?? []).filter(b => b.type === 'text').map(b => b.text).join('\n')
  try { return JSON.parse(text) } catch { return text }
}

// ---------- document conversion ----------

function runTool(cmd, args) {
  const found = spawnSync('which', [cmd], { encoding: 'utf8' }).stdout.trim()
  if (!found) return null
  const r = spawnSync(cmd, args, { encoding: 'utf8', maxBuffer: PDF_TEXT_LIMIT * 4 })
  if (r.status !== 0) throw new Error(`${cmd} exited ${r.status}: ${(r.stderr || r.stdout || '').slice(0, 300)}`)
  return r.stdout
}

function extractText(file) {
  const ext = extname(file).toLowerCase()
  if (ext === '.md' || ext === '.txt') return readFileSync(file, 'utf8')
  if (ext === '.pdf') {
    const out = runTool('pdftotext', ['-enc', 'UTF-8', file, '-'])
    if (out === null) throw new Error('pdftotext not found — install poppler (brew install poppler / apt install poppler-utils)')
    return out
  }
  if (['.docx', '.xlsx', '.pptx', '.doc'].includes(ext)) {
    const out = runTool('markitdown', [file])
    if (out === null) throw new Error(`markitdown not found — install it for ${ext} (pip install markitdown)`)
    return out
  }
  throw new Error(`unsupported type "${ext}" — supported: pdf, docx, xlsx, pptx, txt, md`)
}

function tidy(text) {
  const blocks = []
  let cur = []
  for (const line of text.split(/\r?\n/)) {
    const t = line.trim()
    if (!t) { if (cur.length) blocks.push(cur); cur = []; continue }
    cur.push(t)
  }
  if (cur.length) blocks.push(cur)
  return blocks
    .map(lines => lines.join(' ').replace(/\s{2,}/g, ' ').trim())
    .filter(Boolean)
    .join('\n\n')
}

function cmdConvert(file, outArg) {
  const raw = extractText(resolve(file))
  const md = tidy(raw)
  if (!md) throw new Error('no text extracted — if this is a scanned PDF it needs OCR first (Google Drive OCR / Gemini / tesseract tha)')
  const out = outArg ? resolve(outArg) : resolve(file).replace(/\.[^.]+$/, '') + '.extracted.md'
  writeFileSync(out, md, 'utf8')
  const preview = md.slice(0, 400)
  console.log(JSON.stringify({ out, chars: md.length, preview }, null, 2))
}

// ---------- folder helpers ----------

async function listFoldersFlat() {
  const raw = await call('list_folders')
  const folders = Array.isArray(raw) ? raw : (raw?.folders ?? [])
  const flat = []
  const walk = (nodes, path) => {
    for (const f of nodes) {
      const p = [...path, f.name]
      flat.push({ id: f.id, name: f.name, path: p.join(' / '), note_count: f.note_count ?? f.notes_count })
      walk(f.children ?? f.subfolders ?? [], p)
    }
  }
  walk(folders, [])
  return flat
}

async function resolveFolder(selector) {
  if (!selector) return null
  const folders = await listFoldersFlat()
  const byId = folders.find(f => f.id === selector)
  if (byId) return byId
  const matches = folders.filter(f => f.name.toLowerCase() === selector.trim().toLowerCase())
  if (matches.length === 1) return matches[0]
  if (matches.length > 1) throw new Error(`folder "${selector}" is ambiguous:\n${matches.map(m => `- ${m.path} (${m.id})`).join('\n')}`)
  throw new Error(`folder "${selector}" not found. Available:\n${folders.map(f => `- ${f.path} (${f.id})`).join('\n')}\nCreate it first: brain.mjs new-folder "${selector}"`)
}

// ---------- front matter ----------

function buildFrontMatter(title, tags, source) {
  const lines = ['---', `title: ${title}`]
  if (tags?.length) lines.push(`tags: [${tags.join(', ')}]`)
  if (source) lines.push(`source: ${source}`)
  lines.push('---', '')
  return lines.join('\n')
}

// ---------- commands ----------

const [, , cmd, ...rest] = process.argv
const flag = (name) => {
  const i = rest.indexOf(name)
  return i >= 0 ? rest[i + 1] : undefined
}
const positional = () => rest.filter((a, i) => !a.startsWith('--') && rest[i - 1]?.indexOf('--') !== 0 && !['--title','--folder','--folder-id','--tags','--attach','--source','--parent','--mode','--out'].includes(rest[i - 1]))

try {
  switch (cmd) {
    case 'folders': {
      const folders = await listFoldersFlat()
      for (const f of folders) console.log(`- ${f.path}  [${f.id}]${f.note_count != null ? ` (${f.note_count} notes)` : ''}`)
      break
    }
    case 'new-folder': {
      const name = positional()[0]
      if (!name) throw new Error('usage: brain.mjs new-folder <name> [--parent <folderNameOrId>]')
      const parent = await resolveFolder(flag('--parent'))
      const r = await call('create_folder', { name, ...(parent ? { parent_id: parent.id } : {}) })
      console.log(JSON.stringify(r, null, 2))
      break
    }
    case 'convert': {
      const file = positional()[0]
      if (!file) throw new Error('usage: brain.mjs convert <file> [--out <file.md>]')
      cmdConvert(file, flag('--out'))
      break
    }
    case 'upload': {
      const file = positional()[0]
      const title = flag('--title')
      if (!file || !title) throw new Error('usage: brain.mjs upload <file.md> --title <t> [--folder <name>] [--folder-id <id>] [--tags a,b] [--attach <original>] [--source <label>]')
      const body = readFileSync(resolve(file), 'utf8')
      const tags = (flag('--tags') ?? '').split(',').map(t => t.trim()).filter(Boolean)
      const source = flag('--source') ?? (flag('--attach') ? basename(flag('--attach')) : undefined)
      const folder = flag('--folder-id') ? { id: flag('--folder-id'), path: flag('--folder-id') } : await resolveFolder(flag('--folder'))
      const content = buildFrontMatter(title, tags, source) + body
      const r = await call('create_note', { title, content, ...(folder ? { folder_id: folder.id } : {}) })
      const noteId = r?.note?.id ?? r?.id
      const attach = flag('--attach')
      if (attach && noteId) {
        const data = readFileSync(resolve(attach)).toString('base64')
        const ext = extname(attach).toLowerCase()
        await call('upload_attachment', { note_id: noteId, filename: basename(attach), mime: MIME[ext] ?? 'application/octet-stream', data })
        console.error(`attached: ${basename(attach)}`)
      }
      console.log(JSON.stringify({ note_id: noteId, url: noteId ? `${cfg.url}/n/${noteId}` : null, title, folder: folder?.path ?? null, tags, chars: content.length, attached: attach ? basename(attach) : null }, null, 2))
      break
    }
    case 'attach': {
      const [noteId, file] = positional()
      if (!noteId || !file) throw new Error('usage: brain.mjs attach <noteId> <file>')
      const data = readFileSync(resolve(file)).toString('base64')
      const ext = extname(file).toLowerCase()
      const r = await call('upload_attachment', { note_id: noteId, filename: basename(file), mime: MIME[ext] ?? 'application/octet-stream', data })
      console.log(JSON.stringify(r, null, 2))
      break
    }
    case 'search': {
      const query = positional()[0]
      if (!query) throw new Error('usage: brain.mjs search <query> [--mode lexical|semantic|hybrid|auto]')
      const r = await call('search', { query, mode: flag('--mode') ?? 'auto' })
      console.log(JSON.stringify(r, null, 2).slice(0, 4000))
      break
    }
    case 'get': {
      const id = positional()[0]
      if (!id) throw new Error('usage: brain.mjs get <noteId>')
      console.log(JSON.stringify(await call('fetch', { id }), null, 2).slice(0, 8000))
      break
    }
    default:
      console.error(`brain.mjs — upload documents to an Inkstone brain over MCP

  brain.mjs folders                                   list folders
  brain.mjs new-folder <name> [--parent <nameOrId>]   create folder
  brain.mjs convert <file> [--out <md>]               PDF/DOCX/XLSX -> markdown
  brain.mjs upload <md> --title <t> [--folder <name>] [--folder-id <id>]
                     [--tags a,b] [--attach <orig>] [--source <label>]
  brain.mjs attach <noteId> <file>                    attach original file to note
  brain.mjs search <query> [--mode ...]               search notes
  brain.mjs get <noteId>                              fetch one note

config: env INKSTONE_API_KEY (+ INKSTONE_URL) or ${join(SCRIPT_DIR, 'config.json')}`)
      process.exit(cmd ? 1 : 0)
  }
} catch (err) {
  console.error(String(err.message ?? err))
  process.exit(1)
}
````
