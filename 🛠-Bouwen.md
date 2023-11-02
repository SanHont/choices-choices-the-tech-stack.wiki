# Het opzetten van mijn website

## De eerste stap

Ik heb eerst een nuxt project gestart in de code, dit heb ik gedaan door in de terminal de volgende command line te typen:

`npx nuxi@latest init <project-name>`

Hierdoor kreeg ik het eerste opzetje al mee van Nuxt, vervolgens installeerde ik node door in de terminal `node install` te typen.

Hoe ik wist dat ik het op deze manier moest opstarten heb ik gelezen in de documentatie van [Nuxt](https://nuxt.com/docs/getting-started/installation).

## Mijn CMS Linken

Vervolgens wou ik de Dato CMS ook nog linken met mijn project, ook dit heb ik online opgezocht hoe ik dit moest doen en kwam toen in de documentatie van [Dato](https://www.datocms.com/docs/nuxt) terecht, ik heb dit gevolgd en vervolgens een beetje mee geëxperimenteerd. In mijn code ziet het er als volgt uit:

```js
export default (options) => {
    const { query, variables = {} } = options;
    const runtimeConfig = useRuntimeConfig();
    const key = JSON.stringify(options);
    return useFetch('https://graphql.datocms.com', {
      key,
      method: 'POST',
      headers: {
        Authorization: `Bearer ${runtimeConfig.public.datoCmsToken}`,
      },
      body: {
        query,
        variables,
      },
      transform: ({ data, errors }) => { 
        if(errors) throw new errors;
        
        return data;
       },
    });
  };
```

Dit duurde wel een tijdje voordat het helemaal gelukt was maar vervolgens was het goed geïnstalleerd alleen wist ik niet helemaal hoe ik met Dato moest werken, ik heb hier toen hulp voor gevraagd aan Tolga die ook met Dato werkte. Hij liet mij zien hoe ik dat kon doen en op die manier wist ik ook hoe ik de data kon aanmaken in Dato. Het declaren van de props lukte niet helemaal en daar heb ik vervolgens ook wat onderzoek naar gedaan samen met Tolga, toen kwamen we op een [artikel](https://vuejs.org/guide/components/props.html#props-declaration) uit die ons daar mee had geholpen waardoor het wel weer werkte.

## Het gebruiken van Componenten

Voor mijn website werkten we met best veel componenten, en hoe ik dit in Nuxt moest gebruiken wist ik nog niet. Ik heb daarvoor wat onderzoek gedaan en ook dit kon ik in de documentatie van [Nuxt](https://nuxt.com/docs/guide/directory-structure/components) terug vinden. Ik heb deze vervolgens aangemaakt en het werkte allemaal goed. 

<img src="https://github.com/SanHont/choices-choices-the-tech-stack/assets/112860052/8551814c-e558-403f-8a37-791d0d70b736">

Ik ben vervolgens in deze componenten mijn code gaan opzetten en kon dit in de app.vue inladen waardoor mijn main bestand heel overzichtelijk was. Hoe ik deze componenten kon inladen heb ik gelezen in de documentatie en was erg makkelijk. Ik heb dat als volgt gedaan:

```html
<template>
  <main>
    <ChartContinents />
    <ChartRiverOcean />
    <Image />
    <Infotext />
    <Lastportcall />
    <Map />
    <PieChartContinent />
    <PieChartOceanRiver />
    <Startdate />
    <SystemStatus />
    <TrashRemoved />
    <TrashGraph />
  </main>
</template>
```

