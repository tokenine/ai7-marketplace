---
name: inkstone-upload
description: อัปโหลดเอกสาร (PDF/DOCX/XLSX/PPTX/TXT/MD) ขึ้นคลังความรู้ Inkstone "brain" ขององค์กร (เช่น https://brain.ai7.work) แปลงเป็น Markdown ที่ค้นได้ จัดหมวด (folder) ใส่ tags และแนบไฟล์ต้นฉบับไว้ด้วย เรียกใช้เมื่อผู้ใช้พูดว่า "อัปโหลดขึ้น brain", "เก็บเอกสารนี้ลง inkstone", "เก็บไฟล์นี้เข้าคลังความรู้", "upload to brain" หรือแนบไฟล์มาพร้อมขอให้เก็บเป็นความรู้
---

# inkstone-upload — เก็บเอกสารขึ้นคลังความรู้ (Inkstone brain)

เปลี่ยนไฟล์เอกสารให้เป็น note ที่ค้นได้ (ผ่าน FTS ไทย/จีน/อังกฤษ) จัดหมวดใน folder ใส่ tags และแนบไฟล์ต้นฉบับไว้ทุกครั้ง

## Bootstrap (ใช้ครั้งแรกเท่านั้น)

แพลตฟอร์ม marketplace ไม่ยอมให้แพ็กมีไฟล์ script ติดมา ดังนั้นให้ agent สร้างเองครั้งแรก:

1. สร้างโฟลเดอร์ `scripts/` ข้าง ๆ ไฟล์ SKILL.md นี้
2. เขียนไฟล์ `scripts/brain.mjs` ด้วยเนื้อหา**ทั้งหมด**จากบล็อก `## brain.mjs (source)` ด้านล่างสุด (เก็บตรงตัว ห้ามแก้โค้ด)
3. คัดลอก `package.json` (ด้านล่าง) ไว้ที่ root ของ skill แล้วรัน `npm install` ในโฟลเดอร์ skill (ติดตั้ง unpdf / mammoth / xlsx)
4. ตรวจ: `node scripts/brain.mjs doctor` — ถ้า nodeEngines ครบ = bootstrap สำเร็จ

## package.json (คัดลอกไปไว้ที่ root ของ skill)

```json
{
  "name": "inkstone-upload-skill",
  "private": true,
  "type": "module",
  "dependencies": {
    "unpdf": "^1.3.2",
    "mammoth": "^1.11.0",
    "xlsx": "^0.18.5"
  }
}
```

## การตั้งค่า (ทำครั้งเดียวต่อเครื่องบอท)

1. สร้าง API key บน brain instance: เปิดเว็บ Inkstone → **Settings → MCP** → สร้าง API key (ได้ `ink_...` แสดงครั้งเดียว ให้จดไว้)
2. ตั้งค่าให้ script รู้จัก key — เลือกวิธีใดวิธีหนึ่ง:
   - env var: `INKSTONE_API_KEY=ink_...` (และ `INKSTONE_URL` ถ้าไม่ใช่ https://brain.ai7.work)
   - หรือสร้าง `config.json` ข้าง ๆ `scripts/brain.mjs`: `{"url":"https://brain.ai7.work","key":"ink_..."}`
3. ต้องมี `node >= 18` แล้วติดตั้ง engine แปลงไฟล์ (pure node, ไม่ต้องมี system tools):
   ```bash
   npm install        # ในโฟลเดอร์ skill (ติดตั้ง unpdf / mammoth / xlsx)
   ```
4. ตรวจสถานะทุกอย่าง:
   ```bash
   node scripts/brain.mjs doctor     # เช็ค config + engines
   node scripts/brain.mjs folders    # เช็คการเชื่อมต่อ (แสดงรายการ folder = ใช้ได้)
   ```

การแปลงใช้ **pure-node engines เป็นหลัก**: PDF=unpdf, DOCX=mammoth, XLSX=xlsx — มี system fallback (pdftotext / markitdown / textutil สำหรับ .doc) กรณียังไม่ได้ npm install

## ขั้นตอนการอัปโหลด (ทำตามลำดับนี้เสมอ)

### 1) แปลงไฟล์เป็น Markdown
```bash
node <skill-dir>/scripts/brain.mjs convert "<ไฟล์ผู้ใช้>"
```
- ผลลัพธ์เป็น JSON: `{out, chars, preview}` — อ่าน `preview` เพื่อทำความเข้าใจเนื้อหา
- ถ้า error ว่า no text extracted → เป็น PDF สแกน ให้แนะนำ OCR ก่อน (Google Drive OCR / Gemini / tesseract `tha`) แล้วหยุด

### 2) เดาเองก่อน แล้วเสนอให้ผู้ใช้ยืนยัน ⭐ (ห้ามข้าม)
จาก preview ให้เสนอ 3 อย่าง:
- **ชื่อเรื่อง (title)** สั้น กระชับ สื่อเนื้อหา
- **หมวด (folder)** — ดูรายการ folder ที่มีก่อน: `node scripts/brain.mjs folders`
- **tags** 2–5 ตัว

แล้วถามผู้ใช้ในแชต: *"จะเก็บเป็นเรื่อง X หมวด Y tags Z ถูกไหมครับ?"* — รอยืนยันก่อนขึ้นจริงเสมอ (ถ้าผู้ใช้บอกแก้ ให้แก้ตาม)

### 3) สร้าง folder ถ้ายังไม่มี
```bash
node scripts/brain.mjs new-folder "<ชื่อหมวด>"          # บนสุด
node scripts/brain.mjs new-folder "<ชื่อ>" --parent "<หมวดแม่>"   # ซ้อนใต้หมวดแม่
```

### 4) อัปโหลด + แนบไฟล์ต้นฉบับ (แนบต้นฉบับทุกครั้ง)
```bash
node scripts/brain.mjs upload "<ไฟล์ที่ convert แล้ว.md>" \
  --title "<ชื่อที่ยืนยันแล้ว>" \
  --folder "<ชื่อหมวด>" \
  --tags "tag1,tag2,tag3" \
  --attach "<ไฟล์ต้นฉบับ.pdf>"
```
- script จะใส่ YAML front matter (title/tags/source) ให้เอง → tags และ properties จับอัตโนมัติใน Inkstone
- `--attach` เก็บไฟล์ต้นฉบับไว้ใน note ด้วย (ค้นข้อความได้ + เปิดต้นฉบับย้อนได้)

### 5) ตรวจว่าขึ้นจริง + รายงาน
```bash
node scripts/brain.mjs search "<ชื่อเรื่องหรือคำสำคัญ>" --mode lexical
```
รายงานให้ผู้ใช้: ชื่อเรื่อง / หมวด (path) / tags / note_id / ผลค้นเจอ

## กติกา

- **ถามยืนยันก่อนอัปโหลดทุกครั้ง** — ห้ามเดาเงียบ ๆ แล้วขึ้นเอง
- ไฟล์ที่อาจมีข้อมูลลับ (เงินเดือน, ข้อมูลส่วนบุคคล, token) → เตือนผู้ใช้ก่อนขึ้น
- ไฟล์ > 20MB หรือแปลงแล้ว > 300k ตัวอักษร → เสนอแบ่งเป็นหลาย note (ต่อบท/ต่อหัวข้อ)
- ถ้า folder ที่ผู้ใช้ขอมีชื่อคล้ายกันหลายอัน script จะ error พร้อมรายการ — ให้ผู้ใช้เลือก path เต็ม
- เก็บเฉพาะเอกสาร "ขององค์กร/ของผู้ใช้" เท่านั้น ไม่เก็บของที่ไม่ได้รับอนุญาต

## คำสั่งทั้งหมด

```
brain.mjs doctor                                    ตรวจ config + engines แปลงไฟล์
brain.mjs folders                                   รายการหมวด (path + id)
brain.mjs new-folder <ชื่อ> [--parent <ชื่อ|id>]     สร้างหมวด
brain.mjs convert <ไฟล์> [--out <md>]               PDF/DOCX/DOC/XLSX/PPTX → markdown
brain.mjs upload <md> --title <t> [--folder <ชื่อ>] [--folder-id <id>]
                  [--tags a,b] [--attach <ต้นฉบับ>] [--source <label>]
brain.mjs attach <noteId> <ไฟล์>                    แนบไฟล์เพิ่มให้ note เดิม
brain.mjs search <query> [--mode lexical|semantic|hybrid|auto]
brain.mjs get <noteId>                              อ่าน note
```

## การนำไปใช้กับบอทอื่น

โครงสร้างเป็น agent-skill มาตรฐาน (SKILL.md + scripts) — ก๊อปทั้งโฟลเดอร์ไปวางที่ skill directory ของแพลตฟอร์มไหนก็ได้ (Openbot, Rakazo, Claude/ZCode skills) แล้วตั้งค่า key ตามข้างบน ไม่มี dependency อื่นนอกจาก node 18+

## brain.mjs (source)

แต่งตั้งครั้งแรกให้เขียนเนื้อหาด้านล่างนี้ลง `scripts/brain.mjs` (node >= 18, ไม่มี dependency นอก npm install)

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

const KEY_REQUIRED = new Set(['folders', 'new-folder', 'upload', 'attach', 'search', 'get'])

const MIME = {
  '.pdf': 'application/pdf', '.docx': 'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
  '.doc': 'application/msword', '.xlsx': 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
  '.pptx': 'application/vnd.openxmlformats-officedocument.presentationml.presentation',
  '.txt': 'text/plain', '.md': 'text/markdown', '.png': 'image/png', '.jpg': 'image/jpeg', '.jpeg': 'image/jpeg',
}

function loadConfig() {
  const url = process.env.INKSTONE_URL ?? DEFAULT_URL
  let key = process.env.INKSTONE_API_KEY ?? null
  const configPath = join(SCRIPT_DIR, 'config.json')
  if (!key && existsSync(configPath)) {
    try {
      const cfg = JSON.parse(readFileSync(configPath, 'utf8'))
      if (cfg.key) key = cfg.key
    } catch { /* malformed config — report below */ }
  }
  return { url: url.replace(/\/$/, ''), key, configPath }
}

const cfg = loadConfig()
function requireKey() {
  if (cfg.key) return
  console.error(`Missing INKSTONE_API_KEY.
  Option A: export INKSTONE_API_KEY=ink_...   (create the key on the brain instance: Settings -> MCP -> API keys)
  Option B: create ${cfg.configPath} with {"url":"https://brain.ai7.work","key":"ink_..."}`)
  process.exit(1)
}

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

async function loadPkg(name) {
  try { return await import(name) } catch { return null }
}

async function extractText(file) {
  const ext = extname(file).toLowerCase()
  if (ext === '.md' || ext === '.txt') return readFileSync(file, 'utf8')
  const tool = (cmd, args) => { const out = runTool(cmd, args); return out === null ? null : out }

  if (ext === '.pdf') {
    const unpdf = await loadPkg('unpdf')
    if (unpdf) {
      const pdf = await unpdf.getDocumentProxy(new Uint8Array(readFileSync(file)))
      const { text } = await unpdf.extractText(pdf, { mergePages: true })
      return text
    }
    const out = tool('pdftotext', ['-enc', 'UTF-8', file, '-'])
    if (out !== null) return out
    throw new Error('cannot convert PDF — run `npm install` inside the skill folder (unpdf), or install poppler for pdftotext')
  }
  if (ext === '.docx') {
    const mammoth = await loadPkg('mammoth')
    if (mammoth) {
      const mod = mammoth.default ?? mammoth
      return (await mod.extractRawText({ path: file })).value
    }
    const out = tool('markitdown', [file])
    if (out !== null) return out
    throw new Error('cannot convert DOCX — run `npm install` inside the skill folder (mammoth), or pip install markitdown')
  }
  if (ext === '.xlsx') {
    const xlsx = await loadPkg('xlsx')
    if (xlsx) {
      const lib = xlsx.default ?? xlsx
      const wb = lib.readFile(file)
      return wb.SheetNames.map(n => `## ${n}\n\n` + lib.utils.sheet_to_csv(wb.Sheets[n])).join('\n\n')
    }
    const out = tool('markitdown', [file])
    if (out !== null) return out
    throw new Error('cannot convert XLSX — run `npm install` inside the skill folder (xlsx), or pip install markitdown')
  }
  if (ext === '.pptx') {
    const out = tool('markitdown', [file])
    if (out !== null) return out
    throw new Error('cannot convert PPTX — pip install markitdown')
  }
  if (ext === '.doc') {
    const out = tool('textutil', ['-convert', 'txt', '-stdout', file]) ?? tool('antiword', [file])
    if (out !== null) return out
    throw new Error('cannot convert legacy .doc — use macOS textutil, antiword, or resave as .docx')
  }
  throw new Error(`unsupported type "${ext}" — supported: pdf, docx, doc, xlsx, pptx, txt, md`)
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
  return Promise.resolve().then(async () => {
    const raw = await extractText(resolve(file))
    const md = tidy(raw)
    if (!md) throw new Error('no text extracted — if this is a scanned PDF it needs OCR first (Google Drive OCR / Gemini / tesseract tha)')
    const out = outArg ? resolve(outArg) : resolve(file).replace(/\.[^.]+$/, '') + '.extracted.md'
    writeFileSync(out, md, 'utf8')
    const preview = md.slice(0, 400)
    console.log(JSON.stringify({ out, chars: md.length, preview }, null, 2))
  })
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
  if (KEY_REQUIRED.has(cmd)) requireKey()
  switch (cmd) {
    case 'doctor': {
      const deps = {}
      for (const name of ['unpdf', 'mammoth', 'xlsx']) deps[name] = Boolean(await loadPkg(name))
      const which = (c) => spawnSync('which', [c], { encoding: 'utf8' }).stdout.trim() || null
      console.log(JSON.stringify({
        url: cfg.url,
        key: cfg.key ? `${cfg.key.slice(0, 8)}…` : null,
        nodeEngines: deps,
        systemTools: { pdftotext: which('pdftotext'), markitdown: which('markitdown'), textutil: which('textutil') },
        hint: Object.values(deps).every(Boolean)
          ? 'PDF/DOCX/XLSX conversion ready (pure node).'
          : 'run `npm install` inside the skill folder to enable all node engines.',
      }, null, 2))
      break
    }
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

  brain.mjs doctor                                    check config + conversion engines
  brain.mjs folders                                   list folders
  brain.mjs new-folder <name> [--parent <nameOrId>]   create folder
  brain.mjs convert <file> [--out <md>]               PDF/DOCX/DOC/XLSX/PPTX -> markdown
  brain.mjs upload <md> --title <t> [--folder <name>] [--folder-id <id>]
                     [--tags a,b] [--attach <orig>] [--source <label>]
  brain.mjs attach <noteId> <file>                    attach original file to note
  brain.mjs search <query> [--mode ...]               search notes
  brain.mjs get <noteId>                              fetch one note

engines: pure-node (unpdf/mammoth/xlsx — run \`npm install\` in the skill folder)
         with system fallbacks (pdftotext / markitdown / textutil)
config:  env INKSTONE_API_KEY (+ INKSTONE_URL) or ${join(SCRIPT_DIR, 'config.json')}`)
      process.exit(cmd ? 1 : 0)
  }
} catch (err) {
  console.error(String(err.message ?? err))
  process.exit(1)
}
````
