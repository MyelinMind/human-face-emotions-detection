# MyelinVision

**Tytuł roboczy:** Porównanie architektur Vision Transformer w klasyfikacji emocji na zdjęciach twarzy w skali szarości

> Status: Kamień milowy 01 – wybór tematu i określenie zakresu (PJATK PJN 2026–27, termin: 17.12.2026).
> Sekcje oznaczone jako _do uzupełnienia_ zostaną rozwinięte w kolejnych etapach (m.in. etap 02 – dobór metod, metryk i podziału danych).

## 1. Autorzy

* Oskar Dulik s30895
* Marcin Węgłowski s30283
* Jan Borowski s31890

## 2. Opis projektu

MyelinVision to projekt porównujący architektury typu Vision Transformer (np. ViT, Swin, CvT) w zadaniu rozpoznawania emocji na zdjęciach twarzy.

* **Zastosowanie:** porównanie architektur vision transformer (np. ViT, Swin, CvT) w klasyfikacji emocji.
* **Wejście:** zdjęcie twarzy (plik `.png`) w skali szarości.
* **Wyjście:** jedna z pięciu klas emocji: `Angry`, `Fear`, `Happy`, `Sad`, `Surprised`.
* **Przykład:** `twarz.png` → `ANGRY`

**Zakres projektu (co zostanie wykonane):**

* pobranie danych z Kaggle,
* preprocessing i augmentacja,
* utworzenie architektur,
* utworzenie pipeline'u treningowego,
* funkcja automatycznie zapisująca wyniki eksperymentu w pliku `.md` wraz z historią treningu,
* funkcje ewaluacyjne,
* przeprowadzenie eksperymentów,
* możliwość wgrania własnego zdjęcia przez użytkownika, które zostanie przetworzone i ocenione przez model (całość w konsoli),
* wnioski.

## 3. Cel projektu i motywacja

**Cel:** wytrenowanie i porównanie kilku architektur typu vision transformer w zadaniu 5-klasowej klasyfikacji emocji twarzy oraz zbudowanie prostego narzędzia konsolowego, które klasyfikuje zdjęcie dostarczone przez użytkownika.

**Motywacja:** _do uzupełnienia_ – np. zainteresowanie architekturami transformerowymi poza tekstem, praktyczne zastosowania rozpoznawania emocji (interakcja człowiek–komputer, analiza reakcji), możliwość rzetelnego porównania modeli w identycznych warunkach (te same dane, preprocessing, pipeline).

> Uwaga do uzasadnienia: kamień milowy dotyczy kursu Przetwarzania Języka Naturalnego, a zadanie jest wizyjne. W uzasadnieniu warto wskazać związek z NLP, np. wspólna architektura transformera i mechanizm uwagi.

## 4. Zbiór danych

### 4.1. Źródło danych

Zbiór **Human Face Emotions** z Kaggle:
<https://www.kaggle.com/datasets/samithsachidanandan/human-face-emotions>

Dostęp otwarty dla wszystkich zalogowanych użytkowników Kaggle. Dane zostały już pobrane, więc nie ma ryzyka związanego z dostępem.

**Plan awaryjny:** lokalna kopia zbioru przechowywana przez zespół (w razie niedostępności Kaggle) oraz ewentualnie zastępczy, publiczny zbiór emocji twarzy (np. FER-2013, ograniczony do tych samych pięciu klas).

### 4.2. Charakterystyka danych

* **Format:** obrazy `.png` oraz `.jpg`.
* **Organizacja:** obrazy posortowane w pięć folderów o nazwach etykiet (`Angry`, `Fear`, `Happy`, `Sad`, `Surprised`).
* **Etykiety:** wynikają z nazwy folderu.
* **Rozmiar:** ok. 827 MB.
* **Liczba obrazów, rozkład klas, rozdzielczość:** _do uzupełnienia po analizie danych_.

### 4.3. Preprocessing

Planowane: konwersja do skali szarości, skalowanie do rozmiaru wejściowego modeli, normalizacja, augmentacja (np. odbicia, drobne rotacje, zmiany jasności i kontrastu). Szczegóły: _do uzupełnienia w etapie 02_.

### 4.4. Podział danych

_Do uzupełnienia w etapie 02_ (podział na zbiór treningowy, walidacyjny i testowy).

## 5. Metody i modele

### 5.1. Podejście pierwsze

_Do uzupełnienia w etapie 02_ – pierwsza architektura vision transformer (np. ViT).

### 5.2. Podejście drugie

_Do uzupełnienia w etapie 02_ – druga architektura (np. Swin lub CvT).

## 6. Wykorzystane technologie

_Do uzupełnienia_ – planowane: Python oraz biblioteka do uczenia głębokiego (np. PyTorch), Kaggle jako źródło danych.

## 7. Struktura repozytorium

_Do uzupełnienia_ – przykładowy szkielet:

```
MyelinVision/
├── data/            # dane (nie wersjonowane)
├── src/             # modele, pipeline treningowy, ewaluacja
├── results/         # automatycznie generowane raporty .md z historią treningu
├── README.md
└── requirements.txt
```

## 8. Instalacja i uruchomienie

### 8.1. Wymagania sprzętowe i programowe

_Do uzupełnienia_ (wersja Pythona, GPU, ilość pamięci).

### 8.2. Instalacja zależności

_Do uzupełnienia_ (np. `pip install -r requirements.txt`).

### 8.3. Przygotowanie danych

1. Pobierz zbiór z Kaggle (link w sekcji 4.1).
2. Rozpakuj go do katalogu `data/` tak, aby powstało pięć folderów klas.

_Dalsze kroki: do uzupełnienia._

### 8.4. Uruchomienie eksperymentów

_Do uzupełnienia._

### 8.5. Generowanie wyników

Wyniki każdego eksperymentu są zapisywane automatycznie do pliku `.md` razem z historią treningu. _Szczegóły do uzupełnienia._

## 9. Eksperymenty i ewaluacja

### 9.1. Pipeline eksperymentalny

_Do uzupełnienia_ – trening, walidacja, test, zapis wyników.

### 9.2. Konfiguracja hiperparametrów

_Do uzupełnienia._

### 9.3. Metryki ewaluacyjne

_Do uzupełnienia w etapie 02._

## 10. Wyniki

### 10.1. Porównanie podejść

_Do uzupełnienia po przeprowadzeniu eksperymentów._

### 10.2. Analiza błędów

_Do uzupełnienia._

## 11. Wnioski

### 11.1. Ograniczenia

_Do uzupełnienia._

### 11.2. Możliwości dalszego rozwoju

_Do uzupełnienia._

## 12. Dokumentacja

### 12.1. Raport końcowy

_Do uzupełnienia._

### 12.2. Prezentacja

_Do uzupełnienia._

## 13. Bibliografia

* Zbiór danych: Human Face Emotions, Kaggle – <https://www.kaggle.com/datasets/samithsachidanandan/human-face-emotions>
* Dosovitskiy i in., *An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale* (ViT), 2020.
* Liu i in., *Swin Transformer: Hierarchical Vision Transformer using Shifted Windows*, 2021.
* Wu i in., *CvT: Introducing Convolutions to Vision Transformers*, 2021.
