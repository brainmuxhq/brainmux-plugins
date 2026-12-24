# brainmux — proje talimatları

## 👥 Bu oturumun işi (Ali, 18 Eki 2026)
Bu oturum YALNIZ bu depodan sorumludur; deponun bütün işini baştan sona kendisi yürütür.
Kardeş depoların ya da sunucunun işine karışmaz. Ayrıntı: `~/.claude/CLAUDE.md` ("Çalışma alanı", "Ana hedef").
Sorun / başka alana ait iş / Ali'nin onayını beklerken takılma → `SendMessage` `to: "hq"`.

Global çalışma tarzı `~/.claude/CLAUDE.md`'de (test-önce, direkt/öz, over-engineering yok,
yama/paralel-katman yok). Bu dosya **brainmux'a özel** teknik kurallar + karar kaydıdır.

## 🧠 EN BÜYÜK İLKE — brainmux'un işi TAM OLARAK bu
**Olgun açık-kaynak çekirdekleri al → izole et (container + pin/mirror) → üstüne İNCE wrapper yaz (yalnız BİZİM özelleştirmelerimiz).**
Çekirdeği **asla yeniden yazmayız.** Biz 2 kişiyiz (Ali + Claude); upstream'in ~100 maintainer'ı çekirdeği geliştirsin. Biz onların çekirdeğini **kendi ihtiyacımıza göre** paketler + özelleştiririz. **"Aynı çekirdek — bizim paketleme + wrapper."** brainmux'un tüm işi budur; her yeni plugin bu kalıptan doğar.
- **Vendor + pin, FORK ETME.** Sürümü digest/SHA ile pinle + kendi GHCR'ımıza mirror'la → güncellemeleri **biz istediğimizde** alırız (upstream-ölüm sigortası + kontrollü update). MIT → fork yalnız gerçek özelleştirme ihtiyacı çıkarsa, ileride.
- **Wrapper = ince kontrol katmanı** (kurulum/serve/config, telemetri-off default, bizim komut/araç adları, tuning). Çekirdek mantığı bizim kodumuz değildir.
- **Örnekler:** `LiteLLM` (Anthropic↔OpenAI çeviri çekirdeği — container + digest-pin + GHCR mirror) · planlanan **kod-belleği** plugin'i (aday çekirdek `CodeGraph`, aynı kalıp).
- Lisans/notice'ı koru. Detay: `~/.claude/projects/.../memory/vendoring-house-style.md`.

## Ne bu proje
**brainmux** = LLM tooling markası + monorepo. Claude Code için plugin ailesi barındırır.
- **İlk plugin: `llmproxy`** (paket: `llmproxy` / `@brainmux/llmproxy`, komut: `bmux`) —
  Claude Code'u ucuz/alternatif LiteLLM "beyinleri" arasında yönlendirir ve grunt/tespit
  işini onlara **delege** eder, böylece Opus (Anthropic abonelik kotası) sadece mimari +
  review + fix'te kullanılır.
  (Not: public ad `llmproxy` — "claude" adı PUBLIC üründe kullanılmaz → Anthropic marka riski.
  Prototip `claude-proxy` klasörü migration sonrası silindi.)
- **Repo:** `brainmuxhq/brainmux-plugins` (monorepo). **Marketplace:** `/plugin marketplace add brainmuxhq/brainmux-plugins`.
- **Değer:** darboğaz Anthropic kotası (Pro 5x). Proxy beyinleri OpenRouter'da ayrı sayaçta
  çalışır → abonelik kotasına dokunmaz.

## Marka / altyapı
- Domain: **brainmux.com** (Cloudflare'de register, 2026-09-01).
- GitHub org: **`brainmuxhq`** (bare `brainmux` handle dolu — 2012 ölü kullanıcı). Marketplace repo bunun altında.
- npm scope: **`@brainmux/*`**.
- Sahiplik: Ali'nin şahıs firması (yazılım) altında.
- Claude Code = **kullanıcının kendi kurulumu** (proprietary, biz bundle/dağıtım YAPMAYIZ; sadece env set ederiz).

## Mimari kararlar (onaylı — 2026-09-01)
- **Dağıtım:** Claude Code **plugin**'i (marketplace) birincil; npm opsiyonel. Monorepo (npm workspaces), `plugins/<ad>/`, `.claude-plugin/marketplace.json`.
- **Dil:** Node/TypeScript.
- **Kod ↔ state ayrımı:** kod = plugin (versiyonlu). State = `~/.brainmux/` (BRAINMUX_HOME): `brains.yaml` · `.env` · `generated/` · `data/postgres`.
- **Config SSOT:** `brains.yaml` (zod) → **generate** → LiteLLM config + compose + init sql. "beyin ekle" = tek yaml düzenleme → regen → up.
- **Runtime:** Docker. Beyin başına 1 LiteLLM (wildcard `*`), **1 Postgres** (per-brain DB, spend/UI/growth için tutulur).
- **Routing = PORT.** Claude Code proxy'ye **opak/hash model id** yollar (test edildi 2026-09-01) → model-adına göre tek-instance routing İMKANSIZ. Beyin ayrımı port ile (bmux `ANTHROPIC_BASE_URL` set eder).
- **Kontrol paneli:** Claude Code + `bmux` **birincil** (declarative, `brains.yaml`+`.env` SSOT). **LiteLLM UI = gözlem** (spend/log/param) — link ver, tekrar yazma. **Kendi web UI YAZMA.**
- **Delege disiplini:** ucuz beyin çıktısını Opus **doğrular** (rubber-stamp yok). Task/Agent tool bu beyinlere erişemez (Opus'u miras alır) — sadece `bmux delegate`.
- **Doğal dil çalıştırma (NL → komut):** kullanıcı bir `bmux`/`gmux`/brainmux işini doğal dille isterse Claude uygun komutu **kendisi Bash'le çalıştırır** (elle yazdırma) ve **ne çalıştırdığını tek satır bildirir** (şeffaflık — sonuç + varsa uyarı). Aynı politika **tüm brainmux plugin'lerine** uygulanır (llmproxy `bmux`, graphmux `gmux`, sonrakiler).
  - **Güvenlik riski yoksa → doğrudan koş:** `statusline install`, `spend`, `up|down|restart|ps|health|logs`, `config list|set-model|add-brain|remove-brain`, `models`, `test`; **graphmux:** `gmux install` (SHA-doğrulamalı resmi binary, telemetri kapalı), `gmux index|status|sync`, `gmux orphans` (read-only ölü-kod tarama), `gmux drift <sym>` (read-only graph+kör-zon grep), `gmux -- <sorgu>` (explore/callers/impact).
  - **Riskli/geri-alınamaz/secret/dışa-dönük → önce komutu + etkisini açıkla, onay al:** `delegate --yolo`, `config add-key <değer>` (secret), `statusline install --force` (mevcut ayarı ezer), **graphmux `gmux hook install|uninstall`** (repo'nun git-hook'larını yazar/siler — davranış değiştirir), veri/beyin silen ya da dış servise yazan her iş.
  - **Emin değilsen çalıştırma:** komutu ve ne yapacağını açıkla, kullanıcıya bırak. (En azından komut hakkında bilgi ver.)

## Motor: LiteLLM
- Rol: **Anthropic↔OpenAI çeviri** (streaming + tool-use). Vendored dependency, bizim kod değil.
- Lisans: çekirdek **MIT** (fork/rebrand/dağıtım serbest, notu koru). **`enterprise/` dizini proprietary → ASLA dağıtma.**
- Image: **pinle (digest) + kendi registry'ne mirrorla** (upstream ölürse etkilenme). Pinli digest: `ghcr.io/berriai/litellm-database@sha256:5ead13edd4efd89f32dab349c1f19447d395affca53f3aeae00f5e6e01b8c08d`.

## Güvenlik (public repo)
- **`.env` / gerçek key ASLA commit edilmez.** `.gitignore` zorunlu tutar. `.env.example` (template) commit'lenir.
- Postgres data (`data/`, `~/.brainmux/data`) commit edilmez.

## Test
- Unit: manifest parse/validate, **generator golden-file** (brains.yaml → compose birebir), env r/w.
- Integration: smoke — `bmux up` sonrası her beyne gerçek `/v1/messages` (text VEYA thinking-only = ayakta).
- CI: unit docker'sız, smoke docker-gated. **Test etmeden "çalışır" deme.**

## Kod disiplini
- **Katmanlar tek yön:** `cli → commands → core` (paths·manifest·env·generate·docker). Ters/atlamalı bağımlılık yok.
- **Dosya küçük + odaklı:** bir dosya = bir sorumluluk; ~500 satırı aşmadan sorumluluğa göre böl.
- **Hata yutma yok:** her komut/async yol anlamlı mesaj + doğru exit code döner; sessiz catch yok.
- **Commit hijyeni:** küçük commit (~50–200 satır), Conventional Commits.
- **Docs:** konu başına tek dosya — `_v2/_FINAL` kopya yok, mevcut dosyayı yerinde düzenle; yeni doc'tan önce `docs/`'a bak.
- **README hep güncel:** her yeni komut/bayrak/özellikte `plugins/llmproxy/README.md`'yi (komut listesi + örnek) AYNI commit'te güncelle — README shipped davranıştan asla geri kalmaz.
- **Delege dengesi:** tek/bilinen-dosya işi için subagent açma (inline hızlı); subagent'ı yalnız geniş-arama/paralellik + Ali isteyince kullan.

## Referans
- Mimari: `docs/specs/2026-09-01-brainmux-architecture-design.md`.
- Control-plane: `docs/specs/2026-09-02-llmproxy-control-plane-design.md`. Model seçici: `docs/specs/2026-09-02-openrouter-model-picker-design.md`. graphmux: `docs/specs/2026-09-02-graphmux-plugin-design.md`.
- Sürüm: `plugins/*/package.json`; değişiklik geçmişi: `git log`. Eski ayrıntılı geçmiş: `~/Raporlar/brainmux/arsiv/2026-12-17-brainmux-plugins-surum-gecmisi.md`.

## Bilinmesi gerekenler
- Generated compose'un baktığı image: `ghcr.io/brainmuxhq/brainmux-litellm@sha256:693d839d50828a094b82d1c897fc0dafc526df6b27baee81eb3c2711af3d161e` (amd64+arm64 mirror).
- `bmux` ship = kendi kendine yeten esbuild paketi `dist/bmux.js`; kaynak değişince dist aynı commit'te yenilenir (CI dist-check).
- Claude Code sürümü değişince `BMUX_CLAUDE_E2E=1` testlerini koş: düşünme seviyesi, sıkıştırma sınırı ve görsel engeli gerçek `claude` davranışına bağlı.
- graphmux CLI dosya izlemez: index `gmux sync` ya da `gmux hook` ile tazelenir.

## Açık işler
- (opsiyonel) `?category=` doğrula + `bmux models --category`; direkt-provider (`deepseek`/`openai`) /models listeleri.

## Duties, in order
| # | Duty | When | Runs |
|---|---|---|---|
| 1 | Version check of the plugins | before a commit that changes a version | `npm run guard` |
| 2 | Tests against the real `claude` | when the Claude Code version changes | `BMUX_CLAUDE_E2E=1` (see "Bilinmesi gerekenler") |
