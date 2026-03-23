# Python Examen - Geboorteanalyse 2019

## Over dit project
Dit project bevat de uitwerking van het Python data developer examen op basis van een gesimuleerde dataset met geboortes in Belgie in 2019.


De kernanalyse staat in:
- `opgave.ipynb`

De brondata staat in:
- `data/`

## Inhoud
In de notebook vind je:
- data-inlezing en validatie
- EDA en visualisaties
- outlierdetectie en remediatie
- analyses rond unisex namen
- analyses rond verwachte vs effectieve geboortedatum
- extra analyses (regio-proxy, conceptieproxy, samenvattingen)

## Vereisten
De omgeving staat beschreven in:
- `environment.yml`

## Installatie (Conda)
1. Maak de omgeving aan:

```bash
conda env create -f environment.yml
```

2. Activeer de omgeving:

```bash
conda activate python-examen
```

3. Start Jupyter:

```bash
jupyter notebook
```

Open daarna `opgave.ipynb`.

## Reproduceerbaarheid
- De notebook is opgebouwd zodat analyses sequentieel uitvoerbaar zijn.
- De data wordt dynamisch ingelezen uit de map `data/`.

## GitHub repository
- [Python Examen Geboorteanalyse 2019](https://github.com/marcwyns/Python-Examen-Geboorteanalyse-2019)

## Auteurs
- Marc Wyns
- GPT-5.3-Codex