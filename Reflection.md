# Engineering reflection

## A model prediction is not a system decision

PetGuard AI makes this distinction concrete. A bounding box is an observation. A restricted-zone violation requires a spatial rule, temporal confirmation and evidence. Even a correct detection can produce a wrong zone decision. The evaluation must measure both.

## Not every problem needs an LLM

BizAssist AI separates information retrieval from calculation. Financial totals should come from defined business rules and the correct dataset. Language is useful when interpreting a question or explaining an answer, but it should not replace arithmetic or invent unavailable data.

## Metrics should drive decisions

NewsBot 2.0 reports held-out classification metrics and separately evaluates topic modeling and retrieval. Its query expansion experiment demonstrates why a more complex method should not replace a stronger baseline without evidence. PetGuard compares recall and inference tradeoffs. BizAssist checks fixed cases and automated tests. Each metric answers a different question. A high number is only useful when its denominator, scope and limitations are clear.

## A working demo is not a reliable product

My software engineering background makes me look beyond a successful notebook execution. Data contracts, validation, reproducibility, failure handling and monitoring still matter. AI adds uncertainty and evaluation requirements rather than removing traditional engineering responsibilities.

## Next steps

Improve independent evaluation, test realistic failure scenarios and expand reproducible deployment workflows. For NewsBot, independently verify article provenance and relevance judgments. For PetGuard, correct source repository authorship labeling and expand verified boundary cases. The goal is not to add AI everywhere. It is to use the right technique where it creates measurable value.
