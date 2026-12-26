# Çalışma Günlüğü - Sekiz-Silindir

> En yeni kayıt en üstte. Kayıtlar gunluk-ekle.ps1 ile eklenir; saat elle yazılmaz.
> Eski kayıt düzenlenmez, silinmez. Bu dosyaya ŞİFRE / ANAHTAR DEĞERİ YAZILMAZ.

---

## 2026-12-26 01:32:29 · claude-opus-5-6 · Sürüm 1.5: telefonda online düğmeler, otomatik güncelleme

**Ne yapıldı:** Davet bağlantısıyla telefondan girenlerde görünmeyen çubuk ve ateş düğmeleri düzeldi, göstergeler düğmelerin altında kalmıyor. Yuvarlak çubuk yeniden varsayılan. Kurulu Windows ve Android sürümü yeni sürümü menüde haber verir, istenirse indirip özetini denetleyerek kurar.
**Nerede:** oyun/, katil.html, paket/, surum.json, README.md
**Durum:** çalışıyor
**Sonraki adım:** yok
**Not:** 1.4 ve öncesi kendini güncellemez, bir kez elle kurulur. Android güncellemesi öykünücüde denendi, gerçek telefonda denenmedi.
**Kayıt anındaki HEAD:** main @ b475357, çalışma ağacı temiz

---

## 2026-12-25 20:36:41 · claude-opus-5-6 · Surum 1.4: oyuncu adi, skor siralamasi, canli tablo

**Ne yapıldı:** Kalici oyuncu adi, ada gore skor siralamasi ve mac sirasinda canli skor tablosu (Tab, Share, telefonda kursu dugmesi) eklendi. Web sayfasi kucuk sayfa ve ayri veri dosyasi olarak acilir.
**Nerede:** js/kariyer.js, js/arayuz.js, js/magaza.js, js/dokunmatik.js, web/
**Durum:** bekliyor
**Sonraki adım:** Onayla commit ve push, sonra canli acilis suresi ve canli oda denetimi
**Not:** Siralama yalniz cihazdaki kayittan; butun oyunculara acik siralama yok.
**Kayıt anındaki HEAD:** main @ ec1ef32, commit'lenmemiş değişiklik VAR

---

## 2026-12-25 20:07:22 · claude-opus-5-6 · Tarayici surumu hizli acilir

**Ne yapıldı:** 45 MB'lik tek sayfa yerine 104 KB sayfa, ayri kod ve veri dosyasi. Yuzde gorunur, kopan indirme kaldigi yerden surer, ikinci acilis cihazdan olur. Bazi virus programlari buyuk sayfayi yarim dakika tutuyordu.
**Nerede:** index.html, oyun/, paket/Sekiz-Silindir.html
**Durum:** bekliyor
**Sonraki adım:** Kullanici onayiyla commit ve push, sonra canlida sure olcumu
**Not:** Oyun kodu ve indirilen paketler degismedi, surum ayni.
**Kayıt anındaki HEAD:** main @ ec1ef32, commit'lenmemiş değişiklik VAR

---

## 2026-12-25 17:24:01 · claude-opus-5-6 · Surum 1.3.26359.1719: 12 kisilik online, takimlar, magaza, atolye, lig

**Ne yapıldı:** Online oda 12 kisiye cikti; davetli oyunu kendi cihazinda cizer. 2-4 takim, zirh katmani, uzun gorevler, magaza, arac atolyesi, Takim Ligi, celik kanca, yan testere, surpriz sandiklar, duzeltilen dokunmatik cubuk.
**Nerede:** index.html, katil.html, paket/
**Durum:** bekliyor
**Sonraki adım:** Kullanici onayiyla commit ve push
**Not:** Online odada herkesin surumu ayni olmali; farkliysa davetli goruntuyle oynar.
**Kayıt anındaki HEAD:** main @ ec1ef32, commit'lenmemiş değişiklik VAR

---

## 2026-12-25 15:38:05 · claude-opus-5-6 · Ses duzeltmesi

**Ne yapıldı:** Acilis filmi tarayicida sessiz basliyordu; ses izni yoksa ilk dokunus beklenir ve film sesli baslar. Film bitince menu muzigi kendiliginden girer. Film ve muzik yukseltildi, menude arkadaki dovusun sesi kisildi.
**Nerede:** index.html, paket/, surum.json
**Durum:** çalışıyor
**Sonraki adım:** yok
**Not:** yok
**Kayıt anındaki HEAD:** main @ ec1ef32, commit'lenmemiş değişiklik VAR

---

## 2026-12-25 15:06:10 · claude-opus-5-6 · Ilk yayin: 1.2.26359.1503

**Ne yapıldı:** Tarayici, Windows ve Android surumleri ilk kez yayin klasorune alindi. Kurulum dosyasi 100 MB siniri yuzunden parcali, is akisi birlestirip ozetini denetler.
**Nerede:** index.html, katil.html, paket/, surum.json, .github/workflows/yayinla.yml
**Durum:** çalışıyor
**Sonraki adım:** yok
**Not:** Bu depo yalniz hazir paketleri tasir.
**Kayıt anındaki HEAD:** main @ ec1ef32, commit'lenmemiş değişiklik VAR

---
