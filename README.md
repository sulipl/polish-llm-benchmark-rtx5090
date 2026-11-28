# Polish LLM benchmark: 150 open models on one RTX 5090

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24187301.svg)](https://doi.org/10.5281/zenodo.24187301)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97-dataset-yellow)](https://huggingface.co/datasets/redaipl/modele-obslugujace-jezyk-polski-rtx-5090)

**Pełne badanie z omówieniem, metodą i wszystkimi odpowiedziami:**
**[Modele obsługujące język polski: badanie 150 otwartych modeli w 20 zadaniach na RTX 5090](https://redai.pl/lab/modele-obslugujace-jezyk-polski-rtx-5090/)** (redAi Lab, 2026)

*English summary below.*

## Co jest w tym repozytorium

Ranking z badania redAi Lab, w którym 150 otwartych modeli językowych (0,5 do 35 mld parametrów) deklarujących obsługę
polskiego uruchomiliśmy lokalnie na jednej karcie RTX 5090 (32 GB). Każdy model dostał te same 20 poleceń po polsku
z 10 kategorii: życie codzienne, zdrowie, prawo, finanse, pisanie, zadania kreatywne, logika, kod, wiedza i język.
3 000 odpowiedzi oceniono porównawczo (model sędziujący, zanonimizowane paczki, kotwice, twarde testy kodu i JSON-a).

| Plik | Zawartość |
|---|---|
| [`ranking.csv`](ranking.csv) | 285 wierszy: 150 modeli i ich warianty kwantyzacji (Q4_K_M, Q6_K, Q8_0), średnia, ocena w każdym z 20 zadań, prędkość (tok/s), rozmiar pliku. Separator `;` |

Pełne odpowiedzi modeli (5 834), oceny sędziego z komentarzami (6 910), polecenia, klucze ocen i skrypty są na
[Hugging Face](https://huggingface.co/datasets/redaipl/modele-obslugujace-jezyk-polski-rtx-5090) i na
[Zenodo](https://doi.org/10.5281/zenodo.24187301). Opis metody i ograniczeń jest na
[stronie badania](https://redai.pl/lab/modele-obslugujace-jezyk-polski-rtx-5090/#metodologia).

## Najważniejsze wyniki

- **Wygrywa Gemma 4 31B (Google): 8,77/10**, ok. 114 tok/s na RTX 5090.
- **Gemma 4 26B-A4B to najlepszy kompromis**: 7,90 pkt (2. miejsce) przy ok. 230 tok/s, dwa razy szybciej.
- **Najlepszy polski model to Bielik-11B-v3.1** (SpeakLeash / ACK Cyfronet AGH): 5. miejsce w Q8_0 (7,23),
  8. miejsce w Q4_K_M (6,80) z plikiem 6,7 GB.
- **PLLuM wypada wyraźnie słabiej**: najlepszy wariant jest na 58. miejscu (4,45).
- **Wyższa precyzja pomaga mniej, niż się zakłada**: Q8_0/Q6_K daje średnio +0,08 pkt względem Q4_K_M.
- **Najtrudniejsze zadania**: walidator PESEL w Pythonie, wybór formy opodatkowania JDG i rymowany wiersz AABB.

### Pierwsza dziesiątka

| # | Model | Twórca | Kwant. | Średnia | tok/s | Plik [GB] |
|---|---|---|---|---|---|---|
| 1 | Gemma 4 31B | Google | Q4_K_M | 8,77 | 114 | 19,9 |
| 2 | Gemma 4 26B-A4B | Google | Q4_K_M | 7,90 | 230 | 18,0 |
| 3 | Muse Glimmer 30B | Meta | Q4_K_M | 7,66 | 81 | 18,2 |
| 4 | Gemma 4 12B | Google | Q4_K_M | 7,25 | 217 | 7,6 |
| 5 | Bielik-11B-v3.1-Instruct 🇵🇱 | SpeakLeash | Q8_0 | 7,23 | 112 | 11,9 |
| 6 | Qwen3.6-27B | Alibaba | Q4_K_M | 6,90 | 75 | 17,4 |
| 7 | Qwen3.5-35B-A3B | Alibaba | Q4_K_M | 6,84 | 211 | 22,1 |
| 8 | Bielik-11B-v3.1-Instruct 🇵🇱 | SpeakLeash | Q4_K_M | 6,80 | 159 | 6,7 |
| 9 | Gemma 3 27B | Google | Q4_K_M | 6,75 | 72 | 17,4 |
| 10 | Falcon-H1-34B-Instruct | TII | Q4_K_M | 6,65 | 57 | 20,3 |

Ranking wszystkich 150 modeli z sortowaniem, wynikami w kategoriach i przykładowymi odpowiedziami:
**[redai.pl/lab/modele-obslugujace-jezyk-polski-rtx-5090](https://redai.pl/lab/modele-obslugujace-jezyk-polski-rtx-5090/)**

## English summary

**[Full study (in Polish): 150 open-weight LLMs tested on 20 Polish-language tasks on a single RTX 5090](https://redai.pl/lab/modele-obslugujace-jezyk-polski-rtx-5090/)**

We ran 150 open-weight language models (0.5B to 35B parameters) that declare Polish support locally on one RTX 5090
(32 GB) with Ollama (llama.cpp). Every model got the same 20 Polish prompts in 10 categories (everyday life, health,
law, finance, writing, creative, logic, code, knowledge, language). 3,000 answers were graded comparatively by an
LLM judge on anonymised batches with fixed anchor answers, plus hard tests (a PESEL validator run on 15 test cases,
JSON extraction compared field by field).

- **Winner: Gemma 4 31B (Google), 8.77/10**, about 114 tok/s.
- **Best trade-off: Gemma 4 26B-A4B**, 7.90 at about 230 tok/s.
- **Best Polish model: Bielik-11B-v3.1**, 5th in Q8_0 (7.23), 8th in Q4_K_M (6.80, 6.7 GB file).
- **Higher precision helps less than expected**: Q8_0/Q6_K adds +0.08 on average over Q4_K_M.

`ranking.csv` (semicolon-separated) has 285 rows: every model and quantisation, the mean score, the score for each of
the 20 tasks, speed and file size. Raw answers, judge scores and scripts:
[Hugging Face](https://huggingface.co/datasets/redaipl/modele-obslugujace-jezyk-polski-rtx-5090) ·
[Zenodo DOI 10.5281/zenodo.24187301](https://doi.org/10.5281/zenodo.24187301).

## Licencja i cytowanie / License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Możecie kopiować i publikować te dane, także komercyjnie,
z podaniem źródła. / You may reuse the data, including commercially, with attribution.

```bibtex
@dataset{redai_lab_2026_polish_llm,
  author    = {{redAi Lab}},
  title     = {Modele obsługujące język polski: badanie 150 otwartych modeli w 20 zadaniach na RTX 5090},
  year      = {2026},
  publisher = {Zenodo},
  version   = {1.1},
  doi       = {10.5281/zenodo.24187301},
  url       = {https://redai.pl/lab/modele-obslugujace-jezyk-polski-rtx-5090/}
}
```

Autor: [redAi Lab](https://redai.pl/lab/), redAi, Polska.
