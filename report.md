# Lab 2 — Recommendation to the platform

Name, surname: Aidana Kadyrbay

Dataset: books_gutenberg_4000.csv
Works after cleaning: 4000
Removed empty / duplicate: 3786
TF-IDF settings: (analyzer='word', ngram_range=(1, 2), min_df=2, stop_words='english')
Seed and query selection method: random_state=42

## 1. Initial analysis (no AI)

|                   Query work                 |    Which recommendations I expect and why    |       Hard?     |
| -------------------------------------------- | -------------------------------------------- | --------------- |
|                  Oliver Twist                | Some children classic fiction like peter pan | Not really hard |
|     The Great Speeches and Orations of...    |   Not a fiction but something for speeches   | Not really hard |
| The Bābur-nāma in English (Memoirs of Bābur) |       Something historical, more Asian       |    Quite Hard   |
|      Vice Versa; or, A Lesson to Fathers     |     Father and son dynamics, some comedy     |   Intermediate  |
|      An Investigation of the Laws of...      |                Math or science               | Not really hard |

## 2. Controlled change: prediction before the experiment

What is changed: dataset wasn't cleaned well, duplicates stayed
What should improve: recommendation system, since there won't be any same books
What may get worse: nothing

## 3. Three runs on the same queries

|                 Query                 | A · popularity baseline |          B · initial TF-IDF         |            C · changed TF-IDF            | Matches |
| ------------------------------------- | ----------------------- | ----------------------------------- | ---------------------------------------- | ------- |
|              Oliver Twist             |   Pride and Prejudice   |      Oliver Twist, Vol. 2, 0.95     |        Oliver Twist, Vol. 2, 0.95        |   yes   |
| The Great Speeches and Orations of... |         Moby Dick       | Speeches of Benjamin Harrison, 0.61 | Charles Sumner: his complete works, 0.59 |    no   |
|            Memoirs of Bābur           |  The Secret of Chimneys |     The Tuzuk-i-Jahangiri, 0.49     |        The Tuzuk-i-Jahangiri, 0.62       |    no   |
|               Vice Versa              |       The Odyssey       |            Miss Mapp, 0.52          |               Miss Mapp, 0.54            |    no   |
|   An Investigation of the Laws of...  |         Sherlock        |      Principia mathematica, 0.62    |         Principia mathematica, 0.75      |    no   |

Did the prediction hold? What was gained and what was lost (at least two concrete works): yes, and if for The Great Speeches and Orations the second prediction was worse, for anything else the changed TF-IDF predicted better.

## 4. Three failed recommendations

 Why it does not suit a reader or viewer 

| Query and system answer |        Why it does not suit        |   Likely cause   | Fix, or why unavoidable |
| ----------------------- | --------------------------------   | ---------------- | ----------------------- |
|       Oliver Twist      |      Same book, different vol      |  Vol difference  |   Better data cleaning  |
|        Vice Versa       |         Not really similar         |  Specific genre  |    Less similar books   |
|  The Tuzuk-i-Jahangiri  | Everything suits, but score is low | Parameters issue |      Fix parameters     |

A case where the baseline looked better (or why you found none): Second baseline is better cause it showed higher score

## 5. Recommendation to the platform

Chosen variant and trade-off: The second variant is better than the second one but The Great Speeches and Orations got lower score
Where a human editor is still needed: In properly cleaning the data cause several editions of the same book appear in results

## 6. Sources and AI declaration

Sources: GeeksforGeeks
AI tools, purpose, verification; one verified / corrected / rejected suggestion: Deepseek for dataset cleaning and some changes suggestion.