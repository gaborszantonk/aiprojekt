# Elméleti ismeretek – 1. projektóra

**Név:** ____________________________________  
**Dátum:** __________________________________

## Hogyan használd ezt a dokumentumot?

A projekt során új fogalmakkal és technikai megoldásokkal találkozol. Ezeket ebben a dokumentumban gyűjtsd össze.

1. Keresd meg a fogalom jelentését az általad használt nagy nyelvi modell (LLM) segítségével.
2. Ha szükséges, kérj egyszerűbb magyarázatot vagy példát.
3. A választ **a saját szavaiddal** foglald össze. Ne másold be változtatás nélkül az LLM válaszát!
4. Próbálj a saját projektedből is példát vagy megfigyelést hozzáfűzni.
5. Ha több magyarázatot kapsz, vesd össze őket, és ellenőrizd, hogy valóban érted-e a fogalmat.

A dokumentumot a projekt során folyamatosan bővítheted. A fogalmak mellett szereplő kérdések segítséget adnak a kereséshez, de a válaszokat neked kell megfogalmaznod.

---

## 1. GitHub és a weboldal közzététele

### GitHub

**Keresd meg és fogalmazd meg:**
- Mire használható a GitHub?
- Milyen problémák megoldásában segíthet egy weboldalkészítő projekt során?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**Példa vagy megfigyelés a saját projektből:**

____________________________________________________________________

____________________________________________________________________

### Repository (röviden: repo)

**Keresd meg és fogalmazd meg:**
- Mit jelent a repository kifejezés a GitHubon?
- Milyen fájlokat tárolhat egy weboldal repositoryja?
- Mi a különbség a repository és a publikált weboldal között?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**Példa vagy megfigyelés a saját projektből:**

____________________________________________________________________

____________________________________________________________________

### GitHub Pages

**Keresd meg és fogalmazd meg:**
- Mire szolgál a GitHub Pages?
- Hogyan kapcsolódik a GitHub-repositoryhoz?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**Példa vagy megfigyelés a saját projektből:**

____________________________________________________________________

____________________________________________________________________

### Publikálás (közzététel)

**Keresd meg és fogalmazd meg:**
- Mit jelent egy weboldal publikálása?
- Miben különbözik a saját számítógépen megnyitott weboldal az interneten publikált weboldaltól?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**A saját weboldalam címe (URL):**

____________________________________________________________________

---

## 2. A HTML alapjai

### HTML

**Keresd meg és fogalmazd meg:**
- Mit jelent a HTML rövidítés?
- Mire használjuk a HTML-t egy weboldal készítésekor?
- Miért nem programozási nyelvként, hanem más típusú nyelvként szokás meghatározni?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**Példa a saját projektből:**

____________________________________________________________________

### HTML-dokumentum

**Keresd meg és fogalmazd meg:**
- Mit nevezünk HTML-dokumentumnak?
- Milyen fájlkiterjesztést használunk általában a HTML-dokumentumoknál?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**Példa a saját projektből:**

____________________________________________________________________

### `index.html`

**Keresd meg és fogalmazd meg:**
- Miért gyakori az `index.html` fájlnév a weboldalaknál?
- Mi történik általában, amikor valaki a webhely címét nyitja meg, és nem nevez meg külön HTML-fájlt?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**Hol található az `index.html` a saját repositorymban?**

____________________________________________________________________

### HTML-elem és címke (tag)

**Keresd meg és fogalmazd meg:**
- Mit nevezünk HTML-elemnek?
- Mi a címke (tag) szerepe?
- Mi a különbség a kezdőcímke és a zárócímke között?
- Minden HTML-elemnek van külön zárócímkéje?

**Vizsgáld meg ezt a példát:**

```html
<p>Ez egy bekezdés.</p>
```

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**Saját példa:**

____________________________________________________________________

### `head` – a dokumentum fejrésze

**Keresd meg és fogalmazd meg:**
- Milyen információkat és beállításokat tartalmaz a `head` elem?
- Ezek közül melyek nem jelennek meg közvetlenül az oldal látható tartalmaként?
- Miben különbözik a `head` a weboldal látható főcímétől?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**Mit találtam a saját oldalam `head` részében?**

____________________________________________________________________

### `body` – a dokumentum törzse

**Keresd meg és fogalmazd meg:**
- Milyen tartalmak kerülnek a `body` elembe?
- Milyen kapcsolatban van a `body` a böngészőben megjelenő oldallal?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**Milyen tartalmak vannak a saját oldalam `body` részében?**

____________________________________________________________________

### HTML-címsorok: `h1`–`h6`

**Keresd meg és fogalmazd meg:**
- Mire valók a HTML-címsorok?
- Mi a különbség a `h1` és a `h6` között?
- Miért fontos a címsorok logikus sorrendje?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

____________________________________________________________________

**Példa a saját projektből:**

____________________________________________________________________

### Bekezdés: `p`

**Keresd meg és fogalmazd meg:**
- Mire használjuk a `p` elemet?
- Milyen tartalmat érdemes egy bekezdésbe rendezni?

**Magyarázat a saját szavaimmal:**

____________________________________________________________________

**Példa a saját projektből:**

____________________________________________________________________

---

## 3. Az első HTML-dokumentum vizsgálata

Az alábbi kódrészletet az első órán használtad. Most vizsgáld meg újra, és keresd meg az egyes részek szerepét!

```html
<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <title>Az első weboldalam</title>
</head>
<body>
    <h1>Hello World!</h1>
    <p>Ez az első saját weboldalam.</p>
</body>
</html>
```

### Keresd meg az LLM segítségével, majd írd le a saját szavaiddal!

| Kódrészlet | Mit jelent, mi a szerepe? |
|---|---|
| `<!DOCTYPE html>` | |
| `<html lang="hu">` | |
| `<head>` | |
| `<meta charset="UTF-8">` | |
| `<title>` | |
| `<body>` | |
| `<h1>` | |
| `<p>` | |

### Saját megfigyeléseim

Melyik kódrészlet határozza meg a böngészőlap címét?

____________________________________________________________________

Melyik részben található a weboldalon látható szöveg?

____________________________________________________________________

Mi a különbség a `<head>` és a `<h1>` között?

____________________________________________________________________

____________________________________________________________________

---

## 4. Kérdésminták az LLM használatához

Az alábbi kérdésmintákat szabadon alakíthatod. Ne elégedj meg az első válasszal: kérj példát, egyszerűbb magyarázatot vagy pontosítást, ha szükséges.

- „Magyarázd el, mit jelent a repository a GitHub használatakor! Egy kezdő weboldalkészítő példáján keresztül mutasd be.”
- „Mi a HTML, és milyen szerepet tölt be egy weboldal elkészítésében? Kérlek, különítsd el a HTML és a programozási nyelv fogalmát.”
- „Magyarázd el, mi a különbség a `head` és a `body` között! Mutass rövid példát is.”
- „Mi a különbség a HTML-elem, a kezdőcímke és a zárócímke között?”
- „Segíts értelmezni ezt a HTML-kódrészletet! Először kérdezz rá, hogy én mit gondolok az egyes részek szerepéről, majd javítsd és egészítsd ki a válaszaimat.”

**Emlékeztető:** Az LLM válasza nem automatikusan ellenőrzött tény. Ha valami nem világos, kérdezz vissza, kérj másik példát, és ellenőrizd a magyarázatot a saját weboldaladon is. A cél az, hogy megértsd a fogalmat, és önállóan el tudd magyarázni.
