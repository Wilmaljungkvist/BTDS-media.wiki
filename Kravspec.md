# **KravSpecifikation**

## **1 Funktionella krav**

### _**1.1 Startsida - Information om BDTS media och poddar.**_

**Beskrivning:** Startsidan för BDTS media och startsidan för poddarna ska presentera information om dessa. 

**Kravet är uppfyllt när:** 
Startsidan är en sida där information om media sidan visas.

### _**1.2 Header**_

**Beskrivning:** En header ska finnas som ska innehålla poddens logotyp för att komma till startsidan. Start för att också komma till startsidan. Podden för att komma till podden och forum för att komma till forumet där användare kan diskutera podden tillsammans. 

**Kravet är uppfyllt när:**
1. Genom att trycka på logotypen kommer användaren till startsidan.
2. Genom att trycka på Straight-up kommer användaren till sidan för podden Straight-up. 
3. Genom att trycka på Cutting-edge kommer användaren till en sida för podden Cutting-edge.

### _**1.3 Footer**_

**Beskrivning:** En footer ska finnas där det ska gå att hitta information, hur man tar kontakt, information om sidan och eventuell annan information. 

**Kravet är uppfyllt när:**
1. Det finns en footer. 
2. Det går att hitta information om hur man tar kontakt, samarbete etc…


### _**1.4 Flik för Cutting-edge**_

**Beskrivning:** Användaren ska kunna gå från startsidan till en sida för cutting-edge. 

**Kravet är uppfyllt när:**

Användaren ska kunna trycka på cutting-edge från startsidan och då komma till en sida med avsnitt och information om denna. 


### _**1.5 Flik för Straight-up**_

**Beskrivning:** Användaren ska kunna gå från startsidan till en sida för Straight-up. 

**Kravet är uppfyllt när:**

Användaren ska kunna trycka på Straight-up från startsidan och då komma till en sida med avsnitt och information om denna. 





### _**1.6 Uppdatera när nya avsnitt kommer ut**_

**Beskrivning:** När nya avsnitt kommer ut ska sidan automatiskt uppdateras och lägga till det nya avsnittet.

**Kravet är uppfyllt när:**

När det kommer nya avsnitt ska det automatiskt läggas till i fliken där avsnitten till podden finns. 


### _**1.7 Lyssna på podd**_
      
**Beskrivning:** Användare ska kunna lyssna på podden direkt från webbsidan.

**Kravet är uppfyllt när:**

1. Avsnitten finns att visa.
2. Det går att trycka på avsnittet och då kunna lyssna på podden direkt på sidan. 

### _**1.8 Information av avsnitt**_

**Beskrivning:** Varje avsnitt ska ha en kort beskrivning under den inbäddade länken. 
 
**Kravet är uppfyllt när:**

Det finns ett stycke med text under varje avsnitt som kort beskriver avsnittet.

### _**1.9 Admin panel**_

**Beskrivning:** En admin ska kunna logga in på webbsidan för att kunna redigera.
 
**Kravet är uppfyllt när:**

1. Det finns en admin panel.
2. Det går att logga in.
3. Det går att redigera webbsidan via admin panelen.

### _**1.10 Kontakt**_

**Beskrivning:** Det ska finnas ett formulär där det ska gå att kontakta skaparna utav podden.
 
**Kravet är uppfyllt när:**

1. Det finns ett formulär där man kan kontakta skaparna av podden. 
2. Det går att skriva i formuläret. 
3. Det går att skicka formuläret till personen som står som ansvarig för varje podd. 
4. Personen som skickar formuläret behöver inte veta om någon mail till den ansvariga personen. 


## 2 Icke - funktionella krav

**2.2 Kompatibilitet:** Applikationen ska fungera korrekt och kommer att testas på följande webbläsare: Google Chrome, Mozilla Firefox och Safari. Applikationen ska även vara responsiv och anpassas efter storleken på skärmen. 

**Mätmetod:** Tester utförs på varje webbläsare, där alla funktioner och sidor kontrolleras så de fungerar.

**2.3 Användarvänlighet:** Applikationens gränssnitt ska vara enkelt att använda för att ge en god användarupplevelse. Instruktioner och information ska vara lätt att förstå och enkla att följa.

**Mätmetod:** Användbarhetstester utförs med ett urval av användare. Användarnas feedback och beteenden analyseras för att identifiera eventuella problemområden och förbättringar.

### 3 Organisationskrav

### 3.1 Teknik
Jag kommer att använda Visual Studio Code som min utvecklingsmiljö för att utveckla min applikation. På frontend kommer jag att använda mig av Embedded JavaScript(EJS) och HTML/CSS tillsammans med Javascript och på backend Javascript tillsammans med Express.
Andra Npm paket som kommer användas är dessa:

### 3.2 Versionshantering

Jag kommer att använda Git för att hantera olika versioner av min kod. Koden kommer sedan att pushas till detta projekt i github.

### 3.3 Kodstandard

Återkommer till detta.

### 3.4 Koddokumentation
Jag kommer dokumentera min kod i själva koden med JsDoc och kommentarer. Detta för att personer utifrån ska kunna se min kod och förstå vad den gör. Jag kommer även använda mig av en README.md fil för att beskriva hur applikationen funkar, vad som krävs och kända buggar som inte hunnits återgäldas.

## 4 Externa krav

### 4.1 Etiska krav

Återkommer till detta….

### 4.2 Lagar & Standarder
Viktigt att klargöra och följa lagar och etiska riktlinjer, särskilt med tanke på eventuell insamling av personuppgifter.
Återkommer till detta…….
Ska det finnas inloggningssystem? 
Vilken typ av inloggningssystem kommer att användas och vilka personuppgifter kommer att samlas in och hur kommer de att lagras och användas?
Ska det sparas några personuppgifter? 
Ska det gå att tjäna pengar på webbsidan på något vis?
Om det finns planer på att tjäna pengar på webbplatsen, vilken affärsmodell planerar du att använda och hur kommer du att implementera den?

