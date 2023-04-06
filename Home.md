Welcome to the DKADE wiki!


## Introduction

Adverse drug events (ADEs), which would cause significant harm to patients and increased resource use, are common in clinical practice. To solve the problem of ADE information often buried in unstructured electronic health records (EHRs), Natural Language Processing (NLP) has been applied to provide fast, accurate, and automated ADE detection. But the adaptability of these NLP systems was decreased when drug entities were missed or multiple medications were concerned in the clinical narrative. On the other hand, although there are more than 10 million potential adverse events in China, at present no NLP in Chinese was developed to detect ADEs due to the complexity of Chinese semantics. Facing the above dilemma, we proposed a framework based on deep learning and a knowledge graph for identifying ADEs (DKADE). Compared with the existing models, DKADE reasons and completes the missing drug entity and evaluates its correlation with ADEs by combining medication orders and existing drug knowledge. Additionally, DKADE can automatically screen for new adverse drug reactions. The experimental results showed that the overall F1 score value of DKADE was up to 91.13%, thus suggesting a good recognition effect. And the comparison results indicated that the framework was much superior after the introduction of a drug knowledge graph. Furthermore, the adaptability of DKADE was validated by real-world external clinical data. In summary, the DKADE framework could be a powerful tool for the safety study of drugs and sheds new light on the automated monitoring of adverse events.


## Attatchments

[Appendix 1：Drug Knowledge Graph](data/Appendix-1.xlsx)

Appendix 1 provides examples of triplet data for the drug knowledge graph, which is divided into six columns in total. The first column is the triplet knowledge subject, the ID of the drug entity; The second column is the Chinese name of the drug entity; The third column is the predicate of triplet knowledge, which is the relationship between adverse drug reactions; The fourth column is the name of the adverse reaction relationship; The fifth column is the triplet knowledge object, the adverse reaction entity ID; The sixth column is the Chinese name of the adverse reaction entity.

[Appendix 2：Corpus for binary classificationh](data/Appendix-2.xlsx)

Appendix 2 provides classified corpus of information describing suspected adverse drug reactions; The first column is the description information of suspected drug adverse reactions extracted from clinical course records using regular expressions; The second column is a label manually labeled for the description information. There are two types of labels, namely YES and NO. YES represents the current description information as drug adverse reaction event information, while NO represents non drug adverse reaction event information.

[Appendix 3：Corpus for NER](data/Appendix-3.xlsx)

Appendix 3 provides corpus for named entity recognition. There are six columns of data information provided, with the first column representing the number of clinical course record documents; The second column is the original content of the clinical course record; The third column is the entity information extracted from the clinical course record; The fourth and fifth columns are the starting and ending positions of the current entity information in the clinical course record; The sixth column is the category label of the entity.

[Appendix 4：Corpus for alignemnt](data/Appendix-4.xlsx)

Appendix 4 provides the corpus for entity alignment. There are two columns in total, with the first column being the entity information and the second column being the aligned entity information.