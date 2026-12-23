# modaplus kombin hackathon'u

Takım, modaplus mağazasına kombin öneren bir alışveriş chatbot'u ekliyor. Görev ve değerlendirme ölçütleri: `README.md`.

- `kombin-site/`: mağaza sitesi (port 5173). Önce `kombin-site/CLAUDE.md` dosyasını oku.
- `kombin-api/`: katalog ve kullanıcı API'si (port 8080). Önce `kombin-api/CLAUDE.md` dosyasını oku.
- `data/catalog/`: ürünler ve görseller. `data/users/`: kullanıcılar ve event'ler. Alanların anlamı her klasörün `README.md` dosyasında.
- `events.csv`, `catalog.csv` ve `catalog.json` büyüktür; bütününü okuma, API'yi sorgula ya da ilk satırlarına bak.
- Site ve API birbirinden bağımsız çalışır; komutları ilgili klasörün içinde çalıştır.
- Anahtarlar `.env` dosyasında ve yalnızca sunucu kodunda kalmalı; repoya ekleme.
