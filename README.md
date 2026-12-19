# Ses İzi

**Türkçe şarkıları sesine göre öneren, müziği işitme engelli kullanıcılar için renge, titreşime ve yazıya çeviren web ve mobil uygulama.**

Müzik öneri sistemleri çoğunlukla türe, sanatçıya veya başkalarının dinleme alışkanlıklarına bakar. Ses İzi ise şarkının kendisini dinler: temposunu, frekanslarını ve tınısını sayılara çevirir, sesi birbirine en çok benzeyen şarkıları bulur.

Projenin ikinci amacı erişilebilirliktir. **Hisset** bölümü, müziği duyamayan veya az duyan birinin onu görerek, dokunarak ve okuyarak deneyimlemesini sağlar.

Veri Madenciliği dersi kapsamında geliştirilmiştir.

## İçindekiler

- [Bir bakışta](#bir-bakışta)
- [Web uygulaması](#web-uygulaması)
- [Mobil uygulama](#mobil-uygulama)
- [Nasıl çalışıyor](#nasıl-çalışıyor)
- [Kurulum](#kurulum)
- [Proje yapısı](#proje-yapısı)
- [Sınırlılıklar](#sınırlılıklar)
- [Gizlilik ve telif hakkı](#gizlilik-ve-telif-hakkı)

## Bir bakışta

| | |
|---|---|
| Veri seti | 5.500 şarkı, 796 sanatçı, 12 kategori |
| Ses verisi | Deezer'ın 30 saniyelik önizlemeleri |
| Şarkı başına ses özelliği | 33 |
| Öneri yöntemi | İçerik tabanlı, kosinüs benzerliği |
| Kümeleme | K-Means, silhouette skoru ile küme sayısı seçimi |
| Web | Python, Streamlit, Plotly |
| Mobil | React Native, Expo, TypeScript |

### Web ve mobil karşılaştırması

| Özellik | Web | Mobil |
|---|:---:|:---:|
| Sese göre şarkı önerisi | Var | Var |
| Müzik haritası ve kategori analizi | Var | Var |
| Şarkı sözleri | Var | Var |
| Görsel müzik kartı | Var | Var |
| Vuruşlarda titreşim | Android ve Chrome | Android ve iPhone |
| Enstrümana göre ayrı titreşim deseni | Yok | Var |
| Dokunarak ses haritası okuma | Yok | Var |
| Ritim oyunu | Yok | Var |
| Mikrofonla ortamdaki müziği algılama | Yok | Var |
| Tam ekran ışık modu | Yok | Var |

## Web uygulaması

Bilgisayarda çalışan Streamlit arayüzü dört sekmeden oluşur.

| Sekme | Ne sunar |
|---|---|
| **Keşfet** | Şarkı seçme, dinleme, sözleri okuma ve sesi en çok benzeyen şarkıları görme. Radar grafik, seçilen şarkıyı en benzeriyle karşılaştırır. |
| **Müzik Haritası** | Bütün şarkıların iki boyutlu haritası. Yakın noktalar, sesi benzeyen şarkılardır. Kategoriye veya ses kümesine göre renklendirilir. |
| **Kategoriler** | Türlerin tempo, parlaklık ve bas oranı gibi özelliklerinin kutu grafiği ve ısı haritasıyla karşılaştırılması. |
| **Hisset** | İşitme engelliler için görsel müzik kartı. |

Yan menüden öneri sayısı ayarlanabilir, öneriler aynı kategoriyle sınırlanabilir ve aynı sanatçının şarkıları hariç tutulabilir.

### Web'de Hisset

Şarkının sesi üç frekans bandına ayrılır. Her bandın kendi rengi, yüzdesi ve ses güçlendikçe büyüyen bir dalgası vardır.

| Bant | Frekans aralığı | Ne duyulur | Renk |
|---|---|---|---|
| Bas | 250 Hz altı | Davul, bas gitar | Pembe |
| Vokal ve orta | 250 - 4000 Hz | İnsan sesi, melodi | Sarı |
| Tiz | 4000 Hz üstü | Ziller, "s" ve "ş" sesleri | Turkuaz |

Her vuruşta ekran parlar. Kart ayrıca şarkının ruh halini ve zaman bilgisi bulunan şarkılarda söz satırlarını gösterir.

## Mobil uygulama

Web'deki Keşfet, Harita ve Kategoriler bölümleri telefonda da bulunur. Şarkı verileri uygulamanın içine gömülüdür: öneriler ve analizler internet olmadan çalışır. Şarkı çalmak, kapak resimleri ve sözler için internet gerekir.

### Mobilde Hisset

Telefonun titreşim motoru, ekranı, mikrofonu ve flaşı kullanılarak bu bölüm altı moda genişletilmiştir.

| Mod | Ne yapar |
|---|---|
| **Gör** | Bas, vokal ve tiz dalgalarını, ruh halini ve söylenen sözü gösterir. |
| **Titreşim** | Her ses katmanını ayrı bir titreşim deseniyle verir. Yaklaşan vuruşları ve canlı müzik altyazısını gösterir. |
| **Dokun** | Şarkının ses haritası parmakla okunur. Parmağın yüksekliği frekansı, titreşim o frekanstaki sesin gücünü anlatır. |
| **Ritim** | Vuruşlara dokunma oyunu. Görsel, titreşim ve ikisi birlikte olmak üzere üç koşulda isabeti ölçer. |
| **Ortam** | Düğünde, kafede veya konserde çalan müziği mikrofonla dinleyip anlık titreşime ve görüntüye çevirir. |
| **Işık** | Bütün ekranı müziğin rengi ve gücüyle aydınlatır. İstenirse kamera flaşı da vuruşlara eşlik eder. |

### Titreşim dili

| Ses katmanı | Nasıl hissedilir |
|---|---|
| Bas davul | Uzun ve güçlü |
| Trampet ve zil | Kısa ve keskin |
| Bas hattı | Hafif ve sürekli |

Uygulama bu desenleri tek tek tanıtan bir rehber içerir.

### Kişiselleştirme ve güvenlik

- **Kişisel hissetme eşiği:** Kısa bir test, kullanıcının hissedebildiği en zayıf titreşimi bulur ve uygulamayı buna göre ayarlar.
- **Işık güvenliği:** Işığa duyarlı epilepsi riskine karşı ışık modundaki çakmalar saniyede en fazla üçle sınırlıdır ve mod başlamadan önce uyarı gösterilir.

## Nasıl çalışıyor

Ağır hesaplamalar bilgisayarda bir kez yapılır. Web uygulaması sonuçları doğrudan okur, mobil uygulama ise kendisi için hazırlanan veri paketini kullanır.

```mermaid
flowchart TD
    A[Şarkı veri seti] --> B[Veri temizleme]
    B --> C[Önizlemeleri indirme]
    C --> D[Ses özelliklerini çıkarma]
    D --> E[PCA ve K-Means analizi]
    E --> F[Web uygulaması]
    E --> G[Mobil veri paketi]
    G --> H[Mobil uygulama]
    I[Söz eşleme, isteğe bağlı] --> H
```

### Yöntem

1. **Temizlik:** Boşluklar düzeltilir, tekrar eden kayıtlar atılır, şüpheli sanatçı adları işaretlenir.
2. **Özellik çıkarma:** librosa ile her önizlemeden 33 özellik hesaplanır.
3. **Ölçekleme:** StandardScaler bütün özellikleri aynı ölçeğe getirir.
4. **Öneri:** Seçilen şarkıya kosinüs benzerliği en yüksek şarkılar önerilir.
5. **Kümeleme:** K-Means için 3 ile 10 arasındaki küme sayıları denenir, silhouette skoru en yüksek olan seçilir. Kümelerin kategorilerle örtüşmesi Adjusted Rand Index ile ölçülür.
6. **Görselleştirme:** PCA, 33 özelliği haritada çizilebilecek iki boyuta indirir.

| Özellik grubu | Sayı | Neyi anlatır |
|---|:---:|---|
| Tempo, enerji, dinamik | 3 | Hız, ses gücü ve gücün değişimi |
| Parlaklık, bant genişliği, rolloff, sıfır geçiş oranı, bas oranı | 5 | Sesin frekans dağılımı |
| MFCC | 13 | Tını, yani sesin karakteri |
| Chroma | 12 | Notaların dağılımı |

### Mobil Hisset analizi

Şarkı, harmonik ve perküsif ayrıştırma (HPSS) ile sürekli notalar ve ani vuruşlar olarak ikiye ayrılır. Bu katmanlardan bas davul ve trampet vuruşları, bas hattı, melodi eğrisi, şarkının tonu ve müzik altyazıları üretilir.

### Sözlerin önizlemeyle eşlenmesi

Zamanlı sözler şarkının tamamına göre hazırlanmıştır, önizlemenin şarkının neresinden alındığı ise bilinmez. `6_soz_esle.py`, önizlemeyi Whisper ses tanıma modeliyle dinler ve tanıdığı kelimeleri sözlerle karşılaştırarak doğru başlangıç noktasını bulur. Depodaki veri paketinde 3.023 şarkının başlangıç noktası hazırdır. Diğer şarkılarda uygulama tahmin yürütür, kullanıcı da söylenen satıra dokunarak eşlemeyi düzeltebilir.

## Kurulum

Komutlar Windows PowerShell içindir. Önce depoyu indirin:

```powershell
git clone https://github.com/AsyaIremKarademir/ses-izi.git
cd ses-izi
```

### Web uygulaması

**Gereken:** Python 3.13

```powershell
py -3.13 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Ses dosyaları ve analiz sonuçları depoda bulunmaz, ilk kurulumda üretilir:

```powershell
python 1_temizle.py
python 2_onizleme_indir.py
python 3_ozellik_cikar.py
python 4_analiz.py
```

İndirme ve özellik çıkarma adımlarının her biri yaklaşık 15 - 30 dakika sürebilir. Yarıda kesilirse aynı komut kaldığı yerden devam eder. Ardından uygulamayı açın:

```powershell
streamlit run app.py
```

Uygulama tarayıcıda `http://localhost:8501` adresinde açılır. Titreşimi denemek için telefonu aynı Wi-Fi ağına bağlayıp terminaldeki **Network URL** adresini Android'de Chrome ile açın.

> `activate` komutu "running scripts is disabled" hatası verirse `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` komutunu bir kez çalıştırıp yeniden deneyin.

### Mobil uygulama

**Gerekenler:** Node.js LTS ve telefonda güncel Expo Go uygulaması

Mobil veri paketi depoda hazırdır, Python adımlarını çalıştırmak gerekmez.

```powershell
cd mobil
npm install
npx expo start
```

Terminaldeki QR kodu Android'de Expo Go ile, iPhone'da Kamera ile okutun. Bilgisayar ve telefon aynı Wi-Fi ağında olmalıdır. Bağlantı kurulamazsa `npx expo start --tunnel` komutunu deneyin.

<details>
<summary>Mobil veri paketini yeniden üretmek</summary>

Web kurulumundaki dört Python adımını tamamladıktan sonra ana klasörde çalıştırın:

```powershell
python 5_mobil_veri.py
python 6_soz_esle.py
```

İkinci komut isteğe bağlıdır. Varsayılan olarak en popüler 500 şarkıyı işler, `--hepsi` seçeneği bütün şarkıları kapsar. İlk çalıştırmada yaklaşık 480 MB boyutundaki Whisper modeli indirilir.

</details>

<details>
<summary>Android için APK oluşturmak</summary>

Ücretsiz bir Expo hesabı gerekir. Derleme bulutta yapılır.

```powershell
cd mobil
npx eas-cli login
npx eas-cli build -p android --profile preview
```

Kendi hesabınızla derlemek için `mobil/app.json` içindeki `projectId` değerini kendi Expo projenizinkiyle değiştirmeniz gerekebilir.

</details>

## Proje yapısı

| Dosya veya klasör | Görevi |
|---|---|
| `veri/` | Şarkı ve sanatçı veri seti |
| `ayarlar.py` | Ortak dosya yolları ve özellik listesi |
| `1_temizle.py` | Veri temizleme |
| `2_onizleme_indir.py` | Önizlemeleri indirme |
| `3_ozellik_cikar.py` | Ses özelliklerini çıkarma |
| `4_analiz.py` | PCA ve K-Means |
| `app.py` | Web arayüzü |
| `sozler.py` | Web için şarkı sözlerini getirme |
| `hisset.html` | Web'deki görsel müzik kartı |
| `hisset_analiz.py` | Mobil Hisset için katmanlı ses analizi |
| `5_mobil_veri.py` | Mobil veri paketini hazırlama |
| `6_soz_esle.py` | Sözleri önizlemelerle eşleme |
| `mobil/src/ekranlar/` | Keşfet, Harita, Kategoriler ve Hisset ekranları |
| `mobil/src/hisset/` | Titreşim, Dokun, Ritim ve Işık modları, sözler |
| `mobil/src/ortam/` | Mikrofon ve canlı ses analizi |
| `mobil/src/bilesenler/` | Ortak arayüz parçaları |
| `mobil/assets/veri/` | Uygulamaya gömülü veri paketi |

## Sınırlılıklar

- Analizler şarkının tamamına değil, 30 saniyelik önizlemesine dayanır.
- Vuruş algılama bazı gitar vuruşlarını veya vokal girişlerini davul sanabilir.
- Telefonda tek titreşim motoru bulunduğu için melodi titreşimle değil, görsellerle aktarılır.
- Uygulama henüz işitme engelli kullanıcılarla test edilmemiştir. Bu çalışma projenin bir sonraki adımıdır.

## Gizlilik ve telif hakkı

- **Mikrofon:** Ortam modunda ses kaydedilmez ve hiçbir yere gönderilmez, telefonda anlık işlenir.
- **Ses dosyaları:** Şarkı önizlemeleri bu depoda yer almaz, Deezer üzerinden alınır.
- **Şarkı sözleri:** Sözler [LRCLIB](https://lrclib.net) üzerinden gösterilir ve depoda yer almaz. Yalnızca `6_soz_esle.py` çalıştırılırsa kişinin kendi bilgisayarında önbelleğe alınır.

Şarkıların ve sözlerin tüm hakları sahiplerine aittir. Bu proje eğitim amaçlıdır.
