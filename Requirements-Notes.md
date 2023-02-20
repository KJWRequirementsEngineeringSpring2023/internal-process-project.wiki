# General Requirement Statement Notes 
When written and compiled into an official document, requirements should serve the purpose of being universally understood sentiments for the developers and the clients to communicate the functionality of the final product while it is in development. The sections below are condensed from SWEBOK Ch. 1.2 and 1.3, as well as ISO/IEEE 29148-2018.

## Product and Process Requirements 
Source: SWEBOK Ch. 1.2

Product and process requirements differ based on if the constraint is internal or external. Product requirements constrain from the outside (like “verify the student has prerequisites” or “match login credentials before logging in”). In contrast, process requirements constrain from the inside (like “product will be written in C++” or “developed with an emphasis on readable code”).

Note: Some product requirements imply process requirements (an example might be verification technique).

## Functional & Non-Functional Requirements 
Source: SWEBOK Ch. 1.3

Functional:
* “Functions for the software to execute”
* Examples given:
  * Formatting text
  * Modulating signal
* Can also be described as “features” or ”capabilities”

Non-functional:
* “Constrain the solution”
* Sub-classifications:
  * Performance
  * Maintainability
  * Safety
  * Reliability
  * Security
  * Interoperability
  * etc.

## Requirements Construct 
Source: IEEE 29148-2018 5.2.4

* Main point:
  * Accurately capture stakeholder needs
  * Translates/expresses a need and its constraints
* Good requirements should contain *at least* one of the following
  * Contains measurable conditions
  * Should be included to address a need
  * Bounded by constraints
  * Defines performance of the system by a specific stakeholder, but not necessarily other stakeholders
  * It can be verified
* Should agree on terminology with major stakeholders before writing requirements to avoid confusion

Note: Requirements in Agile can use alternative formats (user stories, etc.)

* Examples of constraints
  * Interface to existing systems
  * Physical size
  * Subject laws
  * Duration or budget
  * Maintenance constraints
  * User capabilities

## Characteristics of Individual Requirements 
Source: IEEE 29148-2018 5.2.5

Each requirement must satisfy the following criteria:
* Necessary
  * Defines an essential capability, characteristic, constraint, and/or quality
  * Applicable and relevant to the project
* Appropriate
  * Intent & LOD are not overly-complex
  * Avoiding unnecessary constraints
* Unambiguous
  * Self-explanatory, cannot be misinterpreted and easy to understand
* Complete
  * Written with enough detail to be necessary and does not need other information to understand
* Singular
  * One requirement = one capability/characteristic/constraint
* Feasible
  * Can be achieved with acceptable risk
* Verifiable
  * Self-explanatory, able to verify requirement in the product
* Correct
  * Requirement is an accurate representation
* Conforming
  * Meets standard templates or similar agreed-upon style guides

## Requirements Language Criteria 
Source: IEEE 29148-2018 5.2.7

**Avoid vague or general terms.** 

Examples include:
* Superlatives, totality, ambiguous comparisons
  * ‘best’, ‘most’, ‘almost always’, ‘never’, etc
* Subjective & non-verifiable terms
  * ‘user-friendly’, ‘provide support’, ‘*x* but not limited to’
* Incomplete information
  * ex. not specifying a reference

## Requirements Attributes 
Source: IEEE 29148-2018 5.2.8

Requirement attributes act like metadata, helping to identify information about the requirement without having to explicitly write it out in each requirement. 

Examples include:
* Identification (ID, mnemonic, name tag, etc.). This is not changed once set.
* Version number (ver++ when the requirement is changed/updated)
* Owner (maintainer, status reporter, anyone who has authority over requirements)
* Stakeholder priority
* Risk (value)
* Rationale (causes for requirement)
* Difficulty (story points, 1-5 scale, or similar)
* Type (sql: group by <x>). Some type attributes could be:
  * Functional/performance
  * Interface
  * Process
  * Non-functional
  * Accessibility
  * Human Factor

# Sample Requirement Statement 
All good requirements are catered to the needs of the stakeholders of the software product. For this project, the following requirement will follow the standard format: 

**condition + subject + action + object/constraint**

**To aid users with ___, the organization should ensure ___ function ___ which will adhere to ____ constraint.**

One good requirement for this project is to consider users with colorblindness or other visual disabilities. A requirement to assist users with colorblindness could be the following: 

_“1.1 To aid users with colorblindness, the Microsoft Teams ticket bot should conform to the different color contrast options included in the default Microsoft Teams application.”_

## Characteristics of This Individual Requirement 
The requirement _“1.1 To aid users with colorblindness, the Microsoft Teams ticket bot should conform to the different color contrast options included in the default Microsoft Teams application.”_ possesses the following characteristics detailed in standard 29148-2018 5.2.5:

* **Necessary** – this requirement is necessary because the aim of the requirement is to ensure the product is accessible to all people regardless of visual ability. This is important because this product should be accessible to all clients of Infotect in accordance with Infotect company values and government regulations. 

* **Appropriate** – this requirement is appropriate because the requirement falls within the capabilities of Teams bots and contains the right amount of detail to recognize how to develop, implement, and test this feature in the product. 

* **Unambiguous** – this requirement is unambiguous because the requirement uses specific language that clearly explains what features are being addressed and why. The requirement names specific applications, features, and user groups being addressed. 

* **Complete** – this requirement is complete because no additional information is needed to understand how to implement and test this feature for users. Microsoft Teams is already developed to accommodate individuals with visual disabilities, so the project developers will need to make sure these features are compatible with the help desk bot. 

* **Singular** – this requirement is singular because it covers one feature of the Microsoft Teams bot. 

* **Feasible** – this requirement is feasible because it can be realized within system constraints. Most of the development needed to implement this feature into the Microsoft Teams bot is already integrated into Teams itself, so the developers of the product will just need to integrate the feature. 

* **Verifiable** – this requirement is verifiable because the result can be visually demonstrated to the client and other stakeholders. 

* **Correct** – this requirement is correct because accounting for visual impairment or disability is necessary in all software projects regardless of the exact problem the project is trying to solve. 

* **Conforming** – this project is conforming because the requirement conforms to the standard form for writing requirements with a condition, subject, action, and constraint. 

## Requirements Language Criteria 
The requirement _“1.1 To aid users with colorblindness, the Microsoft Teams ticket bot should conform to the different color contrast options included in the default Microsoft Teams application.”_ meets the following language criteria in standard 29148-2018 5.2.7:

* **Stating What is Needed** – this requirement states what is needed and not how to implement the feature. The requirement specifically describes the feature built into Microsoft Teams that will need to be reflected in the help desk bot to accommodate users with visual disabilities. 

* **Avoiding Vague and General Terms** – this requirement avoids the use of vague and general terms by specifically stating the features and options required for the help desk bot to be accessible to colorblind or visually impaired users. 

* **Documenting Assumptions** – assumptions about the project and requirements are documented through the business analysis in order to ensure the entire development team is aware. 

## Requirements Attributes 
The requirement _“1.1 To aid users with colorblindness, the Microsoft Teams ticket bot should conform to the different color contrast options included in the default Microsoft Teams application.”_ fulfills the following requirements attributes in standard 29148-2018 5.2.8:

* **Identification** – the “1.1” label included in the requirement acts as the identification label. This requirement is intended to be included under a phase as an activity that will be broken into tasks. Therefore, the tasks for this activity can be labeled as “1.1.1” or otherwise decided by the development team. 

* **Stakeholder Priority** – the priority of this requirement will likely fall under a “Medium” priority as this requirement does not satisfy an essential intended function of the help desk bot but is necessary to successfully complete the project. 

* **Risk** – the risk of this requirement exists with Microsoft Teams. If Microsoft Teams becomes unavailable, this feature of the ticket bot or the entire ticket bot will be inaccessible to users which could negatively impact business functions. 

* **Rationale** – the rationale of this requirement is to make the product as accessible as possible. Individuals who utilize the help desk bot will need to be able to interact with and view the bot messages regardless of ability, so these differing perspectives into be factored into the development of the product. 

* **Type** – the attribute for this requirement will be “Accessibility” as this requirement falls under a much broader scope intended to make the product accessible to as many people as possible regardless of ability. 

