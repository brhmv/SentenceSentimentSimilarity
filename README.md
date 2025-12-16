# Classical-to-Modern Azerbaijani Sentiment & Similarity Analysis

Bu layihə 100+ il əvvəl yazılmış klassik Azərbaycan ədəbiyyatından seçilmiş cümlələrin **müasir qarşılıqları** ilə **sentiment analizi** və **sentence similarity** analizini həyata keçirir. Layihədə **XLM-RoBERTa** və **BERT-base-multilingual** modellərindən istifadə edilmişdir.

---

## Məqsəd

1. Klassik Azərbaycan cümlələrinin müasir qarşılıqlarını sentiment üzrə təsnif etmək.
2. Sentiment analiz nəticələrini **Precision**, **Recall** və **F1 score** ilə qiymətləndirmək.
3. Klassik və müasir cümlələrin semantic oxşarlığını **sentence similarity** ilə ölçmək.
4. XLM-R və mBERT modellərini müqayisə etmək və vizual analiz nəticələrini təqdim etmək.

---

## Dataset

Layihədə istifadə olunan **50 klassik və müasir cümlə** aşağıdakı mənbədən götürülüb:  

**Data Source:** [Şıxəli, "Şıxəli Əsərləri" (PDF)](https://anl.az/el/x/shix_e.pdf)

Dataset nümunəsi:

```python
data = [
    {
        "classical": "İstəmən zahirdə faş olmaq, anınçün gözlərəm",
        "modern": "Açıq şəkildə üzə çıxmaq istəmirəm, buna görə gözləyirəm",
        "label": "Neytral"
    },
    {
        "classical": "Mehri-eşqin razini, ey yar, ilham et mana",
        "modern": "Eşqinin sirrini mənə ilhamla anlat",
        "label": "Çox müsbət"
    },
    ...
]




İstifadə olunan texnologiyalar

⦁	Python 3.12

⦁	Transformers (Hugging Face)

⦁	Torch / PyTorch

⦁	Sentence Transformers

⦁	Scikit-learn

⦁	Pandas


Funksionallıqlar

1.Sentiment Analysis:

⦁	XLM-RoBERTa və BERT-base-multilingual modelləri ilə sentiment təyini

⦁	Precision / Recall / F1 metrikləri ilə qiymətləndirmə


2.Sentence Similarity:

⦁	Klassik vs Müasir cümlələr üçün cosine similarity

⦁	Semantic oxşarlığı vizual rəngli cədvəl şəklində göstərmək


3.Vizual Analiz:

⦁	Similarity gradient rənglə vurğulanır

⦁	XLM-R vs mBERT proqnozları uyğunluğu / uyğunsuzluğu rənglə göstərilir


Nəticələr

⦁	Vizual cədvəllər similarity skorlarını və modellərin proqnoz müqayisəsini göstərir.

⦁	XLM-R və mBERT modellərinin performansı fərqli vəziyyətlərdə müqayisə olunur.

⦁	Layihə, klassik ədəbiyyatın müasir dillə uyğunluğunu sentiment və semantic baxımdan təhlil etməyə imkan verir.

