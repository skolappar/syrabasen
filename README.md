# Syrabasen – pH, indikatorer och neutralisation, kemi åk 7–9

pH-skalan, indikatorer (lackmus, fenolftalein) och neutralisation: syra + bas blir salt + vatten. Kemi åk 7–9.

![Syrabasen – pH, indikatorer och neutralisation, kemi åk 7–9](public/kort.png)

**Spela:** https://syrabasen.skolappar.org · **På Skolappar:** [skolappar.org/app/syrabasen](https://www.skolappar.org/app/syrabasen) · öppen källkod (MIT)

## Om appen

Syrabasen tränar pH-mätning och identifikation av ämnen i kemi åk 7–9. Varje fråga visar en scen som ritas i koden: pH-skalan 0–14 med citron, rent vatten och tvål utsatta, tre bägare där lackmuspapper byter färg i ättika, vatten och tvålvatten, och en syra och en bas som möts och bildar salt och vatten.

Frågan skrivs och läses upp med förinspelad röst, och eleven trycker på ett av tre stora svarskort. Rätt svar ger en stjärna och en förklaring som skrivs och läses upp. Fel svar kostar ingen stjärna: första felet ger en ledtråd, och efter två försök pulserar rätt kort.

Nivå 1 är pH-skalan (surt under 7, neutralt vid 7, basiskt över 7, utspädning). Nivå 2 är indikatorer (lackmus rött i syra och blått i bas, fenolftalein rosa i bas, pH i ett akvarium). Nivå 3 är neutralisation (salt + vatten, natriumklorid av saltsyra och natriumhydroxid, syra + karbonat → koldioxid, kalkvattenprovet, syraneutraliserande medel). 15 uppgifter, 15 stjärnor.

## Läroplanen

Syrabasen följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Separations- och analysmetoder, till exempel filtrering, fällning, pH-mätning och identifikation av ämnen. (KE.7-9.1.2)

## Om Skolappar

Syrabasen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Syrabasen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
