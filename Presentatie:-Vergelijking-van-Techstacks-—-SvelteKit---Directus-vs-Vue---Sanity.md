Inleiding
In ons project maken wij gebruik van SvelteKit als front-end framework en Directus als headless CMS.
Daarnaast hebben wij een zelfonderzoek uitgevoerd naar een alternatieve stack: Vue.js in combinatie met Sanity.io.

Doel van deze vergelijking:

* Evalueren waarom SvelteKit + Directus geschikt is voor ons project.
* Onderzoeken wat de voor- en nadelen zijn van Vue + Sanity als alternatief.
* Een bewuste keuze kunnen verantwoorden op basis van performance, ontwikkelervaring en schaalbaarheid.

---

Techstack 1: SvelteKit + Directus (onze keuze)

Wat is SvelteKit:

* Framework bovenop Svelte, een compiler die HTML, CSS en JS optimaliseert.
* Code wordt bij buildtijd gecompileerd naar pure JS zonder runtime.
* Zeer snelle performance met minder overhead dan React of Vue.
* File-based routing en SSR standaard ingebouwd.

Wat is Directus:

* Open-source headless CMS en database wrapper.
* Gebruikt een relationele database (zoals PostgreSQL of MySQL) als backend.
* API-first: genereert automatisch REST en GraphQL endpoints.
* Geschikt voor complexe datamodellen en role-based permissions.

Waarom dit goed werkt:

* Directus is ideaal als je controle wilt over je data en database.
* SvelteKit is zeer performant en biedt SSR, routing en endpoints direct aan.
* Geschikt voor grotere, datagedreven applicaties.
* Alles is self-hosted, wat meer vrijheid en privacy geeft.

---

Techstack 2: Vue + Sanity (zelfonderzoek)

Wat is Vue.js:

* Een progressief JavaScript-framework voor het bouwen van user interfaces.
* Werkt declaratief met een component-based architectuur.
* Gebruikt Vite voor snelle build en hot reload.
* Sterke TypeScript-ondersteuning.

Wat is Sanity.io:

* Headless CMS met een volledig aanpasbare content-studio.
* Data wordt beheerd via GROQ (Graph-Relational Object Queries).
* Content wordt realtime gesynchroniseerd.
* API-gebaseerd, eenvoudig te koppelen aan elke frontend.
* Ondersteunt real-time updates, image-CDN en schema-based contentmodeling.

Waarom dit een interessante optie is:

* Vue is stabiel en volwassen, met een grote community.
* Sanity biedt een krachtige, visuele CMS-omgeving voor niet-technische gebruikers.
* Data is direct toegankelijk via API, zonder eigen backend of hosting.
* Perfect voor snelle prototypes en marketingwebsites.

---

Vergelijking per categorie

Leerbaarheid:
SvelteKit + Directus heeft een hogere leercurve maar biedt meer controle.
Vue + Sanity is gebruiksvriendelijker en beter gedocumenteerd.

Performance:
SvelteKit compileert naar minimale JS en is daardoor extreem snel.
Vue + Sanity is snel dankzij Vite en on-demand API calls.

Integratie:
SvelteKit + Directus vereist meer setup maar is flexibel en uitbreidbaar.
Vue + Sanity heeft een eenvoudige integratie via de @sanity/client.

Developer Experience:
SvelteKit + Directus biedt volledige controle over data en endpoints.
Vue + Sanity heeft een snellere setup met Vue DevTools en Sanity Studio.

Hosting en setup:
SvelteKit + Directus vereist eigen database en hosting.
Vue + Sanity wordt gehost in de cloud via Sanity.

Gebruiksvriendelijkheid voor editors:
SvelteKit + Directus heeft een functioneel, databasegericht dashboard.
Vue + Sanity biedt een visueel en intuïtief CMS.

Beveiliging en controle:
SvelteKit + Directus geeft volledige controle over data en permissies.
Vue + Sanity gebruikt API-tokens en role-based access in de cloud.

SEO en SSR:
SvelteKit heeft standaard SSR ingebouwd, wat goed is voor SEO.
Vue + Sanity ondersteunt SSR via Nuxt of prerendering.

Schaalbaarheid:
SvelteKit + Directus schaalt mee met de database en hostingconfiguratie.
Vue + Sanity schaalt automatisch via Sanity’s cloudinfrastructuur.

---

Conclusie

Sterke punten van Vue + Sanity:

* Eenvoudige setup zonder eigen server.
* Snelle ontwikkelcyclus, ideaal voor kleine tot middelgrote projecten.
* Sanity Studio is gebruiksvriendelijk voor contentbeheerders.
* Minder onderhoud dankzij cloud-hosting.
* Goed geschikt voor marketingwebsites, portfolio’s en educatieve projecten.

Zwakke punten van Vue + Sanity:

* Minder controle over database (alles via Sanity API).
* Geen directe SQL-toegang.
* Afhankelijk van externe infrastructuur.

Sterke punten van SvelteKit + Directus:

* Volledige controle over data en backend.
* Open-source en self-hosted, geschikt voor maatwerk.
* Ideaal voor grote en datagedreven applicaties.
* SSR en API endpoints zijn standaard aanwezig.

Zwakke punten van SvelteKit + Directus:

* Complexere setup met database en server.
* Minder gebruiksvriendelijk voor niet-technische gebruikers.
* Kleinere community dan Vue + Sanity.
* Meer onderhoud op lange termijn.

---

Aanbeveling voor dit project

Voor ons project is SvelteKit + Directus de beste keuze, omdat:

* We volledige controle over de backend willen behouden.
* De applicatie schaalbaar en data-intensief is.
* We server-side rendering nodig hebben voor performance en SEO.
* Directus beter aansluit bij ons leerdoel en de technische diepgang van het project.

Het onderzoek naar Vue + Sanity was waardevol om te zien hoe een cloud-gebaseerde CMS-oplossing de ontwikkeltijd kan verkorten.
Voor snelle of kleinschalige projecten is Vue + Sanity een uitstekend alternatief,
maar voor dit project biedt SvelteKit + Directus de juiste balans tussen controle, performance en flexibiliteit.
