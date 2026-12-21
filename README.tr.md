# Software Tester Skills: Türkçe hızlı başlangıç

[İngilizce README](README.md) · [Katkı rehberi](CONTRIBUTING.md)

Software Tester Skills, yapay zekâ kodlama ajanları için açık kaynak test ve kalite güvencesi rehberleri sunar. Birim, API, uçtan uca ve erişilebilirlik testleri gibi işlerde ajan, isteğine uyan beceriyi yükler. Her beceri neyi test edeceğini ve sonuçları nasıl kontrol edeceğini açıklar.

## Kurulum

### Claude Code

Claude Code oturumunda şu komutları çalıştır:

```shell
/plugin marketplace add mejbaurbahar/software-tester-skills
/plugin install software-tester-skills@software-tester-skills
```

### Codex, Cursor, Gemini CLI ve diğer ajanlar

Depoyu klonla, kurulacak dosyaları önizle ve ardından kurulumu yap:

```bash
git clone https://github.com/mejbaurbahar/software-tester-skills.git && cd software-tester-skills
./install.sh --dry-run        # preview
./install.sh --auto           # install
```

`--dry-run` dosya yazmadan yapılacak işlemleri gösterir. `--auto` desteklenen araçları otomatik algılar. Tek bir araç için `--codex`, `--cursor`, `--gemini` veya `--antigravity` gibi bir seçenek kullanabilirsin. Yalnızca bu projeye kurmak için `./install.sh --project` komutunu kullan. Tüm seçenekler [İngilizce kurulum bölümünde](README.md#-install).

Kurulumdan sonra ajanı yeniden başlat veya becerileri ve komutları yeniden yükle. Kurulum aracı kendisinin oluşturmadığı dosyaların üzerine yazmaz; `--uninstall` yalnızca kurduğu dosyaları kaldırır.

## İlk kullanım

Ne yapmak istediğini kendi cümlelerinle anlat:

- “Sipariş uç noktası için sayfalama dahil API testleri yaz.”
- “Ödeme adımının testi beş çalıştırmanın birinde başarısız oluyor. Nedenini araştır.”
- “Bu sürümü yayımlamadan önce hangi kontrolleri yapmalıyız?”

Beceriyi adıyla da seçebilirsin: “`checkout.spec.ts` dosyasında `flaky-test-management` becerisini kullan.” Hangi becerinin uygun olduğundan emin değilsen `qa-skill-router` becerisini iste.

## Daha fazla bilgi

- [İngilizce ana belge](README.md)
- [Katkı rehberi](CONTRIBUTING.md)
- [MIT lisansı](LICENSE)
