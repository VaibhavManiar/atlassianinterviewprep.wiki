# Leadership Craft Round

## Expectations
- Responsible for Analysing the Feasibility, Scoping till Delivery and Maintenance Post Delivery

## Structure the discussion:
- Large Scale Project with agile strategy and milestones
- Impact of the project and well tied to the business goals.
- Outcome and Incremental delivery.

## Process and progress path
### Analysing: (Strategic Road Map)
- Understanding requirement
- Connecting with other stakeholders for current system availability
- Doing feasibility studies
- Finding gaps in the current system to implement this
- Finding Technology Gaps in the system
- Doing POCs


### Stakeholder Management and Alignment: (Strategic Roadmap)
- Started communications through email to give high-level project details and share cause.
- Then I started with Live Online Communications to align the reasons.
	- A big bang communication with all the stakeholders.
	- Then starting the communication with each stakeholder team and setting the expectations and helping them to find gaps in the system.
	- Divided the end goal into various milestones.
	- Further divided milestones into tasks and came up with the risks and story points to achieve.
	- Came up with the risk mitigation strategies.

### Planning:
- Risk Analysis and Mitigation Strategy
- Setting Expectations for a larger team: Engineering Best practices (SOLID Principles, Design Patterns, Unit Testing and proof creation, static vulnerability test, exception handling, fault tolerance, cost of coupling vs benefits of reusability and so on...), Metrics and Observability Expectations. 
- Progress Communication in a metrics format.

### Engineering Best Practices:
- SOLID Principles, 
- Design Patterns, 
- Unit Testing and proof creation, 
- Static vulnerability test (Snyk)
- Static Code Analysis (Sonar)
- Exception handling
- Fault tolerance
- Cost of coupling vs benefits of reusability, 
- Metrics and Observability
- Cluster Certification Proofs
- Async Processing & Thread Safety

### Code Quality Rating:
Static Code Analysis + Code Vulnerabilities Scan + Unit Tests Coverage + Success + CCE Test Results ==> Code Quality Rating

### Technology Decisions:
- Trade-off decisions.
- Metrics and data points are needed to make that decision.
- How to maintain high code quality.

### Regular Communication on progress metrics.


### Behavioural:
- Conflict of interest within your group.

### Knowledge Sharing:
- Tech Sessions: 
   - Async vs Sync Communication
   - Event-Driven Communication
   - Datastore Selection Strategies
   - Postgres DB Performance Improvement using Indexing
   - Journey to API Test Automation
   - Columnar Datastore - Casandra
- Code Reviews
- Design and Tech selection discussions.
- Involving the team in POCs and decision makings.
- Providing and taking Reviews.
- Support the growth of other individuals in the project or in your team. Situational Leadership Model.
![image](https://github.com/user-attachments/assets/fd1dff2e-3969-480b-8669-b4fd395f5cd7)


### Success Metrics
- 

## Project to Discuss: Credit on UPI

### Analysing: (Strategic Road Map)
**Understanding requirement:**
- Set up a meeting with the product and business team to understand how they are evaluating enabling credit (credit card and credit line) on UPI.
- Work with the Product Team to clean up the product document and develop the final product requirement and approach.
- Understood the product strategy and business impact of it as per the company perspective, what all are the potential customers and how they are gonna use it.
-  How it's affecting customers business.


**Doing feasibility studies:**
- Understanding what is available in bits and pieces that will be used in the project to create an end-to-end Credit On UPI Platform.
- Ex: Loan System is available, the accounting system is available, tokenization is available but UPI Issue is not available, payment account providers are not present, authentication is not available, network setup with NPCI not available, ORG registration with NPCI not available, certification strategy from NPCI not available and so on...

**Finding gaps in the current system to implement and Risk Analysis and Highlighting it:**

**Finding Technology Gaps in the Current System:**
- As we are using PostgreSQL and as per the requirement of the number of transactions per second (5000 TPS) it was impossible to have a single node database. So we need to think about whether to introduce a new data store that is transactional in nature, maintenance, creating knowledge around it and the cost of that as well.

### Connecting with other stakeholders for current system availability:
- Connected with stakeholders like network infra team, data infra team, security infra team, DevOps team, and other engineering teams.
- Aligned all the stakeholders with the requirements.
- Asking for a few of their team members who can support the project.
- Started communications through email to give high-level project details and share the cause.
- Then I started with Live Online Communications to align the reasons.
	- A big bang communication with all the stakeholders.
	- Then starting the communication with each stakeholder team and setting the expectations and helping them to find gaps in the system.
	- Divided the end goal into various milestones.
	- Further divided milestones into tasks and came up with the risks and story points to achieve.
	- Came up with the risk mitigation strategies.

### Risk Analysis, Evaluation and Mitigation Strategies:

**Risk Register:**
Known - Known
Known - Unknown
Unknown - Unknown 

**Contingency** - Only planning no cost added
**Mitigation** - Actions already taken and cost added accordingly

**Risk Appetite** --> How much risk can be bearable?  

**Known-Known Risks:**
- **Transaction failures due to network issues:** Automated heartbeat checks (as mentioned in your Credit on UPI project) can help mitigate this by proactively identifying issues between your servers and NPCI.
- **Scalability challenges:** You would need to ensure that the system can handle spikes by performing load testing and having a partitioned database structure.
- **Security threats:** Securing cryptographic keys via HSM and ensuring proper IAM policies to restrict access to sensitive data.
- **Connection with NPCI through Bank** --> ORG setup, SSL certificates exchange & handshake, network setup with NPCI through bank network. (Known-Known)
- **NPCI Certifications:**



**Known-Unknown Risks:**
- **Unforeseen traffic spikes:** UPI is growing rapidly, and during key events or promotions, traffic may grow unpredictably. Preemptive load testing and having auto-scaling architecture can help manage this.
- **Regulatory changes from NPCI:** Being up to date with regulatory requirements is important as new mandates could affect your architecture and compliance mechanisms.
- **HSM Procurement (Hardware Security Module) & Integration** - Thales HSM
- Database not 


**Unknown-Unknown Risks:**
- **New types of fraud or security vulnerabilities:** Continuous monitoring, a robust incident management framework, and collaboration with security teams would help in mitigating unforeseen security risks.
- **Interoperability challenges with third-party systems:** 1. As new third-party players integrate into the UPI ecosystem, unforeseen compatibility issues may arise.  2. Integrations with Mindgate.


### Documentation:
- Conceptual Document
- Technical Solution Document
    - Approaches and Tradeoffs Documentation.
    - Non-Functional Requirement Documentation
    - Post Delivery: 
          - Operational Tasks
          - Operational Cost
- Implementation Tasks.


### Setting up Engineering Expectations:
- SOLID Principles, 
- Design Patterns, 
- Unit Testing and proof creation, 
- Static vulnerability test (Snyk)
- Static Code Analysis (Sonar)
- Exception handling
- Fault tolerance
- Cost of coupling vs benefits of reusability, 
- Metrics and Observability
- Cluster Certification Proofs
- Async Processing & Thread Safety

### Design Decisions:
- **Database Selection & Scaling:** Data sharding among multiple shards: Did a POC between a self-developed library vs using cockroach db. Did sharding as per the account-holder-id. The idea is to distribute data among numerous Postgres instances. 

> **Evaluation Criteria:**
1. Traffic Distribution 
2. Shard Management 
3. Instance Management 
4. Scalability
5. ReSharding 
6. Downtime 
7. Cost 
8. Observability
9. Support
10. Impact Radius 

- **Push Provisioning:**
- **Message Router:**
- **Token Generator:**
- **NPCI Connectivity:** Regular Heart Beat to NPCI Network switch.
- **NPCI Async to Sync Communication:**
- **NPCI Network Simulator**
- **CQRS:** Near Cache vs Far Service
- **Using DB as Near Cache**
- **Fault Tolerant:** Circuit Breaker, Rate-Limiter.
- **UPI Authentication:** HSM (Hardware Security Module), Swipe2Pay Authentication (ACS), UPI Passkeys Authentication.
- **Refactoring PSP - Multi VPA Support:**
