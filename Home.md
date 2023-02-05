Welcome to the DKADE wiki!


## Introduction

Adverse drug events (ADEs), which would cause significant harm to patients and increased resource use, are common in clinical practice. To solve the problem of ADE information often buried in unstructured electronic health records (EHRs), Natural Language Processing (NLP) has been applied to provide fast, accurate, and automated ADE detection. But the adaptability of these NLP systems was decreased when drug entities were missed or multiple medications were concerned in the clinical narrative. On the other hand, although there are more than 10 million potential adverse events in China, at present no NLP in Chinese was developed to detect ADEs due to the complexity of Chinese semantics. Facing the above dilemma, we proposed a framework based on deep learning and a knowledge graph for identifying ADEs (DKADE). Compared with the existing models, DKADE reasons and completes the missing drug entity and evaluates its correlation with ADEs by combining medication orders and existing drug knowledge. Additionally, DKADE can automatically screen for new adverse drug reactions. The experimental results showed that the overall F1 score value of DKADE was up to 91.13%, thus suggesting a good recognition effect. And the comparison results indicated that the framework was much superior after the introduction of a drug knowledge graph. Furthermore, the adaptability of DKADE was validated by real-world external clinical data. In summary, the DKADE framework could be a powerful tool for the safety study of drugs and sheds new light on the automated monitoring of adverse events.


## Attatchments

[Appendix 1：Drug Knowledge Graph](data/Appendix-1.xlsx)

[Appendix 2：Corpus for binary classificationh](data/Appendix-2.xlsx)

[Appendix 3：Corpus for NER](data/Appendix-3.xlsx)

[Appendix 4：Corpus for alignemnt](data/Appendix-4.xlsx)