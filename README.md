# 🧑‍💻 AI Coding Rules & Prompts

Repository ini berisi **aturan, standar, dan prompt template** untuk bekerja dengan AI sebagai partner coding.  
Tujuan utama repo ini adalah agar hasil kode yang dibuat AI tetap konsisten, sederhana, bersih, dan sesuai prinsip serta standarisasi yang saya pegang.

---

## 🎯 Tujuan
- Menghindari AI membuat kode yang terlalu kompleks atau tidak sesuai permintaan.
- Menjaga kualitas kode sesuai prinsip **Clean Code**, **DRY**, dan **SOLID**.
- Menetapkan standar penulisan untuk React, Next.js, NestJS, TypeScript, dan teknologi lain.
- Menyediakan reusable prompt sehingga tidak perlu mengulang instruksi dari awal.

---

## 📂 Struktur Repository
```
ai-coding-rules/
├── README.md              # Dokumentasi utama (file ini)
├── prompts/
│   ├── react.md           # Prompt & aturan khusus React / Next.js
│   ├── nestjs.md          # Prompt & aturan khusus NestJS
│   ├── database.md        # Prompt & aturan query, ORM, schema
│   └── general.md         # Prinsip umum (clean code, DRY, naming)
├── standards/
│   ├── eslint-rules.md    # Aturan linting & formatting
│   ├── folder-structure.md# Struktur folder standar
│   └── typescript.md      # Preferensi TypeScript
└── examples/
    ├── good-code.md       # Contoh kode sesuai standar
    └── bad-code.md        # Contoh kode yang harus dihindari
```

---

## 🧑‍💻 Cara Menggunakan
1. Saat bekerja dengan AI (misalnya ChatGPT, Claude, atau lainnya), sertakan instruksi:
   ```
   Gunakan rules dari repo ini: [link ke repo GitHub].
   ```
2. Pilih aturan sesuai kebutuhan:
   - `prompts/react.md` → untuk development React/Next.js
   - `prompts/nestjs.md` → untuk backend NestJS
   - `standards/eslint-rules.md` → untuk linting & formatting
   - `general.md` → prinsip umum
3. Jika AI melenceng, ingatkan dengan:
   ```
   Sesuaikan kembali dengan rules dari repo ini.
   ```

---

## 📖 Prinsip Utama
- **Sederhana lebih baik daripada kompleks.**
- **DRY (Don't Repeat Yourself)** → hindari duplikasi kode.
- **Clean Code** → penamaan jelas, struktur rapi, minim komentar berlebihan.
- **Consistency** → gunakan gaya dan pola yang sama di seluruh project.
- **Minimalism** → hanya gunakan library tambahan jika benar-benar diperlukan.

---

## 📝 Contoh Prompt
```text
Buatkan komponen React bernama `SelectCheckbox` sesuai aturan pada `prompts/react.md`. 
Gunakan TypeScript, styling dengan Tailwind, dan ikuti prinsip DRY.
```

---

## 📌 Catatan
- Repo ini akan terus berkembang seiring kebutuhan saya dalam menggunakan AI untuk coding.
- Bisa difork atau diadaptasi sesuai standar tim/proyek masing-masing.
