Op 24 november 2023 gaf Yolijn van der Kolk een presentatie over design systems. Zij is een product manager bij NL design systems. Het gaat over componenten die worden ontworpen (vooral in Figma) voor developers om het gemakkelijk te implementeren bij het bouwen van een website. Ze heeft uitgelegd wat een design system nou precies inhoudt: een stijlgids (onderdeel van) design kit, componenten bibliotheek, richtlijnen teksten en microcopy, goed geteste patronen en gedeelde inzichten uit gebruikersonderzoek (gebruikersonderzoeken.nl). 

Het doel van een design system is dat het zorgt voor een consistente look, waardoor de gebruiker vertrouwen en herkenbaarheid kan opwekken. Ook kunnen de developers efficiënt werken door herbruikbare componenten. 


***


**Voorbeelden van design systems**: 

* Sanoma learning
* lion-web.netlify.app/
* Bold (belastingsdienst)
* ING

NL design system, het bedrijf waar ze voor werkt, heeft een community van 600+ leden. Samen met de community werken ze samen aan een overheidsbreed design system. Ze hebben een samenwerking met overheden en leveranciers van overheden. Ze gebruiken het estafette model: help wanted -> community -> candidate -> hall of fame

**Rekening houden met**:

* De componenten kunnen hergebruikt worden
* Elke organisatie heeft een eigen styleguide
* Elke organisatie laat eigen digitale producten bouwen
* Code en design in sync
* Open source voor iedereen, eupl

**Design tokens**: Iedereen een eigen stijl en design
> * Huisstijl tokens: kleur, lettertype (brand tokens)
> * Algemene tokens: font-family, interactie
> * Component tokens: border-color, background

**JSON**: Een bron van waarheid voor code en design. Figma --> Github --> Style dictionary --> CSS. 

**Architectuur**: 


De technologiestack omvat CSS-componenten met voorspelbare namen (BEM-benaming), design tokens in JSON, webcomponents waar mogelijk, framework-componenten waar handig, en documentatie in markdown, storybooks met visuele regressie tests. 

**CSS**: 
* BEM-benaming
* Geen dubbele underscores/koppeltekens
* Klein risico op onduidelijkheid
**High contrast mode**





