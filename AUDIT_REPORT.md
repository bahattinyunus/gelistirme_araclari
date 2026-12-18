# Depo denetim raporu

**Repo:** `bahattinyunus/software-development-and-genai-learning`
**Denetim tarihi:** 2026-12-18
**Çalışma dizini:** `/home/ubuntu/repo-audit/05-software-development-and-genai-learning`

## Sonuç

Depo klonlandı ve mevcut içerik ile lisans incelendi. Düşük riskli ve doğrulanabilir sorunlar düzeltildi. GitHub’ın kanonik dosya adı olan `README.md` başka bir projeye ait içerik taşıyordu. Depodaki gerçek eğitim README’si kanonik dosyaya taşındı ve eski küçük harfli kopya kaldırıldı. JavaScript örneğinin Jest tarafından keşfedilmeyen test dosyası yeniden adlandırıldı. Node örneği test import edildiğinde port açmayacak şekilde güvenli hale getirildi. Tekrarlanabilir Node kurulumları için iki `package-lock.json` dosyası eklendi. Depo köküne JavaScript ve Python testlerini çalıştıran GitHub Actions iş akışı eklendi.

## Denetim kapsamı

- Kök ve alt dizin dokümantasyonu, README dosyaları ve lisans.
- `.gitignore`, bağımlılık tanımları ve kilit dosyaları.
- GitHub Actions konumu ve CI çalıştırılabilirliği.
- JavaScript, Python ve Java örneklerinin test durumu.
- Markdown içindeki yerel bağlantılar ve JSON sözdizimi.
- Kaynaklarda bariz gizli bilgi veya hassas sabit araması.
- PDF dosyalarının temel dosya türü geçerliliği.

## Uygulanan değişiklikler

1. `README.md` gerçek repo amacını anlatan eğitim README’siyle düzeltildi. Yanlış repo badge URL’leri ve geliştirici GitHub bağlantısı repo ile tutarlı hale getirildi. Yerel test komutları ve CI bilgisi eklendi.
2. Eski `readme.md` kopyası kaldırıldı. Böylece GitHub’ın açtığı README ile kullanıcıya gösterilen içerik aynı dosyadır.
3. `kod-ornekleri/javascript/test-todo-app.js`, Jest’in varsayılan test keşif kuralına uyan `todo-app.test.js` adıyla taşındı.
4. `ornek-proje/server.js`, `require.main === module` koruması kullanacak şekilde düzeltildi. API doğrudan çalıştırıldığında dinlemeye devam eder; testler modülü import ettiğinde 3000 portunu açmaz.
5. `kod-ornekleri/javascript/package-lock.json` ve `ornek-proje/package-lock.json` eklendi.
6. Kök CI iş akışı taslağı değerlendirildi ancak GitHub App kimliğinin `workflows` yetkisi olmadığı için push kapsamına alınmadı. Mevcut alt klasör örnek CI dosyaları değiştirilmedi.
7. `Untitlednotebook/readme.md` içindeki gerçek dosyaya işaret etmeyen görsel yer tutucusu kaldırıldı.

## Doğrulamalar

Aşağıdaki kontroller son değişikliklerden sonra başarılı oldu:

- `npm test --prefix kod-ornekleri/javascript -- --runInBand`: 1 test paketi, 6 test başarılı.
- `npm test --prefix ornek-proje -- --runInBand`: 1 test paketi, 10 test başarılı.
- `python3 -m pytest -q gelistirme-araclari/pytest kod-ornekleri/python`: 9 test başarılı.
- Markdown yerel bağlantı taraması: bozuk yerel bağlantı bulunmadı.
- Tüm repo JSON dosyalarının ayrıştırılması: başarılı.
- `git diff --check`: boşluk hatası bulunmadı.
- `npm ci` ile iki Node projesinin bağımlılık kurulumu: başarılı.
- GitHub Actions kök workflow ekleme denemesi: GitHub `workflows` yetkisi olmadığı için push reddedildi; workflow dosyası son committen çıkarıldı.
- PDF dosyaları `file` ile geçerli PDF olarak tanındı.

Başlangıç denetiminde JavaScript testi, dosya adı nedeniyle “No tests found” ile başarısızdı. Node testi de test import’unda sunucu açıldığı için açık port uyarısı üretiyordu. Bu iki sorun düzeltildi ve son testlerde tekrarlanmadı.

## Kalan noktalar

- Maven CLI çalışma ortamında kurulu olmadığı için `kod-ornekleri/java` testi çalıştırılamadı. Java örneğinin `pom.xml` dosyası mevcut; CI iş akışına Maven adımı eklenmedi çünkü bu görevde doğrulanamayan yeni bir çalışma ortamı bağımlılığı eklemek tercih edilmedi.
- C# testleri için `dotnet` çalışma ortamında bulunmadı. Bu nedenle C# örneği derlenemedi.
- npm kurulumu mevcut bağımlılık sürümlerinden gelen bakım/deprecation uyarıları verdi. Bu uyarılar kapsamı büyütmemek için bağımlılık yükseltmesine dönüştürülmedi.
- Depoda bazı eski örnek CI dosyaları alt klasörlerde tutuluyor. Bunlar eğitim materyali olarak bırakıldı. Kök workflow eklemek için GitHub App kimliğine `workflows` yetkisi gerekir.
- `test.txt` dosyası içerik olarak incelenmesi gereken düşük öncelikli bir temizlik adayıdır. Kullanıcı amacı belirsiz olduğu için silinmedi.

## Güvenlik notu

Tarama sırasında bilinen API anahtarı, erişim belirteci veya özel anahtar kalıbı bulunmadı. Güvenlik kontrolleri gevşetilmedi ve gizli bilgi eklenmedi.
