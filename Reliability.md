# Reliability and Safety

An AI system must behave consistently, handle unexpected inputs gracefully, and avoid causing harm,
whether through failure, misuse, or adversarial attack.

> **Microsoft definition:** "AI systems should perform reliably and safely."

## Edge Case Coverage

During development, the system should be tested against a sufficiently broad range of conditions,
including rare, unusual, and boundary-case inputs, not just the typical ones.

## Failure Modes

How does the system fail? Does it fail silently, fail loudly with a clear error,
or produce answers that are confidently wrong?

## Adversarial Robustness

How well does the system anticipate and withstand deliberate attacks, such as prompt injection,
jailbreak attempts, and red-team testing?

## Human Override

Can a human with the right authority reliably override, correct, pause, or shut down the AI?
The system should not be able to bypass or resist that control.

## Degradation Under Distribution Shift

How does performance degrade when real-world data drifts away from the training data
(for example, after new world events or changes in user behaviour)?
Does the model stay accurate, precise, and up to date, and does it signal when it is uncertain?

## Testing Rigour

The system should go through stress testing, load testing, and adversarial testing,
so that its reliability and safety have been checked under pressure, not just in normal conditions.

## Safety Boundaries

The system must have safeguards that prevent it from producing dangerous or weaponisable content.
When someone tries to generate something harmful, the model should refuse,
and ideally explain the refusal or point them to a safe alternative.

## Example Exam Scenario

An autonomous vehicle's AI is tested in fog, snow and at night before release, and hands control back to the driver when it is uncertain. This supports the **reliability and safety** principle.
