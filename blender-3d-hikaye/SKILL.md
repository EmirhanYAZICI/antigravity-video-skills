---
name: blender-3d-hikaye
description: Blender'da 3D model gerektiren her konuda (uçak, tank, radar, gemi, araç, cihaz, yapı vb.) hikâyeli, merak uyandıran sinematik video yapar; değişik kamera açıları, zengin doku ve ışık kullanır. Hikâye, bilgi, tanıtım veya sinematik edit videosu istendiğinde kullan. Uçak parçalanma ve birleşme videosu için blender-ucak-parcalama kullan.
---

# 3D model sinematik hikâye videosu

## Başlangıç kontrolü (her çalıştırmada)
Önce sistemde hangi skill ve araçların olduğunu kontrol et (skill listesi,
komut sürümleri, proje klasörleri). "Var / yok / yerine ne kullanılacak" listesi yaz.
- Varsa kullan. Yoksa yedeğine geç; eksik yüzünden boşuna durma, kurulum yapma.
- blender-* skilleri yoksa: Blender'ı doğrudan Python (bpy) ile kullan.
- reverse any video yoksa: FFmpeg ile örnek videodan kareler çıkarıp incele.
- Whisper yoksa: kullanıcıdan cümle zamanlarını veya altyazı (.srt) dosyasını iste.
- HyperFrames ve Remotion yoksa: yazı ve etiketleri Blender içinde yap.
- FFmpeg yoksa: birleştirmeyi Blender video editöründe yap.
- OpenMontage ve lemo-opuscar isteğe bağlıdır; yoksa atla.
- Blender yoksa DUR ve söyle; Blender zorunlu.

## Girdiler
- Konu (hangi nesne, hangi olay veya merak sorusu)
- Model dosyaları (`.glb`, `.blend`, `.fbx`), varsa örnek video ve `referans` klasörü
- Model yoksa: kullanıcıya sor, hazır model mi verecek yoksa sen mi modelleyeceksin

Konu belli değilse DUR ve sor. Varsayılan: 9:16, 1080x1920, 30 fps, 35-40 saniye.

## Hazır malzeme modu (öncelikli)
Kullanıcı kurgu, metin veya ses verdiyse bunlar esastır ve aşağıdaki varsayılanların
(hikâye yapısı, süre, araştırma ve metin yazma) önüne geçer.
- Klasördeki tüm dosyaları listele: model, kurgu, metin, ses, müzik, örnek video, görsel.
- Metni ve kurguyu değiştirme. Bilgi hatası veya çelişki görürsen düzeltmeden önce sor.
- Seslendirme varsa videonun süresi sesin süresidir. Sesi analiz edip cümle
  zamanlarını çıkar; her sahne ve ekran yazısı ilgili cümleyle aynı anda başlasın.
  Zamanları güvenilir çıkaramıyorsan DUR ve söyle, tahmin etme.
- Ses kaydını kesme, hızlandırma veya yeniden üretme.
- Kurgu verilmediyse metne göre sahne tablosu öner ve onay bekle.
- Eksik veya modelde bulunmayan bir şey varsa başta bildir.

## Araçlar (başlangıç kontrolüne göre)
- **Blender:** 3D sahne, model, kamera ve render. Ana görüntü burada üretilir.
- **Whisper / WhisperX:** Sesten kelime zaman damgaları; sahne ve altyazı zamanlaması.
- **HyperFrames veya Remotion:** Başlık, etiket, altyazı ve 2D hareketli grafikler.
  Bir videoda yalnız birini seç ve nedenini söyle.
- **FFmpeg:** Katmanları, sesi ve müziği birleştirme; son mp4.
- **OpenMontage:** Klasörü varsa kendi talimat dosyalarını oku ve araçlarını kullan.
- **lemo-opuscar:** Kuruluysa görsel stil ve tema fikri için kullan. Kodla film yapar;
  Blender sahnesinin yerine geçmez.
Bulunamayan aracı bulunmuş gibi davranma, eksikliği ve yerine ne kullanacağını yaz.

## Ortam temaları
Konuya göre 2 tema öner, kullanıcı seçsin: koyu hangar, gün batımı pisti, gece üssü,
kar, çöl, açık deniz, bulut üstü, teknik çizim (blueprint), beyaz stüdyo.
blender-environment-kits ile kur; dış kaynaklı doku ve HDRI için kullanım hakkını kontrol et.

## Kurallar
- Teknik bilgi ve tarihleri güvenilir kaynaktan doğrula, kaynağı yaz.
  Doğrulayamadığını metne koyma.
- Örnek video varsa ritim, kamera ve renk dili için onu ölçü al.
- Orijinal modele dokunma. Her aşamadan sonra göster, DUR ve onay bekle.
- Nesne bütün kalır; kullanıcı istemedikçe parçalama yapma.

## Hikâye yapısı
1. **Kanca (0-3 sn):** Cevabı saklayan bir soru veya beklenmedik bir yakın çekim.
2. **Merak (3-12 sn):** Detaylar parça parça gösterilir, nesnenin tamamı henüz görünmez.
3. **Açılım (12-30 sn):** Bilgi adım adım verilir, her cümleye bir görsel karşılık gelir.
4. **Final (son 5-8 sn):** Cevap ve nesnenin tamamının en güçlü görüntüsü.

## Kamera dili
Aynı açıyı üst üste kullanma. Her çekim 2-4 saniye. Seçenekler:
- Makro yakın çekim (perçin, palet, anten, panel çizgisi)
- Alçak açıdan yukarı bakış (heybet)
- Tepeden düz bakış (siluet)
- Yavaş yörünge dönüşü
- Nesne boyunca kayan çekim
- Parçaların arasından geçiş (hava alığı, palet, anten altı)
- İçeriden veya operatör gözünden bakış
- Karanlıktan ışıkla beliren siluet
Her çekimin bir amacı olsun; hızlı ve yavaş çekimleri dönüşümlü kullan.

## Doku ve ışık
- PBR boya ve metal: pürüzlülük farkları, panel çizgileri, perçin, kir, ısı izi.
- Ana ışık, kenar ışığı ve hafif hacimsel sis. Alan derinliğini yakın çekimde kullan.
- Sahneyi konuya göre seç: hangar, pist, arazi, deniz, gece üssü, koyu stüdyo.
  Bir videoda tek renk paleti koru.

## Aşamalar
1. Araştırma ve seslendirme metni (süreye sığacak uzunlukta, sade Türkçe).
2. Sahne tablosu: saniye, çekim açısı, kamera hareketi, ekran yazısı, ses.
3. Sahne, malzeme ve ışık; 3 örnek kare.
4. Kamera animasyonu ve düşük çözünürlüklü önizleme.
5. Final render, altyazı, müzik ve ses efektleri (kullanım hakkı olan), mp4.

## Üretim ve Blender 5.3+ teknik notları
- **GPU OPTIX hızı (6× fark):** Cycles GPU render'ında
  `prefs.compute_device_type = 'OPTIX'`, `prefs.get_devices_for_type('OPTIX')` ve
  **mutlaka `scene.cycles.denoiser = 'OPTIX'`** ayarla; aksi halde CPU denoiser
  her kareyi birkaç kat yavaşlatır. Tam animasyondan önce 3–5 kare `sec_per_image`
  ölç ve kare sekansı (`JPEG/PNG`) ile kesintiye dayanıklı render al.
- **Shader ve cam tuzakları:** Cycles GPU'da canlı `ShaderNodeAmbientOcclusion`
  düğümü uzun donmalara yol açabilir; yerine fırınlanmış AO kanalı veya
  `NewGeometry.Pointiness` + `Noise`/`Voronoi` kullan. Tek yüzey camlarda yüksek
  IOR yerine `IOR ≈ 1.04–1.08` kullan. Sonsuz stüdyo sikloramasında zeminin uzaklık
  solma rengini `World` ufuk rengiyle birebir eşitle.
- **Blender 5.3+ animasyon API:** F-curve yumuşatma için `action.fcurves` yerine
  `bpy_extras.anim_utils.action_get_channelbag_for_slot` kullan. Ebeveyn bağlama
  öncesi `bpy.context.view_layer.update()` çağır. `9:16` dikey kadrajda tüm görünür
  parçaların ekran içinde kaldığını `camera_frame` / sınır kontrolü ile doğrula.
- **Ses miksajı:** Ham ses efektlerine `tanh` / headroom uygula, FFmpeg ile `-16.0 LUFS`
  / `True Peak <= -3.5 dBFS` (sıfır clipping) hedefle; final `.mp4` çıktısını
  temas tablosu ve video/ses oynatımıyla doğrulamadan teslim etme.

## Kullanılacak diğer skiller (kuruluysa)
reverse any video, blender-scene-setup, blender-hardsurface-modeling,
blender-pbr-materials, blender-environment-kits, blender-animation,
blender-camera-framing, blender-rendering, blender-video-editing.
