# Balkondan

**See the view before it is built.** Pick a flat in a building that does not exist yet, step onto its balcony, and see when the sun reaches the living room.

**[Open the live demo](https://barangonul.github.io/balkondan/?dil=en)** · [Türkçe](#türkçe)

![The building, with flats coloured by availability](gorsel/kapak.jpg)

## What a buyer can do

- **Pick a flat** on the building or in the list. Green is available, orange is reserved, grey is sold.
- **Ride up floor by floor** and watch the view open up over the neighbours' roofs.
- **Check the sun.** For April, June, October and December, the panel shows when direct sun enters that living room.
- **Find landmarks.** It lists what is visible from that balcony and turns the camera towards it.
- **Send the exact view.** The copied link opens the same flat, month and time of day.

![Going up floor by floor](gorsel/katlar.gif)

| Living room, October afternoon | Balcony, December sunset |
|---|---|
| ![](gorsel/salon.jpg) | ![](gorsel/balkon.jpg) |

## How it works

- One HTML file under 1 MB, built with three.js. No server, no tracking, and it works offline.
- No image or model files. Sky, clouds, sea, city and furniture are generated in code.
- The sun is placed from the date, the time and Istanbul's coordinates.
- Sun hours and visible landmarks come from casting rays against the surrounding buildings and terrain. In a test against the rendered geometry, 102 of 105 sun checks and all 66 landmark checks agreed.

## Limits

- The building, flats and prices are fictional. The city resembles Istanbul but is not surveyed, so distances are compressed.
- A real project would need the measured plot, neighbouring buildings and terrain.
- Trees are not counted in the sun hours. Times are rounded to 10 minutes.
- Needs a browser with WebGL 2. A phone-sized window was tested, but not yet a real phone.

## Want this for your own project?

We can build one for another neighbourhood or a real building. Write to us: [barann.gonul@gmail.com](mailto:barann.gonul@gmail.com?subject=Balkondan)

## Credits and licence

Built with AI assistance (Claude). The source code is not included. All rights reserved. See [third-party licences](THIRD-PARTY-LICENSES.txt).

---

## Türkçe

**Bina bitmeden balkonundan bak.** Henüz yapılmamış bir binadan daire seç, balkonuna çık, salona güneşin kaçta girdiğini gör.

**[Canlı dene](https://barangonul.github.io/balkondan/?dil=tr)**

- Boş, ayrılmış ve satılmış daireler binanın üstünde renkli görünür.
- Kat kat çıkarken manzaranın nasıl değiştiğini izlersin.
- Nisan, haziran, ekim ve aralık için salona doğrudan güneş giren saatler yazar.
- Balkondan hangi simge yapıların göründüğünü söyler ve kamerayı oraya çevirir.
- Kopyalanan bağlantı aynı daireyi, aynı ay ve saatte açar.

### Kendi mahallen veya projen için ister misin?

Başka bir mahalle ya da gerçek bir bina için benzerini biz yapalım. Bize yaz: [barann.gonul@gmail.com](mailto:barann.gonul@gmail.com?subject=Balkondan)

### Notlar

Bina, daireler ve fiyatlar hayalidir. Şehir İstanbul'a benzer ama ölçülü değildir. Gerçek bir projede arsanın ve çevre binaların gerçek ölçüleri gerekir. Yapay zekâ (Claude) yardımıyla yapıldı. Kaynak kod paylaşılmamıştır, bütün hakları saklıdır.
