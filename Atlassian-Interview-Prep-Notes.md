# Pre Read

## Set of Interviews for Principal Software Engineer
- Atlassian DS Algo
- Code Design
- Backend System Design
- Leadership Craft 
- Value

## Coding Questions:
### Content Management System: 
- Find the Popularity of each content. Find the top popular content.
https://leetcode.com/discuss/interview-question/1508471/code-design-file-processing-scenario 

- Knapsack 
- Snake Game


# Discussion Points in the Interview
- IDE - No AI Tools
- Machine Coding
- Be a driver 
- Interactive 
- Unit Tests (Must)
- Test Driven
- Less Hand Holding
- Note Problem Statement
- Keep Ask Questions
- Multiple Approaches
- Pros and Cons


## Expectations in Coding Rounds
- Discuss multiple approaches
- Approach Limitations
- Best Practices
- Production level code
- Readable 
- Naming should correct
- Low Coupling 
- Performance, Maintainability
- Multiple Technics to improve code quality
- Adaptability:  New requirements, justify decisions
- Try to solve bugs
- Pros and cons 

### Conceptual Thinking 
- Challenges 
- Pros /Cons
- Break down the problem and discuss on each.
- Complexity 
- Logging, Exception 

Communication and Decisions:
- TradeOffs

Resourcefulness:
- Any resource can be used to finish 



# System Design Questions:
Tagging System
HLD
LLD
APIs
Find all the contents by Tag
Find all the tags over the content.
API Rate Limiter 
Design Snake and Ladder Game
Voting System (Rank Based or Stream of votes)
Tagging files and Top N collections/tags
Web crawler
Design colour picker
Tagging Atlassian products


# Problem Statement
Ask Clarifying Questions
Showcase and discuss on Approaches and Tradeoffs
Test Cases and Edge Cases
Automated Testing
Performance of Solution
Code is easy to understand refactor 
Naming variables properly
Renaming variables as the situation changes
Clean comments




# Code Design - DS/Algo
## Points to be taken care
- Ask Clarifying Questions
- Showcase and discuss on Approaches and Tradeoffs
- Test Cases and Edge Cases
- Automated Testing
- Performance of Solution
- Code is easy to understand refactor 
- Naming variables properly
- Renaming variables as the situation changes
- Clean comments

## Sample Questions:
### Voting Application
- Find the winner of a hackathon round. 
- List Ballets (Votes)
- List of Candidates in descending order
- Assume that we extract names from the votes as we process 
- Voters can vote for 3 different candidates 👍 
        * 1st vote -> 3points
	* 2nd vote -> 2points
- Deal with tie condition
- How to take care of tie-breaking
	* 1st candidate with the largest number of points wins
	* 1st candidate with most 1st place vote will win 

- Could you explain time and space complexity? 
	
**Code Link:** https://github.com/VaibhavManiar/evm.git

### Collection of Files
- System store files which can grouped into collections
- Interested in knowing where 

- Generate a report. The collection is tagging - check with the interviewer also
	* Total size of all the files stored
	* Top n collections by file size - n in input
	* Collections No files 
	* Files not in any collection 
	* Files in collection
	* Collection with the same size.
	* More cases think

- Files in multiple collections 
	* Allowing files to be part of multiple collections, we want collection size to be the total size of all files in the collection itself however total size is reported to each file only once.
	* Update multiple collection sizes as you iterate.

- Hierarchical collection:
	* Collections inside collection
	* Size of the collection the total size of the collection + the size of files in that collection
	* Collection as a tree/graph and calculate 

- Real-time reporting
	* Instead of receiving the total file as input. Instead, file events and maintain reports in real-time, so that the web frontend reads them. 
        * File events - 1. File added OR  2. File deleted.

#### Hint:
- Use priority queues
- Explain the internal implementations of DS used
- Explain time and space complexity.

**Code Link:** https://github.com/VaibhavManiar/file-system.git


### Popular content: Instagram feed: Given a stream of content IDs. Along with an associated action to be performed on it. ex: content: video

- There are 2 actions associated with content ID:
      * Increase popularity by 1 on likes and comments. 
      * Decrease popularity by 1 on likes and comment removal
- Content IDs are positive integers
- Implement a class that can return the most popular content ID anytime while consuming the stream of content IDs. and its associated actions. if there are no content IDs with popularity greater than 0, return -1.

#### Scaleup 1:
- In case of a tie, return the most recently consumed content id.

#### Scaleup 2
- What if all the data does not fit into one physical hardware? 
- N server boxes - Consistent Hashing
- Single point of failure - Replication

#### Hint:
- The interviewer will share a snippet of the sudo code.
- Think about tie cases.

**Code Link:** https://github.com/VaibhavManiar/atlassianinterviewprep/blob/master/ContentPopulatityCalculator.java


### Commodity Prices:
Imagine you are given a stream of data points. It consists of timestamps and commodity prices. Return the maximum commodity price at any point in time. The timestamp of the stream is out of order or there can be duplicate timestamp. We need to update the commodity price at that particular timestamp. If an entry for the timestamp already exists. Create an in-memory solution to prioritise frequent reads and writes.

#### Scaleup 1
- Add a method int getCommodityPrice(int timestamp, int checkpoint) that provides a mechanism to manage and query commodity prices at a specific timestamp associating each update with a unique checkpoint identifier. Every upsert operation is related to the unique checkpoint.

#### Hint: 
- The interviewer will provide a small snippet of the sudo code.

**Code Link:** https://github.com/VaibhavManiar/atlassianinterviewprep/blob/master/CommodityPriceConsumer.java


-----------

# Code Design Round: 
* IDE Setup 
* Laguange agnostic
* Video on
* Note Problem Statement 
* Collection Functional 
* Security, Maintainability, Reliability, Performance
* Ask questions and write assumptions
* Production-ready code.
* Edge Case
* Basic Level Question + Scale up Question
* Time Management => 25 + 10 + 10
* Interactive Discussion
* Proactively talk about Tradeoffs in approaches.
* Breakdown problem statement 
* Unit tested
* Discuss the test cases.
* No AI Tools
* Code Quality 
* Low Coupling 
* Code Readability
* Adaptable Code
* Choises, Rapid Learning 
* Demonstrate Experience by past experience


## Conceptualization: 
* Abstraction
* Logging, Exception
* Describe high-level 
* Vider Range of concept selectection
* Select Map for fast lookup
* Talk through improvisation changes in context of 
* Discuss the conrrency issues.


## Decision Making 
* Solve all the problems asked
* Articulate the pro
* Understand the shortcuts 
* Tradeoffs 
* Minimal Prompts or help should be needed

## Resourcefulness 
* IDE
* Print Statement 
* Google the 
* Be more independent
* Ask questions from the interviewer

Sample:
* Game of chess
* Time Explorer
* Middleware router
* Rate Limiter 

Check: Blind, Glassdoor, Leetcode

# System Design 
* Ask clarifying questions
* Discuss multiple approaches (2 approaches): Tradeoffs
* Functional and Non-Functional Requirements: Security, Scalabity, Performance and Reliability

## Assessment Area:
*. Problem Solving & Analytical Thinking:
* Breakdown problem 
* Data access patterns 
* Take charge of 
* Describe the problem 
* Limitations and correctly identify Scalability challenge 


## Technical procession
* Scale
* High Throughput
* Rate limits & content limits and other orthogonal concerns
* Tradeoffs and provide solutions for it.
* Different Scaling techniques
* Deep knowledge of technology
* Clarifying question

## Operational Mindset:
* Describe bottleneck: single point failure, performance, latency
* Observability
* Discuss Test Build and Deployment 
* Clearly enumerate failures
* Describe Opententila trade-offs 
* Eventual Consistency: CQRS
* Scale motoring 

## Technical Adaptability
* Proactively justify decisions with data

## Decision making:
* Keep track of progress
* Pros and Cons
* Data-driven mindset 
* Ability to divide problems into smaller ones and 
* Take decisions wider context.
* Functional And Non-Functional
* Clarifying questions should be open-ended.
* Approaches


Sample Questions:
* 



***

Code Design:
* Test Cases
* Edge Cases
* Base + Scaleup

* Rate Limiter => x req per y sec, sliding, fixed window
Credit System: accumalation, decrement, rate limit on zero


* Middleware router for a web services: as per the path return different strings. These will represent functions to invoke in real application.
Interface of router in code format will shared
- Unknown path matching and varialbles in path

Extend route declaration, suich that we can have wild cards in the path

- They will give implementation and ask to allow the ability to add arguments to the handlers via path parameters.
- 


* Game of snake:
- Basic Logic
- Move functions up/down/ left/right
- One step at time
- initial size 3 grow by every 5 moves
- game ends when the snake hits itself
- wall hit


Scaleup:
1. snake will move every sec until direction is changed as per the direction

2. Render: print the snake positions and points x time per minute (clarify). Renderer need data internal to game. How does render fination and set direction funtion are called by different threads.

3. Snake move when it food ==> Use maps and lists


* Cost Explorer :
Working on payments team, customer susbcribes to jira and interested in exploring how much it will cost them to keep using the product for the rest of the year. Your task to create cost explorer that calculates the total cost a customer has to pay in a unit year. Cost explorer should be able to provide report of :
1. Monthly Cost :  Generate a bill for each month including the amount for future months for the unit year.
2. Yearly Cost estimate for the unit year.
How to define a unit year.
Keeping one pricing for all the products.


Scale up:
1. Introduce trail plan with trial period
2. Add multiple products instead of one with yearly cost per product.


## System Design:

1. API discriptions
2. Data Modelling 
3. Rate Limiting 
4. Content Limiting 
5. Operational Cost
6. Observability 
7. Security: Auth 
8. Permisions
9. Latency, num of suers , permisions, multi region, 
10. Market place products 

It will be a HLD, like design a 
- parking system 
- elevator
- jira ticket distribution system based on story points
- Tag Management System
- job scheduler
- rate limiter
https://www.teamblind.com/post/Atlassian-System-design-interview-QbOBTD5i
https://github.com/systemdesignfightclub/SDFC/tree/main/system-design/rate-limiter/images
Must Watch: https://www.youtube.com/playlist?list=PLlvnxKilk3aIKa3Vv688ELv-DeAEg3YQ1

For more HLD Questions, please check blind, leet-code, or other sites.


***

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
- Setting Expectations for a larger team: Engineering Best practices (SOLID Principles, Design Patterns, Unit Testing and proof creation, static vulnerability test, exception handling, fault tolerance, cost of coupling vs benefits of reusability and so on...), Metrics and Observability Expectations, 
- Progress Communication in a metrics format.


### Technology Decisions:
- Trade-off decisions.
- Metrics and Data Points for making that decision.
- How to maintain high code quality.

### Regular Communication on progress metrics.


### Behavioural:
- Conflict of interest within your group.

### Knowledge Sharing:
1. Tech Sessions
2. Code Reviews
3. Design and Tech selection discussions.
4. Involving team in POCs and decision makings.
5. Providing and taking Reviews.
6. Support the growth of other individuals in the project or in your team. Situational Leadership Model.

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
- Implementation Tasks.


### Setting up Engineering Expectations:
- SOLID Principles, 
- Design Patterns, 
- Unit Testing and proof creation, 
- Static vulnerability test, 
- Exception handling, 
- Fault tolerance, 
- Cost of coupling vs benefits of reusability 
- Metrics and Observability Expectations,
- Progress Communication in a metrics format.

### Design Decisions:
- **Database Selection & Scaling:** Data sharding among multiple shards: Did a POC between a self-developed library vs using cockroach db. Did sharding as per the account-holder-id. The idea is to distribute data among numerous Postgres instances. 
Evaluation Criteria: 
1. Traffic Distribution 
2. Shard Management 
3. Instance Management 
4. Scalability
5. ReSharding 
6. Downtime 
7. Cost 
8. Observability
9. Support




