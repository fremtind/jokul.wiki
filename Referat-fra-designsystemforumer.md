## Referat fra 23. september 2025

### Agenda Rådgiverforum

- Hvordan skal denne møteserien være?
- Tema: Hvordan sikre god handover mellom design og utvikling på ting som ikke er rent visuelle

### Møteserien

Hva er Rådgiverforum i forhold til designsystemforum?
Fokus på brukeropplevelse og kvaliteten vi leverer på tvers av fag og løsninger. Det handler mer opplevelsen vi gir, enn systemet og byggeklossene i seg selv. 

Ting vi tenker rådgiverforum kan brukes til:
- Kartlegging og diskusjon av gjenbrukbare mønstre
- Deling av innsikt og effekt 
- Sparringsgrupper

Mål:
- Tverrfaglig forståelse: hvordan det ser ut, og hvordan det fungerer
- Bruker i sentrum
- Gjenbruk og helhet
- Styrke samarbeid på tvers av siloer

For at møtene skal gi mest mulig verdi, er det fint å forbrede seg med relevante skisser eller kode til neste møte.
Neste gang ser vi på kvittering og hvordan vi kan løse det på en felles måte.

### Tema

Ole Jørgen viser og forklarer tilgjengelighetsprinsipper man må være obs på, eksemplifisert med ny oversiktside for reiseforsikring. Med prinsipp om oversikt før innhold, er det viktig at vi også navngir ting som ikke kan ses visuelt, slik at alle får den samme gode opplevelsen vi etterstreber. 


***



## Referat fra 2. september 2025

### Agenda

- Nytt innhold i portalen, vi har lyst på tilbakemeldinger!
- Ny komponent ute: Segmented Control
  - Hvordan skal vi eksponere mønstre/eksempler i Figma?
- Rådgiverhjørnet: hvordan har ditt team jobbet med Rådgiveren i det siste?

### Segmented Control er nå i Figma (og ordentlig ute i kode)

Her bygges den opp av `SegmentedControlButton` av teamene selv.

For å gjøre det enklere å komme i gang med den i Figma har vi lagd komponenter med eksempler på bruk av `SegmentedControl`. Dere finner eksempler på dekningsvelger og temavelger, som tilsvarer [eksemplene på `SegmentedControl` i Storybook](https://jokul-portal.intern.app.prodaws.fremtind.no/storybook/?path=/docs/komponenter-segmentedcontrol--docs). Vi ønsker gjerne innspill på hvordan dette fungerer for dere.

### Rådgiverhjørnet

- Kristine viser sine erfaringer med å teste ut det å dele opp skjemaet i ett og ett spørsmål. Hun har fått tilbakemelding fra en bruker som sa at det opplevdes som veldig "guidende". Det er bra!
- Dusan og Joakim viser fornyet flyt for fornyelse i rådgivende forsegling. For å forenkle flyten har de flytta behovet for endring frem i forløpet. I følge kundene er dette en forbedring. Flott!


***


## Referat fra 19. august 2025

### Agenda

- Vi lurer litt på om dere føler et behov for:
  - Statusside på komponentene ([eksempel på statusside hos eBay](https://playbook.ebay.com/design-system/components/status))
  - En side hvor vi viser hva vi jobber med nå
- Rådgiveren release strategi (!): Mer samarbeid. 
  - Visning av hva det vil si for åpne sider.
  - (Kanskje en diskusjon om hvordan vi tilnærmer oss interne løsninger hvis vi får tid. Foreløpig har vi ikke noe godt svar, men tar gjerne imot innspill)
- Innspill fra forsamlingen

### Rådgiveren (release-strategi)

Vi kommer ut med rådgiveren som et eget "tema", hvor det deles i to: "**expressive**" og "**productive**" er arbeidstittelen på modusene i dette temaet. Her ønsker vi å **rendyrke modusene mer** enn det som gjøres mellom compact og comfortable i dag.

### Hva vil dette si for deg?

**I Figma** lager vi et nytt bibliotek med temaene "satt på" komponetene. Dette gjør at ingenting ødelegges eller endres uten at teamene er klar for det. Det gjør også at vi kan følge mer opp hva som fungerer og ikke. Compact/Comfortable erstattes altså av den nye aksen Expressive/Productive.

**I kode** legger vi dette til som en ny "data"-attributt. Dette betyr at dere ikke får noen endringer uten å be om det, tilsvarende som i Figma.

**Som sagt er ønsket vårt at vi involverer og involveres mer enn i dag.**


***


## Referat fra 5. august 2025

Takk for fint forum, og vel tilbake fra ferie for de fleste først og fremst!

### Jøkul 1.0 ute

Trang fødsel vel overstått. Dere finner en liste over endringene både i portalen og i releasene her inne.

### Segmented Control

Etter et toårig ønske om å ha en fullverdig erstatning for `<ToggleSlider />` har vi begynt å teste `<SegmentedControl />`. 

Noen use-cases er for eksempel å kunne skru av og på to eller flere tilstander. Funksjonalitetsmessig er den derfor lik en `<Radio />`.

Noen ønsker for videre arbeid fra forsamlingen:

- [ ] Mulighet for ikoner istedenfor radio som visuell indikator på hva som er valgt. Skal man kunne ha kun ikoner da?
- [ ] Mulighet for flervalg (checkbox) - her må se det i sammenheng med `<Chip />`. Et eksempel på bruk er ved filtrering av innhold.

### Fete ikoner endres fra 500 til 400 i tykkelse

Fonten vår står ikke så fint til fete ikoner, derfor er det ønske om å endre tykkelsen. Dette burde la seg gjøre veldig enkelt, og er også et godt grunnlag i arbeidet med Segmented Control Checkbox style.


***


## Referat fra 3. juni 2025

### Filopplaster får ny drakt

Vi fikk et innspill på at filopplasteren fungerer dårlig på `container-high`. Dette ga oss mulighet til å se på redesign av både filer og opplasteren.

Det er per nå ikke av høyeste prioritet, men jobbes med på si, og vil komme etterhvert.

### Ønsker til features i [den nye portalen](https://jokul-portal.intern.app.prodaws.fremtind.no/komponenter)

1. Søk i komponenter
2. Flere eksempler på komponenter i bruk
3. Vise props I komponenter. Storybook fungerer helt greit, men det er litt langt unna, særlig for design.
4. Bruk av ikoner, særlig nå som vi kan bruke alt fra [material icons](https://fonts.google.com/icons).

### Personinformasjon i tilbakemeldingsmodulen

Prøv å unngå fritekst der det lar seg gjøre. Vi har samme problem i samtlige team, og må bli flinkere til å fjerne muligheten til å gjøre feil der brukerne gjør det i dag.


***


## Referat fra 20. mai 2025

- RadioPanel og CheckboxPanel kan nå være åpen hele tiden også i figma,  akkurat som i kode.
- SummaryTable eksisterer nå i Figma
- Modal har justert spacing i tittel

### Roadmap for arbeid med Jøkul

Dere kan nå følge med på [planlegginga vår i GitHub](https://github.com/orgs/fremtind/projects/57/views/19). Her vil dere se et tidsestimat for oppgaver og epics. Denne perioden jobber vi med design tokens og monopakka.

### Ny portal-MVP "i prod"

[Ny portal](https://jokul-portal.intern.app.prodaws.fremtind.no/komponenter) er “lansert”.

### Hva gjør vi med eksterne lenker som brekker?

[Lever med det til vi finner en løsning](https://github.com/fremtind/jokul/issues/4859#issuecomment-2894254007).

### Er det noen som har begynt å jobbe ut fra Rådgiveren?

- Det blir ganske mange endringer, med mye involvering av folk, så det testes som et konsept i ulike team. Det vil kunne løse mange problemer dersom det fungerer etter sin hensikt. Det er mange flere enn designerne som trenger å bli informert om retningslinjene som har blitt utarbeida.
- BM og PM har begynt å teste ut en samkjøring av designet på detaljsidene for forsikringer.

**Selv om ikke alt er godkjent fra øverste hold vil vi bruke Rådgiveren som bakteppe i Jøkul for å sette retning for oss selv.**

### Lukke toasts programmatisk

[Yes](https://github.com/fremtind/jokul/pull/4870).