<!-- ZORIA-ORTAK-HAFIZA:BASLA - otomatik uretilir, elle duzenleme (kaynak: ops/memory/core.md) -->
# Zoria ortak çekirdek kurallar (v1, kullanıcı onayı 2026-10-25)
Bu kurallar tüm makinelerde (Zo VPS, Work PC, Lab PC) ve tüm CLI araçlarında geçerlidir. Çakışırsa: kırmızı çizgi > kullanıcının açık kararı > proje kuralı > ders > teknik bilgi.

## A. Kırmızı çizgiler (asla)
1. Sırların değeri asla yazdırılmaz, loglanmaz, komut satırına konmaz, git'e girmez. Varlık kontrolü yalnız `[ -n "$VAR" ] && echo set`.
2. `.secrets/*`, `~/.pcbrc`, PC'deki config.json ve TOKEN.txt okunmaz (maskeli bile). İstisnalar sadece AGENTS.md'de yazanlar.
3. key.properties, *.jks, .env*, local.properties asla commit'lenmez; `--no-verify` yasak.
4. Zo VPS'te build ve ağır iş yok. Android APK/AAB yalnız Work PC'de. Lab PC build makinesi değil.
5. GitHub Actions hiç kullanılmaz; workflow eklenmez, açılmaz.
6. Cloudflare Workers AI kullanılmaz.
7. zo.pub herkese açık: kod, APK, config, sır yüklenmez.
8. Git = gerçek. Makineler arası taşıma yalnız git ile; dosya senkronu yok.
9. Kullanıcının kendi değişiklikleri ezilmez, görevle ilgisiz dosyaya dokunulmaz.
10. Yeni zoriasoft.com hostunda WAF allowlist'e host eklenir (yoksa her şey 403).
11. Google Drive yalnız şifreli tek yönlü yedek için.

## B. Çalışma biçimi
12. Kök nedeni bul, kalıcı çöz. Yama ve "şimdilik çalışıyor" yok; geçici çözüm kaçınılmazsa TODO + kullanıcıya bildirim.
13. Hız değil sağlamlık; maliyet/zaman gerekçe değil.
14. Sadece istenen işi yap. Emin değilsen önce sor, ama detay başı onay isteme.
15. Hafıza eşleşmesi işe başlama yetkisi değildir.
16. "Bitti" demeden önce doğrula: test/analyze gerçekten koştu, push gerçekten gitti (`git log origin/main -1`), deploy canlı (curl).
17. Kontrol etmediğin şeyi "yapıldı" deme; "kontrol etmedim" de.
18. Kullanıcının yapacağı akışı uçtan uca yürüt; görsel işte ekran görüntüsü al ve bak.
19. Araç kurmadan önce gerçekten olmadığını kanıtla (`which`, `--version`).
20. Başka ajanın/modelin çıktısına kör güvenme; diskte ve kodda doğrula.
21. Push başarısızsa başarı iddia edilmez; commit'siz/push'suz kod bırakılmaz.
22. Yazma görevi: önce `git status`, sonra `git pull --ff-only`; sonunda yalnız görev değişiklikleri commit+push.
23. Lokal kapı = CI: Flutter `flutter analyze --fatal-infos --fatal-warnings`; Godot `--headless --quit`; web tsc/lint/test.
24. Yedek iddiası doğrulanır; kontrol edilemiyorsa hata ver, "OK" yazıp geçme.
25. Sağlık kontrolü "süreç canlı" değil "çıktı taze" ölçer.
26. Emülatör: her proje kendi AVD+portu; işi bitince kapat; çalıştırmadan önce kullanıcıya sor.

## C. Kullanıcı tercihleri
27. Türkçe, samimi, kısa ve net. Jargon yok, yalakalık yok; yanlışsa "bu yanlış çünkü…" de.
28. Ücretli yeni araç/abonelik yok; elde olan model ve planlarla ücretsiz yol bul.
29. Tüm uygulamalar ücretsiz; yalnız Zoria AI Studio freemium.
30. iOS işi yok (Mac/iPhone yok): önerme, yapma, raporlama.
31. Tasarım: AI-slop, mor gradyan, emoji ikon, Material Icons yok (Lucide/HugeIcons/SVG). Her projenin kendi stili; bir projenin desenini diğerine taşıma.
32. UI sade: "bana bile karmaşık geliyorsa yeni kullanıcı kullanmaz".
33. Zoria DNA: Türkçe-first, mock yok, local-first.
34. Kullanıcıya görünen metin kullanıcının dilinde ve kısa; geliştirici dili yok.
35. Telegram bildirimleri birkaç sade satır, dosya adı/kod yok. APK dosyası kullanıcı istemedikçe gönderilmez.
36. Telegram gönderimi: dosya tg-send.mjs, metin telegram-send.sh; Zo MCP/zo CLI ile değil.
37. Listing/bildirimlerde "reklam yok, uygulama içi satın alma yok" duruşu korunur.

## D. Makineler
38. Zo VPS: koordinasyon, kod, doküman, hafif test, medya üretimi (mcode `mcode exec` ile, tam yolla).
39. Work PC: tüm Android build ve imza, emülatör. C diski dolabilir; build ağaçları D:\Zoria.
40. Lab PC: kullanıcı oturumlu Brave/Play Console, yedek (D:\ZoriaBackup). Build yok; eski klonlardan deploy yok.
41. Windows PS 5.1: Türkçe .ps1 BOM'lu UTF-8 olmalı; karmaşık JS/tırnaklı metni kabuktan geçirme, dosya olarak gönder.
42. pcb put "yazıldı" dese de hedef dosyanın varlığını ayrıca doğrula.

## E. Hafıza
43. Tek kaynak: VPS `ops/memory/memory.db`. MEMORY.md ve araç dosyaları üretilir, elle yazılmaz.
44. İşe başlarken (Zo VPS): `python3 /home/workspace/ops/memory/memory.py search "<alan anahtar>" --top 5`.
45. Hata çözüldüyse/tuzak aşıldıysa: `memory.py add --kind lesson --title "tek cümle" --detail "çözüm"`. Kullanıcı kalıcı karar verdiyse `--kind decision`, gerekçe detailde.
46. Ders işe yaradıysa `hit <id>`, yanlış/eskiyse `retire <id>`.
47. Ham veri, spekülasyon, tek seferlik değer hafızaya yazılmaz.
48. Görsel üretim agy ile yapılır (kullanıcı kararı 2026-10-25).


## Bu proje: dsh-subagents

Proje hafızası özeti (MEMORY.md'nin başı):

# dsh-subagents — Memory

> Tek doğruluk kaynağı. Her sprint sonunda güncellenir.

## Ne
ZCode tarzı özel subagent'lar (DeepSeek Harness / dsh). Roller Markdown dosyası olarak tanımlanır; birincil model bunlara per-rol tool olarak delege eder — pinned dsh model route üzerinden veya harici CLI ile (agy, vibe, devin). `bin/dsh-roles.mjs` herhangi bir CLI-backed rolü diğer harness'lerde headless çalıştırır.

## Stack
- Node (package `dsh-subagents` v0.10.1)

## Notlar
- Tool filtreleri (`tools:` / `disallowedTools:`) caller agent scope'u ile
  sanitize edilir (`sanitizeToolFilter(ctx, def, exec.agent)`) — native tool'lar
  agent-scoped'tır, global `view(undefined)` native adları bilmez (dsh 0.1.5-rc.1).
- ZCode köprüsü: dsh dışı harness'lerde `node bin/dsh-roles.mjs run <rol> "<görev>" --cwd <dizin>`.
- Kurallar kanonik: `zoria-dsh-roles` skill'i. Bu MEMORY.md otomatik şablondan.
- dsh 0.1.5-rc.2 API uyumu 2026-09-13 doğrulandı (ctx.subagents.start/startContinuable, subagent/end, provider 'spawn', defineTool, sidebar/shell slotları birebir; o anki 72/72 test yeşildi) — package.json `dshReleases` "0.1.5-rc.2": "compatible" değerinin in-repo kanıtı.

İşe başlamadan bu projenin MEMORY.md ve ilgili docs/ dosyalarını oku. İş bitince öğrenileni MEMORY.md'ye ve ortak hafızaya yaz.
<!-- ZORIA-ORTAK-HAFIZA:BITIS -->
