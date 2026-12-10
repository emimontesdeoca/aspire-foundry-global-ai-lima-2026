# En tu máquina también: agentes con Aspire y Foundry

Material de la charla para Global AI Lima 2026.

> Arrancar un agente en local es una cosa. Que todo el equipo pueda ejecutar la aplicación, probar
> varios modelos y entender qué pasa cuando algo falla es otra.
>
> En esta charla enseño cómo orquesto aplicaciones .NET con Aspire, Microsoft Agent Framework y
> Microsoft Foundry. Uso el AppHost para definir los servicios y sus dependencias, conecto los
> agentes a varios modelos en Foundry y trabajo en local sin repartir claves.
>
> Con la telemetría de Aspire, sigo las llamadas a los modelos para ver dónde se va el tiempo y
> localizar fallos. Y cierro la demo desplegando la aplicación con un comando.

## Slides

- [Deck Marp](slides/deck.md)
- [Ver la presentación publicada](https://emimontesdeoca.github.io/aspire-foundry-global-ai-lima-2026/)

Para presentar en local, con vista de ponente disponible al pulsar `P`:

```powershell
cd slides
npx --yes @marp-team/marp-cli@4.5.1 deck.md --output deck.html --allow-local-files --html
```

Para exportar a PDF:

```powershell
npx --yes @marp-team/marp-cli@4.5.1 deck.md --pdf --output deck.pdf --allow-local-files
```

## Assets

El deck utiliza el logo de Global AI Nights Lima, la fuente Space Grotesk (licencia OFL incluida)
y las insignias del ponente almacenadas en `slides/assets/`.
