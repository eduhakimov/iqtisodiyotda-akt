# QA jurnali — Iqtisodiyotda AKT

## Umumiy tekshiruv (2026-11-28)
- Statik tekshiruv (`tekshir.py`, barcha darslar): 0 xato.
- Brauzer (headless Chrome, har bir sahifa): JS xatolar 0; barcha w-py/w-trace/w-sql/w-web vidjet testlari yechim bilan o‘tdi; har sahifadagi tugmalar bosib ko‘rildi — xato yo‘q; 404 resurs yo‘q; buzilgan rasm yo‘q; © va profil havolasi bor.
- Emoji: manbada emoji bor, lekin dvigatel ularni qurishda SVG ikonga aylantiradi — qurilgan sahifada emoji qoldig‘i 0 (faqat dvigatel bezagi ✎ ☰ — dvigatel egasiga xabar berildi).
- Mobil (375px): toshish topildi (sarlavha, pager — dvigatelda tuzatildi; vidjet panjaralari, jadvallar, uzun fayl nomlari) → `tema.css` oxiriga «QA: mobil toshishdan himoya» bloki qo‘shildi. Natija: 0 sahifa toshadi.
- Mazmun: alohida agent barcha darslarni reja.py/kurs.py bilan solishtirdi, test kalitlari, faktlar, imlo tekshirildi; topilmalar qo‘lda tasdiqlanib tuzatildi (pastda).

## Tuzatildi
- m04: «Qaerda qulay» → «Qayerda qulay».
- m14: «Turing testi» → «Tyuring testi» (kursdagi boshqa darslar bilan bir xil).
- a01: jadval raqamlari tartibi (1.3 → 1.2 oldin keladi) tuzatildi.
## Tekshirildi, xato emas
- a13 «statistikani to‘qima» — bo‘lishsiz buyruq («to‘qimang» ning sen-shakli), to‘g‘ri.
- m06/a04/a05 dagi ruscha bank xabari va Access menyu nomlari — real interfeys iqtiboslari.
- a07, a09 dagi qo‘shimcha bo‘limlar (raqamli gigiyena, SI qoidalari) — reja mavzusini kengaytiruvchi amaliy qism, qoldirildi.
