# AGENTS.md — SDSCRM GitHub çalışma sözleşmesi

R11 taslak geçiş · 2026-12-11

Kullanıcının kararı: sgoxel/SDSCRM public kalır, GitHub ana geliştirme merkezi hedefidir; yalnız demo verisiyle çalışılır. Boş ve sentetik veri içeren rapor şablonları public depoda bulunabilir. Gerçek kişi/kurum kayıtları, özel rapor içerikleri, parolalar, token, config.env, gerçek DB, yedek ve özel Drive bağlantıları yayımlanmaz. Önceki özel kaynaklar ve geçmiş korunur.

## Başlangıç
README, CHANGELOG, Roadmap, PRODUCT_REQUIREMENTS, ARCHITECTURE, QUALITY_GATES ve mevcut kaynakları sırayla incele. Eksik aktarılmış belgeyi var sayma; özel aslına erişip kamuya uygun hale getir. Aktif görev RB-01 / CRM-001 kapanmadan CRM-002 yok. Kullanıcıdan tasarım veya sürüm onayı bekleme.

## Kalite
Analiz → denetim → kök neden → geliştirme → yeni QA → puan → doğrulama → teslim. Fonksiyonellik, Roadmap, UI ve UX ayrı ayrı en az 8/10; her biri önceden tanımlı beş ölçülebilir 0–2 kontrol. Kanıtsız kabul yok. Eski QA_SOURCE kullanım dışı; güncel gereksinimlerden bağımsız yeni birikimli QA korunur. Windows 10/11 x64 uyumluluğu zorunlu; native Windows/insan testi isteğe bağlı ve yapılmadıysa N/E. Güvenlik, rol ayrımı, migration, yedek/restore ve veri bütünlüğü korunur.

## Kaynak ve yayın
Tek kanonik Git çalışma ağacı hedefle. Geçmişi ve yerel veri dizinlerini silme, force push yapma. Kamuya açık Git geçmişini ve dosyaları hassas bilgi açısından denetlemeden yükleme. Geliştirme commit ve testlerle, dağıtım doğrulanmış açık uygulama ve tam ZIP ile ayrı izlenir; son üç doğrulanmış sürüm korunur. GitHub Releases hedefidir; tam aktarım ve release eşliği doğrulanmadan kabul verme. Sites ve demo yalnız sentetik veri, üretim uygulamasından ayrı. FTP dağıtımı ayrı yetki ve ortam gerektirir. Her oturum CHANGELOG ve Roadmap durumunu güncelle, test edilmemişi test edilmiş gösterme.
