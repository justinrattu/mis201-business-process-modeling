# Business Process Redesign & System Modeling for Misty Mountains Health & Wellness (MMH&W)

Two linked case studies in business process analysis and requirements modeling for **Misty Mountains Health & Wellness (MMH&W)**, a (fictional) health and wellness resort offering stay packages, cooking classes, and wellness programs. The work moves from strategic business analysis, through an AS-IS/TO-BE business process redesign, to a UML-based system design for the digital platform that would support it.

## Overview

MMH&W relies on manual, paper-based operations — manual bookings, manual health-data consent forms, and no digital customer engagement — which limits its ability to scale and secure sensitive guest health data. These case studies analyze that problem and design the information systems response:

1. **Case Study 1** diagnoses the business problem and redesigns the core customer/staff/management workflow as a BPMN process.
2. **Case Study 2** turns the resulting requirements into a UML system design (use cases, class model, sequence diagram) for the booking and wellness-management platform.

## Case Study 1 — Business Process Redesign (BPMN)

**Business problem:** MMH&W relies on outdated, manual systems for bookings, guest data, and health-data consent, which limits operational efficiency, exposes sensitive medical data to risk, and leaves marketing/customer engagement underdeveloped.

The analysis started with a **rich picture** of the AS-IS situation (`diagrams/rich-picture-as-is.png`), mapping founders, management, staff, and customers against problems like scattered data, slow processes, manual waitlists, and missed marketing opportunities. This fed into a SWOT and stakeholder analysis, which recommended four IT/IS strategies: a cloud-based health record system, role-based access control (RBAC), an AI-driven CRM system, and predictive analytics on customer/booking data.

Building on this, a **TO-BE BPMN 2.0 diagram** was developed to capture the redesigned operational process across three swimlanes — Customer, MMH&W Staff, and MMH&W Management. The process covers customer registration and multifactor authentication; browsing and booking stay packages, cooking classes, or cookbooks; secure submission and storage of health data where required; payment processing, confirmation, and refunds; staff receiving and fulfilling bookings/orders (including logging daily vitals and personalizing programs); delivery tracking for cookbook orders; post-service feedback and follow-up messaging; and management-side operations such as payroll, reporting, simulating and approving product/service updates, and advertising.

![TO-BE BPMN process diagram for MMH&W](assets/bpmn-process-redesign.png)

- `diagrams/BPMN-final.drawio` — editable draw.io source of the final BPMN diagram
- `diagrams/BPMN-final.png` — rendered final BPMN diagram
- `diagrams/rich-picture-as-is.png` — AS-IS rich picture from the initial business analysis
- `report/Assessment1_MMHW_Business_Analysis.docx` / `.pdf` — Assessment 1: enterprise information analysis (problems, rich picture, SWOT, stakeholder analysis, recommendations)
- `report/Assessment3_BPMN_Process_Redesign.docx` — Assessment 3: requirement elicitation techniques (document analysis and focus groups) and the BPMN process redesign writeup

Assessment 3 also included a **recorded presentation** of the BPMN redesign; the video file itself is not included in this repository.

## Case Study 2 — UML Requirements & System Design

**Business problem:** turning MMH&W's operational requirements into a concrete system design for the booking and wellness-management platform, as a group project. Stakeholder needs were gathered for customers, wellness staff, and the management team — for example, customers needing secure storage of personal/payment information, wellness staff needing to monitor guest health progress in real time, and management needing a dashboard of booking trends, revenue, and staff performance for business intelligence.

**What was designed:**
- A **UML Class Diagram** modeling the domain: `Customer`, `Booking`, `Payment`, `Order`, `StayPackage`, `CookingClass`, `Cookbook`, `HealthProfile`, `DailyVitals`, `Employee`/`WellnessStaff`/`Management Team`, and `CustomerReview`, with their attributes, operations, and relationships (e.g. bookings linking customers to stay packages and cooking classes, staff logging daily vitals against a guest's health profile).
- A **UML Sequence Diagram** for the "Book Package" use case, covering the guest selecting a wellness package and entering booking details, the system checking availability (with alternative flows for available/unavailable slots), payment validation and deposit, and generation of a booking receipt on success (or re-entry of payment details on decline).
- Supporting **requirements statements** and **use case descriptions**, including assumptions such as guests needing an account and login to make bookings, requiring a deposit and secured payment method, and providing consent for health data used by an AI-driven program-personalization feature.

![UML class diagram for the MMH&W booking platform](assets/uml-class-diagram.png)

- `diagrams/class-diagram.png` — UML class diagram of the booking/wellness domain model
- `diagrams/sequence-diagram-book-package.png` — UML sequence diagram for the "Book Package" use case
- `report/Assessment2_Requirements_UML_Modelling.docx` — Assessment 2: requirements specification and UML modelling (group assignment)

## Notation & Tools

- **BPMN 2.0** (Business Process Model and Notation) for process modeling
- **UML** (Class Diagrams, Sequence Diagrams, Use Case Descriptions) for requirements and system design
- **draw.io** for all diagramming

## What This Demonstrates

- Business process analysis: problem diagnosis (rich picture, SWOT, stakeholder/importance-influence analysis), and IT/IS strategy recommendations
- AS-IS → TO-BE process redesign using BPMN, spanning multiple organizational roles (customer, staff, management)
- Requirements elicitation and translation into structured requirements statements
- Object-oriented system design using UML (domain modeling and interaction modeling)

## Repository Structure

```
README.md
LICENSE
.gitignore
case-study-1-process-redesign-bpmn/
    diagrams/   # BPMN source + final diagram, AS-IS rich picture
    report/     # Assessment 1 (business analysis) and Assessment 3 (BPMN redesign) reports
case-study-2-uml-system-design/
    diagrams/   # UML class diagram, UML sequence diagram
    report/     # Assessment 2 (requirements & UML modelling) report
assets/         # Diagram images embedded in this README
```

## Author

Rafael Justin Rattu — Business Analytics, Deakin University
