# Ondaa POS — Güncelleme Dağıtım Reposu

Bu repo, **Ondaa POS** masaüstü uygulamasının otomatik güncelleme paketlerini barındırır.
Uygulamanın kaynak kodu burada **değildir**; yalnızca yayınlanan sürümler (release) tutulur.

## İçerik

Her sürüm (release), Tauri updater'ın kullandığı dosyaları içerir:

- Platform paketleri — `.app.tar.gz`, `.dmg`, `.AppImage`, `-setup.exe` …
- Her paketin imza dosyası — `.sig`
- `latest.json` — updater'ın okuduğu sürüm bildirim dosyası

## Nasıl çalışır?

1. Ana depoda (`Ondaa-POS`) bir `vX.Y.Z` etiketi (tag) push'lanır.
2. GitHub Actions üç platformda (macOS / Windows / Linux) derleme yapar.
3. İmzalı paketler ve `latest.json` bu repodaki ilgili release'e yüklenir.
4. Kurulu uygulamalar şu adresi kontrol ederek güncelleme arar:

   ```
   https://github.com/fahreddinbayrm/tarimx-updates-2/releases/latest/download/latest.json
   ```

## Notlar

- ⚠️ Bu repo **public** kalmalıdır; aksi halde updater `latest.json`'a erişemez ve güncelleme çalışmaz.
- Buraya manuel dosya eklemeye gerek yoktur — release'ler otomatik yayınlanır.
