# Kotten och diagrammet

Kotten och diagrammet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kottendiagrammet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kottendiagrammet

> Räkna i bildraden, läs stapeln och hitta rätt ruta i tabellen. Frågan läses upp.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Räkna i bildraden, läs stapeln och hitta rätt ruta i tabellen. Frågan läses upp.

![Kotten och diagrammet](public/kort.png)

**Spela:** https://kottendiagrammet.skolappar.org · **På Skolappar:** [skolappar.org/app/kottendiagrammet](https://www.skolappar.org/app/kottendiagrammet) · öppen källkod (MIT)

## Om appen

Kotten har varit i skogen och samlat nötter, svampar, löv och kottar – och ritat upp det han hittat.
Nu gäller det att läsa hans diagram. Frågan skrivs ut och läses upp på svenska, och den rad, de
staplar eller de dagar som frågan gäller markeras med en pulserande ram, så barnet ser var det ska
titta utan att kunna läsa hela meningen.

- Nivå 1: bilddiagram med tre rader (1–5 saker i varje). Hur många svampar har Kotten?
- Nivå 2: stapeldiagram med siffror på axeln. Hur många fler nötter än löv? Hur många sammanlagt?
- Nivå 3: tabell med fyra dagar och två rader. Läs en ruta, summera två dagar eller räkna
  skillnaden mellan nötter och kottar en dag.

Svaret ges med en av tre stora sifferknappar. Stämmer det lyser knappen grön, alla siffror visas i
diagrammet och Kotten förklarar ("3 fler. 7 nötter och 4 löv."). Är det fel händer inget farligt:
Kotten funderar, frågan läses om, och efter två försök lyser rätt knapp och spelet går vidare.

Åtta uppgifter per runda, ungefär 3–5 minuter. Prickar visar hur många som är kvar och stjärnorna
hur många som blev rätt; resultatrutan säger "8 av 8 rätt" och erbjuder en runda till. Högtalarknappen
läser om frågan och ljudknappen stänger av både tal och ljud.

Alla uppgifter räknas fram ur diagrammet självt och kontrolleras av ett testprogram: svaret är alltid
exakt det som står i tabellen, skillnaden eller summan.

Tränar Lgr22 MA.1-3.4.2: "Enkla tabeller och diagram och hur de används för att sortera data och
beskriva resultat från undersökningar, såväl med som utan digitala verktyg." och MA.1-3.1.6: "De
fyra räknesättens egenskaper och samband samt användning i olika situationer."

## Läroplanen

Kotten och diagrammet följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** De fyra räknesättens egenskaper och samband samt användning i olika situationer. (MA.1-3.1.6)
- **Matematik, åk 1–3 – Sannolikhet och statistik:** Enkla tabeller och diagram och hur de används för att sortera data och beskriva resultat från undersökningar, såväl med som utan digitala verktyg. (MA.1-3.4.2)

## Om Skolappar

Kotten och diagrammet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten och diagrammet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Filer

```
public/index.html      appen (startskärm med läroplansruta, spel, överlägg)
public/app.js          uppgiftsgenerator (ren funktion) + SVG-ritning + ljud
public/styles.css      Kotten-familjens färger
public/kort.png        1200×900 spelmoment (kortbild till katalogen)
kit.py                 appikoner, favicon, og.png, manifest, robots, sitemap
verify.mjs             räknar om 90 000 uppgifter mot sin egen data
```

## Test

```
node verify.mjs     # 0 fel = varje svar stämmer med tabellen/diagrammet
```

Rikt browser-test: `python3 -m http.server` i `public/`, sedan touch-events på sifferknapparna
(se KONCEPT.md, testplanen). 0 px scroll i 1024×768, 768×1024, 390×844 och 1440×900.

## Iteration efter test

Första versionen bröt frågetexten mot ett fast teckenantal och klippte långa frågor (t.ex.
"Hur många nötter sammanlagt på tisdag och onsdag?") utanför viewBox i stående läge. Nu mäts den
tillgängliga bredden mot en uppskattning per tecken, frågan bryts i så många rader som behövs och
fonten krymps tills blocket ryms i bubblan; testat med 8 uppgifter × 3 nivåer × 4 skärmstorlekar –
ingen text sticker ut. Två frågor kortades också ("har Kotten sammanlagt" → "sammanlagt", "blev det
på" → "på") eftersom de satt ihop med långa dagnamn.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
