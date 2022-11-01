# Introductie

Het onderzoeken van de developer experience in de door mij gekozen tech stack heb ik gedaan door het project van de CMD Midterm van vorige sprint opnieuw te bouwen in de tech stack die ik deze sprint heb gekozen. Dit hield in dat ik mijn applicatie ging bouwen in nuxt3 en dat ik de content van de website zou gaan gebruiken vanuit prismic.io.

## Functie van Nuxt3

Toen ik begon met het bouwen van de CMD Midterm website in deze tech stack was ik overrompeld met alle basis functionaliteiten en configuratie opties die nuxt3 vanuit de doos met zich meebrengt, dit zijn er een paar die ik erg prettig vond om te gebruiken:

- `Auto imports` (componenten worden automatisch ingeladen)
- `Asset handling` (afbeeldingen worden automatisch ingeladen)
- `File based routing` (bestanden krijgen automatisch een /bestandnaam route)
- `Data fetching` (functies die data inladen makkelijk maken)
- `State management` (makkelijk states opslaan die overal in de applicatie opnieuw gebruikt kunnen worden)

De meeste gave functie van nuxt3 vind ik de hybrid rendering. Ik heb dit zelf niet nodig gehad tijdens het bouwen van de CMD Midterm website, maar ik vind dit wel zó gaaf dat ik dit systeem even toe wil lichten. Hybrid rendering in nuxt3 is ingebouwd en geeft je als developer de mogelijkheid om per route verschillende route opties mee te geven. Hieronder staat een code-snippet die voor verschillende routes verschillende 'regels' definieert, bijvoorbeeld static page generation, spa routing, cors headers toevoegen en redirect headers toevoegen.

```js
export default defineNuxtConfig({
  routeRules: {
    // Static page generated on-demand, revalidates in background
    '/blog/**': { swr: true },
    // Static page generated on-demand once
    '/articles/**': { static: true },
    // Set custom headers matching paths
    '/_nuxt/**': { headers: { 'cache-control': 's-maxage=0' } },
    // Render these routes with SPA
    '/admin/**': { ssr: false },
    // Add cors headers
    '/api/v1/**': { cors: true },
    // Add redirect headers
    '/old-page': { redirect: '/new-page' },
    '/old-page2': { redirect: { to: '/new-page', statusCode: 302 } }
  }
})
```

## Performance & betrouwbaarheid

**Performance**: Nuxt3 geeft goede testresultaten als het om performance gaat. Ik kwam hierachter door een lighthouse performance check te doen op mijn website, zie onderstaande schermafbeelding voor de testresultaten.

<img width="800" alt="Scherm­afbeelding 2022-10-30 om 15 29 11" src="https://user-images.githubusercontent.com/45170095/199005814-0745a72d-26e4-4237-8818-bab5eb315a71.png">

**Betrouwbaarheid**: Alhoewel nuxt3 nog niet super lang bestaat staat het wel op een solide basis van vue3. Doordat nuxt3 de basis vue3 principes en conventies gebruikt zijn er heel veel resources, documentaties en bug fixes op het internet te vinden, daarnaast is vue volledig open-source wat er voor zorgt dat iedereen eigenlijk meewerkt aan het verbeteren van vue3 en daarmee ook nuxt3. De community van vue is ook erg groot. Dit zorgt er voor dat bugs snel worden opgelost en dat er veel mogelijke oplossingen en verbeteringen op het internet te vinden zijn.

## Gemak

Tijdens het bouwen van de CMD Midterm website ervaarde ik zelf dat het gebruiken van nuxt3 wel iets lastiger was dan bijvoorbeeld sveltekit. Dit kwam vooral omdat vue op een aantal vlakken een hele andere syntax gebruikt dan ik gewend ben, bijvoorbeeld het meesturen van props en het renderen van data. Gelukkig heeft nuxt3 wel vrij uitgebreide documentatie er zijn er veel beantwoorde vragen en code snippets online te vinden die mij een helpende hand gaven bij het gebruiken van nuxt3 als mijn tech stack.

## Heldere interface

In mijn tech stack heb ik het al eerder gehad over het headless cms prismic.io. Prismic.io was in deze tech stack de api waar ik mijn data uit haalde om te gebruiken in mijn applicatie. Ik had prismic.io al gebruikt in mijn vorige tech stack, dus ik was met deze headless cms al bekend. Het gebruiken van prismic.io met nuxt3 was wel een stuk simpeler dan het gebruiken van prismic.io in sveltekit, omdat er voor nuxt3 vanuit prismic.io zelf al een package is gemaakt waardoor het integreren een heel stuk sneller en simpeler is gemaakt. Qua heldere interface zit het bij prismic.io wel goed, je kan natuurlijk in je code alle data in de console van je browser tonen, maar je kan ook gebruik maken van de online json viewer van prismic.io. Deze json viewer geeft je in één oogopslag alle data terug die er in de prismic repository staan opgeslagen. Al met al heb ik als ontwikkelaar ervaren dat prismic.io een heldere interface heeft.

## Conclusie

Als ontwikkelaar zou ik nuxt3 zeken aanraden, al helemaal als iemand al bekend is met vue. Persoonlijk vind ik nuxt3 een goed framework en werkt het prettig, alleen bepaalde zaken, zoals het meegeven van props en het fetchen van data vind ik (over) gecompliceerd en dit vind ik dan ook wel een minpunt aan nuxt3, maar verder vind ik nuxt3 een goed framework.