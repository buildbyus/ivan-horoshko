AVONET Explorer is a website for exploring how beaks, wings, legs and body mass vary across the world, between groups of birds, and between single species. It covers the 11,009 bird species of the [AVONET](https://doi.org/10.1111/ele.13898) dataset and is built with [d3.js](https://d3js.org).

It was made for the Information Visualization course at the University of Aveiro, 2026/27.

![The explorer: filters on the left, the world map in the middle and the species of one map cell on the right](cover.png)

## Three views

The explorer follows Shneiderman's mantra: overview first, zoom and filter, then details on demand.

- **Map**: the average of a chosen trait over the species in each 1° cell of the world. Zoom, move, and click a cell.
- **Groups**: box plots of the trait for each group of birds (diet, lifestyle, habitat, migration), with species as dots.
- **Compare**: up to three species side by side, with their ranges on a map, a star plot of their traits and a table of values.

![The Map view](map.png)
![The Groups view](groups.png)
![The Compare view](compare.png)

Filters on the left (migration, lifestyle, diet) apply to Map and Groups. The right panel shows the selected cell or species, with photo and sound.

## Data and credits

- Bird traits: Tobias, J. A. et al. (2022). AVONET: morphological, ecological and geographical data for all birds. *Ecology Letters* 25: 581–597.
- Ranges: BirdLife International species distribution maps (2019).
- Photos from [Avicommons](https://avicommons.org) and sounds from [xeno-canto](https://xeno-canto.org), each under its own Creative Commons licence.

Made by @ivan-horoshko and @goncalooliveirasilva. We used Claude as a programming assistant for parts of the code and wording, and we reviewed and tested everything.
