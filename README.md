# Awesome Expert Data for AI

A list of primary sources that say which people did the data work behind AI benchmarks, datasets and models: who they were, how many, and how they were found and paid, where the source states it.

A benchmark or dataset is here because its own paper or page says who did the work, or shows that nobody did. It is a record, not a recommendation. There is no list here of companies that sell such work; a benchmark or dataset published by such a company is listed like any other.

Run by GLASP INC., which also runs [Expert Data for AI](https://expertdataforai.com/). There each benchmark below has an entry with quotations, its sources and the date each source was read, and each dataset has a row in a table with its source and the date it was read; some of those rows have no quotation. Long sources were often searched for the relevant parts and not read from start to end, as the site's [method](https://expertdataforai.com/method/) page says. The links on this list were opened on 2026-12-09, Japan time.

## Contents

- [Benchmarks](#benchmarks)
- [Datasets](#datasets)
- [Model documentation](#model-documentation)
- [Tables and data](#tables-and-data)
- [Related reading](#related-reading)
- [Contributing](#contributing)

## Benchmarks

### Medicine

- [HealthBench](https://arxiv.org/abs/2505.08775) - Rubrics written by 262 physicians; the paper says they were paid, with no amount.
- [HealthBench Professional](https://arxiv.org/abs/2604.27470) - Conversations, rubrics and ratings by physicians; 190 in all.
- [MentalHealthBench](https://openai.com/index/introducing-mentalhealthbench/) - More than 80 licensed psychologists and psychiatrists.
- [JHealthBench-L](https://arxiv.org/abs/2611.34024) - A Japanese localisation of HealthBench; eight licensed physicians took part in adapting, reviewing and grading.

### Law and finance

- [Legal Research Bench](https://arxiv.org/abs/2610.00609) - 15 practising attorneys with an average of 15 years of experience.
- [Vision Follow-Through](https://arxiv.org/abs/2611.27273) - IPO filings, each labelled by three annotators.

### Professional work and software

- [APEX](https://arxiv.org/abs/2509.25721v1) - Tasks from 76 experts in version 1.0; the link opens that version of the paper.
- [GDPval](https://arxiv.org/abs/2510.04374) - At least five qualified professionals for each of 44 occupations.
- [SWE-Lancer](https://arxiv.org/abs/2502.12115) - Freelance software tasks; 100 professional software engineers were paid to write and verify the tests.
- [PaperBench](https://arxiv.org/abs/2504.01848) - Each rubric written with an original author of the paper, for 20 papers; eight people in the human baseline.

### Science and general knowledge

- [FrontierMath](https://arxiv.org/abs/2411.04872) - Problems from more than 60 mathematicians.
- [Humanity's Last Exam](https://arxiv.org/abs/2501.14249) - Questions from nearly 1,000 subject experts.
- [BrowseComp](https://arxiv.org/abs/2504.12516) - Questions written by human trainers; their number is not stated.

### Speech and language

- [Audio MultiChallenge](https://arxiv.org/abs/2512.14865) - 47 speakers in 452 conversations.
- [Alikbachan](https://arxiv.org/abs/2611.26336) - Bengali; two teams of five undergraduate volunteers.
- [Primeape](https://arxiv.org/abs/2611.30925) - Multilingual; one annotation lead and 15 annotators.
- [Linguistic Knowledge Benchmark](https://arxiv.org/abs/2611.34823) - Early-grade literacy; expert review of the Kiswahili items twice and of the English items once.

## Datasets

Who labelled each of these, with what training and checks, or that nobody did, is set out in one table at [Who labelled AI datasets](https://expertdataforai.com/who-labelled-datasets/).

### Medical imaging

- [VinDr-CXR](https://arxiv.org/abs/2012.15029) - Chest X-ray.
- [CheXpert](https://arxiv.org/abs/1901.07031) - Chest X-ray.
- [MIMIC-CXR-JPG](https://arxiv.org/abs/1901.07042) - Chest X-ray.
- [ChestX-ray8](https://arxiv.org/abs/1705.02315) - Chest X-ray.
- [PadChest-GR](https://arxiv.org/abs/2411.05085) - Chest X-ray, with grounded reports in two languages.
- [BraTS](https://pmc.ncbi.nlm.nih.gov/articles/PMC4833122/) - Brain MRI.
- [CAMELYON](https://pmc.ncbi.nlm.nih.gov/articles/PMC6007545/) - Pathology, lymph nodes.
- [PANDA](https://pmc.ncbi.nlm.nih.gov/articles/PMC8799467/) - Pathology, prostate.
- [NuCLS](https://pmc.ncbi.nlm.nih.gov/articles/PMC9112766/) - Pathology, breast.
- [Fitzpatrick 17k](https://arxiv.org/abs/2104.09957) - Dermatology.
- [DDI](https://pmc.ncbi.nlm.nih.gov/articles/PMC9374341/) - Dermatology.
- [SCIN](https://arxiv.org/abs/2402.18545) - Dermatology.

### Law

- [CUAD](https://arxiv.org/abs/2103.06268) - Commercial contracts.
- [MAUD](https://arxiv.org/abs/2301.00876) - Merger agreements.
- [ACORD](https://arxiv.org/abs/2501.06582) - Contract clauses rated for relevance to a query.
- [ContractNLI](https://arxiv.org/abs/2110.01799) - Non-disclosure agreements.
- [PrivacyQA](https://arxiv.org/abs/1911.00841) - Privacy policies of mobile apps.
- [LegalBench](https://arxiv.org/abs/2308.11462) - 162 tasks of legal reasoning.
- [LEXam](https://arxiv.org/abs/2505.12864) - Law exams of one university.
- [CaseHOLD](https://arxiv.org/abs/2104.08671) - Holdings of cited cases; the answers were taken by software from court decisions, not labelled by people.
- [Hallucination-Free?](https://arxiv.org/abs/2405.20362) - A study of the answers of AI legal research tools.

### Finance

- [FinQA](https://arxiv.org/abs/2109.00122) - Questions with calculation steps on earnings reports.
- [ConvFinQA](https://arxiv.org/abs/2210.03849) - Conversations of questions built from FinQA.
- [TAT-QA](https://arxiv.org/abs/2105.07624) - Questions on tables and text of financial reports.
- [MultiHiertt](https://arxiv.org/abs/2206.01347) - Calculation questions on reports with several tables.
- [Financial PhraseBank](https://arxiv.org/abs/1307.5336) - Sentences of financial news labelled by sentiment.
- [FOMC dataset](https://arxiv.org/abs/2305.07972) - Sentences of the US central bank labelled hawkish, dovish or neutral.
- [FinTextQA](https://arxiv.org/abs/2405.09980) - Long-answer questions with rated evidence.

## Model documentation

System cards and reports that say something about the people behind a model, and those that say nothing, are read side by side at [Models and benchmarks](https://expertdataforai.com/models-and-benchmarks/). Counts of what is and is not stated are at [Numbers](https://expertdataforai.com/models-and-benchmarks/numbers/).

## Tables and data

- [Models and benchmarks: data.csv and data.json](https://expertdataforai.com/models-and-benchmarks/) - One row per release, CC BY 4.0 except the quotations.
- [The same data on Hugging Face](https://huggingface.co/datasets/expertdataforai/models-and-benchmarks-human-data) - With a record of how far an AI model got through each source.
- [Who labelled AI datasets: data.csv and data.json](https://expertdataforai.com/who-labelled-datasets/) - One row per dataset, CC BY 4.0 except the quotations.

## Related reading

- [Critical Dataset Studies Reading List](https://knowingmachines.org/reading-list) - Knowing Machines; includes the labour of training data.

## Contributing

Pull requests are welcome for a benchmark, dataset or model whose own paper or page describes the people who did the data work. Give the link and the sentence that describes them. Entries for companies, paid placements and referral links are not accepted.

## Licence

The text of this list is offered by GLASP INC. under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The licence does not cover the titles and content of the linked sources, quotations from them, or the names of companies and products.
