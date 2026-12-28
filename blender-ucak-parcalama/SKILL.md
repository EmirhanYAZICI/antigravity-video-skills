---
name: blender-ucak-parcalama
description: Blender'da bir uçak modelinin parçalara ayrıldığı ve birleştiği gerçekçi video yapar. Parçalanma, birleşme, patlatılmış görünüm (exploded view) veya "parçalar birleşiyor" videosu istendiğinde kullan. Hikâyeli sinematik video için blender-3d-hikaye kullan.
---

# Uçak parçalama ve birleştirme videosu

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
- Uçak modeli (`.glb`, `.blend`, `.fbx`). Hangi uçak olduğunu dosyadan veya kullanıcıdan öğren.
- Varsa örnek video (ör. `ornek.mp4`) ve `referans` klasörü.

Başlamadan bulduğun dosyaları yaz. Model yoksa DUR ve iste.
Örnek video yoksa varsayılan: 9:16, 1080x1920, 30 fps, 15 saniye.

## Kurallar
- Örnek video varsa süre, oran, ritim, kamera, ışık ve arka plan için ana ölçü odur.
- Orijinal modele dokunma. Her aşamayı ayrı `.blend` olarak kaydet.
- Her aşamanın sonunda görsel göster, kısa rapor yaz, DUR ve onay bekle.
- Temsili modellediğin veya yapamadığın şeyi açıkça söyle.

## Kullanılacak diğer skiller (kuruluysa)
reverse any video (örnek videoyu çözümleme), blender-scene-setup,
blender-hardsurface-modeling, blender-pbr-materials, blender-animation,
blender-camera-framing, blender-rendering, blender-video-editing.

## Aşamalar
1. **Analiz:** Örnek videoyu sahne sahne çözümle (video dosyasından kare çıkarıp bak).
   Modelin ölçeğini (`dimensions` — bazı `.glb`'ler 10× büyük gelebilir, metrik ölçeğe
   ve `Z = 0` pist tabanına oturt), eksen yönünü (ör. burun `+X`), hiyerarşisini,
   ayrı ve tek mesh parçalarını listele. Örtüşen kapalı kapak vb. yedek parçaları
   silmek yerine gizli `99_Yedek` koleksiyonuna arşivle. Sahne planı çıkar.
2. **Dış parçalar:** Uçakta hangileri varsa: burun, radom, kanopi, paneller, kanatlar,
   flaplar, kanatçıklar, kuyruk yüzeyleri, hava alıkları, iniş takımları, tekerlekler,
   kapaklar, mühimmat. Gerçek birleşim çizgilerinden (`bisect_plane`) MECE sırayla
   ayır, açık kesit yüzeylerini düzlemsel kapak (`MAT_Bulkhead_Inner`) ile kapat ve
   `qa_check` ile çift yüzey (`z-fighting`) olmadığını doğrula.
3. **İç parçalar ve motor:** Radar (AESA T/R modüllü), fırlatma koltuğu, çift MFD/HUD
   gösterge paneli, yan kafes iskelet (`Side_Truss`), karın tepsisi, omurga kirişleri,
   gövde yakıt tankları, hidrolik manifold, borular, kablolar.
   - **Motor ayrımı:** Alt muhafaza -> merkez mil -> çok kademeli dönen fan ->
     kompresör -> delikli yanma odası ve enjektörler -> ters dönüşlü türbin -> art
     yakıcı -> nozul mekanizması -> yarı saydam üst muhafaza -> borular -> kablolama.
     Motor sayısını ve tipini uçağa göre doğrula.
   - **Kanat iskeleti:** Blok yerine ok açılı CNC hafifletme delikli sparlar,
     konikleşen airfoil sinirler (`ribs`), kanat katlama mafsalı ve iki bölmeli esnek
     kanat yakıt hücreleri kullan.
   - Modelde olmayan parçaları temsili modelle, listele ve dış kabuk kapalıyken iç
     parçaların taşmadığını (`closed_fit_proof`) render ile kanıtla.
4. **Malzeme:** PBR metal, boya, cam, lastik; panel çizgileri, perçinler, hafif aşınma.
   - **Cycles OPTIX tuzağı:** GPU render'da canlı `ShaderNodeAmbientOcclusion` düğümü
     kare başına dakikalık donmalara yol açabilir; dış gövdede fırınlanmış ORM kırmızı
     kanalı (AO), iç metallerde `ShaderNodeNewGeometry.Pointiness` + `Noise`/`Voronoi`
     perçin dokusu kullan.
   - **Tek yüzey kanopi camı:** Tek kalınlıklı kanopi mesh'lerinde yüksek IOR (`1.52`)
     görüntüyü bozar; ince cam kırılımı için `IOR ≈ 1.04`, yüksek geçirgenlik ve
     altın/amber ITO tonu uygula.
   - **Sonsuz stüdyo sikloraması:** Zemin `View Z Depth` geçiş rengini `World` ufuk
     rengiyle birebir eşitle; aksi halde ufukta koyu şerit oluşur.
   - Önden, yandan, üstten ve yakından kontrol görseli al.
5. **Animasyon:**
   - **Akış ve kamera:** İstenirse açılışta tam `360°` yörüngede dıştan içe yavaş
     parçalanma, ardından tepe/üst görünüme (`üst görünüm`) tırmanıp örnek videonun
     ana arka-üst açısına inerek içten dışa sıralı birleşme ve kalkış koşusu uygula.
   - **Blender 5.3+ F-Curve API:** `action.fcurves` yerine
     `bpy_extras.anim_utils.action_get_channelbag_for_slot(ad.action, ad.action_slot)`
     kullan.
   - **Hiyerarşi ve senkron:** Kök boşluğa (`Takeoff_Root`) bağlamadan önce mutlaka
     `bpy.context.view_layer.update()` çağırıp `matrix_parent_inverse` koru; kalkışta
     tekerlek dönüşünü `yol / yarıçap` ile eşitle. `9:16` dikey kadrajda tüm
     parçaların kenardan kesilmediğini (`camera_frame` / sınır kontrolü) doğrula.
6. **Önizleme:** Düşük çözünürlüklü tam önizleme (`onizleme.mp4`) al, örnek videoyla
   yan yana kare karşılaştırması yap (`karsilastirma_yan_yana.png`), odak uzaklığı,
   zemin tonu, doluluk ve kalkış hızı farklarını yazıp düzelt.
7. **Final:**
   - **6× OPTIX Render Hızı:** Headless Cycles GPU render'da `prefs.compute_device_type = 'OPTIX'`,
     `prefs.get_devices_for_type('OPTIX')` ve **mutlaka `scene.cycles.denoiser = 'OPTIX'`**
     ayarla (varsayılan CPU OpenImageDenoise kare süresini ~1.4 sn'den ~8.5 sn'ye
     çıkarır). Önce 3–5 kare `sec_per_image` ölç; stüdyoda `max_bounces=4`,
     `diffuse=2`, `glossy=2` ve kesintiye dayanıklı `JPEG (quality=98)` sekansı kullan.
   - **Ses efektleri ve master:** Kilitlenme/ayrılma anlarına senkron mekanik kilit,
     pnömatik hava, motor devir yükselmesi ve kalkış art yakıcı seslerini
     `lock_timestamps.json` ile üret; `tanh`/headroom uygulayıp FFmpeg ile `-16.0 LUFS`
     / `True Peak <= -3.5 dBFS` (sıfır clipping) olarak `.mp4` içine birleştir ve
     20 karelik QA temas tablosu + video oynatımı ile son kontrolü yap.
