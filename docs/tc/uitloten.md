# Uitloten

Per competitie bepaal je hoeveel teams er per dagdeel en samenstelling mee mogen doen. Zijn er meer inschrijvingen, dan loot de TC de overtollige teams uit. Een uitgeloot team wordt alleen **gemarkeerd**: de inschrijving wordt niet gewijzigd of geannuleerd.

## 1. Uitlootinstellingen invullen

Ga naar **Instellingen → Competitie-instellingen → Uitlootinstellingen** (of kies **Uitlootinstellingen** in de lijst *Competities*) en maak per regel:

<!-- agent:begin draw-setup-fields -->

| Veld | Betekenis |
|---|---|
| **Competitie** | De competitie waarvoor de regel geldt. |
| **Dagdeel** | Bijvoorbeeld donderdagavond, vrijdagmiddag of zaterdag. |
| **Samenstelling** | Bijvoorbeeld dames dubbel of gemengd. **Leeg** = het maximum geldt voor alle samenstellingen samen (bijvoorbeeld bij de najaarscompetitie). **Heren/Dames** = één maximum voor heren- en damesteams samen. |
| **Max. teams** | Het maximum aantal teams voor die combinatie. |

<!-- agent:end draw-setup-fields -->

Een nieuw seizoen? Gebruik **Uitlootinstellingen kopiëren** om de regels van het vorige seizoen over te nemen. Regels die al bestaan, blijven ongewijzigd.

## 2. Uitloten uitvoeren

1. Ga naar **Competities**, kies de competitie en kies **Uitloten Teams**.
2. Vul de opties in:

<!-- agent:begin draw-options -->

| Optie | Wat doet het |
|---|---|
| **Eerdere competities** | De codes van eerdere competities (meerdere gescheiden met `|`). Teams die daar zijn uitgeloot, krijgen **voorrang** en worden niet opnieuw uitgeloot. |
| **Dubbele inschrijvingen eerst uitloten** | Heeft een inschrijver meerdere teams ingeschreven, dan blijft er één over: het team met voorrang, anders de eerste inschrijving. De overige worden als eerste uitgeloot. |
| **Vrijwilligers meewegen** | Teams met vrijwilligers hebben minder kans. De kans om uitgeloot te worden is 1 gedeeld door (1 + aantal vrijwilligers in het team). |

<!-- agent:end draw-options -->

<figure markdown="span">
  ![Dialoog Uitloten Teams](../assets/img/tc-uitloten-dialoog.png)
  <figcaption>De dialoog <em>Uitloten Teams</em> met de competitiecode en de drie opties.</figcaption>
</figure>

3. Bevestig. Het systeem toont een lijst met **Uitgelote teams**: dagdeel, samenstelling, competitiesoort, de registrant, de teamnaam, het aantal teams voor het uitloten en het maximum.

<figure markdown="span">
  ![Uitgelote teams](../assets/img/tc-uitgelote-teams.png)
  <figcaption>Na het uitloten meldt het systeem hoeveel teams zijn uitgeloot. De lijst <em>Uitgelote teams</em> laat zien welke. Namen zijn onherkenbaar gemaakt.</figcaption>
</figure>

!!! info "Voorrang gaat voor"
    Alleen teams zonder voorrang worden uitgeloot. Hebben de teams met voorrang alleen al het maximum overschreden, dan krijg je een waarschuwing en worden alleen de teams zonder voorrang uitgeloot.

!!! tip "Wie telt mee?"
    Alleen bevestigde en gewijzigde teams die nog niet zijn uitgeloot tellen mee. Een team heeft voorrang als dezelfde teamcode eerder is uitgeloot. Zonder teamcode kijkt het systeem naar dezelfde registrant en samenstelling.

## Daarna

De uitgelote teams zie je in de lijst **Inschrijvingen** in de kolom *Uitgeloot*. Neem contact op met de betreffende captains (zie de actie **Captains**) en breng de KNLTB op de hoogte volgens jullie eigen werkwijze.
