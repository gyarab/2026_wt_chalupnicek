# Miniprojekt: JS hra

Další **2 hodiny** věnujeme miniprojektu: postavíš malý responzivní web (Bootstrap 6) s **jednou jednoduchou hrou**
v JavaScriptu, která **mění HTML stránky**.

Než začneš programovat, napiš si **zadání vlastní hry** do `hra/README.md`. To je první kontrolní bod.

---

## 1. Vyber si hru

| Hra | Co dělá | Obtížnost |
|---|---|---|
| **A) Pexeso** | Karty lícem dolů, otáčím po dvou, shodné zůstanou otočené. Počítám tahy. | ⭐⭐ |
| **B) Interaktivní galerie** | Mřížka obrázků; klik otevře velký náhled, šipky „další / předchozí“, filtrování podle kategorie, ❤️ oblíbené s počítadlem. | ⭐⭐ |
| **C) Vlastní nápad** | Např. chyť krtka, praskání balónků, piškvorky, reakční test, kvíz, simon says. **Musíš si ho nechat schválit.** | ⭐–⭐⭐⭐ |

> Galerie není „hra“ v pravém slova smyslu, ale kvůli práci s HTML je stejně náročná.
> Chceš ji „zahrát“? Přidej režim „najdi obrázek“: náhodně vyber název a hráč musí kliknout na správný obrázek.

## 2. Kontrolní bod: `hra/README.md` se zadáním

**Každý odevzdá** (pushne na GitHub) složku `hra/` s tímto obsahem:

```
hra/
├── README.md               ← zadání tvé hry (body 1–4 níže)
├── index.html              ← zatím jen upravená šablona
├── wireframe-desktop.jpg
├── wireframe-mobil.jpg
└── img/                    ← všechny obrázky, které hra použije
    ├── kocka.jpg
    └── …
```

Začni zkopírováním šablony: [sablona/index.html](sablona/index.html) a [sablona/README.md](sablona/README.md).

### README.md musí obsahovat

1. **Název hry** (nadpis `#`) a tvoje jméno.
2. **Popis herní logiky.** Co je na začátku na ploše, co hráč dělá, co se po kliknutí stane,
   co se počítá (tahy / skóre / čas), kdy hra končí a co udělá **Nová hra**.
   Piš tak, aby podle toho hru naprogramoval i spolužák.
3. **Popis uživatelského rozhraní.** Jaké sekce stránka má (navbar, hero, hra, pravidla, patička)
   a co se změní na mobilu (např. „pexeso má 4 sloupce, od MD 6“).
   - **Wireframe pro desktop a pro mobil.** Stačí tužkou na papír → vyfotit → uložit jako `.jpg`
     do `hra/` → vložit do README:
     ```markdown
     ![Wireframe desktop](wireframe-desktop.jpg)
     ![Wireframe mobil](wireframe-mobil.jpg)
     ```
4. **Assets.** Seznam **všech obrázků**, které hra použije (soubor, k čemu slouží, odkud je),
   a obrázky samotné **nahrané na GitHubu** ve složce `hra/img/`.
   - Pokud používáš emoji, napiš jejich seznam (i to jsou assets).
   - Obrázky **zmenši** (šířka ~800 px stačí, ne 5 MB fotka z mobilu).
   - Názvy souborů malými písmeny, bez diakritiky a mezer: `pes-1.jpg`, ne `Pes 1.JPG`.

> Ověř si na GitHubu, že se README **zobrazí i s oběma obrázky** wireframů.
> Když místo obrázku vidíš jen text, máš špatně název souboru (pozor na `.JPG` vs `.jpg`).

## 3. Požadavky na hotovou hru

### Web (HTML + Bootstrap 6)
- [ ] Hlavní soubor `hra/index.html`, Bootstrap **6** z CDN a správný `<meta name="viewport">` (je v šabloně).
- [ ] **Navbar** s hamburgerem na mobilu (`md:navbar-expand` + drawer).
- [ ] Aspoň **3 sekce**: úvod (hero), **hra**, pravidla / jak hrát. Patička se jménem autora.
- [ ] Hrací plocha / galerie je udělaná **gridem** a mění počet sloupců aspoň na **2 breakpointech**
      (např. pexeso 4 → 6 sloupců, galerie 2 → 3 → 4).
- [ ] Funguje bez vodorovného posuvníku na **375 px**, **768 px** a **1280 px**.
- [ ] Vlastní CSS je v `<style>` nebo v `hra/style.css`. Nezahlcuj ho věcmi, které umí Bootstrap.

### JavaScript (manipulace s HTML)
- [ ] JS je ve `<script>` na konci stránky nebo v `hra/script.js`.
- [ ] Prvky hry (karty / obrázky) **vytváří JavaScript z pole** (`createElement` + `appendChild` v cyklu), ne 16× ručně v HTML.
- [ ] Reakce na kliknutí přes `addEventListener`.
- [ ] Vzhled se mění přes **třídy** (`classList.add/remove/toggle`), ne přes `element.style`.
- [ ] Na stránce se zobrazuje **stav hry**: počet tahů / skóre / počet oblíbených apod. (`textContent`).
- [ ] Tlačítko **Nová hra / Reset**, které hru vrátí na začátek (u pexesa i zamíchá karty).
- [ ] Hra pozná **konec** a oznámí to **na stránce**, ne jen přes `alert`.
- [ ] V konzoli (F12 → Console) nejsou **žádné červené chyby**.

### Git
- [ ] Commituješ průběžně, aspoň **5 commitů** s rozumnou zprávou (ne `asdf`, ne jeden commit na konci).
- [ ] V README doplň na konec **zdroje**: odkud máš obrázky, návody a kód. Patří sem i AI nástroje: napiš, s čím ti pomohly.

> Kód musíš umět **vysvětlit**, na libovolném řádku.

## 4. Co bude hodnoceno

| Oblast |
|---|
| **Kontrolní bod:** README se zadáním (název, logika, UI + 2 wireframy, assets na GitHubu) |
| Responzivní layout (grid, breakpointy, nic nepřetéká, navbar) |
| Hra funguje podle pravidel včetně konce hry a resetu |
| Manipulace s DOM správně (generování z pole, `classList`, `addEventListener`, stav na stránce) |
| Čitelný kód (odsazení, smysluplné názvy proměnných, komentáře u složitějších míst) |
| Git: průběžné commity + `README.md` se zadáním a zdroji |
| Vzhled a dotažení (konzistentní barvy, texty bez chyb, favicon, titulek) |
| ⭐ Bonus: časomíra, nejlepší skóre v `localStorage`, obtížnosti, animace otočení karty, tmavý režim … |

## 5. Nápověda

- Postup krok za krokem pro **pexeso** a **galerii**: [boxes/domaci_ukol.md](../boxes/domaci_ukol.md) (kapitoly 5 a 6).
- Užitečné kousky kódu: [boxes/cheatsheet.md](../boxes/cheatsheet.md) (kapitola 9),
  [boxes/ukazky/06_dom_zaklady.html](../boxes/ukazky/06_dom_zaklady.html).
- Hra s pohybem a skóre (balónky): [balloons/](../balloons/), tahák [balloons/tahak_js.md](../balloons/tahak_js.md).
