# Privacy and Security

AI systems must protect the personal and sensitive data they rely on, comply with privacy regulation, and be resilient against attacks that could compromise data or model integrity.

> **Microsoft definition:** "AI systems should be secure and respect privacy."

## Data Minimisation

Collect only the data required for the task, and don't retain it for longer than necessary.

## Consent and Transparency

Users should know what data is collected and how it is going to be used, including whether it will be used to train AI.

Give users the option to request deletion of their data (a right under GDPR).

## Data Privacy

Protect any personal data used to train or run the model. The model should not leak personal data in its outputs, and personal data should not be used for purposes users haven't agreed to.

### Model Inversion and Extraction Attacks

- **Model inversion:** attackers probe a model's outputs to reconstruct the data it was trained on.
- **Model extraction:** attackers query a model repeatedly to copy its behaviour or steal its weights.

## Secure Infrastructure

Expect attackers to target endpoints, storage and data pipelines. Make sure data is encrypted in transit and at rest, and apply the principle of least privilege.

## Anonymisation and Synthetic Data

- **Anonymisation / masking:** remove or mask personally identifiable information (PII) in training data.
- **Synthetic data:** artificially generated data that mimics the patterns of real data, so a model can be trained without exposing real people's information.

## Regulatory Compliance

Follow regulations and obligations such as GDPR, HIPAA, etc.

## Example Exam Scenario

A healthcare chatbot is trained on patient records. Removing names and other PII before training, and encrypting the stored records, supports the **privacy and security** principle.
