# Kesit Seçici — indirme

Bursa Kadı Sicilleri projesi için görüntü üzerinde ortak koordinatlarla kesit seçme programı. Mac ve Windows'ta çalışır, internet ya da hesap gerektirmez.

Kesit Seçici, **MEK (Muhammed Emin Kızılay)** tarafından geliştirilmiştir. © 2026 Muhammed Emin Kızılay. Tüm hakları saklıdır. Program yalnız proje ekibinin kullanımı içindir; kopyalanması, değiştirilmesi ve dağıtılması hak sahibinin yazılı iznine bağlıdır.

## İndir (sürüm 0.4.7)

Bilgisayarınıza uygun dosyaya tıklayın; indirme hemen başlar:

| Bilgisayar | İndir |
|---|---|
| Mac, Apple Silicon (M1, M2, M3, M4…) | [Kesit.Secici_0.4.7_aarch64.dmg](https://github.com/muhammedekizilay-stack/kesit-secici-indir/raw/main/indir/Kesit.Secici_0.4.7_aarch64.dmg) |
| Mac, Intel işlemcili | [Kesit.Secici_0.4.7_x64.dmg](https://github.com/muhammedekizilay-stack/kesit-secici-indir/raw/main/indir/Kesit.Secici_0.4.7_x64.dmg) |
| Windows | [Kesit.Secici_0.4.7_x64-setup.exe](https://github.com/muhammedekizilay-stack/kesit-secici-indir/raw/main/indir/Kesit.Secici_0.4.7_x64-setup.exe) |

Mac'inizin hangisi olduğunu bilmiyorsanız: sol üstte  → **Bu Mac Hakkında**. "Çip: Apple M…" yazıyorsa Apple Silicon, "İşlemci: Intel" yazıyorsa Intel.

## Kurulum

**Mac**
1. `.dmg` dosyasını açın, **Kesit Seçici**'yi **Uygulamalar** klasörüne sürükleyin.
2. İlk açılışta "geliştirici doğrulanamıyor" uyarısı çıkar; program imzasız olduğu için bu beklenen bir durumdur. **Tamam** deyin.
3. **Sistem Ayarları → Gizlilik ve Güvenlik**'e gidin, aşağıda "Kesit Seçici engellendi" satırının yanındaki **Yine de Aç**'a basın ve onaylayın. Bu yalnız bir kez yapılır.

**Windows**
1. `setup.exe` dosyasını çalıştırın.
2. "Windows bilgisayarınızı korudu" uyarısı çıkarsa **Ek bilgi → Yine de çalıştır** deyin.

## İlk ayar (bir kez)

1. Programı açın, boş ekrana tıklayıp **görüntü klasörünü** (A-03) seçin.
2. Üst çubuktan **Ortak alan**'a basın ve editörden aldığınız **katılım kodunu** yapıştırın (`https://script.google.com/…#parola` biçiminde tek satır).
3. Adınızı ya da rumuzunuzu yazın; gönderdiğiniz bölgelerde ve okunuşlarda bu ad görünür.

Program bu seçimleri hatırlar; sonraki açılışlarda doğrudan son baktığınız görüntüden başlar.

## Ortak çalışma

- **Sayfa sınırları:** Birinin çizdiği sağ/sol sayfa sınırı herkeste görünür. Bir görüntü için en son çizilen sınır geçerlidir.
- **Okunuş satırı:** Seçili bölgenin hemen altındaki satıra sonradan okuyabildiğiniz metni yazın.
- **Ortak alan:** Okunamayan bir yeri seçip not yazın ve **Seçili bölgeyi ortak alana gönder**'e basın. **⤢ Ortak alanı aç** ile bütün ekibin gönderdiği bölgeler tam ekranda listelenir; her birinin altına kendi okunuşunuzu ekleyebilir, **görüntüde göster** ile o yere gidebilirsiniz. Görüntüler hiçbir yere yüklenmez; yalnız koordinat, not ve okunuşlar gider.
- **Koordinat satırı:** `0106 · a · x=2246..2349, y=1061..1135` biçimindeki satırları e-postayla ya da mesajla da paylaşabilirsiniz; **Konuma git** kutusuna yapıştırmak yeterli.
- Ortak alan, editörün Google hesabındaki bir Google E-Tablo üzerinden çalışır; katılım kodunu giren herkes aynı alana bağlanır. Program ortak alanı yarım dakikada bir yeniler, bu yüzden gönderilen bölgeler ve okunuşlar kısa sürede herkese ulaşır. OneDrive'da ortak bir klasör seçmeniz gerekmez.
- Sayfa sınırları ve kayıt haritaları seçtiğiniz görüntü klasörüne de yazılır (`sayfa_sinirlari.json`, `kayit_haritasi/NNNN.json`). Bu yüzden görüntü klasörünün kendi bilgisayarınızdaki bir kopyasıyla çalışmanız önerilir.

## Güncelleme

Yeni sürüm çıkınca program açılışta üstte sarı bir şeritle haber verir. **İndir ve kur**'a basın, dosya inince **programdan tamamen çıkın** (Mac'te ⌘Q; yalnız pencereyi kapatmak yetmez) ve yeni dosyayı kurun. Ayarlarınız ve kayıtlarınız korunur.

Mac'te yeni sürüm açılmazsa: program arka planda açık kalmış olabilir (Etkinlik İzleyici'de "Kesit" arayıp çıkmaya zorlayın) ya da macOS'un onayı gerekiyordur (Sistem Ayarları → Gizlilik ve Güvenlik → **Yine de Aç**). Gerekirse Terminal'de: `xattr -cr "/Applications/Kesit Seçici.app"`

## Koordinat standardı

Orijinal görüntü pikseli; başlangıç sol üst köşe (0,0); x sağa, y aşağı artar. Sayfa: sınır çizgisinin sağı **a**, solu **b**. Döndürülmüş seçimde `açı`, serbest seçimde `çokgen=(x,y; …)` eklenir.
