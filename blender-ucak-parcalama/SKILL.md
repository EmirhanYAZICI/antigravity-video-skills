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
