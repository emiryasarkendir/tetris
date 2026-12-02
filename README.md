# NEON BLOCKS - Cyberpunk Arcade Tetris

Modern, profesyonel, akıcı ve eksiksiz bir Tetris deneyimi sunan saf HTML5 / CSS3 / JavaScript ile geliştirilmiş web oyunu.

---

## 🎮 Oyunun Özellikleri

- **Resmi Tetris Kuralları**:
  - Standart 10 sütun × 20 satır oyun alanı.
  - 7 klasik tetromino: **I, O, T, S, Z, J, L** (Neon renk paletiyle).
  - **7-Bag Randomizer**: Adil parça dağılımı (aynı parçanın art arda aşırı gelmesini veya uzun süre gelmemesini önler).
  - **Super Rotation System (SRS)**: Resmi Tetris duvar tekmesi (wall kick) tabloları ile dar alanlarda akıcı dönüşler.
  - **Ghost Piece (Gölge Parça)**: Parçanın düşeceği konumu anlık yansıtan neon projeksiyon.
  - **Hold Piece (Parça Saklama)**: [C] veya [Shift] ile parçayı beklemeye alma / geri alma.
  - **Next 5 Pieces (Gelecek 5 Parça)**: Sıradaki 5 parçayı önizleme kuyruğunda net olarak görme.
  - **Lock Delay (Kilit Gecikmesi)**: 500ms kaydırma payı ve 15 hamlelik sınırlı sıfırlama ile parçayı zeminde kaydırma.
  - **Soft Drop (+1 puan/hücre)** ve **Hard Drop (+2 puan/hücre)**.

- **Puanlama & Seviye**:
  - Tekli (Single): 100 × Seviye
  - İkili (Double): 300 × Seviye
  - Üçlü (Triple): 500 × Seviye
  - Dörtlü Tetris: 800 × Seviye
  - Kombo çarpanı bonus puanları.
  - Her 10 temizlenen satırda seviye atlama ve yerçekimi hızlanması.
  - Rekorlar yerel tarayıcı belleğinde (`localStorage`) kalıcı olarak saklanır.

- **Ses Sistemi (Web Audio API Synthesizer)**:
  - Sıfır harici dosya bağımlılığı; tüm sesler tarayıcının Web Audio API modülüyle anlık sentezlenir.
  - Parça hareketi, dönüşü, kilitlenmesi, sert düşüşü ve saklanması için özel ses efektleri.
  - Tekli, ikili, üçlü ve 4'lü Tetris için armonik arpejler.
  - Orijinal dinamik Cyberpunk / 80s Synthwave arka plan müziği.
  - Bağımsız Müzik sesi, Efekt sesi ve Tek tıkla Sessize Alma (Mute) kontrolleri.

- **Görsel Tasarım & Efektler**:
  - Koyu lacivert uzay ızgarası üzerinde neon cam tasarımı (Glassmorphism).
  - Parça patlama parçacıkları (particle explosions) ve sert düşüş toz efektleri.
  - Satır temizleme esnasında neon flaş ve hafif ekran titremesi (screen shake).
  - Uçuşan skor bildirimleri (`+800 TETRİS!`, `SEVİYE ATLADI!`).

- **Gelişmiş Kontroller**:
  - **Masaüstü Klavye**:
    - `◀ ▶` veya `A` / `D`: Sola / Sağa hareket (DAS & ARR ile ultra akıcı).
    - `▼` veya `S`: Hızlı Düşürme (Soft Drop).
    - `BOŞLUK (SPACE)`: Anında Düşürme (Hard Drop).
    - `▲` veya `X`: Saat yönünde döndür.
    - `Z`: Ters yönde döndür.
    - `C` veya `SHIFT`: Parçayı sakla (Hold).
    - `P` veya `ESC`: Duraklat / Devam et.
  - **Mobil / Tablet Dokunmatik**:
    - Ekranın altında yer alan neon dokunmatik tuş takımı.
    - Oyun alanı üzerinde kaydırma hareketleri (Sola/sağa kaydır, aşağı indir, hızlı indir, dokunarak döndür).

---

## 🚀 Nasıl Çalıştırılır?

1. Klasördeki `index.html` dosyasına çift tıklayarak herhangi bir modern web tarayıcısında (Google Chrome, Microsoft Edge, Mozilla Firefox, Safari) doğrudan açın.
2. İnternet bağlantısı, harici sunucu veya kütüphane kurulumu gerektirmez.

İyi oyunlar!

