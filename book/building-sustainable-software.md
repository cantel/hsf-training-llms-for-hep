---
title: Building Sustainable Software
subtitle: From Prototype to Production
description: This tutorial discusses the transition from software prototype to production-ready software, focusing on sustainability and best practices.
---


AI-assisted coding tools have enabled the rapid development of software prototypes. Between the initial idea and a working
prototype, a developer can quickly iterate and test their concepts. However, the transition from prototype to production-ready
software requires a much more careful consideration on the long-term lifecycle of the software.

As a software project matures, it is important to consider the sustainability of the software. As introduced in the
book "Designing Data-Intensive Applications" [@kleppmann2017designing], sustainable software is software that is reliable, scalable and
maintainable:

- **Reliable**: The software should work correctly and consistently, even in the face of unexpected inputs or conditions, or human errors.

- **Scalable**: The software should be able to reasonably handle increasing amounts of load or data without significant performance degradation.

- **Maintainable**: Over time, many different people will work on the codebase. The software should be easy to understand, modify, and extend.

Covering these three aspects of software sustainability is a large topic, and this tutorial will focus on introducing some of the
key principles and best practices that can help developers build sustainable software when adopting AI-assisted coding tools.


## Guidelines for collaborative projects

Collaborative software in an NP/HEP experiment typically gets contributions from hundreds of physicists with different levels of coding experience. Validation goes well beyond CI tests: Tests are run every night on larger input datasets on the latest software to check for errors and crashes; Furthermore, validation rounds (small-scale Monte Carlo productions, data reprocessings) that produce a suit of monitoring plots of physics distributions, are held on a weekly or monthly basis to validate a new software release. Dedicated software validation coordinators will lead the validation rounds and shifters will review the physics plots.

When contributing to collaborative software in your experiment, the most effective guideline is to put yourself in the shoes of the software validation coordinators. Given that tens of contributions may go into repository every day, a long list of pull requests (merge requests) may need to be consulted to follow up on the possible cause of an error or a discrepancy in a physics distribution. This is especially true for weekly or monthly validation rounds.

Therefore, a good start to being a helpful contributor to your experiment's code, is to submit good quality pull (merge) requests:

- A title that narrows down the area of code that you are changing.
- A description that explains the intent and expected consequences and their reach.
- Highlight newly introduced knobs and features, such as the names of configurable parameters.

In the age of AI, the same advice holds, given that: 

- You are the architect of the code: Your intentions are not defined by the LLM.
- Good pull (merge) requests aid both an LLM and human in validating code or finding bugs.

_You_, the human, should be clear on the pull request description - that being the intent and expected consequences - before you start talking to an LLM. 
Once the LLM has implemented your request, ask it to verify if the changes comply with what is written in the request description. Make sure to update the description if needed to truly reflect the effects of the changes.
The title and description should be useful not just for the code reviewers, but for those validating a software release long after.

## Software design principles



## Maintainable code
