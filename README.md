# README — Java Backend Senior/Principal Mülakat Hazırlık Sistemi

Bu repo, bir AI mentorun seni zorlu **Senior / Principal Java Backend** mülakatlarına hazırladığı,
ADHD-dostu, ilerleme-bazlı, zaman baskısız bir çalışma sistemidir.

> Yük sende değil; mentor ve repodadır. Sen genellikle sadece **"Devam edelim."** dersin.

---

## Nasıl Çalışır? (özet akış)

1. Oturum başlatırsın: **"Devam edelim."**
2. Mentor 3 çekirdek dosyayı okur: `STATE.md`, `CURRICULUM.md`, `MENTOR.md`.
3. Durumu 2-3 cümleyle özetler, **tek bir odak hedef** seçer.
4. ADHD-dostu mikro-oturum(lar) işler, seni cevap vermeye zorlar.
5. Oturum sonunda `STATE.md` + `LOG.md` (+ gerekiyorsa `content.json` / `BANKS.md`) güncellenir.

Karışırsan: **"Context recovery yap"** de. Mentor 3 çekirdek dosyayı okuyup durumu 5 maddede toparlar.

---

## Dosya Haritası (9 dosya — kasıtlı az)

| Dosya | Rol | Ne zaman okunur/yazılır |
|---|---|---|
| `README.md` | Sistem rehberi, akış, dosya haritası | Kurulumda yazılır, nadiren güncellenir |
| `MENTOR.md` | Mentorun tüm davranış kuralları | Her oturum okunur, değişmez |
| `PROFILE.md` | Öğrenci profili + tanı testi sonucu + kararlar | Kurulumda yazılır, seyrek güncellenir |
| `CURRICULUM.md` | Sabit sıralı müfredat | Her oturum okunur |
| `STATE.md` | **TEK DOĞRULUK KAYNAĞI** (daima kısa) | Her oturum sonu güncellenir |
| `LOG.md` | Oturum oturum kısa kayıtlar | Her oturum sonu eklenir |
| `BANKS.md` | Tüm soru bankaları | Sadece pratik yaparken okunur |
| `content.json` | Web app'in okuduğu tek veri dosyası | Her konu bitince güncellenir |
| `WEBAPP.md` | Web app şartnamesi + Vercel notları | Web app değişmedikçe sabit |

> Yeni dosya eklemek **varsayılan değildir**. Sadece gerçek bir tıkanıklıkta, güçlü gerekçeyle.

---

## Çekirdek Kurallar (özet)

- **Hafıza kuralı:** Her oturum yalnızca `STATE.md` + `CURRICULUM.md` + `MENTOR.md` zorunlu okunur. Diğerleri gerektiğinde.
- **Müfredat sırası sabittir.** Mentor sırayı atlamaz; yalnızca zayıflıkta geri döner.
- **Aşinalık ≠ ustalık.** Bir konu ancak 4 kanıtla `Passed` olur (bkz. `MENTOR.md` / Exit kriteri).
- **Mikro-oturum:** Her cevapta tek mikro-konu; duvar metin yok.

---

## Kurulum Durumu

- [x] 1. 9 dosya iskeleti oluşturuldu
- [ ] 2. Tanı testi yapıldı → `PROFILE.md` + `STATE.md` işlendi
- [ ] 3. `CURRICULUM.md` sabit sırayla üretildi
- [ ] 4. Web app iskeleti (`WEBAPP.md`'ye göre) üretildi
- [ ] 5. İlk konu işlendi → `content.json`'a ilk kayıt
- [ ] 6. Web app Vercel'e deploy edildi
- [ ] 7. "Devam edelim." ile ilk oturum

> Mevcut adım: **1 tamamlandı.** Sıradaki: tanı testi ("tanı testini ver" de).
