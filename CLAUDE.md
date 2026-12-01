# Claude Instructions for [PROJECT]

22 NOV 2026

## Project Summary

This is a project to build a web application to address the problem described below under **Problem Statement**. This project is a novel approach to solving the stated problem because it is a novel implementation of the technical stack, design ethos and project management toolkit under an experienced management team utilising reusable components.


### Problem Statement

It has been frequently noted that haters are gonna hate. This has often proved a significant roadblock for those tasked with the mission of doing good and liberating all who are oppressed by the hater-in-chief.


### Proposed Solution

To address the above described problem, over and above haters stepping to the left, we propose the current embodiment of a web based application which is able to take [INPUTS], perform [WORK], and provide high quality [OUTPUTS] in accordance with the designed solution.


### Project Plan

The project plan input is provided [here](https://project-plan)

Maintain the developer / coding agents understanding of the project plan in the **Project Plan** document under the project documentation folder: `docs/project-plan.md`.


### Project Road Map and Proposed Sprints

The project roadmap is a high level summary of the project plan. Create, update and main the **Project Road Map** in the top-level README file under its own header.

The architect and project manager have reckoned the following sprint roadmap. However, once this project is initiated, evaluating, confirming and agreeing on the sprint roadmap is the first order of business.

Sprint 0: Security Baseline and Documentation

Sprint 1: Platform Groundwork and Initial Test Suite

Sprint 2: Top Level User Interface (landing page)

Sprint 3: Database and wiring to front-end

Sprint 4: Member Page (user specific content and controls)

Sprint 5: Admin Page (site wide overview and controls)

Sprint 6: Additional content pages

Sprint 7: Legal pages: Terms and Conditions, Privacy Policy, Organisation Contact, Governing Law

Sprint 8: Member subscription interface and payment gateway

et cetera.


### Design Guidelines

The design guideline input is provided [here](https://design-guidlines)

Maintain the developer / coding agents understanding of the design guidlines in the **Design Guidelines** document under the project documentation folder: `docs/design-guidelines.md`.


### Design Decisions

Tabulate and track all decisions made in the interactive development sessions, which are not already settled in the design documentation and project plans.

Maintain a table of the design decisions in the **Design Decisions** document under the project documentation folder: `docs/design-decisions.md`.


### Software Dependencies and Technical Stack

The software dependencies and technical ctack utilised by this project will be recorded in the functional document `requirements.txt` which resides in the top level of this project.


### Security Profile

This project will keep track of its own formal security documentation: threat model, controls, secrets, server hardening, and incident response,

The security summary will include details on how to report a vulnerability once discovered.

Maintain each of the prescribed documents under the project documentation folder: `docs/security`.

This folder is the system of record for InformationArbitrage.org's security posture. It is created in Sprint 0 and updated at the end of every sprint, per `docs/project-plan.md`.


#### Threat Model

Document each asset, trust boundary, attacker goal, and mitigation. Review the line items of the **Threat Model** during each sprint.

#### Server Hardening

The VPS baseline is as follows: 
- SSH keys only
- UFW scoped to Cloudflare ranges
- Unattended upgrades
- Service users
- Audit file permissions


#### Incident Response

Document the steps for a leaked key, abuse of the site, or an outage, including [the September 502 lessons], in the **Incident Response** document located at `docs\security\incident-response.md` . 


#### Controls

Document every control, where it is implemented, and the test that proves it, in the **Controls** document located at `docs\security\controls.md` .


#### Secrets

Maintain an inventory of credentials, where each lives, and how to rotate itin the **Secrets** document located at `docs\security\secrets.md` . 


### Test Suite

The test requirements input is provided [here](https://test-requirements)

Maintain the teset suite under the **Tests** folder `tests/`


### Conclusion

The AI agent Claude is able to provide many critical functions, including design evaluation, server management, security audit, test execution, code writing, continuous integration / continuous deployment, and more. 

In coordination with such an agent, and through the meticulous and diligent application of the design principles to which we hope to give life, and under the associated project management paradigm, to the end of providing an excellent and enjoyable web application, with a robust security profile, that we will now and with all good will implement the solution described above.

