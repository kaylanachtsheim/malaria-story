# Could a hotter world change malaria in big cities?

An interactive data story for high school science classes: how malaria-suitable days could change in 996 of the world's largest cities in a 3°C warmer world.

**View the story:** https://kaylanachtsheim.github.io/malaria-story/

## About

The story walks through five "think like a scientist" steps: make a prediction, define what you're measuring, explore the data, dig deeper, and ask what's missing. It compares each city's malaria-suitable days in the recent past (1995–2014) with a world 3°C warmer than pre-industrial levels.

Created by Kayla Nachtsheim for Visualization in Practice at MICA (2026).

## What's in this repository

| File | Description |
|---|---|
| `index.html` | The complete site in one file. It also works offline: download it and open it in a browser. |
| `malaria-story-source.zip` | Source code (React, TypeScript, Vite), the data used in the story, and instructions for editing and rebuilding. |

## Data

- World Resources Institute (2024), city-scale climate hazard indicators, licensed CC BY 4.0
- Methods: Wong, T. and E. Mackres (2024), [WRI technical note](https://doi.org/10.46830/writn.23.00154)

A "clear change" means a city gains or loses at least 30 malaria-suitable days, and the change is bigger than the uncertainty in WRI's estimates. This threshold is the story's own, not WRI's.

## Credits

- **Temperature curve:** Mordecai et al. (2013), Ecology Letters; malaria-suitable range from Ryan et al. (2020)
- **Illustrations:** globe adapted with Canva AI from a design by @id-rixels-images; mosquito drawn in code; arm generated with Canva AI
- **Icons:** via Canva, including designs by @kliwirart, @restutristian, and @tanvirislam
- **Map outlines:** R maps package
- **Mosquito sound:** "Real mosquito" by bruno.auzet (Freesound, CC0)
- **Fonts:** Fredoka, Atkinson Hyperlegible, Kalam (SIL Open Font License)
