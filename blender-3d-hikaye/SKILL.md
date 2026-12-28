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
