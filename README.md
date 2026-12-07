# Lace Pavilion VR

Lace Wall araştırmasındaki yürünebilir pavyon simülasyonu, Meta Quest 3 (WebXR) için.

## GitHub Pages ile yayınlama (HTTPS)
1. GitHub'da yeni bir repo oluştur (ör. `lace-pavilion-vr`).
2. Bu klasördeki dosyaları (`index.html`, `README.md`, `.nojekyll`) repo köküne yükle.
3. Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save.
4. Bir dakika sonra `https://<kullanici>.github.io/lace-pavilion-vr/` adresi hazır olur.

## Quest 3'te kullanım
1. Quest Browser'da bu adresi aç.
2. **Quest 3 VR'a gir** düğmesine bas.
3. Sol elini sıkıp ileri iterek yürü; sağ elini sıkıp sağa/sola kaydırarak dön. Başınla bak.
4. VR görünümündeki **VR'dan çık** düğmesini kullan veya sol elini açık biçimde başının üstünde tut. VR Browser DOM overlay'ini destekliyorsa görünen çıkış düğmesi de çalışır.

## Masaüstü
Sayfada "Walk inside (FPS)": WASD yürü, Shift koş, fare ile bak. Ekranda kalan çıkış düğmesi veya Esc ile çık.

## Notlar
- Başlangıç görünümü gündüz; gece parıltısı isteğe bağlıdır.
- Quest el takibi gerekir. Sol eli sıkıp iterek yürü, sağ eli sıkıp kaydırarak dön; açık sol eli baş üstünde tutarak çık.
- Her göz Quest'in kendi görüş matrisi ve göz konumuyla çizilir. Görüntü yüksek çözünürlükte başlar ve kare süresi uzarsa akıcılık için çözünürlüğü kademeli düşürür.
- Baş hareketi 360° çevreyi döndürür; pavyon çevresinde dünya konumuna sabit ufuk ve güneş bulunur.
- Dokular kare başına yeniden ayrılmaz; yapı fiziği VR'da saniyede 30 adımda çalışır.
- Yerelde test: `python -m http.server`, ardından `adb reverse tcp:8000 tcp:8000` ve Quest'te `localhost:8000`.
