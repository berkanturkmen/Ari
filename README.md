# Arı

![Arı, açık ve koyu görünüm](ekran/kapak.png)

Claude Code, Cursor, VS Code, Codex ve Gemini CLI gibi yapay zekâ uygulamalarını WISECP’ye bağlayan modül. Bildiğimiz ilk WISECP MCP sunucusudur.

## Ne Yapar?

<table>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-sohbet.png" width="100%" alt="Örnek bir sohbet">
            <h3>Sorarsınız, Yapar</h3>
            <p>WISECP API’sindeki 756 işlemi kullanır. Müşteri, fatura, destek, ürün, ayar, hepsi.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-1.png" width="100%" alt="Bağlanma ekranı">
            <h3>Kolay Bağlanır</h3>
            <p>Anahtarı panelden oluşturursunuz, hazır metni uygulamanıza yapıştırırsınız.</p>
        </td>
    </tr>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-3.png" width="100%" alt="Yapılan değişiklikler">
            <h3>Ne Yaptığını Gösterir</h3>
            <p>Yapay zekânın değiştirdiği ve okuduğu her şey, değerleriyle birlikte listelenir.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-4.png" width="100%" alt="Gizlilik ve onay ayarları">
            <h3>Bilgileri Gizler</h3>
            <p>Müşterinin e-postası, telefonu ve parolalar yapay zekâya kapalı gider. Önemli işlerde size sorar.</p>
        </td>
    </tr>
</table>

Görüntülerdeki kişiler ve kayıtlar uydurmadır.

## Kurulum

1. WISECP 5.1 veya daha yenisi gerekir. Lisansınızda API kullanımının açık olduğuna bakın.
2. Sağdaki **Releases** (sürümler) bölümünden `Ari-0.1.0.zip` dosyasını indirin.
3. WISECP’de **Araçlar → Eklentiler** sayfasını açın, **Yeni Eklenti Yükle** ile bu dosyayı seçin.
4. Modülü etkinleştirin. Sol menüde **Domatesli** başlığının altında açılır.

## Güncelleme

Yeni sürüm çıkınca modülün ekranında yazar. Yeni dosyayı aynı yerden, **Yeni Eklenti Yükle** ile yükleyin. Kayıtlarınız ve ayarlarınız yerinde kalır.

## Başlarken

1. **Bağlan** sayfasında anahtara bir ad verin ve neler yapabileceğini seçin. İlk denemede **Yalnızca Okusun** yeterlidir.
2. Uygulamanızı listeden açın, hazır metni kopyalayıp yapıştırın. Anahtar içine kendiliğinden yazılır ve bir daha gösterilmez.
3. Uygulamanıza “Bugün ilgilenmem gereken ne var?” diye sorun.

## Bağlanabilen Uygulamalar

| Uygulama | Nasıl bağlanır? |
| --- | --- |
| Claude Code | Hazır komutu terminale yapıştırırsınız. |
| Cursor, VS Code, Codex, Gemini CLI | Hazır metni uygulamanın ayar dosyasına yazarsınız. |
| Claude (web ve masaüstü) | Özel bağlayıcı eklerken istek başlığı yazabiliyorsanız bağlanır. Bu alan her hesapta henüz açık değildir. |
| Diğerleri | Uzak MCP sunucusuna istek başlığıyla bağlanabilen her uygulama. |

ChatGPT gibi yalnızca OAuth ile bağlanan uygulamalar bu sürümde desteklenmez.

Bağlantının adresi `https://panelinizin-adresi/api/v1/mcp` biçimindedir. İnternetten bağlanan uygulamalar için panelinizin `https` ile açılması gerekir.

Paneliniz kendi bilgisayarınızdaysa ngrok gibi bir tüneli yalnızca `/api/v1/mcp` adresine açın. Bütün `localhost`’u açarsanız phpMyAdmin dahil her şey internete açılır.

## Müşterileriniz de Bağlanabilir

**Ayarlar**’dan açarsanız müşterileriniz kendi API anahtarlarıyla bağlanır; hizmetlerini, faturalarını, alan adlarını ve taleplerini kendi yapay zekâ uygulamasından yönetir. Herkes yalnızca kendi kayıtlarını görür. Başlangıçta kapalıdır, WISECP’de müşteri API’sinin de açık olması gerekir.

## Güvenlik

- Anahtar yalnızca seçtiğiniz işleri yapabilir, sizin WISECP yetkinizi hiçbir zaman aşamaz. İstediğiniz zaman WISECP’nin API ayarlarından silersiniz.
- Not eklemek, görevi güncellemek gibi küçük işler dışında her değişiklik önce özetini gösterir ve onay ister. İsterseniz küçük işlerde de sorar.
- Tam yetkili yöneticinin **Bağlan** sayfasında oluşturduğu anahtar yalnızca Arı’da çalışır. WISECP API’sini doğrudan kullanamaz, bu yüzden onay ve gizleme atlanamaz.
- Yeni uygulamalarda onayı pencerede siz verirsiniz. Eski uygulamalarda onayı sohbette yapay zekâ sorar, bu yüzden uygulamanızın araç izinlerini de “her seferinde sor” durumunda bırakın.
- Müşterinin e-postası ve telefonu yapay zekâya kısaltılarak gider. Adresi, kimlik numarası ve parolalar hiç gitmez. Bir müşterinin mesajına kendi yazdığı bilgilerin tamamı yakalanamayabilir.
- Yapay zekâ yanılabilir. Önce **Yalnızca Okusun** ile başlayın, yetkiyi gerektikçe artırın.
- Ayrıntılar: [Gizlilik](PRIVACY.md)


Sorular için: merhaba@domatesli.com

WISECP, sahibinin tescilli markasıdır. Arı bağımsız bir üründür, WISECP ile bağlantılı değildir.
