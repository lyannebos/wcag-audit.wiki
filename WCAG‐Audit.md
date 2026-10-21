
Lighthouse Accessibility test

**Website:** [NOS.nl https://nos.nl/]

## Score

![Lighthouse score]
<img width="1508" height="839" alt="Scherm­afbeelding 2026-10-21 om 09 13 35" src="https://github.com/user-attachments/assets/bfc72a18-59ca-4c0f-a408-ed9de3dfaa39" />

De website scoort **96** op toegankelijkheid. Dat is een hoge score, maar het betekent niet automatisch dat de website goed toegankelijk is. Lighthouse kan namelijk maar een deel van de problemen automatisch vinden. Er zal ook handmatig gekeken moeten worden naar de website. 
---

## Problemen

### Contrast is niet voldoende

**Wat betekent het?**
De kleur van de tekst lijkt te veel op de kleur van de achtergrond. Hierdoor is de tekst moeilijk te lezen, bijvoorbeeld voor mensen die slecht zien, kleurenblind zijn of hun telefoon in de zon gebruiken.

Volgens de WCAG (succescriterium 1.4.3) moet gewone tekst een contrastverhouding hebben van minimaal **4,5:1**. Grote tekst moet minimaal **3:1** zijn.

**Waar gaat het mis?**
In de sectie met het thema Sport: bij de link in de sectiekop en bij de korte beschrijvingen onder de artikelen. [Vul hier de gemeten contrastverhouding in, bijv. 3,2:1]

**Hoe los je het op?**
De tekstkleur donkerder maken (of de achtergrond lichter), tot het contrast minimaal 4,5:1 is. Dit kun je controleren met de [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/).

    .description {
      color: #333333; /* donkerdere kleur voor beter contrast */
    }

### Identieke links hebben niet hetzelfde doel

**Wat betekent het?**
Links met dezelfde tekst moeten ook naar dezelfde pagina gaan. Als twee links allebei "Meer" heten maar naar verschillende pagina's gaan, weet een screenreadergebruiker niet welke link waarheen gaat.

**Waar gaat het mis?**
Bij een link in de subnavigatie en bij twee links in de footer.

**Hoe los je het op?**
Elke link een duidelijke, unieke tekst geven die zegt waar de link naartoe gaat.

    <!-- Niet duidelijk -->
    <a href="/sport">Meer</a>

    <!-- Wel duidelijk -->
    <a href="/sport">Meer sportnieuws</a>

---

## Wat gaat er goed?

De website slaagt voor 24 controles. Deze vallen mij op:

- **Afbeeldingen hebben een alt-tekst.** Een screenreader kan voorlezen wat er op een afbeelding staat.
- **De html heeft een `lang`-kenmerk.** De screenreader weet in welke taal de tekst voorgelezen moet worden.
- **Koppen staan in de goede volgorde** (h1, h2, h3). Screenreadergebruikers kunnen zo makkelijk van kop naar kop springen.
- **Inzoomen wordt niet geblokkeerd.** Slechtziende mensen kunnen op hun telefoon inzoomen.
- **Knoppen en links zijn groot genoeg om aan te tikken.** Ook handig voor mensen met trillende handen of een arm in het gips.

---

## Conclusie

De website scoort goed in Lighthouse. Er zijn twee verbeterpunten: het **kleurcontrast** in de sportsectie en **links met onduidelijke tekst**. Omdat Lighthouse niet alles kan testen, ga ik de website ook handmatig testen met toetsenbord en screenreader.