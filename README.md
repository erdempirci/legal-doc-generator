<div align="center">

# Legal Doc Generator

**Fill-in Turkish legal document templates with live preview and A4 print/PDF** · Canlı önizlemeli, A4 yazdırma/PDF çıktılı Türkçe hukuki belge şablonları

[Live / Canlı](https://legal-doc-generator-gamma.vercel.app) · [English](#english) · [Türkçe](#türkçe)

</div>

---

## English

### About
Pick a document, fill in your details and see the document update live. The result is printed or saved as an A4 PDF from the browser's print dialog.

### Templates
Eviction undertaking (tahliye taahhütnamesi), residential lease, commercial lease, rent increase and notice letter, enforcement request without judgment (ilamsız icra takip talebi, form no. 1), general notary warning letter, consumer arbitration committee petition, standard employment contract (Labour Law 4857), resignation and termination letter, employee release (ibraname), vehicle sale and deposit protocol, company vehicle handover record, website KVKK privacy and cookie notice, distance sales contract and pre-information form.

The template list lives in `src/data/documents.ts`.

### Tech stack
Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, lucide-react, clsx, tailwind-merge.

### Getting started
```bash
npm install
npm run dev      # http://localhost:3000
npm run build
```

### Disclaimer
The templates are general examples, not legal advice. Have important documents checked by a lawyer.

---

## Türkçe

### Hakkında
Belgeyi seçin, bilgilerinizi girin, belge canlı önizlemede güncellensin. Çıktı tarayıcının yazdırma penceresinden A4 olarak yazdırılır ya da PDF kaydedilir.

### Şablonlar
Tahliye taahhütnamesi, konut kira sözleşmesi, işyeri kira sözleşmesi, kira artış ve ihtar bildirimi, ilamsız icra takip talebi (örnek no: 1), genel noter ihtarnamesi, tüketici hakem heyeti başvuru dilekçesi, standart iş sözleşmesi (4857 sayılı Kanun), istifa ve fesih dilekçesi, personel ibranamesi, araç satış ve kapora protokolü, şirket aracı zimmet ve teslim tutanağı, web sitesi KVKK aydınlatma ve çerez politikası, mesafeli satış sözleşmesi ve ön bilgilendirme.

Şablon listesi `src/data/documents.ts` dosyasındadır.

### Teknoloji
Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, lucide-react, clsx, tailwind-merge.

### Kurulum
```bash
npm install
npm run dev      # http://localhost:3000
npm run build
```

### Uyarı
Şablonlar genel örneklerdir, hukuki tavsiye değildir. Önemli belgeleri bir avukata kontrol ettirin.
