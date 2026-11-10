# Considerations for fairness in an AI solution

An AI system should produce equitable outcomes for all people. Regardless of demographic characteristics such as Rasce, Gender, Age, Diability, Religion or Socioeconomic Status.

## Training Data Bias

A model learns patterns from its training data. If that data is unrepresentative, incomplete or reflects historical prejudice, the model will reproduce (and can amplify) that bias.

## Performance Parity

The model should perform comparably well for every group it serves. A high *overall*
accuracy can hide much worse accuracy for a minority group.

## Sensitive Feature Leakage

Removing a sensitive attribute (such as race or gender) from the data doesn't guarantee
fairness. Other features can act as **proxies** that let the model infer it anyway.
Eg. Postcode, First Name/Surname, Gaps in employment history (disabilities)

## Allocation vs Quality of service

**Allocation harm** | The system withholds an opportunity, resource or piece of information from a group | Loans, jobs, housing, school places or medical treatment unfairly denied |

| **Quality-of-service harm** | The system works worse for one group, even if nothing is formally "denied" | Facial recognition that fails more often on darker skin; voice assistants that misunderstand older users |

## Evaluation across subgroups

Evaluate the model for each relevant group and **intersection** of groups, not just on the
whole test set.

## Feedback Loops

When a model's outputs influence the data it is later retrained on, any bias can
**reinforce and amplify itself** over time.