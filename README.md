# Czyszczenie danych dla modeli Machine Learning

Projekt portfolio pokazujący pełny proces czyszczenia danych przed trenowaniem modelu Machine Learning.

Strona została przygotowana w **Quarto** i pokazuje krok po kroku, jak przejść od surowych danych do uporządkowanego pipeline'u ML w Pythonie.

## Cel projektu

Celem projektu jest pokazanie, że skuteczny model Machine Learning nie zaczyna się od wyboru algorytmu, ale od dobrego przygotowania danych.

W projekcie analizowany jest zbiór danych Titanic. Na jego podstawie pokazuję:

- przegląd danych,
- analizę braków danych,
- analizę duplikatów,
- sprawdzanie typów danych,
- wykrywanie wartości odstających,
- kodowanie zmiennych kategorycznych,
- skalowanie zmiennych liczbowych,
- budowę pipeline'u preprocessingowego,
- porównanie modelu przed i po czyszczeniu danych.

## Technologie

W projekcie wykorzystano:

- Python,
- Pandas,
- NumPy,
- Matplotlib,
- Seaborn,
- scikit-learn,
- Quarto,
- Markdown / QMD.

## Struktura projektu

```text
data-cleaning-ml-quarto/
│
├── _quarto.yml
├── index.qmd
├── introduction.qmd
├── dataset-overview.qmd
├── missing-values.qmd
├── duplicates.qmd
├── data-types.qmd
├── outliers.qmd
├── encoding-scaling.qmd
├── ml-pipeline.qmd
├── model-comparison.qmd
├── conclusions.qmd
│
├── data/
│   ├── raw/
│   └── processed/
│
├── images/
├── styles.css
├── requirements.txt
└── README.md
```

## Zakres analizy

Projekt składa się z kilku części:

1. **Wprowadzenie**  
   Wyjaśnienie, czym jest czyszczenie danych i dlaczego ma znaczenie dla modeli ML.

2. **Przegląd danych**  
   Pierwsza analiza zbioru Titanic: rozmiar, kolumny, typy danych, braki i podstawowe statystyki.

3. **Braki danych**  
   Wykrywanie braków, liczenie procentu braków i decyzje dotyczące uzupełniania lub usuwania kolumn.

4. **Duplikaty**  
   Sprawdzenie pełnych duplikatów oraz potencjalnie podobnych rekordów.

5. **Typy danych**  
   Podział kolumn na numeryczne, kategoryczne i logiczne oraz wykrycie ryzyka data leakage.

6. **Wartości odstające**  
   Analiza zmiennych liczbowych, wykresy pudełkowe, metoda IQR i interpretacja wartości skrajnych.

7. **Kodowanie i skalowanie**  
   Ręczne przygotowanie danych do modelu: imputacja, One-Hot Encoding, StandardScaler.

8. **Pipeline ML**  
   Budowa profesjonalnego pipeline'u preprocessingowego w scikit-learn.

9. **Model przed i po czyszczeniu danych**  
   Porównanie modelu bazowego z modelem po pełnym preprocessingu.

10. **Wnioski końcowe**  
   Podsumowanie decyzji analitycznych i pomysły na rozwój projektu.

## Najważniejsze decyzje analityczne

W projekcie pokazano kilka typowych decyzji z procesu przygotowania danych:

| Problem | Decyzja |
|---|---|
| Braki w `age` | uzupełnienie medianą |
| Braki w `embarked` | uzupełnienie najczęstszą wartością |
| Dużo braków w `deck` | usunięcie kolumny |
| Zmienna `alive` | usunięcie ze względu na data leakage |
| Zmienne tekstowe | One-Hot Encoding |
| Różne skale wartości | StandardScaler |
| Wartości odstające w `fare` | analiza i dokumentacja, bez automatycznego usuwania |

## Jak uruchomić projekt lokalnie?

### 1. Sklonuj repozytorium

```bash
git clone https://github.com/TWOJ-LOGIN/data-cleaning-ml-quarto.git
cd data-cleaning-ml-quarto
```

### 2. Utwórz środowisko wirtualne

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\activate
```

Linux / macOS:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Zainstaluj biblioteki

```bash
pip install -r requirements.txt
```

### 4. Uruchom podgląd strony Quarto

```bash
quarto preview
```

### 5. Wygeneruj stronę statyczną

```bash
quarto render
```

Wygenerowana strona znajdzie się w folderze:

```text
docs/
```

## Wymagania

Plik `requirements.txt` powinien zawierać:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

Dodatkowo trzeba mieć zainstalowane Quarto:

```text
https://quarto.org/
```

## Czego uczy ten projekt?

Projekt pokazuje praktyczne umiejętności z obszaru data science:

- praca z danymi tabelarycznymi,
- eksploracyjna analiza danych,
- diagnozowanie problemów jakości danych,
- przygotowanie danych do modelowania,
- użycie pipeline'ów w scikit-learn,
- ocena modelu klasyfikacyjnego,
- dokumentowanie decyzji analitycznych,
- tworzenie raportu technicznego w Quarto.

## Możliwe rozszerzenia

Projekt można rozbudować o:

- Random Forest,
- XGBoost,
- walidację krzyżową,
- strojenie hiperparametrów,
- feature engineering,
- zapis modelu do pliku,
- aplikację Streamlit,
- publikację strony na GitHub Pages.

## Status projektu

Projekt w wersji podstawowej zawiera pełny proces:

```text
surowe dane
→ analiza jakości danych
→ czyszczenie danych
→ preprocessing
→ pipeline ML
→ model
→ ocena wyników
→ raport w Quarto
```

## Autor

Projekt przygotowany jako element portfolio data science.

Autor: Łukasz