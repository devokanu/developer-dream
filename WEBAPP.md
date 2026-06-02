# WEBAPP — Basit Mobil Tekrar/Mock Web App Şartnamesi

> Web app ana öğrenme yeri **değildir**, öğretmen **değildir**.
> Sadece mobil tekrar ve mock mülakat test aracıdır.
> Başarısı: öğrencinin 2-5 dakikalık boşluklarda soru çözebilmesi (özellik sayısı değil).

---

## 1. İçerik (özellikler)
- Konu listesi
- Konu detay sayfası (özet, key concepts, common mistakes, mülakat soruları)
- Kısa tekrar notları
- Gizli/aç cevap (shortAnswer / deepAnswer)
- "Bana 5 rastgele soru sor" modu
- Konu-bazlı mock + karışık mock
- Zayıf sorular listesi (`weak: true`)
- Basit arama
- Mobil-öncelikli layout

---

## 2. Teknik Kısıt (over-engineering YASAK)
İlk sürüm **statik ve minimal**:
```
HTML + CSS + vanilla JavaScript + content.json
```
İLK SÜRÜMDE KULLANILMAZ: React, Next.js, backend, database, authentication, user account,
complex state management, component library.

YASAK: auth, database, user account, dashboard, animation, gamification, LMS feature,
admin panel, backend API.

> İleride öğrenci açıkça isterse ve sistem zaten çalışıyorsa, sade yapı bozulmadan
> framework geçişi AYRICA değerlendirilebilir.

---

## 3. İçerik Okuma
- App, içeriği **bir dosya listesi** üzerinden okuyacak şekilde yazılır
  (örn. `const CONTENT_FILES = ["content.json"];`).
- Başlangıçta yalnızca tek `content.json` kullanılır.
- İleride domain-bazlı bölme yapılırsa (`content-java.json` vb.) app kırılmaz.

---

## 4. `content.json` Sabit Schema
```json
{
  "version": "1.0",
  "topics": [
    {
      "id": "core-java-jvm-001",
      "domain": "Core Java",
      "module": "JVM Fundamentals",
      "title": "JVM Architecture",
      "difficulty": "medium",
      "status": "review",
      "summary": "Tek paragraf kısa Türkçe özet.",
      "keyConcepts": ["Class Loader", "Bytecode", "JIT Compiler"],
      "commonMistakes": ["JVM ile JRE kavramlarını karıştırmak."],
      "questions": [
        {
          "id": "q-core-java-jvm-001",
          "type": "interview",
          "level": "senior",
          "question": "JVM nedir ve Java kodunun çalışmasındaki rolü nedir?",
          "shortAnswer": "Kısa model cevap.",
          "deepAnswer": "Daha derin mülakat cevabı.",
          "tags": ["jvm", "core-java"],
          "weak": false
        }
      ],
      "review": { "lastReviewed": null, "nextReview": null, "strength": 0 },
      "tags": ["core-java", "jvm"]
    }
  ]
}
```

### Sabit Enum Değerleri (dışına çıkma)
```
difficulty:      easy | medium | hard
status:          review | weak | passed
question.type:   interview | deep-dive | code | debugging | system-design | behavioral | review
question.level:  junior | mid | senior | principal
```

### Kontrollü Büyüme
- Varsayılan: tek `content.json`.
- Aşırı büyürse **bir kez** domain-bazlı bölme yapılabilir:
  `content-java.json / content-spring.json / content-db.json / content-system-design.json`.
- Veritabanı/backend/auth/karmaşık content management KURULMAZ.

---

## 5. Dosya Yapısı (önerilen, web app üretildiğinde)
```
/webapp
  index.html
  style.css
  app.js
  content.json   (repo kökündeki ile senkron veya buraya kopya)
```
> Not: Web app **iskeleti henüz üretilmedi.** "Web app iskeletini üret" dediğinde oluşturulur.

---

## 6. Vercel Deploy Notları
- Statik site; build step gerekmez.
- Vercel'de "Other / No framework" olarak deploy edilir; output dizini web app kökü.
- `content.json` aynı dizinden `fetch` ile okunur (CORS sorunu olmaması için relative path).
- Güncelleme akışı: `content.json` değişir → git push → Vercel otomatik yeniden deploy.
