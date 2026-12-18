---
tip: XXXX
title: "AVP-DS: Increasing the Number of Confirmed Transactions Through Address-Based Parallel Validation Paths and Separation of the Decision Layer from the Execution Layer"
author: Ali (@alichatme)
status: Draft
type: Standards Track
category: Core
created: 2026-07-11
discussions-to: https://github.com/tronprotocol/tips/issues/905
---
# AVP-DS
**Address-Based Validation Paths — Dynamic & Smart**

### Increasing the Number of Confirmed Transactions Through the Creation and Expansion of Address-Based Parallel Validation Paths and Separation of the Decision Layer from the Execution Layer
___
___
# Introduction

Blockchain networks, given the increase in the number of users, the growth of economic activities, and the expansion of their applications, always require higher processing capacity and a capability for sustainable growth so that they can increase the number of confirmed transactions in the network in proportion to the growth of incoming transactions.

However, increasing transaction processing capacity does not depend solely on hardware resources; factors such as how transactions are routed, workload distribution, the organization of parallel validation paths for transactions, and the utilization of new capacities also play an effective role in increasing transaction confirmation capacity and in using network capacity more effectively.

Improving scalability requires examining how transaction flows can be organized more effectively, without compromising the fundamental requirements of the protocol, the correctness of transaction processing, or the consistency of the network's final state.

Various solutions have been proposed to improve blockchain scalability, including parallel execution of independent transactions, increasing the capacity of each block, Layer 2 solutions (such as rollups and sidechains), and sharding (dividing state and processing load among independent shards). The effectiveness of each approach depends on the design of the network protocol, how transactions access shared state, and the degree of integration with the fundamental rules of the network (consensus, state transition, and ledger).

The AVP-DS capability, by separating the decision layer from the execution layer in a network and by organizing and creating address-based parallel validation paths, offers an effective approach to increasing the network's processing capacity. The goal of this capability is more efficient distribution of transactions based on the instructions and permits issued by the network protocol; in such a way that parallel validation paths are created and expanded not by default or pre-determined, but dynamically and based on addressing and the permit issued by the network protocol. These paths are considered in accordance with the current capacity of the network or new hardware and software capacities—such as new signature algorithms, new nodes, or new execution engines. This approach increases transaction confirmation capacity without replacing the fundamental mechanisms of the network—such as consensus, state transition, or the ledger structure.

### 1. Separation of the Decision Layer from the Execution Layer

One of the main principles of the AVP-DS capability is the separation of the decision-making layer regarding the permitted validation path of transactions from the components responsible for validation in the network. In this framework, the network protocol is the authority for issuing permits to route transactions to the network and to place them in the permitted validation path. The instructions regarding the processing path, the permitted components, and the validation conditions are determined within the same issued permit, and the network components act based on the instructions contained in the permit and within the scope of the components specified therein.

This separation is carried out with the aim of using parallel validation paths and providing a basis for organizing these paths according to the path specified in the permit and the rules of the network protocol. Path changes, handling invalid or dependent transactions, and management of exceptional conditions are carried out in accordance with the rules and mechanisms of the network protocol. After the permit is issued and the components and validation path are determined therein, no path or component outside the framework of the issued permit is valid, and all network components are required to comply with the instructions and the processing path specified in the permit.

### 2. Address-Based Parallel Validation Paths

The AVP-DS capability focuses on creating and expanding parallel validation paths using the mechanism of addressing transactions. Its goal is to provide a framework for routing transactions to parallel paths for validation, using the division of the network's existing hardware capacity and the effective distribution of incoming transactions among these groups.

In this approach, validation paths are not limited to a single fixed path; rather, the possibility of expanding them based on the number and type of incoming transactions and based on the permit issued by the network protocol for each transaction is considered and executed.

When issuing a permit, the network protocol, based on the received information, makes the necessary decisions regarding sequential validation or parallelization, as well as transactions requiring a specific order. Transactions requiring a specific order are managed for conflicts by the network protocol before entering the network, and are then sent for validation with the issuance of a permit and addressing to the components specified in the permit.

The role of AVP-DS in the network is solely to add a capability, not to impose a requirement or interfere with existing mechanisms. This capability only adds the possibility of creating and expanding address-based parallel validation paths to the network and does not create any requirement for its use; it also does not create any change in the consensus algorithm, ledger structure, state transition logic, or the native validation rules of the network. All decisions regarding sequential or parallel validation, path determination, conflict management, and permit issuance are made exclusively within the framework of the policies and rules of the network protocol, and AVP-DS has no interference in these mechanisms. In other words, AVP-DS is an optional and activatable platform that, if the network protocol decides, places the existing processing capacity and new capacities at the disposal of parallel validation paths.

### 3. Addressing Based on Existing and Added Capacity to the Network

One of the important goals of the AVP-DS capability is to provide parallel validation paths using addressing and determining the validation path in real time and in the form of a permit for each transaction by the network protocol.

This mechanism is not limited solely to the capacity existing at the time of launching the capability; rather, this capability provides the possibility of utilizing new capacities that are added to the network in the future, through organization into new parallel processing paths.

In this approach, the network protocol, using the addressing mechanism and based on usable capacity and the defined rules of the network, determines the minimum and maximum permitted validation paths for various types of transactions. When new processing capacities are added to the network, the network protocol, by addressing transactions and determining the validation path of each transaction from the moment of entry into the network until registration in the ledger in the form of permit issuance, uses the added capacity to confirm transactions.

In this way, the AVP-DS capability, with the aim of providing the possibility of gradual expansion of new parallel validation paths, increases the network's transaction confirmation capacity in proportion to the increase in the input of hardware capacity added to the network and the increase in parallel validation paths; in such a way that with the request for transactions to enter the network, new parallel validation paths are added and the volume of confirmed transactions in the network increases.

These transaction confirmation capacities include the use of the current and available hardware capacities of the network in the first stage and the capacities added in subsequent stages to the network.

In this framework, existing capacities and newly added capacities are used with organization for transaction confirmation and provide the basis for effective distribution of processing load based on addressing. The number of active paths is determined dynamically and in proportion to the increase in incoming new transactions to the network, based on the permit issued by the network protocol and in real time.

Adding parallel paths increases the input validation capacity to the network and consequently raises the number of confirmed and finalized transactions, without increasing the base TPS of the network or the TPS of the network's execution engine. This increase results from the distribution of incoming transactions among parallel validation paths and the effective use of existing capacity or capacity added in the future. The degree of utilization of the new capacity depends on factors such as the number of incoming transactions, the maximum permitted validation paths that can be created based on the network's existing hardware capacity, the conflict management capacity for sending incoming transactions to parallel validation paths, and the limitations existing under the network protocol.

The goal of this capability is to add parallel validation paths in proportion to the rate of incoming transaction requests to the network, so that the basis for effective use of existing capacity or capacity added in the future to the network is provided; this goal is realized based on addressing and separate determination of the validation path of each transaction in the network and based on the permit of the network protocol.

### 4. Preserving the Current Mechanisms of the Network

The AVP-DS capability, with the aim of improving and organizing validation paths and effectively using the current capacity of the network, is designed based on the important principle of separating the decision layer from the execution layer. This capability does not create any change in initial validation, transaction execution engines, state transition, consensus, block production, finalization, or registration of results in the network ledger.

The AVP-DS capability is presented with the aim of organizing and expanding parallel validation paths and within the framework of the native mechanisms of the network. Therefore, changes in validation paths, the manner of using new capacity, or the allocation of transactions are always carried out in line with the rules and under the supervision of the network protocol, and consequently do not undermine the correctness of processing or the requirements for transaction finalization.

In this approach, the network protocol is the authority for issuing the necessary permits and determining the instructions for routing transactions within the same permit for organizing parallel validation paths.
___
___
# Conflict Management in Parallel Execution with Network Support of the AVP-DS Capability

The continuous growth of the blockchain ecosystem, the increase in transaction volume, the expansion of active accounts, and the development of smart contracts and on-chain applications have transformed blockchain networks into one of the world's most important financial and digital infrastructures. The continuity of innovations and the expansion of this technology's applications further highlights the role of blockchain networks in shaping the future of the global financial system.

Current blockchain network architectures have demonstrated remarkable stability and performance; however, the growth in demand and the increase in operational volume — particularly in high-traffic networks — have placed increasing pressure on the validation and execution capacity for transactions.

The continuation of these mechanisms, without leveraging innovative solutions, will in the long term increase the gap between the network's operational capacity and the volume of incoming requests.

In contrast, the development and deployment of new architectures makes it possible to expand the validation and execution capacity for transactions in proportion to the network's demand.


The long-term evolution of networks — including support for parallel validation and execution of transactions, and increasing the number of confirmed transactions in proportion to the growth of incoming requests — requires a novel mechanism in the admission system, validation, and other network components.

This capability must enable the dynamic expansion of validation lanes, without requiring changes to the network's validation and consensus protocols.


Parallel validation, aimed at increasing confirmed transactions, and horizontal scaling of networks (adding parallel validation lanes) as opposed to vertical scaling (increasing the speed of each validation lane), have become one of the most important practical research directions in blockchain scalability.

Existing approaches in this field — including optimistic execution, dependency analysis, speculative execution, locking mechanisms, access-list-based scheduling, and object-oriented execution — attempt to enable parallel execution and increase the network's throughput by identifying, preventing, or managing transaction conflicts.

As the number of concurrently executed transactions increases, so does the likelihood of their simultaneous access to shared data and states. Therefore, conflict management is one of the determining factors in the productivity gained from parallelization. The higher the cost of identifying and resolving conflicts, the more of the capacity gained from adding parallel lanes will be consumed by managing these conflicts.

### Why Does Conflict Limit Horizontal Scaling?

The relationship between horizontal scaling and conflict management can be explained as follows:

1. Horizontal scaling means increasing parallel execution capacity by adding more validation lanes.
2. As the number of lanes increases, the possibility of executing more transactions concurrently is provided.
3. As concurrent transactions increase, so does the likelihood of multiple transactions accessing shared states and data.
4. In the event of a conflict, the network must, in order to preserve the correctness of the final state, respect the execution order of related transactions. Depending on the conflict management mechanism, this may lead to waiting, temporary suspension, rescheduling, re-execution, or rollback of part of the operations.
5. Therefore, if conflict management is not efficient, the cost of handling conflicts can eliminate a significant portion of the capacity gained from adding parallel lanes.

Hence, conflict management is one of the important bottlenecks in the effective exploitation of horizontal scaling.

With network support of the AVP-DS capability, this very bottleneck is targeted: by predicting conflicts before the transaction enters the network, determining the validation path, and managing the order of related transactions, the cost arising from conflict is reduced.

Today, the use of a fixed and pre-determined validation path in the network is no longer sufficient to respond to the volume and diversity of incoming requests, and leads to execution bottlenecks, increased queue lengths, unbalanced load distribution, and reduced network productivity.

Under such conditions, as incoming requests increase, the network is no longer able to validate all requests, because the validation capacity — due to the limited number of validation paths — remains limited.

The AVP-DS Solution

Level One — Prediction and Prevention of Conflict, Before the Transaction Enters the Network: The Network Protocol, upon receiving the transaction submission request from the wallet, reviews the network state and related transactions, and by issuing the Execution Permit, determines the validation path, responsible components, and appropriate conflict management policy for each transaction. At this stage, in addition to determining the path, the Network Protocol also specifies the order of handling related transactions, so as to prevent the concurrent execution of incompatible operations and, consequently, the creation of conflict.

Level Two — Conflict Management After the Transaction Enters the Network: If one of the execution components, during validation or execution, identifies a conflict or exceptional condition, it first verifies and reviews the Execution Permit and the completed stages, and then sends the relevant report to the Network Protocol and waits for a response. Decision-making regarding how to manage the conflict and continue the process rests exclusively with the Network Protocol, and none of the execution components are permitted to independently decide on how to handle the identified conflict.

In this manner, with network support of the AVP-DS capability, conflict management transforms from a purely reactive mechanism into a two-level process: prevention before the transaction enters the network, and controlled management of identified cases after its entry. The goal of this approach is to reduce the need for rollback and re-execution of transactions and to increase the productivity gained from horizontal scaling.


Hence, with network support of the AVP-DS capability, a fundamentally different and innovative approach is adopted for achieving network growth — in the direction of increasing transaction validation. The most important feature of this approach is the separation of the Decision Layer from the Execution Layer.


The parallelization approach, by leveraging the existing capacity and current components of the network — creates parallel validation lanes dynamically and based on the volume of incoming transactions — and acts in accordance with the priorities, rules, and required difficulty level for validation, on a per-transaction basis.

This approach moves the starting point of transaction management from the stage after the transaction enters the network to the stage of the transaction submission request in the wallet and before its final signing. At this stage, the wallet sends the information required for admission and initial assessment of the request to the Network Protocol, and the Network Protocol, after review, issues the Execution Permit appropriate to that transaction.

### Next Priority: Horizontal Scaling of the Network

Horizontal scaling of the network becomes possible through the dynamic formation of parallel validation lanes in proportion to the increase in incoming requests. The Network Protocol, using the existing hardware capacity and the capacities that will be added to the network in the future, dynamically determines the number and composition of required lanes.

This process is carried out based on conflict management, appropriate path selection, and designation of validation components on a per-transaction basis, so that the network's parallel capacity expands according to demand and available resources.

Difference from Conventional Networks

In many conventional architectures, parallel execution capacity depends on a pre-defined execution structure and resources, and changing the composition of execution paths usually requires architectural or configuration changes.

With network support of the AVP-DS capability, the network — in a different manner — forms validation lanes as dynamic software paths, using existing components or current capacity and under the management of the Network Protocol. The Execution Permit determines the path and components required for each transaction, and the Network Protocol, based on the volume of requests and available resources, provides the possibility of forming and allocating more lanes.

Whenever new hardware capacity is added to the network, the Network Protocol, using the addressing mechanism and the Execution Permit, organizes and employs that new capacity within validation paths.

Therefore, the number and composition of validation lanes, with network support of the AVP-DS capability, are not limited to a fixed and pre-determined structure, but can be expanded dynamically and in proportion to the network's resource capacity.

### The Central Role of the Execution Permit in Creating Parallel Validation Lanes

With network support of the AVP-DS capability, parallel validation lanes are formed as dynamic software paths on a per-transaction basis, not as fixed and pre-determined hardware paths.

The Execution Permit is the basis for creating, allocating, and organizing parallel validation lanes on a per-transaction basis. The Network Protocol, by reviewing the conditions, the number of incoming transaction requests, and the minimum validation difficulty level required under network rules, determines — through the issuance of the Execution Permit — the roadmap and dedicated validation path of each transaction.

This path includes the designation of initial validation nodes, the least-loaded execution engine from among the parallel execution engines of a domain, and other components required to complete the validation of a transaction — from the moment the transaction submission request is sent by the wallet to the Network Protocol until the monitoring of the expected outcome and the registration of the final validation result in the network ledger.

Accordingly, parallel validation lanes are formed and organized dynamically, not as public and fixed paths for the entire network, but in accordance with the issued Execution Permits and on a per-transaction basis.

The designation of the validation roadmap in the Execution Permit, on a per-transaction basis, means that the transaction — in accordance with the designated components — after passing through each validation stage, is directed along its dedicated path in the Execution Permit to the next designated execution component.

In this manner, the parallel validation lane for each transaction is formed through the selection and logical connection of the required network components within a specific execution path. These paths are formed using the existing hardware capacity and the capacities that will be added to the network in the future, in a software manner and under the management of the Network Protocol on a per-transaction basis, and are allocated through the issuance of the Execution Permit.

Therefore, the Execution Permit is not merely a routing instruction; it is the Network Protocol's primary mechanism for forming, designating, and dynamically allocating parallel validation lanes on a per-transaction basis in the network.


With network support of the AVP-DS capability, the Network Protocol is the authority for decision-making and lifecycle management of the transaction. The Network Protocol, upon receiving the transaction submission request from the wallet — containing the information required under the rules of the Network Protocol, before signing and before the transaction enters the network — and upon receiving the required information from the network (including real-time load monitoring, the number of transactions under validation, and other required information), makes the decisions regarding admission of the request, validation path, selection of relevant components, execution domain, the least-loaded execution engine from the designated domain, and conflict management policy, and records them in the Execution Permit.

After receiving the Execution Permit, the wallet grants the user permission to sign the transaction, and then sends the transaction — along with the Execution Permit and the per-permit encryption key — to the initial validation nodes designated in the Execution Permit.

The transaction, in accordance with the stages and components designated in the Execution Permit, after passing through each validation stage, is directed along its dedicated path to the next designated execution component.

The members designated in each Execution Permit are not permitted, at any stage of validation, to make independent decisions; all stages must be performed exactly in accordance with the issued Execution Permit.

### With network support of the AVP-DS capability, the Network Protocol assumes the following responsibilities:

- Receiving the transaction submission request, including the information required to review the request, from the wallet, in accordance with the rules of the Network Protocol
- Analyzing the received information, including the sender's address, the receiver's address, the asset type, the access list, and other metadata required for issuing the Execution Permit
- Applying admission policies and checking Sender Consistency, using network state information and analytical reports of previous conflicts
- Reviewing transactions under validation and related transactions, in order to determine the order of handling them and to prevent the concurrent execution of incompatible operations
- Dynamically selecting validation nodes for each transaction, based on network policies and the minimum permitted difficulty level under protocol rules
- Dynamically forming the validation lane of each transaction, through the selection and designation of a path among validation nodes, execution domain, execution engine, and other required components — up to the monitoring of behavior and expected outcome and the registration of the final result in the ledger
- Designating the execution domain and classifying transactions, including TRX, USDT, NFT, and other operation types
- Selecting the least-loaded execution engine of a domain, based on monitoring the load of execution engines at the time of issuing the Execution Permit
- Designating the conflict management policy on a per-transaction basis, at two levels: prevention before the signed transaction enters the network, and management of conflict or exceptional condition after the signed transaction enters the network
- Issuing the Execution Permit, including the information required for validation, the designated path and components, addressing, routing, transaction direction, conflict management policy, and other instructions necessary to complete the transaction lifecycle
- Encrypting the Execution Permit with a per-permit encryption key, storing the encrypted copy in the Provisional State under the control and supervision of the Network Protocol, and sending a copy of the Execution Permit along with the corresponding per-permit encryption key to the requesting wallet, in order to provide the possibility of verification in the network

The responsibility of the Network Protocol begins upon receiving the transaction submission request from the wallet and continues until the final status of the transaction is determined — that is, the review of the behavior or final outcome and the registration of the transaction in the network ledger.

With network support of the AVP-DS capability, the Network Protocol is responsible for all decisions regarding the designation of the validation roadmap, addressing, dynamic selection of nodes, domain selection, selection of the least-loaded engine from among the parallel engines of a domain, and management of exceptions and conflicts if identified — throughout the entire transaction lifecycle.

### One of the Fundamental Innovations of the AVP-DS Capability: Execution Permit–Based Conflict Management at Two Levels

- Level One: Prediction and prevention of conflict, before the signed transaction enters the network.
- Level Two: Identification and management of conflicts and exceptional conditions, after the transaction enters the network.

In many conventional architectures, a significant portion of conflict management is performed after parallel execution has begun and dependencies or actual collisions have been identified. This process may require rescheduling, building a dependency graph, waiting, re-execution, or the use of locking mechanisms.

With network support of the AVP-DS capability, a different approach is adopted: transaction management begins from the stage of the transaction submission request in the wallet. At this stage, before the final signing of the transaction, the transaction submission request, including the required information, is sent to the Network Protocol so that the protocol can review the received request and, after receiving the required information from network components, make the decisions regarding admission, validation path, addressing, routing, execution domain, execution engine, and conflict management policy.

All decisions related to validation — on a per-transaction basis, including the designation of the roadmap, the designation of relevant components, routing, and addressing — from the moment of the transaction submission request and before the transaction is sent to the network, up to the monitoring of the expected outcome and the registration of the final result in the network ledger, are recorded in the Execution Permit and, along with the transaction, are communicated to the relevant components — and not to the entire validation capacity of the network.

As a result, this innovation moves conflict management from the stage after the transaction enters the network (in conventional networks) to before the transaction enters the network — and to the moment of the transaction submission request in the wallet.

### Conflict Management

With network support of the AVP-DS capability, conflict management is part of the Network Protocol's decision-making process and is performed in two stages:

- Prediction and prevention of potential conflicts, at the time of issuing the Execution Permit and before the transaction enters the network
- Identification of conflicts or exceptional conditions by the execution components designated in the Execution Permit, after the transaction enters the network

Stage One — Prediction and Prevention of Conflict, Before the Transaction Enters the Network

With network support of AVP-DS, the Network Protocol, before issuing the Execution Permit and before the signed transaction enters the network, reviews the information of the submission request sent from the wallet against the real-time network state, the transactions under validation, and the analytical information from previous conflicts.

Based on this review, the Network Protocol assesses the likelihood of dependency or conflict among transactions and takes appropriate preventive measures. These measures may include designating a compatible validation path, selecting responsible components, determining the order of handling related transactions, and recording the appropriate conflict management policy in the Execution Permit.

In this manner, the Network Protocol, for each transaction, before its entry into the validation and execution process, designates the roadmap and the necessary instructions. This process, using the request information, the network state, and the experience gained from previous conflicts, provides the possibility of reducing the likelihood of recurrence of similar conflicts.

Stage Two — Conflict Management After the Transaction Enters the Network

At this level, whenever one of the execution components related to the validation and execution of the transaction — for example, the execution engine — identifies a conflict or exceptional condition during validation, the following actions are taken:

- Verification of the Execution Permit and review of the validation stages. The component that has identified the conflict must, as its first action, verify the transaction's Execution Permit and review the completed validation stages. This review is carried out with the aim of ensuring the validity of the Execution Permit, the conformity of the transaction with the path designated by the Network Protocol, and the correctness of the performance of the previously designated components. In this manner, it is determined whether the validation stages have been correctly performed in accordance with the instructions of the Execution Permit and in accordance with the roadmap designated by the Network Protocol.
- Reporting to the Network Protocol and waiting to receive a decision. After completing the review, the component identifying the conflict prepares a report containing the conflict information, the result of the Execution Permit verification, and the results of the review of the validation stages, and sends it to the Network Protocol. Regardless of the outcome of the review, the relevant component must send the report to the Network Protocol and wait until it receives a response and instructions.

Decision-making regarding how to manage the conflict and continue the process rests exclusively with the Network Protocol. None of the execution components are permitted to independently, and outside the instructions of the Network Protocol, change the validation path or the manner of handling the conflict.

The Network Protocol, based on the received report and the current state of the transaction, issues the necessary instructions for continuing the process. These instructions may include actions such as the following:

- Continuing validation or execution from the specified stage
- Re-executing the transaction in the execution engine that identified the conflict
- Issuing a new Execution Permit and resending the transaction to new validation components, if a change of path, addressing, or composition of execution components is needed
- Or any other action that the Network Protocol deems necessary under its rules and policies

All network components are required to act in accordance with the received response and the instructions issued by the Network Protocol.

Prevention of Recurrence of Identified Conflicts. The Network Protocol, for each identified conflict or exceptional condition, prepares an analytical report containing the manner of identification, the cause, the handling method, and the final outcome, and uses these reports to improve the policies for transaction admission, scheduling, selection of validation nodes, selection of the execution domain, selection of the execution engine, and other policies related to the issuance of the Execution Permit — for the purpose of analyzing and preventing the recurrence of conflict.

In this manner, the information obtained from past conflicts is used in the subsequent decision-making of the Network Protocol, so that the recurrence of similar conflicts in the validation of future transactions — from the request stage — is predicted and prevented.

### Foundations of the Effectiveness of Conflict Management in the AVP-DS Capability

Three Fundamental Pillars

With network support of the AVP-DS capability, conflict management rests on three fundamental pillars; each of these three pillars plays a determining role in its effectiveness and correctness:

- Separation of the Decision Layer from the Execution Layer
- Transfer of transaction management from after entry into the network to before its entry — in the wallet and before signing
- Addition of addressing and designation of the validation path of transactions with support of the AVP-DS capability

Why Do These Three Pillars Make Conflict Management Possible?

The answer lies in a fundamental point: conflict management in conventional architectures is performed after the occurrence of conflict, with reactive mechanisms — whereas these three pillars transfer conflict management to the stage before its occurrence.

- Separation of the Decision Layer from the Execution Layer enables the Network Protocol, before any execution decision, to designate the path and responsible components.
- Transfer of transaction management to before entry into the network enables the Network Protocol, before the signing of the transaction and before its submission, to be aware of the existence of related or under-confirmation transactions.
- Addressing and designation of the validation path enables the Network Protocol, for related transactions, to designate identical or compatible paths and to prevent the collision of paths.

The result of combining these three pillars is the provision of the possibility of proactive conflict management and the reduction of the cost of handling conflicts at execution time. This can increase the productivity gained from adding parallel validation lanes and provide the ground for horizontal scaling of the network.

Two Assumptions with the Highest Conflict Rate

To demonstrate the effectiveness of these three pillars, two assumptions of conflict management that produce the highest conflict rate are examined:

Example 1 — Related Transactions from One Account or to One Account

Suppose account A has a transaction under execution in the network. At the same time:

- Account A sends another transaction submission request to the Network Protocol; or
- Account B presents a transaction submission request that is related to account A.

Under these conditions, the Network Protocol, being aware of the existence of a transaction under confirmation related to account A, when issuing the Execution Permit for the new requests, designates a shared and coordinated path with the path of the transaction under execution. This path includes the initial validation nodes, the domain, and the parallel execution engine designated.

Therefore, the Execution Permits issued for these related transactions designate identical validation and execution components, and their roadmap — from the stage of receiving the transaction submission request to the registration of information in the network ledger — will be shared.

As a result, the related transactions, instead of being distributed among independent parallel lanes and execution engines, are executed in a shared and coordinated path. This approach prevents the creation of independent execution paths for transactions that are related to one another and provides the possibility of coordinated management of them.

With network support of the AVP-DS capability, the possibility of using parallel validation paths for independent transactions is preserved; while the Network Protocol, for related transactions, designates a shared and coordinated path. In this manner, parallelization for independent transactions and shared routing for related transactions become possible alongside each other.

The Network Protocol, as long as there are transaction submission requests related to account A or transactions under execution related to it, maintains the shared path for new related requests. After the completion of the execution of previous transactions and the absence of a related request or transaction under execution, the Network Protocol can, for subsequent requests, designate a new validation and execution path in accordance with the real-time conditions of the network.

Example 2 — High-Traffic Accounts (such as Exchanges)

Suppose the account of an exchange continuously receives from various accounts and sends to various accounts, and a large number of transaction submission requests to the destination of this account or from its origin are presented to the Network Protocol.

Under these conditions, the Network Protocol, using the information received before the signing of the transaction and its submission from the wallet, identifies the requests related to the exchange account. Then, when issuing the Execution Permit, for transactions that are related to each other's state or operations, it designates a shared and coordinated path including the initial validation nodes, the domain, and the parallel execution engine.

In this manner, the Execution Permits issued for the related transactions designate identical validation and execution components, and their roadmap — from the stage of receiving the transaction submission request to the registration of information in the network ledger — will be shared. This approach provides the possibility of coordinated management of transactions related to the exchange account and prevents the creation of independent execution paths for operations dependent on one another.

In contrast, transactions that, from the perspective of account states and execution operations, do not have effective dependency or relationship with one another, can be directed through independent Execution Permits to different parallel lanes, validation nodes, domains, and execution engines. Therefore, the high-traffic nature of an account by itself does not cause all transactions related to it to be confined to a single path; rather, the type of relationship and dependency of transactions will be the basis of the Network Protocol's decision for choosing a shared or parallel path.

The Network Protocol can also, considering the information received before the signing of the transaction, the real-time network state, execution records, and information obtainable from smart contracts, predict potential conflicts and, at the time of issuing the Execution Permit, designate the appropriate path for preventing and managing them.

Three Principles Governing This Approach

The examples presented demonstrate the Network Protocol's capability in predicting, preventing, and managing conflicts based on three fundamental principles:

1. Separation of the Decision Layer from the Execution Layer: The Network Protocol is the decision-making authority and is responsible for designating the path, selecting validation and execution components, and managing conflicts; while the execution components perform the designated tasks in accordance with the Execution Permit.
2. Managed Admission, instead of Unmanaged Admission: Transaction submission requests, before the signing and entry of the transaction into the network, are reviewed by the Network Protocol so that execution conditions, potential dependencies, and predictable conflicts are identified.
3. Dedicated Routing, Addressing, and Direction of Transactions: The Network Protocol, using the Execution Permit, designates the path and required components of each transaction on a dedicated basis. Accordingly, independent transactions can use parallel validation paths and different execution engines; while for related transactions, a shared and coordinated path is designated so that the possibility of coordinated execution and management of them is provided.

All of these processes are carried out under the supervision of the Network Protocol and through the Execution Permit mechanism, and none of the execution components independently have the authority to change the decisions and the designated path.

Conclusion

The prediction of conflicts from the stage of receiving the transaction submission request, alongside dedicated routing for independent transactions and shared and coordinated routing for related transactions, enables the Network Protocol to effectively reduce the conflict rate and manage it at a low level.

The reduction of the conflict rate prevents the waste of resources caused by unsuccessful and repeated executions and increases the network's capacity to confirm a larger number of independent transactions — through parallel paths.

As a result, with network support of the AVP-DS capability, the ground for continuous horizontal scaling and extensive scalability of the network is provided.

### The Execution Permit: The Validation Roadmap of Each Transaction

The most important innovation of AVP-DS is the separation of the Decision Layer from the Execution Layer and the use of the Execution Permit to designate and manage the validation path on a per-transaction basis.

With network support of the AVP-DS capability, the Network Protocol, instead of unmanaged admission of transactions, uses the Managed Admission mechanism. In this mechanism, before the signed transaction enters the network, the initial request is reviewed, and the Network Protocol, by issuing the Execution Permit, designates the validation path, addressing, routing, transaction direction, and responsible components.

These three fundamental principles — namely the separation of the Decision Layer from the Execution Layer, Managed Admission, and the dynamic formation of the validation path using the Execution Permit — provide the ground for predicting and managing conflicts and for more effective exploitation of parallel lanes.

All stages of the validation of a transaction — from the transaction submission request in the wallet to the monitoring of the expected outcome and the registration of the transaction in the ledger — are designated by the Network Protocol and recorded in the Execution Permit. This permit acts as the reference validation contract for the entire transaction lifecycle — from the moment of the transaction submission request by the wallet to the monitoring of the expected outcome and the registration of the validation result in the network ledger.


The Execution Permit is a software contract and the reference for the validation instructions of each transaction, issued by the Network Protocol. This permit includes the validation roadmap, addressing, routing, and direction of the transaction to the designated components of the network.

The Network Protocol, using the Execution Permit, forms the validation lane of each transaction dynamically and in a software manner. This lane is formed through the selection and designation of the combination of required network components, including initial validation nodes, execution domain, execution engine, and other relevant components.

The number and composition of validation lanes are determined based on the volume of incoming requests, the validation requirements, the policies of the Network Protocol, and the available execution resources. These resources may include the existing hardware capacity of the network and the capacities that will be added to the network in the future.

In this manner, the Network Protocol can, in proportion to demand and available resources, dynamically form parallel validation lanes and communicate the Execution Permit corresponding to each transaction to the designated components, along with the transaction.

The Execution Permit includes the following information and instructions:

- The identifier of the Execution Permit and its validity period
- The permitted signature algorithm
- The initial validation nodes selected
- The validation path and roadmap, including addressing, routing, and direction of the transaction to the relevant components
- The designated execution domain
- The least-loaded execution engine from among the parallel engines of a domain
- The order of handling or the necessary instructions for coordination with related transactions, if needed
- The conflict management policy and the instructions for handling exceptional conditions
- Other parameters and protocol information required to complete the validation process and the final registration of the transaction

After the issuance of the Execution Permit:

1. The wallet, based on the permit, sends the signed transaction, along with the Execution Permit and the per-permit encryption key, to the related initial validation nodes designated.
2. The initial validation nodes, as their first action, use the per-permit encryption key received from the wallet to decrypt the encrypted copy of the Execution Permit retained in the Provisional State, and then verify the permit received from the wallet against the decrypted copy, line by line. After completing the initial validation, they direct and send the transaction, together with the Execution Permit and the per-permit encryption key — without any new decision-making and solely based on the information in the Execution Permit — to the designated execution domain and execution engine.
3. The execution engine executes the transaction in accordance with the designated path and sends it to the next designated components.
4. All stages are performed in accordance with the roadmap designated in the Execution Permit, on a per-transaction basis and according to its designated components; and none of the components are permitted to make a decision or take an action independently and outside the instructions of the Execution Permit.
5. After monitoring and comparing the expected outcome or behavior with the result obtained from the validation, the transaction is registered in the network ledger.
6. In the event of an exception or conflict, the identifying component first re-verifies and reviews the Execution Permit and the completed stages, then sends a report to the Network Protocol and waits to receive a response.

All validation and routing stages of the transaction, from the moment of the issuance of the Execution Permit to the finalization of its status, are pre-determined in the Execution Permit, and all network components are required to act accordingly. All validation stages must be performed in accordance with the Execution Permit issued by the Network Protocol.

### The Fundamental Achievements of AVP-DS

With network support of the AVP-DS capability, three fundamental new capabilities are added to the network:

- Separation of the Decision Layer from the Execution Layer
- Replacement of Managed Admission in place of Unmanaged Admission
- Dynamic formation of validation lanes and designation of the roadmap, addressing, routing, and direction of each transaction based on the Execution Permit

These three capabilities are employed under the management of the Network Protocol and through the Execution Permit issuance mechanism, with the aim of reducing conflicts, increasing the productivity of parallel execution, and providing the possibility of horizontal scaling of the network.

As a result, the network can, using the existing execution capacities and the capacities added in the future, validate and confirm a larger number of incoming transactions in proportion to its resources and operational conditions.

In the event of new hardware capacities being added, the Network Protocol, through the addressing and routing mechanism, employs the new capacities for transaction validation. In this manner, the network's execution capacity can increase in proportion to the increase in incoming transaction requests.

### Conflict Management in Smart Contracts and Internal Calls

With network support of the AVP-DS capability, to request interaction with a smart contract, the user sends a transaction submission request from the wallet to the Network Protocol.

Upon receiving this request, to prevent conflicts, the Network Protocol collects the necessary data from the network, including the contract's recorded content (such as its code and state) and previous execution records.

If the Network Protocol determines based on this data that the transaction might internally call other contracts during execution, upon issuing the Execution Permit, it considers the entire possible internal call chain as part of the same transaction and, accordingly, issues the Execution Permit along with the per-permit encryption key.

All network components complete the validation stages of the main contract and the potentially invoked internal contracts based on the roadmap and path specified in the permit. Therefore, potential internal calls do not receive separate permits and do not follow separate paths; because their independent execution along different paths could lead to conflict in the shared state.

If the Network Protocol receives other transaction submission requests related to the same contracts or shared state, being aware of the transaction under confirmation, it determines a shared path coordinated with the path of the transaction being executed when issuing Execution Permits for the new requests, and then issues the new permit.

If, during the execution of the smart contract and within the internal contract call, changing the path for the invoked internal contract becomes unavoidable, this event is considered an exceptional condition. In this case, the component identifying the exception first re-verifies the Execution Permit and, after reviewing the validation stages, sends the report to the Network Protocol and waits for a decision. In this state, the Network Protocol can issue a new Execution Permit including the new validation path.

All network components are required to act in accordance with the response and instructions issued by the Network Protocol. No network component is permitted to make independent decisions or take actions outside the Network Protocol's instructions within the framework of the Execution Permit.

### Parallel Validation with Sequential Execution Simulation

Preserving transaction order is one of the pillars of security and correctness in blockchain networks. Respecting validation order helps maintain the integrity of account states, prevent conflicts, prevent double-spending, ensure predictability of network behavior, and enable accurate auditing.

As networks move toward parallel validation, preserving the logical order among dependent requests becomes even more important; because the simultaneous execution of related requests leads to conflicts and state inconsistency in the network, and increases validation cost.

The AVP-DS capability manages this issue by enforcing order through a shared path at the Admission Layer and using the Execution Permit mechanism.

As a result, transactions related to each account are executed along a single path and sequentially — similar to the behavior of a network with sequential execution, but at the level of that account.

Other transactions from other accounts are organized by the Network Protocol, using the Execution Permit, across other parallel software execution paths — in line with transaction validation and utilizing the full hardware capacity of the network.


1. Enforcing Order through a Shared Path at the Admission Layer

With network support of the AVP-DS capability, the order of requests is enforced not by suspending permit issuance until the validation of the transactions under validation related to an account is complete — including sends and receives, smart contract invocations, and interactions with a shared state (whether a shared contract such as a decentralized exchange, or a shared account such as a centralized exchange) — but through the designation of a shared path for the new transaction with the transactions under validation, by means of the Execution Permit and based on the information received from the wallets in the form of transaction submission requests to the network.

When an admission request is received from a source account, the Network Protocol reviews the execution state of previous requests and the received requests related to that same account. Accordingly, it issues the Execution Permit for the new request with the same roadmap, path, and components designated for the previous request under validation, or for the received requests related to that same account.

Therefore, the execution order of requests is preserved through the shared path, not by suspending permit issuance until the validation of the transactions under validation is complete.

As a result, an account cannot bypass the execution order of its previous requests by submitting a new request, changing the fee amount, or choosing a different path — because the path remains the same. This rule applies equally to individual transactions and Bundles.


2. Independence from Submission Type

The sequential relationship between requests from the same account is independent of their submission type:

- A new individual transaction cannot bypass the execution order of a previous request from the same account by choosing a different path.
- A new Bundle cannot bypass the execution order of a previous request from the same account by choosing a different path.
- The number of transactions within a Bundle or the fee amount alone does not grant it priority over a previous request from the same account.

Therefore, the execution order of requests is determined by their logical and temporal relationship at the account level, not by the apparent form of submission or the fee amount.


3. Defense Against Reordering and Front-Running

This mechanism creates a new defensive layer against attempts to reorder transactions. If an attacker attempts to enter their transaction into the network earlier than the target transaction, they cannot deliver it to the network through a different validation path; because the permits issued for transactions related to a shared state — such as the same liquidity pool in a shared contract (for example, a decentralized exchange) or the balance of a shared account (for example, a centralized exchange) — with network support of the AVP-DS capability, must all follow the same path and components as the previous transactions under validation, through the Execution Permit mechanism for addressing, routing, and direction.

Therefore, submission time or submission path cannot bypass the defined order — because the path remains identical.


4. Benefits of Preserving Order in AVP-DS

· Preserving State Integrity: Respecting the order of requests prevents inconsistent states and certain double-spend scenarios.
· Reduced Race Conditions and Reordering: Consecutive requests from the same account cannot enter the execution path without respecting the required order.
· Predictability: Network behavior becomes clearer and more predictable for users and applications.
· Easier Auditing: The sequential relationship of requests and their results can be reconstructed and verified.
· Safe Parallelization: By preserving the order of requests within each account, requests from independent accounts — in terms of state — can be validated and executed in parallel; while requests related to a shared state (such as a shared contract or a shared account) are directed in a coordinated manner, in accordance with the shared-path policy.


5. Relationship with Conflict Management

Sequential validation does not replace conflict management; it is complementary to it.

Sequential validation at the level of each account is carried out by simulating the behavior of sequential validation in conventional networks within a single validation lane. This approach prevents a significant portion of conflicts — including conflicts caused by the improper order of requests from an account — at the Admission Layer itself and before entering execution.


6. Simulating Sequential Validation for Each Account

The path designated for the transactions of each account, in terms of the order of handling, functions similarly to the sequential validation approach in conventional networks; with the difference that, with network support of the AVP-DS capability, this order is confined to the specific path of that same account, and independent accounts can be handled simultaneously in other parallel execution paths. Within this framework, transactions that access a shared state — such as the same liquidity pool in a shared contract or the balance of a shared account — are directed according to the shared-path policy, so that the order and coordination of related transactions are also preserved.


7. Foundational Principle

Execution Permit issuance must respect, for requests related to a shared state — such as the same liquidity pool in a shared contract or the balance of a shared account — the same roadmap, path, and components designated for the previous request related to that same shared state. A subsequent transaction or Bundle must become eligible for admission with the same path and components as its related predecessor request — not with a new path.

This principle ensures that the order of requests related to a shared state cannot be bypassed by creating a new request, changing the fee amount, changing the submission path, or reconstructing a previous transaction; while preserving the network's parallelization capacity for requests from independent accounts.

In this manner, with network support of the AVP-DS capability, order is preserved at the level of each account and each shared state, while parallelization expands at the network level. These two — order and parallelization — are not in opposition, but in mutual evolution: each account follows its own sequential path; independent accounts advance simultaneously along parallel paths. This is the very balance between security and scalability that AVP-DS realizes at the network level.
___
___
# Economic Impact and Incentive Model

### The Challenge of Conventional Networks

In many blockchain networks, increasing the number of nodes beyond a certain threshold does not necessarily lead to an increase in the network's execution capacity. In these networks, although more validators join the network, the transaction execution path remains limited to the fixed capacity of the network's validation and execution system.

As a result, as validators increase in conventional networks:

- Revenue from fees is distributed among a larger number of nodes.
- The network's operational capacity remains nearly constant, and only overhead costs are added to the network.
- The economic efficiency of each node gradually decreases.
- And increased demand typically leads to longer queues and higher fees, rather than an increase in actual execution capacity.

For this reason, in many networks, the growth in the number of nodes does not necessarily result in a proportional growth in the network's validation capacity.

### The Network's Different Approach with AVP-DS Capability Support

In conventional networks, adding new hardware — due to the atomic structure and dependency on a single shared validation lane — does not necessarily lead to an increase in throughput and merely creates redundant load or coordination overhead.

In contrast, with network support of the AVP-DS capability, absorbing new initial validation nodes and execution engines means adding parallel validation lanes and expanding actual execution capacity. The Network Protocol, utilizing the addressing mechanism and issuing Execution Permits, organizes new hardware into parallel validation lanes (including initial validation nodes and execution engines). The direct result of this approach is an increase in admission capacity for incoming transactions, the ability to respond to a higher volume of requests without creating long queues, and an increase in the number of confirmed transactions; without the need for any changes to native consensus, the account model, or the network's ledger structure.

### Positive Economic Feedback Loop

Network support of the AVP-DS capability enables the creation of a positive economic feedback loop. This loop operates as follows:

New hardware, including nodes and execution engines, joins the network. Then, the Network Protocol, utilizing the AVP-DS capability, organizes the new hardware capacity into parallel validation lanes via Execution Permits. As a result, total admission and validation capacity increases.

In response to an increase in incoming transaction requests to the network, the Network Protocol creates and activates more parallel validation lanes — including initial validation nodes and execution engines — in a software-driven and dynamic manner. As the number of parallel validation lanes increases, more transactions enter the validation and execution cycle. This leads to an increase in the number of confirmed transactions in the network. An increase in confirmed transactions means collecting more fees and increasing the network's total revenue.

Revenue is not merely a function of the number of nodes; rather, it is a function of the network's actual execution capacity, and the more transactions the network executes, the total revenue and the distributable revenue among participating validators increase. Increased revenue creates greater incentive to invest in network infrastructure and for new hardware to join, and the cycle repeats.

The stability of this cycle depends on the existence of real demand for incoming transactions and appropriate Network Protocol policies for developing the network's execution resources — through absorbing new hardware, organizing and utilizing the absorbed components via Execution Permits, and resolving bottlenecks.

### Conceptual Example and Multi-fold Growth Analysis

Suppose a network has 10,000 validation nodes, one execution engine, and a base execution capacity of approximately 1,000 transactions per second (TPS). Now suppose the number of nodes increases to 20,000, and no execution engine is added.

In conventional networks, with an increase in the number of nodes, typically:

- The operational execution capacity remains nearly constant.
- Coordination overhead and latency increase.
- Fees and revenue are divided among a larger number of nodes, and as a result, the economic efficiency of each node gradually decreases.

In contrast, with network support of the AVP-DS capability, adding new hardware capacities to the network — such as initial validation nodes or execution engines — is carried out within the framework of the Network Protocol's policies, and through the issuance of Execution Permits, these capacities are organized into parallel validation lanes. This approach, provided that other network components grow proportionally, bottlenecks are resolved, and incoming transaction demand increases proportionally, leads to a multi-fold growth in validation capacity and, ultimately, an increase in the network's throughput.

In the above example, with the numerical increase of network nodes to 20,000, suppose the Network Protocol, during increased incoming transaction demand, facilitates the formation of parallel validation lanes consisting of, for instance, 200 nodes along with one execution engine, and identifies independent transactions and distributes them among the newly formed lanes based on Execution Permits.

Under this assumption, the number of parallel validation lanes — including initial validators and execution engines — can be formed in software up to 100 lanes. The Network Protocol, using the Execution Permit mechanism and based on receiving the required information upon receiving the transaction submission request, identifies independent transactions and routes and validates them in the new lanes. In this case, theoretically, the network's throughput before transactions enter consensus increases significantly and effectively.

Throughput does not increase merely by adding initial validators and execution engines; after initial validation, each transaction is directed according to the Execution Permit to the designated execution domain and the least-loaded execution engine in that domain. Adding and scaling parallel execution engines across different domains (software-wise or via execution capacities compatible with Network Protocol policies) allows the network to increase parallel execution capacity proportional to the execution load, by separating independent state from shared state by the Network Protocol through receiving transaction information in the form of transaction submission requests from the wallet and organizing transactions via routing and component designation using the Execution Permit mechanism.

For a better understanding, one only needs to look at the number of reverted transactions (Reverted) based on the mandatory mechanism of Atomicity in cryptocurrency networks.

A large portion of networks' bandwidth is spent on dealing with reverted transactions, resending them, and consecutive reverts.

This is while, with network support of the AVP-DS capability, a large portion of these transactions cannot pass the filter of the "transaction submission request" stage due to the lack of required information. Additionally, for other transactions, the Network Protocol uses the "Execution Permit" mechanism to determine the best validation path in order to prevent reverts, conflicts, or potential exceptions.

This process leads to the cleansing of incoming transactions to the network and the full dedication of bandwidth to healthy transactions.

This example is presented solely to demonstrate the potential for multi-fold growth in parallel validation and execution layers and does not mean a guaranteed fixed multiplier in TPS or the network's final efficiency; because ultimately, the final recording capacity of transactions in the network ledger still depends on the power of initial validation nodes, execution engines, bandwidth, Network Protocol policies, and block and consensus capacity limitations.

### Passing the Consensus Layer Bottleneck Based on the AVP-DS Capability and the Principle of "Separating Independent State from Shared State"

In the practical realization of this potential, several key pillars operate together; with the explanation that the final recording capacity in the ledger remains subject to the capacity of the consensus layer and network blocks, and AVP-DS, by increasing efficiency and reducing waste, allocates a larger portion of this capacity to healthy transactions:

1. Increasing and Grouping Initial Validation Nodes in Parallel Lanes
By separating the decision-making layer from the execution layer and issuing Execution Permits by the Network Protocol, initial validation nodes are organized into parallel groups and the initial load is distributed among them; without transactions being sent to the entire network capacity or a public layer.

2. Horizontal Network Expansion by Increasing Parallel Execution Engines
The Network Protocol, with real-time load monitoring and based on Execution Permits, directs transactions to the appropriate domain and the least-loaded execution engine. In case of increased demand and the need for higher execution capacity, based on the AVP-DS capability, the possibility of absorbing and utilizing new parallel execution engines is always available.
As soon as new hardware is absorbed or added — for example, a new execution engine in a domain — the Network Protocol, using the Execution Permit mechanism and by addressing transactions, organizes this hardware into parallel validation lanes and directs new transactions (considering the real-time load) to this fresh capacity, so that this capacity is utilized for executing transactions and increasing the network's validation capacity.

3. Reducing and Purposefully Passing the Consensus Bottleneck via the Principle of Separating "Independent State from Shared State"
The biggest potential limitation against a network's multi-fold validation growth is the finalization and consensus stage; because at this stage, parallel paths must reach a coherent and final network state. With network support of the AVP-DS capability, the pressure of this limitation is significantly reduced through the separation of independent state from shared state, as well as the prevention of resource waste:

- Transactions that operate on independent states (such as accounts or non-overlapping resources that have no state or operational dependency on each other) can proceed without global locking and without causing interference in parallel paths, and their concurrency is achieved with minimal friction.
- Transactions that depend on a shared state or shared root (such as a high-traffic account like an exchange, a liquidity pool in a smart contract, or accounts related to a shared root) are identified before entering the network and at the time of issuing the Execution Permit, and are placed by the Network Protocol in a shared and coordinated path.

4. Drastically Reducing Reverted Transactions and Saving Bandwidth
In cryptocurrency networks, the mandatory mechanism of Atomicity requires that if a transaction cannot be completed for any reason (conflict, lack of resources, logical error, or data defect), its entire operation is reverted. One only needs to look at the statistics of reverted transactions to realize that a large portion of networks' bandwidth is spent on dealing with these failed transactions, resending them, and repeated attempts at re-execution.

With network support of the AVP-DS capability, this defective cycle is heavily curbed:

- Admission Filter: A large portion of incomplete, lacking-required-information, or spam transactions are filtered and rejected by the Network Protocol at the very stage of "transaction submission request" and before entering the network; thus, they do not occupy execution and consensus resources at all.
- Proactive Conflict Prevention: For valid transactions, the Network Protocol uses the "Execution Permit" mechanism to determine the best validation path. This intelligent routing (based on the separation of states) does not allow transactions to face conflicts in the lower layers and lead to reverts.

This intelligent separation and filtering drastically reduces simultaneous conflicts, costly returns (Reverts), unnecessary repetitions, and invalid transactions before reaching the finalization stage. As a result, network bandwidth, instead of being wasted on reverted transactions, is fully dedicated to healthy transactions. The consensus layer, instead of wasting power to resolve clashes caused by unregulated parallelization, faces a more orderly, refined, and compatible stream of transactions; at the same time, the network's native consensus is preserved, and in the future horizon, networks can also evolve their consensus and finalization mechanisms in proportion to the growth of parallel capacities.

### Conclusion

In most networks (including TRON), consensus means agreement on a single sequence of blocks. Even if validation and execution become fully parallel, the output must be recorded in blocks with limited capacity (size, resources/gas, block time) and a total order. Therefore, the actual TPS ceiling is determined by block capacity and consensus time, and the AVP-DS capability alone does not remove it.

What network support of the AVP-DS capability actually provides with the current mechanism regarding consensus bottleneck management is:

- Reducing Waste: Conflicting, reverted (Reverted), and invalid transactions are filtered before entering the network through the "transaction submission request" mechanism. Also, for authorized transactions, correct routing is performed through the "Execution Permit" mechanism and the prevention of potential exceptions and conflicts. As a result, blocks contain a larger share of healthy transactions, the efficiency of block capacity increases (not the raw block capacity itself), and consensus in the network is effectively optimized.
- Batch Preparation: Since dependencies and paths are predetermined, the block producer can arrange transactions more orderly without re-execution or redundant conflict checking.
- Consensus Evolution Groundwork: If the network upgrades block capacity or the consensus mechanism in the future, the parallel and separated output is already prepared.

Since the validation output is pre-separated into independent groups with support of the AVP-DS capability, networks can, in the future, if they wish, employ these groups in parallel consensus and finalization mechanisms (such as multi-block or committee models); this decision is entirely at the discretion of the Network Protocol, and the AVP-DS capability does not mandate it.
___
___
# Key Features and Mechanisms of the Network After Support of the AVP-DS Capability

### « Provisional State »

The Concept of Provisional State in Blockchain

In blockchain, Provisional State is a temporary storage space and a logical layer that sits between the stage of initial information admission and the final registration of transactions in the ledger.

The purpose of this temporary storage space is the secure and orderly management of data awaiting finalization — without violating the principles of finality and the integrity of the ledger.

With network support of the AVP-DS capability, the Network Protocol uses the Provisional State layer to store and retain the Execution Permit — before the transaction is registered in the network ledger.

After issuing the Execution Permit, the Network Protocol encrypts it with a per-permit encryption key and retains the encrypted copy in the Provisional State for verification purposes. The designated initial validation nodes, upon receiving the transaction along with the Execution Permit and the per-permit encryption key, are required to decrypt the copy stored in the Provisional State using the received per-permit encryption key, and to verify the authenticity and conformity of the received permit, line by line. After successful verification and completion of the initial validation process, they direct the transaction — along with the Execution Permit and the per-permit encryption key — to the next components, in accordance with the roadmap specified in the Execution Permit.

Other designated components, in the continuation of the validation process, upon encountering a conflict or exceptional condition and requiring re-verification of the permit, use the per-permit encryption key that they have received — along with the transaction and the Execution Permit — from the previously designated component in the permit, to re-decrypt the copy stored in the Provisional State and re-verify the permit.

The retention of the Execution Permit in the Provisional State is temporary, and its lifecycle depends on the status of the related transaction. Accordingly, the removal of the temporary copy of the Execution Permit and its per-permit encryption key is achieved in two ways:

- In the case where the validation process of a transaction results in the registration of an outcome in the network ledger: Regardless of the outcome obtained (successful or unsuccessful), the transaction, along with the Execution Permit, is registered in the final network ledger; then, the encrypted copy of the relevant Execution Permit in the Provisional State and the per-permit encryption key specific to that permit — which was accompanying the transaction — are also removed.
- In the case where the validation process does not result in the registration of an outcome in the network ledger: If the transaction in question is not sent to the network within the specified deadline, or if the transaction is rejected during validation in such a way that its final outcome is not registered in the ledger (such as the rejection of the transaction at the initial validation stage), or after the expiration of the time deadline specified by the Network Protocol, the Execution Permit is removed from the Provisional State, and the per-permit encryption key specific to that permit is simultaneously removed from the operational cycle.

In this manner, the Provisional State plays the role of a temporary and conditional space for supporting pre-finalization verification — without temporary data entering the main ledger or violating the principles of finality and the integrity of the ledger.

### Encryption of the Execution Permit in the Provisional State

To prevent misuse of the information contained within the Execution Permit and to enhance network security against attacks such as Front-Running and Sandwich Attacks, the Network Protocol uses an encryption mechanism for storing Execution Permits in the Provisional State, as follows:

First, simultaneously with the issuance of each Execution Permit, the Network Protocol generates a unique encryption key specific to that permit, and uses it to encrypt the issued Execution Permit.

It then stores the encrypted copy of the Execution Permit — alone and without retaining the encryption key alongside it — in the Provisional State. At the same time, it sends the unencrypted copy of the same Execution Permit, along with the per-permit encryption key specific to that permit, to the requesting wallet.

After signing the transaction, the wallet sends the signed transaction, along with the Execution Permit and the corresponding per-permit encryption key, to the initial validation nodes designated in that same permit.

The nodes designated in the Execution Permit, upon receiving the transaction along with the Execution Permit and the corresponding per-permit encryption key, use the same per-permit encryption key received from the wallet to access the Provisional State and decrypt the Execution Permit related to the transaction stored therein. They then verify the permit received from the wallet against the Execution Permit stored in the Provisional State, line by line.

After successful verification and completion of initial validation, they direct and send the transaction, together with the Execution Permit and the per-permit encryption key — without any new decision-making and solely based on the information in the Execution Permit — to the designated execution domain and execution engine.

Security advantages of this mechanism:

- No early access: Although the nodes have access to the Provisional State space, they cannot decrypt the permit related to themselves, or view its contents, before receiving the signed transaction along with the Execution Permit and the per-permit encryption key from the wallet.
- Simultaneity of decryption with transaction entry: The per-permit encryption key becomes available to the designated nodes only when the signed transaction, along with the Execution Permit and the per-permit encryption key, arrives at the initial validation nodes designated in that same permit. As a result, the contents of the permit become accessible only after the signed transaction has entered the network, and the time window between viewing the permit's contents and executing the transaction becomes so small and limited that it deprives an attacker of the possibility of carrying out an effective attack.
- Restricted access to designated nodes and components: Only the nodes and components designated in the Execution Permit — and only after receiving the transaction along with the Execution Permit and the per-permit encryption key — can access the Provisional State and decrypt and view the contents of the relevant Execution Permit using the received per-permit encryption key.

Other network components that have access to the Provisional State cannot decrypt or, consequently, view the contents of the permits, due to the lack of the per-permit encryption key.

### Monitoring Expected Behavior and Outcome

With network support of the AVP-DS capability, the transaction lifecycle transforms from a simple "send and wait for result" process into a fully verifiable cycle encompassing planning, execution, monitoring, and result validation.

Expected Behavior and Outcome refers to the set of results that, based on the information in the transaction submission request sent from the wallet to the Network Protocol, Network Protocol rules, and the data recorded in the Execution Permit, are anticipated to be observed after transaction execution and before its final recording in the network ledger.

For example, if the wallet submits a request to transfer 10 TRX from account A to account B, the Expected Behavior and Outcome of this transaction would include:

- Deduction of 10 TRX from account A's balance;
- Addition of 10 TRX to account B's balance;
- Execution of the transaction exactly according to the validation path, roadmap, and components specified in the Execution Permit;
- Comparison and monitoring of the validation result obtained from the transaction after the execution engine, with the value recorded in the Execution Permit, by the Network Protocol.

For simple transactions, this behavior is usually highly predictable. Conversely, for more complex transactions—such as smart contract calls—the Expected Behavior and Outcome may involve a set of state changes, outputs, constraints, or conditions defined by the contract itself.

Consequently, for a smart contract call, as with other transactions, the user first sends a request to interact with the contract to the Network Protocol via the wallet, and an Execution Permit is issued for this call by the Network Protocol and sent to the wallet along with the encryption key specific to that permit. The Network Protocol obtains the data required to define the Expected Behavior and Outcome from the contract's recorded content in the network (such as its code and state), previous execution records, and the transaction submission request, and incorporates it into the Execution Permit issuance process.

Internal Calls and the Smart Contract Call Chain

A smart contract call transaction may, during execution, internally call other contracts. In the AVP-DS capability, this entire call chain is considered part of the same transaction and is executed under the same Execution Permit and based on the same roadmap, path, and components specified therein. Internal calls do not receive separate permits and do not follow separate paths; because their independent execution along different paths could itself lead to conflicts in the shared state.

When issuing the permit, the Network Protocol predicts the contracts and accounts that are likely to be involved in the call chain by reviewing the contract's code and state, previous execution records, and the request information, and determines the path and execution engine based on the entirety of them. If other transactions are also related to these same contracts or shared state, they are directed along the same coordinated path in accordance with the shared path policy.

However, if during execution it becomes apparent that the call chain reaches a contract or state that necessitates a different path or components, this event is considered an exceptional condition and, in accordance with Level Two conflict management, its report is sent to the Network Protocol. In this case, the Network Protocol can issue a new Execution Permit for the transaction, and the transaction will be executed along the new path. The execution engine does not independently change the path.

Network Protocol Responsibility

Based on the transaction lifecycle after network support of the AVP-DS capability, the Network Protocol's responsibility does not end with the issuance of the Execution Permit. The Network Protocol monitors the lifecycle of each transaction until its final recording in the network ledger. After the transaction validation is completed in the execution engine and before the transaction is finally recorded in the network ledger, the Network Protocol compares the resulting outcome with the Expected Behavior and Outcome.

- If the observed outcome does not conflict with the Expected Behavior and Outcome, the transaction enters the consensus process and is finally recorded in the network ledger.
- If the execution outcome conflicts with the Expected Behavior and Outcome, the Network Protocol first verifies the Execution Permit and the completed validation stages, and then records it as an exception and prepares an analytical report containing the cause, root cause analysis of the discrepancy, and the handling method. These reports are used to improve policies for defining and monitoring Expected Behavior and Outcome in future transactions and to prevent the recurrence of similar cases.

Investigating the cause of the exception, determining its origin, and deciding on the continuation of the process (including continuation, transaction rejection, or re-validation) is solely the responsibility of the Network Protocol. No consensus, security, or governance rule is modified by this mechanism.

Impact on Resource Allocation

One of the advantages of this model is that the Network Protocol can consider the certainty of the Expected Behavior and Outcome when issuing the Execution Permit. In general:

- Transactions whose Expected Behavior and Outcome are simple, deterministic, and highly predictable can be scheduled with the minimum execution resources required by the Network Protocol.
- Transactions whose Expected Behavior and Outcome are more complex, more sensitive, or dependent on the shared network state can be directed to stronger validation paths or allocated more resources in accordance with Network Protocol policies.

These decisions are fully governed by Network Protocol rules and are reflected in the Execution Permit.

Assisting in Detecting Unexpected Behavior

Monitoring Expected Behavior and Outcome can be an effective tool for detecting unexpected behaviors in the network.

If the final outcome recorded in the ledger deviates from the Expected Behavior and Outcome, the Network Protocol can consider this event as an indicator to investigate issues such as:

- A node exhibiting abnormal behavior;
- Execution errors;
- Synchronization issues;
- Other exceptional conditions.

If the Network Protocol identifies any of the above cases, it first prepares and records an analytical report of the identified deviation for further investigation and record-keeping, and then places the appropriate action regarding the identified unexpected behavior on its agenda.

Re-validation Capability

After the transaction execution is completed in the execution engine and before the final outcome is recorded in the ledger, the Network Protocol compares the "Expected Behavior and Outcome" recorded in the Execution Permit with the outcome obtained from the execution engine.

If the transaction execution outcome in the execution engine conflicts with the Expected Behavior and Outcome recorded in the Execution Permit, the Network Protocol first re-verifies the Execution Permit and, after reviewing the completed validation stages, prepares an analytical report including how it was identified, the cause, the handling method, and the final outcome. It then uses these reports to prevent the recurrence of similar cases in the future, and based on its policies, issues a new Execution Permit for the same request and selects a different validation path. The new permit is issued along with its specific encryption key, and the previous permit and its specific key are removed from the Provisional State.

Comparing the results of independent execution of a transaction along different paths can provide valuable data to the Network Protocol for root cause analysis of the discrepancy, verifying the transaction execution, and detecting abnormal behavior of network components.

Summary

The concept of Expected Behavior and Outcome is one of the complementary capabilities provided by network support of the AVP-DS capability to enhance the observability and auditability of the transaction execution process.

This approach enables the Network Protocol to fully monitor the transaction lifecycle from the moment the transaction submission request is sent from the wallet to the Network Protocol until its final recording in the ledger.

This approach not only enables full monitoring of the transaction lifecycle before the transaction enters the consensus process but also provides a valuable tool for error analysis, policy improvement, increasing validation transparency, and facilitating the investigation of unexpected behavior. As a result, unexpected behavior can be identified more quickly and investigated in accordance with Network Protocol policies, without introducing any changes to the network's consensus mechanism or security model.

### Managed Admission

Network support of the AVP-DS capability replaces "unmanaged admission" with "managed admission."

In many current networks, wallets send transactions to the transaction-hosting network without any awareness of the real-time state. After transactions are propagated and enter the network, networks make transaction management possible only after entry, through scheduling or queueing.

Network support of the AVP-DS capability makes transaction management possible not after they are sent, but before sending, at the wallet. Before signed transactions enter the network, the Network Protocol:

- Reviews the real-time network state.
- Then determines the most appropriate validation and execution path for that transaction.
- Based on the volume and number of incoming transaction requests, dynamically forms parallel validation lanes and communicates them, on a per-transaction basis, to the relevant components within the Execution Permit.
- The Execution Permit contains the validation-related components, on a per-transaction basis for each incoming transaction, and designates the relevant validation components for each transaction based on the dynamic validation lanes, in proportion to the volume of incoming transaction requests.
- Each transaction uses only the designated validation path and the designated validation components — not a public path, and not the entire network's capacity for validation — in accordance with the Execution Permit issued by the Network Protocol.

As a result, transaction management becomes possible before the signed transaction enters the network, through the interaction of the wallet with the Network Protocol — such that the issuance of the Execution Permit and the determination of the transaction path occur before signing the transaction and before sending the transaction to the network.

Thus, the network's input is no longer an unmanaged stream of transactions, but an intelligent, controlled, scheduled, dynamic flow in the hands of the Network Protocol.

### The Execution Permit

The Execution Permit is not merely an admission authorization; it is the dedicated roadmap of each transaction, in which the Network Protocol determines addressing, routing, and transaction direction — from the moment the wallet sends the transaction submission request to the Network Protocol until registration in the ledger. This permit is the interface between the Decision Layer and the Execution Layer, and it conveys the dedicated instructions of each transaction to the relevant components.

The Execution Permit includes the following:

- Designation of the components responsible for validation (only the designated components, not the entire network capacity)
- The policy for preventing potential conflicts at two levels (before and after network entry)
- Designation of the signature algorithm
- Transaction information: sender and receiver addresses, asset type and amount, expected behavior or outcome, relevant validators, initial validation lane, execution domain and the least-loaded parallel execution engine, and other parameters required by the Network Protocol

Addressing and routing are performed exclusively for each transaction and are not limited to a single public, fixed path for validating all incoming transactions. All relevant components designated in the Execution Permit, on a per-transaction basis, are required to follow the path and instructions specified therein and to advance the process in accordance with the Network Protocol's decisions.

After the Execution Permit is issued, the Network Protocol encrypts it with a per-permit encryption key and retains the encrypted copy in the Provisional State. It then sends a copy of the Execution Permit along with the corresponding per-permit encryption key to the requesting wallet, so that the relevant components can decrypt the copy retained in the Provisional State, and verify the authenticity and conformity of the received permit.

After receiving the Execution Permit, the wallet enables the user to sign the transaction and, after signing, sends the transaction — along with the Execution Permit and the per-permit encryption key — to the designated initial validation nodes.
___
___
# Transaction Lifecycle Management Based on Required Difficulty

One of the most important capabilities of the AVP-DS capability is transforming the transaction validation process from a static and fixed process into a fully dynamic and intelligent process based on the "required difficulty" for validation.

In conventional networks, after a transaction enters the network, network components process almost all transactions using similar logic, and validation decisions are made at runtime. As a result, all network resources are typically subjected to an identical processing load to confirm transactions.

Changing the processing load proportional to the required difficulty of validating a transaction is crucial, yet conventional networks lack the necessary structure to implement it; because in those networks, the validation path is fixed, and all components process all transactions in a linear procedure. This type of validation creates significant limitations in transaction confirmation, execution, and other aspects.

With network support of the AVP-DS capability, the necessary infrastructure to change the validation process based on the required difficulty — depending on the transaction type — is placed at the disposal of the Network Protocol.

### Minimum and Maximum Required Difficulty

Although a specific and fixed number (e.g., the number of nodes) cannot be determined to guarantee absolute network security, the minimum and maximum required difficulty levels can be determined — based on each network's policies, the AVP-DS capability, and relying on the expected behavior and outcome — with a probability of error close to zero:

- Minimum Difficulty: The minimum resources and number of nodes required to securely confirm a transaction, proportionate to its type and value.
- Maximum Difficulty: The ceiling determined by the Network Protocol to prevent the allocation of more resources than necessary and to avoid network capacity waste.

These two parameters are recorded in each transaction's Execution Permit and serve as the basis for resource allocation. The basis for determining the required difficulty is the prediction of expected behavior and outcome for that transaction and the Network Protocol's monitoring of the process before entering consensus.

### For Example

The importance of this issue becomes clear when we ask: Why should the transaction confirmation path and the amount of resources and components required in the network for transferring, say, 1 TRX from account A to account B be the same as a Swap transaction that requires interaction with smart contracts and connection to liquidity pools?

In the example of transferring 1 TRX from account A to account B:

The expected behavior and outcome are entirely predictable: 1 TRX is deducted from account A, and 1 TRX is added to account B.

Consequently, if we assume the network has 800 validation nodes, a limited number of validation nodes — for example, 50 nodes — can be used to validate this transaction:

- If the validation outcome, after the execution engine, matches the expected behavior and outcome value, the transaction is finalized and recorded in the network ledger along with the Execution Permit.
- If the resulting outcome does not match the expected behavior and outcome, the Network Protocol identifies this as an exception and may place the following on its agenda:
  1. Re-verifying the Execution Permit and reviewing the completed stages and matching them with the Execution Permit, or reviewing and re-confirming the parameters of the expected behavior and outcome;
  2. Using more hardware resources;
  3. Re-validating by routing the transaction using limited resources but along a different path and with different components, and then comparing the results and preparing a report to correct the policies for predicting expected behavior and outcome;
  4. Reviewing the completed stages in accordance with the issued Execution Permit, reviewing the results, and ultimately identifying the violating component or identifying a fault or failure in the network.

The Network Protocol determines the required difficulty for validating a transaction after receiving the transaction submission request and, accordingly, performs routing, addressing, and designation of relevant validation components — using the Execution Permit mechanism.

### Countering Spam Transactions

There is almost no network that does not expend a large portion of its processing power on validating spam transactions or transactions with negligible value.

Attackers, aiming to create long input queues to drive real users away from the target network, render the network inefficient, or send numerous low-value transactions to keep an account number in a particular account's transaction history (hoping to trick the account owner into making a mistaken deposit), enable third-party statistical analysis of the network, and other such tactics — exacerbated by new network approaches to reducing fees — put pressure on real users and network validation components.

In conventional networks, the solution for dealing with spam transactions is increasing the cost of such transactions or creating restrictions for them.

Based on the AVP-DS capability, by adopting a correct difficulty-oriented policy and allocating "minimum network resources for validating spam transactions," it is possible to prevent the aforementioned damages to real users and network validation components. This is achieved without changing consensus or compromising network security.

In other words, the Network Protocol determines the required difficulty for validating transactions not by changing the validation stages or consensus, but by managing resources — and through determining the required difficulty proportionate to the transaction type and value.

### How the Network Protocol Manages Resources

Modern blockchain networks are no longer limited to simple asset transfers. Depending on software capabilities, a network may support various types of operations, including:

- Native currency transfers
- Token transfers
- Smart contract execution
- dApp interaction
- Staking operations
- Voting and governance
- Multi-signature transactions
- State-sensitive operations
- Cross-module operations
- And any new operation type the Network Protocol introduces in the future.

Obviously, not all these transactions can be processed with a single routing and validation policy, or relying on a single difficulty-oriented policy.

Therefore, validation policies based on the required difficulty for each transaction type are regulated solely by the Network Protocol and in the form of an Execution Permit — on a per-transaction basis — considering network policies, real-time load monitoring of network components, the number of transaction submission requests, and other factors. This permit, along with the transaction and its per-permit encryption key, is sent directly by the wallet to the initial validation nodes designated in the Execution Permit.

### Execution Permit: The Transaction Execution Blueprint

After receiving the admission request, the information received from the wallet, the current state of the network, and the required validation policies regarding conflict management and the required difficulty — and after assessing the real-time load of network components — the Network Protocol issues the Execution Permit.

The Execution Permit is, in effect, the execution blueprint of a transaction, which is regulated based on the network's difficulty-oriented policies, within the network's minimum and maximum allowed difficulty range, and considering the real-time load monitoring of components and the number of incoming transaction requests to the network.

This permit may specify the following:

- The permitted signature algorithm
- The roadmap, routing, addressing, and direction of the transaction from the moment of entry into the network until monitoring the expected behavior and outcome and recording in the ledger
- Initial validators, execution domain, and the least-loaded execution engine among the parallel engines of a domain
- Scheduling policies
- Default conflict management policy
- Default exception handling policies
- Monitoring policies or expected behavior and outcome
- Execution constraints and any other parameters the Network Protocol deems necessary.

Upon receiving the transaction along with the Execution Permit and its per-permit encryption key, network components do not make independent decisions regarding how to process the transaction; they merely follow the steps defined in the Execution Permit.

### How Resources Are Allocated

After network support of the AVP-DS capability, the possibility of allocating and adding various resources to the network is provided, and the network uses the addressing mechanism to make the best use of available resources for transaction validation and execution.

Resources available or addable to the network include:

1. Different Signature Algorithms

Each signature algorithm has its own specific advantages and disadvantages; some offer higher security and some offer higher speed. Networks add different signature algorithms to the network as new software capabilities based on their pros and cons, and the Network Protocol determines, based on the required difficulty, which algorithm each transaction should be signed with.

For a better understanding, one only needs to look at the minimum resources required for validating transactions based on different signature algorithms. A first review reveals the difference between algorithms in terms of speed, security, and resource utilization.

With network support of the AVP-DS capability, the Network Protocol, using the Execution Permit mechanism, determines — in addition to items such as the components required for validation including initial validation nodes and the least-loaded execution engine of a domain — the required resources and the permitted signature algorithm for each transaction, considering the network's difficulty-oriented policies within the allowed minimum and maximum range.

Within the allowed minimum and maximum difficulty range, the Network Protocol determines — by designating the components required for validating a transaction (and not the entire hardware capacity of the network), as well as designating the permitted signature algorithm from among the algorithms supported in the network — using the Execution Permit mechanism, on a per-transaction basis. In reality, it determines how much hardware, software, and processing resources of the network a transaction will use.

The wallet signs the transaction with the permitted signature algorithm specified in the Execution Permit and then, based on the roadmap specified in the same permit, sends the signed transaction along with the Execution Permit and its per-permit encryption key directly to the initial validation nodes designated in the Execution Permit.

Further Explanation

The wallet, using the child account generation mechanism (according to the hierarchical deterministic derivation model, including the TRC-102 standard and the OTAK-NES model), generates a child key from the account's private key compatible with the signature algorithm specified in the Execution Permit, signs the transaction with it, and sends it along with the Execution Permit and its per-permit encryption key directly to the initial validation nodes designated in the Execution Permit — and not all initial validation nodes in the network.

2. Dynamicity Centered on Required Difficulty

One of the fundamental differences of the AVP-DS capability compared to conventional networks is the network's difficulty orientation proportionate to the number of transaction submission requests to the network.

With network support of the AVP-DS capability, there is no fixed path for any category of transactions. Even two completely identical transactions may receive different Execution Permits if the status of incoming transaction requests to the network has changed.

Therefore, the execution path of each transaction is always a function of two factors:

- one: The required difficulty for execution, based on the transaction type and considering the monitoring of expected behavior and outcome.
- two: The real-time status of transaction submission requests to the network and the real-time load monitoring of network components at the moment of Execution Permit issuance.

The Network Protocol may adopt different validation policies for different transaction types. For example, based on the minimum and maximum allowed difficulty range and using the Execution Permit mechanism, it may determine that:

- A simple transfer, given the accurate prediction of expected behavior and outcome monitoring in these cases, should be validated using the minimum required difficulty.
- The transfer of a specific token requires a different execution domain, or must be validated using the minimum allowed difficulty but along two different parallel paths with different validation components, and the results from both paths should be compared with the outcome specified in the expected behavior and outcome.
- Invoking a smart contract requires more initial validators, or the use of the maximum allowed difficulty, or a specific signature algorithm.
- Certain sensitive transactions must be validated through dedicated paths or with higher difficulty.
- Certain transactions must be executed in parallel but with sequential validation simulation, along a specific or shared path with other transactions of an account.

The Network Protocol determines policies and difficulty levels based on actual need, real-time component load, the number of incoming transaction requests to the network, and other valid parameters, and communicates these decisions to the designated network components in each permit through the Execution Permit mechanism on a per-transaction basis, so that resources are utilized only as much as needed and exactly along the correct path. Thus, processing capacity growth keeps pace with transaction demand, without changing the network's native consensus, state transition logic, or ledger structure.
___
___
# Removal of Public Transaction Propagation with Network Support of the AVP-DS Capability via Changing Mempool Access from a Shared Memory to a Dedicated Memory

### What is a Mempool?

From a technical perspective, the "mempool" is not a central and unified memory across the entire network; rather, each node (Full Node or validation node) has its own local in-memory data structure, typically kept in RAM, referred to as a Mempool (short for Memory Pool).

In conventional networks, when a transaction is propagated, it is sent to all nodes and copied into the mempool of each individual node. Transactions are distributed in the memory of all network nodes and are observable; in technical literature, this entire distributed layer is referred to as the "Public Waiting Layer" (Public Mempool).

Transaction Admission in Conventional Networks

In conventional blockchain networks, regardless of the consensus algorithm, transaction admission follows a common pattern:

- The wallet signs the transaction;
- The transaction is propagated across the network and placed in the public waiting layer;
- After public propagation, the validation process begins upon the transaction's entry into the network.

In conventional networks, the transaction first enters the waiting pool; therefore, the time of entry is not the same as the time of selection for execution. This model entails the following characteristics:

- Signed transactions enter the network before the allocation of execution resources.
- All transactions are passed around in the nodes' memory and propagated across the entire network.
- The time a transaction enters the network is not the same as the time the validation process begins.
- During periods of congestion, the waiting layer naturally grows.
- The execution path of a transaction remains unknown until validators initiate the validation process.
- All nodes can observe the signed transaction during the waiting period.

Therefore, the public waiting layer in conventional networks is a structural component, not merely an implementation detail.

### Transaction Admission After Network Support of the AVP-DS Capability

With network support of the AVP-DS capability, the transaction lifecycle is redesigned. Instead of allowing a signed transaction to enter the network immediately, the wallet first sends a transaction submission request to the Network Protocol. This request contains the information the Network Protocol needs for admission decision-making. At this stage, no signed transaction exists.

After receiving the required information in the form of a transaction submission request from the wallet—and after monitoring the real-time load and receiving the necessary and supplementary information from network components—the Network Protocol evaluates the current operational state and, by creating a parallel software validation lane that includes the validation roadmap, addressing, routing, and directing the transaction to the designated components (and not the entire hardware capacity), issues the respective Execution Permit in two versions:

- One version is encrypted with the per-permit encryption key and stored in the Provisional State for subsequent verifications.
- The other unencrypted version of the Execution Permit is then sent to the requesting wallet along with its per-permit encryption key.

The Execution Permit contains the transaction's validation roadmap—from the moment the transaction enters the network, including:

- The designated initial validation nodes (and not all initial validation nodes in the network)
- The execution domain
- The least-loaded execution engine among the parallel engines of a domain
- The scheduling policy
- The default conflict management policy
- Monitoring the expected behavior and outcome

—until the transaction is recorded in the network ledger.

Upon receiving the Execution Permit along with the per-permit encryption key, the wallet enables the user to sign the transaction. After the user signs the transaction, the wallet sends the signed transaction along with the Execution Permit and the per-permit encryption key (used to decrypt the stored version of the permit in the Provisional State) directly to the initial validation nodes designated in the Execution Permit, and not to all initial validation nodes in the network.

### Although from a hardware perspective, local memory (mempool) space still exists:

1. This space is no longer public and observable for all network components; rather, it is a private memory dedicated to that specific node.
2. Once the transaction enters this memory, it is not passed around among network nodes.
3. Only the validation nodes designated in the Execution Permit (and not all validation nodes in the network) receive the transaction directly from the wallet in accordance with the Execution Permit.

With network support of the AVP-DS capability, each transaction receives its execution path from the Network Protocol in the form of an Execution Permit prior to entering the blockchain.

Although transactions still utilize the mempool memory space from a hardware perspective, this storage space is no longer public and accessible to all nodes; rather, it becomes a storage space with access dedicated to that specific node.

From the moment the Execution Permit is issued, the wallet already knows:

- Where the transaction must be sent;
- How it will be validated;
- What execution policies will be applied;
- And which validators are responsible for processing it.

Therefore, immediately after signing, the transaction follows its pre-determined execution path. Based on the Execution Permit, each transaction is routed, addressed, and directed along its validation path and designated components (and not the entire hardware capacity of the network).

### Consequences of This Redesign

Removal of the Public Waiting Layer: With network support of the AVP-DS capability, the public waiting layer of transactions is removed from the transaction lifecycle. Transactions no longer wait in a shared pool before execution. First, the hardware capacity and execution resources of the network are assessed; then, parallel software validation lanes are formed, and by determining the allocated hardware capacity, the Execution Permit is issued by the Network Protocol. Validation begins and ends based on the allocated hardware capacity, and not the entire hardware capacity of the network.

Determining the Execution Path Prior to Transaction Creation: Unlike conventional networks, with network support of the AVP-DS capability, the Network Protocol—even before the transaction is signed and enters the network—determines all validation stages, transaction routing, and related components in the form of an Execution Permit and communicates them, along with the transaction, to the designated components and not all network components. From the moment the wallet sends the transaction along with the Execution Permit and the per-permit encryption key to all initial validation nodes designated in the Execution Permit, and upon receipt of the transaction along with the Execution Permit and per-permit encryption key (used to decrypt the stored version of the permit in the Provisional State) by the relevant initial validation nodes, until monitoring the expected behavior and outcome and recording the validation result in the network ledger.

All components designated in the transaction's Execution Permit are required to act without any independent decision-making and strictly in accordance with the stages and components specified in the Execution Permit; such that after passing through each validation stage, the transaction is directed along its dedicated path to the next designated execution component.

Managed Transaction Admission: In conventional networks, the wallet sends the signed transaction, and transaction management is performed after its entry into the network—through scheduling or queuing—and after receipt by network components.

With network support of the AVP-DS capability, this procedure transforms into a managed admission model. Transaction management is performed by the Network Protocol prior to signing and in the wallet. Before the transaction is signed and enters the network, the Network Protocol reviews the real-time state of the network, determines the most appropriate validation and execution path for each transaction, dynamically forms parallel validation lanes based on the volume of incoming requests, and records all these decisions in the Execution Permit.

It then sends the Execution Permit along with its per-permit encryption key to the wallet. After receiving the Execution Permit from the Network Protocol, the wallet allows the user to sign, and after the user signs the transaction, the wallet sends the transaction along with the Execution Permit and the per-permit encryption key (used to decrypt the stored version of the permit in the Provisional State) to all initial validation nodes designated in the Execution Permit.

As a result, the network's input is no longer an unmanaged transaction flow; rather, it is an intelligent, controlled, scheduled, and dynamic flow managed by the Network Protocol.

No Competition or Queuing Among Transactions: Transactions are no longer queued in a public waiting layer. Each transaction, along with the Execution Permit and the per-permit encryption key, enters the network solely through its dedicated execution path specified in the Execution Permit, sent directly from the wallet to all initial validation nodes designated in the permit.

Removal of Unnecessary Public Disclosure: Since signed transactions are not propagated before the allocation of execution resources, unnecessary public disclosure of transaction information is eliminated. The signed transaction becomes visible only to the validation chain responsible for processing that specific transaction.

### Security Implications of the AVP-DS Capability

Transforming the public transaction waiting layer into a local, dedicated buffer specific to each node has important security implications. In conventional blockchain systems, the public mempool acts as a propagation layer where signed transactions are accessible to all network nodes prior to execution.

Researchers have examined various attack scenarios that rely on observing transactions during the waiting period prior to execution and finalization; including Front-Running, transaction copying or replay, and Denial of Service (DoS) attacks and their amplification. Furthermore, another long-term concern exists: when transactions and their signatures are publicly propagated in the network environment—including the mempool, nodes, block producers, validators, and RPC/API providers—they are exposed to widespread observation and recording and are recorded in the network history; as a result, a future attacker might be able to extract the account's private key by analyzing the exposed signature and public key using quantum computers.

With network support of the AVP-DS capability, the conditions required for such attacks are eliminated. Because signed transactions are never placed in a waiting layer with public accessibility:

- There is no public transaction pool to observe;
- No global transaction queue is available for monitoring;
- No structural waiting period exists between public propagation and execution.

Instead, transactions are signed only after receiving the Execution Permit and are sent directly by wallets, along with the respective Execution Permit and the per-permit encryption key, to all validators designated in the Execution Permit.

In this design, the public disclosure surface resulting from conventional designs based on public/shared mempools no longer exists; because the mempool in this design is a private, local memory specific to each node, not a public memory accessible to all network nodes.

### Native Compatibility

As a result, with network support of the AVP-DS capability and the transformation of the publicly accessible mempool into local and dedicated buffers specific to each node, the wallet sends the transaction along with the Execution Permit and the per-permit encryption key (used to decrypt the stored version of the Execution Permit in the Provisional State) directly to all initial validation nodes designated in the Execution Permit. In this state, the structural exposure layer caused by the shared mempool no longer exists; while the native consensus, execution engine, and security model of the Network Protocol remain intact.

### Summary of the AVP-DS Capability

With network support of the AVP-DS capability, the transaction waiting layer—which was previously a structural component and a public, accessible memory for all network nodes—is transformed into a dedicated buffer specific to each node. Following this change, instead of being passed around in the mempool until reaching the entire network, the transaction is sent directly by the wallet to all initial validation nodes designated in the Execution Permit.
___
___
# Transaction Lifecycle After Network Support of the AVP-DS Capability

With network support of the AVP-DS capability, the lifecycle of each transaction begins from the moment the transaction submission request is sent by the wallet to the Network Protocol, and continues until the comparison and monitoring of the "expected behavior or outcome" recorded in the Execution Permit against the validation result — and then the registration of the final transaction result in the network ledger.

In this framework, the Network Protocol is the authority for issuing Execution Permits to route transactions into the network and place them on the authorized validation path — on a per-transaction basis.

The instructions concerning the execution path, the relevant authorized components, and the validation conditions — including conflict management at two levels (prevention of conflict before the transaction is sent, and management of conflict after the transaction is sent to the network if identified by the relevant validation components) — are issued within that same permit, on a per-transaction basis, by the Network Protocol.

After the components and validation path are determined and the Execution Permit is issued on a per-transaction basis, all relevant and designated components are required to follow the path and instructions of that same permit, and no designated execution component is permitted to independently alter the path or the designated decisions.

### Phase 1: User's Decision to Submit a Transaction

The lifecycle of every transaction begins with the user's decision to submit a transaction. Initially, the user intends to perform an operation in the network, and to initiate the process, the user enters the required transaction information into the wallet. Depending on the type of operation, this information may include the following:

- Network selection
- Sender address
- Receiver address
- Asset amount
- Asset type (TRX, TRC-20, NFT, etc.)
- Smart contract invocation
- Contract parameters
- And any other information the user deems necessary.

After completing the selections and determining the values by the user, the wallet displays the transaction summary on the confirmation screen prior to signing; however, it does not grant the user permission to sign the transaction.

### Phase 2: Wallet — Initial Transaction Preparation

After the user completes the selections and values and the wallet displays the transaction summary on the pre-signature confirmation screen, the wallet initiates the initial transaction preparation completely locally within the same pre-signature window.

In this phase, without any interaction or communication with the network, the wallet performs only the following local actions:

- Local data validation: Checking the format validity of the sender and receiver addresses, the compatibility of the asset type with the selected network, the sufficiency of the account balance, and any other local checks the wallet deems necessary according to network rules.
- Local data structure preparation: The wallet organizes the entered data into its local data structure and prepares the transaction data structure based on the Network Protocol rules.

In this phase, the wallet organizes the data entered by the user for subsequent actions.

### Phase 3: Wallet — Data Collection and Sending the Transaction Request to the Network Protocol

This phase is the first interaction of the wallet with the network and the starting point of transaction management by the Network Protocol.

Accordingly, in conventional networks, transaction management is performed after signing and after the transaction enters the network; however, in networks with support of the AVP-DS capability, transaction management is moved to before signing and to the stage of sending the transaction request in the wallet.

In this phase, using the organized data, the wallet prepares a transaction submission request — containing the required information according to the rules and requirements defined by the Network Protocol — based on the transaction type and Network Protocol requirements.

Then, the wallet sends the prepared transaction submission request to the Network Protocol.

The transaction submission request contains the necessary information, including:

- Sender and receiver addresses
- Asset amount and type
- And other supplementary data in accordance with Network Protocol policies.

This request is sent by the wallet to the Network Protocol and contains the essential information required by the Network Protocol for subsequent decision-making.

### Phase 4: Network Protocol — Receiving the Transaction Request from the Wallet

In this phase, the Network Protocol receives the transaction submission request. This request contains the information required for evaluation and decision-making, including sender and receiver addresses, asset amount and type, and other supplementary data in accordance with the Network Protocol's policies and requirements.

If the Network Protocol, after an initial review, evaluates the received request as lacking the necessary information or conflicting with the basic admission rules, it rejects the request at this very stage, before occupying network resources and starting validation and execution, and returns a message containing the reason for rejection to the requesting wallet.

### Phase 5: Network Protocol — Receiving Required Information from Network Components

In this phase, after receiving the initial information in the form of a transaction submission request from the wallet and performing a preliminary evaluation of the received request, if the request does not conflict with the requirements defined by the network, the Network Protocol receives the required information from various network components to make precise subsequent decisions.

In many conventional networks, transaction decision-making and execution take place without precise, real-time awareness of the state of network components; however, with network support of the AVP-DS capability, the Network Protocol receives the necessary data from network components before any decision-making.

This information may include the following:

- Real-time load of initial validation nodes and their available capacity.
- Status and load of all execution engines across different domains.
- Execution status of transactions from the same account (to maintain logical order).
- Related or dependent transactions.
- Utilization of stored records and analytical reports.
- Smart contract information (code and state), if applicable.
- And any other supplementary information the Network Protocol deems necessary according to its policies.

By collecting data related to the received request from network components and monitoring the real-time load of components, the Network Protocol assesses the actual and real-time state of the network, thereby providing a precise basis for its subsequent decision-making and operations.

### Phase 6: Network Protocol — Preventing Exceptions and Conflicts, and Predicting Expected Behavior and Outcome

In this phase, the Network Protocol, by analyzing the information collected from the wallet (in the form of a transaction submission request) and network components — including the status of executing transactions, related transactions, and smart contracts — and after monitoring the real-time load of execution components, predicts and evaluates the probability of exceptions and conflicts for the new transaction. This evaluation is carried out relying on network policies and utilizing past analytical records. This evaluation specifically focuses on identifying potential dependencies with executing transactions.

The Network Protocol, considering the following inputs:

- Information received from the wallet in the form of a transaction submission request to the Network Protocol
- The actual and real-time status of executing transactions and the load of network components
- Network policies and rules
- Experience and analytical reports prepared regarding how past conflicts were handled

adopts potential conflict prevention policies. These policies may include the following:

- Determining the handling order for related transactions (to prevent simultaneous execution of incompatible operations)
- Requiring the use of a "Shared Path" for transactions that access a shared state or an executing transaction in the network
- Directing independent transactions by determining components and based on the validation difficulty level to new or existing parallel validation paths with low processing load, to prevent the creation of queues and bottlenecks

Based on this evaluation, the Network Protocol adopts preventive policies appropriate to the specific conditions of that transaction; including determining whether the transaction operates on independent states, or depends on a shared state, shared root, or a transaction whose outcome depends on the outcome of an executing transaction (such as an exchange with a high-traffic account, a liquidity pool, and similar cases):

- Transactions with an independent state: Are distributed into new independent parallel validation lanes or low-load lanes to be validated without friction, queue creation, bottlenecks, or global locking.
- Transactions related to a shared state or shared root, or a transaction whose outcome depends on the outcome of an executing transaction: Are routed and directed with the requirement to use the roadmap and the "identical path." In these cases, by selecting an identical component combination for new transactions and the transactions under confirmation of the same account (with a shared state, shared root, or a transaction whose outcome depends on an executing transaction), the Network Protocol simulates the sequential validation behavior of conventional networks within a single validation lane. This approach causes the majority of conflicts — including conflicts resulting from the incorrect ordering of transaction submission requests related to an account with a shared root, shared state, or a transaction whose outcome depends on an executing transaction — to be predicted and prevented by the Network Protocol at the admission layer itself, prior to entering the execution layer.

After adopting conflict prevention policies, the Network Protocol determines and specifies the expected behavior and outcome for these transactions.

Expected behavior and outcome means predicting the final result of the transaction's validation and execution before it enters the network — a result expected to be achieved after the transaction is executed in the network.

This result is predicted, defined, and determined by the Network Protocol based on the information received from the transaction submission request from the wallet, the transaction type, and the network's validation policies.

Transactions are divided into the following groups based on the received requests and the degree of certainty in predicting the expected behavior and outcome:

- Transactions whose expected behavior and outcome are predictable with certainty — such as transferring an asset (e.g., 10 TRX) from the sender's address (transaction submission requester) to the receiver's address. In this example, the Network Protocol predicts the expected behavior and outcome with high certainty. Consequently, if the requested transaction has an independent state, the Network Protocol considers the minimum allowed difficulty for its validation and allocates the minimum allowed resources and hardware to it.
- Transactions whose expected behavior and outcome are more complex or sensitive and have an independent state — such as a smart contract invocation — are validated in validation paths with higher difficulty in accordance with network validation policies, and more hardware and resources are allocated to them.
- Transactions that depend on a shared state or shared root, or transactions whose outcome depends on the outcome of an executing transaction — are routed and directed in accordance with conflict prevention policies, without determining new difficulty and without considering the degree of certainty in predicting the expected behavior and outcome, but with the requirement to use the roadmap, components, and the "shared and identical path" with the executing transactions of the same state in the network.

The degree of certainty in predicting the validation result of the requested transactions (i.e., the expected behavior and outcome) — based on the network's validation policies, the information received in the form of a transaction submission request from the wallet, and the transaction type — provides the Network Protocol with the ability for "right-sized" and dynamic allocation of resources and hardware required for validation — only for transactions with an independent state — and on a per-transaction basis.

For transactions with a shared state or shared root, or a transaction whose outcome depends on the outcome of an executing transaction, in accordance with conflict prevention policies, they are validated using the identical roadmap, path, and components — with the transaction having a shared state and executing in the network.

In addition to the above, the expected behavior and outcome provides a useful tool at the disposal of the Network Protocol for analyzing errors, improving policies, increasing validation transparency, and facilitating the investigation and identification of unexpected behaviors of network components during transaction execution.

### Phase 7: Network Protocol — Creating Parallel Software Validation Lanes and Determining the Validation Path

1. Creating Parallel Validation Lanes for Transactions with an "Independent State"

For transactions with an independent state, the Network Protocol determines the validation difficulty level on a per-transaction basis and based on the following criteria:

- The degree of certainty in predicting the validation result of the requested transaction (i.e., the expected behavior and outcome)
- Network policies
- The volume and number of incoming transaction requests to the network
- Real-time load monitoring of network components
- Past experiences and analytical reports

Accordingly, transactions with an independent state are distributed into new or existing low-load parallel validation lanes to be validated without friction, queue creation, bottlenecks, or global locking. The Network Protocol selects the components responsible for validation and execution exclusively for that transaction, and through this selection, determines the exact validation and routing path. Each transaction uses only the designated path and components (and not the entire hardware capacity of the network or a public and fixed path) for its validation.

2. Determining the Validation Path for Transactions with a "Shared State or Root, or a Transaction Whose Outcome Depends on the Outcome of an Executing Transaction" — Without Creating a New Lane

For transactions with a shared state or shared root, or a transaction whose outcome depends on the outcome of an executing transaction, the Network Protocol routes and directs the transaction by simulating sequential validation similar to conventional networks and with the requirement to use the roadmap, components, and the "shared path" with the transactions under validation — without determining new difficulty, without considering the required difficulty level, and without creating a new validation lane.

By identically selecting the roadmap, addressing, routing, and using identical components for new transactions and those with a shared state or shared root (or a transaction whose outcome depends on the outcome of an executing transaction), the Network Protocol causes the simulation of the sequential validation behavior of conventional networks within a single validation lane. This approach causes the majority of conflicts — including conflicts resulting from the incorrect ordering of requests of an account with a shared root or state, or a transaction whose outcome depends on the outcome of an executing transaction in the network — to be identified and prevented at the admission layer itself, prior to entering the execution layer.

### Phase 8: Network Protocol — Issuing the Execution Permit

The Network Protocol, after identifying and determining the policies related to the transaction's state (whether it has an independent state — or its outcome depends on the outcome of an executing transaction):

- If the requested transaction has an independent state: After determining the difficulty level, it forms new parallel software validation lanes using the least-loaded network components (prioritizing components with available validation capacity — or, in the absence of available capacity, using the least-loaded existing software lane) — including initial validation nodes and the least-loaded execution engine among the parallel engines of a domain — dynamically and on a per-transaction basis. Then, it issues the Execution Permit for the respective transaction submission request in two versions.
- If the requested transaction has a shared state or shared root, or is a transaction whose outcome depends on the outcome of an executing transaction: The Network Protocol routes and directs the transaction by simulating sequential validation similar to conventional networks and requiring the use of the identical roadmap, identical components, and "shared path" with the executing transactions (having a shared state or root, or dependent on the outcome of an executing transaction) — without determining new difficulty, without considering the required difficulty level, and without creating a new validation lane. Then, it issues the Execution Permit in two versions.

The Execution Permit is not merely a permit for network entry; rather, it is the dedicated roadmap of each transaction, in which the Network Protocol determines addressing, routing, and transaction direction — from the moment the wallet sends the transaction submission request to the Network Protocol until registration in the ledger. This permit is the interface between the Decision Layer and the Execution Layer and conveys the dedicated instructions of each transaction to the relevant components.

The Execution Permit is issued on a per-transaction basis and based on conflict prevention policies and the required difficulty level, and includes the following:

- The designated components responsible for validation on a per-transaction basis
- The determined difficulty level (only for transactions with an independent state)
- Default exception and conflict management
- Designation of the permitted signature algorithm
- Expected behavior or outcome
- Transaction type
- Amount being transferred
- Sender address
- Receiver address
- Utilization of designated components and not the entire available hardware capacity of the network, including initial validators, execution domain, and the least-loaded execution engine among the parallel engines of that domain
- And other required parameters based on Network Protocol requirements.

The Execution Permit is the official document and dedicated roadmap of that transaction, in which the Network Protocol's decisions — based on conflict management policies and required difficulty, including designated components, validation path, addressing, and other necessary parameters — are recorded. This permit will be the basis for executing all subsequent phases of the transaction lifecycle in the network, and all designated components are required to act strictly in accordance with it.

### Phase 9: Network Protocol — Storing the Encrypted Copy of the Execution Permit in the Provisional State

After receiving the required information in the form of a transaction submission request from the wallet — and after monitoring the real-time load and receiving the required and supplementary information from network components — the Network Protocol, by identifying and determining the policies related to the transaction's state (independent state, shared state or root, or a transaction whose outcome depends on the outcome of an executing transaction) and based on conflict prevention policies and the required difficulty level, evaluates the current operational state. It then issues the respective Execution Permit in two versions by creating a parallel software validation lane including the validation roadmap, addressing, routing, and directing the transaction to the designated components (and not the entire hardware capacity of the network).

Then, the Network Protocol encrypts one copy of the Execution Permit with a per-permit encryption key and stores the encrypted copy in the Provisional State.

Retaining the encrypted copy of the Execution Permit in the Provisional State enables the network to possess a controlled and protected reference for the Execution Permit.

During the validation stages, only the designated validation and execution components that receive the per-permit encryption key along with the transaction have access to the content of the stored Execution Permit. These components can, if necessary, use the aforementioned key to decrypt the copy of the Execution Permit stored in the Provisional State and access its content.

The encrypted copy of the Execution Permit, without its corresponding key, is stored in the Provisional State and maintained in this location until the completion of the transaction lifecycle.

Retaining the encrypted copy of the Execution Permit in the Provisional State is essential. In validation based on the Execution Permit, the copy sent along with the transaction during the processing path is made available to various components; and a malicious or faulty component in the processing path might attempt to change or ignore the path, algorithm, designated components, or the instructions within the permit. The existence of this protected copy in the Provisional State — without carrying the encryption key in the same space — creates a reliable and intact verification reference so that:

- Protection of the integrity of the permit's path and instructions: During the validation stages, the designated network and execution components can, if necessary, use the corresponding encryption key for that permit to decrypt the Execution Permit copy stored in the Provisional State. They can then verify the authenticity and full conformity of the Execution Permit accompanying the transaction against the copy recorded in the Provisional State, detecting any manipulation, path alteration, or deviation from the Network Protocol instructions before proceeding or simultaneously with the occurrence of a conflict or exception.
- Prevention of early disclosure and exploitation of information recorded in the Execution Permit: Until the transaction along with the permit and the per-permit encryption key reaches the authorized components, the content stored in the Provisional State is not decryptable or exploitable by other components or unauthorized observers (such as path exploitation or observation-based pre-execution attacks).
- Enabling documented review of Execution Permit instructions and comparison with completed steps: In the event of a conflict, error, or exceptional condition during the validation or execution stages, the copy stored in the Provisional State enables a documented review of the instructions issued in the Execution Permit and their comparison with the completed steps.

### Phase 10: Network Protocol — Sending the Unencrypted Copy of the Execution Permit and its Per-Permit Encryption Key to the Wallet

After issuing the Execution Permit in two versions, the Network Protocol encrypts one copy of the Execution Permit using a per-permit encryption key and stores it in the Provisional State; then, it sends the same per-permit encryption key — with which the copy stored in the Provisional State was encrypted — along with the unencrypted copy of the Execution Permit, to the wallet requesting the transaction submission to the network.

Sending the unencrypted copy of the Execution Permit along with its per-permit encryption key enables the wallet to become aware, before any subsequent action, of the validation roadmap of the requested transaction — including the relevant components, routing, and policies determined by the Network Protocol.

Access to the content of the received Execution Permit enables the wallet to know exactly:

- To which designated components in the Execution Permit the transaction must be sent (and not to a public queue or all network components)
- With which permitted signature algorithm the transaction must be prepared — as within the proposal framework, the network can determine the permitted signature algorithm in the permit according to the required difficulty level and operational conditions. The wallet, based on that (and by generating a compatible key through the child key generation mechanism, according to the hierarchical deterministic derivation model — including the TRC-102 standard and the OTAK-NES model), completes the ready-to-send transaction with the permitted algorithm;
- To become aware of the conditions, path, and validity constraints of the permit — in such a way that in subsequent phases, the creation of transactions outside the path, lacking a permit, or outside the time window determined by the Network Protocol is prevented.

### Phase 11: Wallet — Displaying the Signature Window to the User and Signing the Transaction

With network support of the AVP-DS capability, prior to this phase, the "Managed Admission" process has been fully completed, as follows:

- The transaction submission request has been sent by the wallet to the Network Protocol.
- Incomplete or non-compliant requests have been filtered before occupying network resources, and the reason for rejection has been returned to the wallet.
- Validation policies (including conflict prevention and predicting expected behavior and outcome) have been determined based on the independent or shared state of the transaction.
- The roadmap, addressing, routing, validation components, and parallel software lanes have been formed.
- The Execution Permit has been issued and sent to the wallet along with its per-permit encryption key.

The wallet has also prepared the transaction based on the permitted signature algorithm determined in the Execution Permit.

Now in this phase, after all prerequisites for managed admission are provided, the wallet displays the signature window to the user. The user, upon viewing the information summary and final confirmation, signs the transaction.

### Phase 12: Wallet — Directly Sending the Signed Transaction Along with the Execution Permit and its Per-Permit Encryption Key to the Initial Validation Nodes Designated in the Execution Permit

In this phase, after the user signs the transaction, the wallet sends the signed transaction, along with the unencrypted copy of the Execution Permit and the per-permit encryption key, directly to the initial validation nodes designated in the Execution Permit — not to a public queue, not to all validation nodes in the network, and not through any public waiting layer.

Mempool Transformation: From Shared Public Memory to a Local Buffer Dedicated to the Node

- In conventional networks, when a transaction is sent from the wallet to the network, upon entering the mempool memory, it is passed around among nodes and propagated across the entire network. Consequently, transactions are distributed in the memory of all network nodes and are observable; in technical literature, this entire distributed layer is referred to as the "public waiting layer" (public mempool).
- With network support of the AVP-DS capability, this procedure changes fundamentally:
  - From a hardware perspective, local memory space (mempool) still exists in each node; however, this space is no longer public and observable to all network components; rather, it is a private memory with restricted access dedicated to that specific node.
  - After the transaction enters this memory, it is not passed around among network nodes; because the transaction, along with the Execution Permit and the per-permit encryption key, is sent directly from the wallet to the initial validation nodes designated in the Execution Permit, and not to all initial validation nodes in the network.

As a result, with network support of the AVP-DS capability, the public transaction waiting layer — which was previously a structural component and a public, accessible memory for all network nodes — is transformed into a local and dedicated buffer specific to each node.

Security Implications

Transforming the public transaction waiting layer into a local and dedicated buffer specific to each node has important security implications. In conventional blockchain systems, the public mempool acts as a propagation layer where signed transactions remain publicly accessible prior to execution and are exposed to attacks such as Front-Running, transaction copying or replay, and Denial of Service (DoS) attacks.

With network support of the AVP-DS capability, the conditions required for such attacks are eliminated; because signed transactions are never placed in a waiting layer with public accessibility:

- There is no public transaction pool to observe;
- No global transaction queue is available for monitoring;
- No structural waiting period exists between public propagation and execution.

Instead, transactions are signed only after receiving the Execution Permit and are sent directly by the wallet, along with the Execution Permit and the per-permit encryption key, to the initial validation nodes designated in the Execution Permit (and not all initial validation nodes in the network).

### Phase 13: Initial Validation Nodes — Upon Receiving the Transaction Along with the Execution Permit and the Per-Permit Encryption Key, Before Any Action, They Mandatorily Compare and Verify the Execution Permit Received from the Wallet Against the Other Copy of the Same Permit Stored in the Provisional State

With network support of the AVP-DS capability, upon the very first entry of a transaction along with the Execution Permit and its per-permit encryption key into the network — the Execution Permit accompanying the transaction — is mandatorily verified line by line by the relevant initial validation nodes, to ensure the authenticity of the permit and its full compliance with the recorded Network Protocol instructions before any action is taken.

For line-by-line verification of the Execution Permit, the initial validation nodes designated in the Execution Permit, who have received the signed transaction along with the Execution Permit and its per-permit encryption key from the wallet, first use the encryption key received with the permit to decrypt the encrypted copy of the received Execution Permit stored in the Provisional State. They then mandatorily compare and verify the received Execution Permit accompanying the transaction, line by line, against the decrypted copy stored in the Provisional State.

This mandatory verification at the very first entry point of the transaction into the network prevents the entry of transactions with manipulated, invalid, or modified permits, and ensures that the continuation of the validation and execution cycle proceeds solely based on a valid and verified permit.

The Advantage of Line-by-Line Verification for Cryptocurrency Networks

In conventional cryptocurrency networks, after a transaction is sent from the wallet, there is no pre-defined and encrypted reference document specific to that transaction in a controlled intermediate layer, allowing a validation node to evaluate the "permitted path," "designated components," "signature algorithm," "expected behavior or outcome," and "approved protocol control policies" against an intact and undisclosed reference before execution. In networks lacking AVP-DS, nodes either encounter transactions in a public pool/queue and act locally based on predefined defaults. Furthermore, if in the sending or transmission path, one of the network intermediary components — for example, a malicious or faulty node — changes the amount, path, destination, order, or processing conditions, there is no standard and immediate mechanism to compare and identify the unusual behavior.

Verification in AVP-DS precisely addresses this structural gap in cryptocurrency networks that was previously impossible.

- Documenting Errors and Conflicts for Network Protocol Decision-Making
If the mandatory verification of a transaction's Execution Permit at the moment of entry into the network by the initial validation nodes is unsuccessful — such that the initial validation nodes identify a discrepancy, manipulation, or exceptional condition during verification — each initial validation node, without making independent decisions, independently prepares a precise and analytical report containing the identified discrepancy, conflicting parameters, and the reason for the verification failure, and sends it to the Network Protocol, waiting for a decision and instruction.
Why is Independent Reporting and Waiting for the Network Protocol's Decision Essential?
Initial validation nodes are distributed worldwide, and the Execution Permit reaches them via different paths. It is possible that the Execution Permit was manipulated only in the transmission path to one node, while other nodes received a healthy copy of the same Execution Permit, and the verification result of the other designated initial validation nodes was successful. Therefore, unilateral decision-making by a single node — whether rejecting the transaction or continuing it — is incorrect. For this reason, each node independently sends its report to the Network Protocol, and the Network Protocol, through comprehensive review based on network policies, makes the final decision; for instance, it can order the node that reported the discrepancy to ignore the transaction and exclude that node from the path, while other nodes continue the process. Decision-making regarding transaction rejection, continuation of the process, re-validation, ignoring the transaction by the reporting node, or any other action, rests exclusively with the Network Protocol.

- Secure Verification Simultaneous with Transaction Entry
Because the per-permit encryption key only reaches the initial validation nodes designated in the Execution Permit along with the transaction and the respective Execution Permit, decryption and verification occur exactly at the moment of the transaction's entry into the network, and only by the relevant initial validation nodes; without the permit's content being accessible to other network components or unauthorized observers prior to the transaction's entry.

- Preventing Deviation or Manipulation in Path and Instructions
If the permit accompanying the transaction is manipulated in the transmission path, or if one of the relevant execution components attempts to ignore or change the path, designated components, or protocol instructions, the mandatory verification of the Execution Permit at the first entry point reveals this deviation.

- Mandatory Verification as a Point of Reliance for the Network Protocol
The mandatory verification of the Execution Permit, at the first stage of transaction entry into the network and by the relevant initial validation nodes, serves as an excellent point of reliance and a useful tool in the hands of the Network Protocol to facilitate the investigation and identification of unexpected behaviors of network components during the execution of a transaction. With a successful mandatory verification of an Execution Permit, it can be ensured that:
  - From the Time of Issuance by the Network Protocol Until the Very First Moment of Entry into the Network: In this state, the Network Protocol ensures that the admission of the transaction — within the framework of the roadmap, path, and permitted components recorded in accordance with the Execution Permit and defined instructions — has reached the initial validation nodes and fully matches the reference stored in the Provisional State.
  - From the Very First Moment of Entry into the Network Until the End of the Validation Stages: In this state, relying on the successful and mandatory verification of the Execution Permit at the moment of the transaction's entry into the network, in the event of occurrence or identification of any change or deviation from the Execution Permit instructions, the Network Protocol — relying on this verified point of reliance — can identify with higher precision the component that has exhibited unexpected behavior.
 
### Phase 14: Initial Validation Nodes — Mandatory Matching of the Signed Transaction with the Verified Execution Permit

After the initial validation nodes successfully verify and confirm the authenticity of the Execution Permit, the second stage of the initial validation control gates begins: mandatory matching of the signed transaction with the content of the verified Execution Permit.

In this phase, before any subsequent action, the designated initial validation nodes:

- match the transaction sender address against the address recorded in the Execution Permit,
- match the transaction receiver address against the address recorded in the Execution Permit,
- match the transaction asset amount against the amount recorded in the Execution Permit,
- match the transaction asset type against the type recorded in the Execution Permit,
- in the case of a smart contract invocation, match the contract address and invocation parameters (or their valid cryptographic commitment) against the values recorded in the Execution Permit,
- and match any other information the Network Protocol has designated for matching,

mandatorily and item-by-item against one another.

Why Is This Matching Essential? (Explanation of the Attack Assumption)

Suppose an attacker in the transaction transmission path, or a malicious node in the network validation path, succeeds in recovering the signature of a transaction and, through signature analysis, obtains the private key corresponding to that transaction. In such a case, the attacker can use the recovered private key to create a new transaction with arbitrary content (for example, transferring assets to the attacker’s own address) and replace the previous transaction with it.

Although, based on the AVP-DS capability, the transaction is not sent from the wallet to an ordinary validation node and is not placed in a public and shared space; rather, the transaction is sent from the wallet directly to the initial validation nodes designated in the Execution Permit, without being placed in a shared memory. Nevertheless, under the above assumption, even if the attacker has access to all initial validation nodes or all transaction transmission paths — which, given the vast geographical distribution, the multiplicity of initial validation nodes, and the use of encrypted communication between the wallet and the network, is highly unlikely — under a strict assumption and from a cryptographic perspective, this new transaction has a valid signature and, at first glance, is indistinguishable from the original transaction.

Verification of the Execution Permit also guarantees only the authenticity of the permit itself; that is, the initial validation nodes ensure that the permit has not been manipulated. However, if the attacker recovers the transaction and obtains the private key, then creates a new transaction with that key, replaces the original transaction with it, and — assuming access to all transaction transmission paths — sends his new transaction, along with the same valid permit, to all nodes in place of the original transactions, permit verification succeeds — because the permit is genuinely valid — while the transaction content does not match the permit.

Concrete Example: Suppose the Execution Permit issued for a transaction contains the following information:

- Transaction type: TRX transfer
- Amount being transferred: 10
- Sender address: A
- Receiver address: B
- And any other information required by the network’s requirements

The attacker, using the recovered private key, creates a new transaction and, assuming access to all transaction transmission paths to the initial validation nodes, replaces the original transaction with the new transaction and sends it to the nodes along with the same valid permit. If the initial validation nodes only verify the Execution Permit as their first action, the permit is valid and the transaction enters the subsequent stages — while the transaction content does not match the permit.

Although other mechanisms also exist in subsequent stages for detecting a replaced transaction, the network uses mandatory matching to compare the content of the Execution Permit with the received transaction before consuming processing resources, thereby detecting this type of attack. This is because the transaction’s Execution Permit, which was verified in the previous phase, contains the precise transaction information that the Network Protocol considered when issuing the Execution Permit.

If the attacker has manipulated the transaction, the initial validation nodes, through mandatory matching of the received transaction content against the information in the Execution Permit, immediately detect the mismatch; for example:

- The Execution Permit states that 10 TRX must be sent to address B, but the signed transaction sends 100 TRX to address C.
- The Execution Permit states that a specific smart contract must be invoked with specified parameters, but the transaction shows different parameters.
- The Execution Permit specifies the asset type as TRX, but the transaction has changed the asset type.

In all these cases, the mismatch between the signed transaction and the Execution Permit is detected, and the transaction is stopped before entering the subsequent validation and execution stages.

Importance of This Matching for Various Transaction Types

- Simple transactions (such as TRX or TRC-20 transfers): Matching the sender address, receiver address, asset amount, and asset type prevents any manipulation of the transaction content.
- Smart contract invocation transactions: In addition to the above, matching includes the contract address and invocation parameters and prevents any change in the invocation logic or contract destination.
- Transactions with an internal call chain: Matching ensures that the main contract and any possible internal contracts are the same contracts anticipated in the Execution Permit.

In Case of Detecting a Mismatch

If the initial validation nodes detect a mismatch between the received signed transaction and the verified Execution Permit in this check, they do not independently reject the transaction; rather, in accordance with the principle of “separation of the decision-making layer from the execution layer,” they prepare a precise report containing the type of mismatch and the observed conflicting parameters, send it to the Network Protocol, and wait until receiving the final decision and instruction from the Network Protocol. Decision-making regarding rejection of the transaction, continuation of the process, or any other action rests exclusively with the Network Protocol.

Mandatory matching of the signed transaction with the verified Execution Permit creates a critical defense layer against attacks based on signature recovery and transaction manipulation. This matching ensures that only transactions that exactly match the decisions of the Network Protocol and the information recorded in the Execution Permit enter the subsequent validation and execution stages, and that no manipulated transaction, even with a valid signature, can enter the network.

The initial validation nodes, after mandatory verification of the Execution Permit and before beginning initial validation, match the received transaction with the verified Execution Permit in order to prevent the consumption of the network’s processing resources for validating forged or manipulated transactions.

Supplementary Explanations

The question may arise: given that the attacker has gained access to the account’s private key through signature recovery, why is it necessary for the attacker to replace the new transaction with the previous transaction? Why does the attacker not send a new transaction directly to the network?

The answer to this important question lies in the OTAK-NES security architecture.

In the OTAK-NES security architecture, the account’s long-term keys (Access Keys) are by no means used to sign everyday operational transactions. Authority to sign these transactions is delegated solely to Child Keys, which are generated from keys authorized to access the account assets using a hierarchical deterministic (HD Key Derivation) mechanism based on TRC-102 or models compatible with its principles.

Each Child Key has a distinct public-private key pair that is cryptographically derived from the parent key. In this architecture, child key derivation must be performed using Hardened Derivation so that recovery of the parent private key through public information and the child private key is not possible.

In addition, each Child Key is valid for only one transaction. After successfully accepting the transaction, the network records the consumption of that key in the State and prevents its reuse.

Therefore, even if the attacker can obtain the account’s long-term private key through analysis or recovery of old signatures, this key alone will not be sufficient to sign new operational transactions; because the network does not accept direct signing with long-term keys for this type of transaction and considers valid only transactions that are constructed with an authorized Child Key, accompanied by valid proof of its membership in the account Merkle tree and compliance with the non-reuse condition.

In the OTAK-NES security architecture, generating a Child Key is not possible merely by possessing the account’s long-term private key. In addition to the private key, this process depends on two other essential components:

- Seed: The root of hierarchical deterministic key derivation from which the account’s key structure is generated.
- Chain Code: A 32-byte value derived from the Seed and used as one of the cryptographic inputs in the Child Key derivation process via HMAC-SHA512.

According to the OTAK-NES architecture, the Chain Code is not stored, published, or transmitted in transactions, blocks, or the network State, and remains solely with the account owner and their wallet.

Therefore, if an attacker succeeds in recovering the account’s long-term private key by analyzing historical signatures, this achievement alone does not enable the attacker to recover the Seed or Chain Code; because the standard derivation process from Seed to private key is one-way, and reversing it to extract the Seed from the private key is not possible.

As a result, an attacker who possesses only the account’s long-term private key will lack the information necessary to reconstruct the Extended Private Key and generate a valid Child Key in accordance with OTAK-NES requirements. In contrast, the real account owner, by possessing the Seed, can reconstruct the derivation structure in their wallet and generate new Child Keys.

The combination of the OTAK-NES security architecture with the AVP-DS capability enables the network, in addition to benefiting from intelligent and dynamic performance management, to enjoy a multi-layered defense mechanism and readiness against known and unknown attacks as well as future security threats.

### Phase 15: Initial Validation Nodes — Upon Successful Verification and Completion of Initial Validation, They Send the Transaction Along with the Execution Permit and the Per-Permit Encryption Key to the Execution Domain and Execution Engine Designated in the Execution Permit

The initial validation nodes designated in the Execution Permit, after receiving the signed transaction along with the Execution Permit and the per-permit encryption key from the wallet, first use the received encryption key to decrypt the encrypted copy of the Execution Permit stored in the Provisional State. They then mandatorily and line-by-line verify the received Execution Permit accompanying the transaction against the decrypted copy in the Provisional State.

The mandatory verification at the very first entry point of the transaction into the network, as an important point of reliance, before the transaction enters the costly stages of validation and execution, determines the authenticity of the permit and its full conformity with the recorded Network Protocol instructions, and provides a reliable basis for the continuation of the transaction's validation path.

The initial mandatory verification, by early detection of discrepancies, prevents the waste of the network's processing and hardware capacity; because a transaction whose permit conflicts with the reference copy is reported to the Network Protocol before the start of initial validation and reaching the execution engine and consuming execution resources, so that a decision can be made about it. Consequently, network resources are allocated as much as possible to the validation of healthy and verified transactions.

Upon successful verification and confirmation of the full conformity of the Execution Permit with the decrypted copy from the Provisional State, the initial validation nodes perform the preliminary checks of initial validation based on the items specified by the Network Protocol, including the following:

- The signature algorithm type matches the received Execution Permit
- Digital signature validity
- Transaction structure
- Account balance
- Request validity
- And any other check defined by the Network Protocol.

After successful verification and completion of initial validation, the initial validation nodes, exactly in accordance with the roadmap designated in the respective Execution Permit, send the transaction — along with the Execution Permit and the per-permit encryption key — directly to the designated "execution domain" and, from among the parallel engines of that domain, to the execution engine designated in the Execution Permit.

The initial validation nodes and other network members are not permitted to make independent decisions at any stage of validation and routing; each relevant component, after the successful completion of the validation of its stage, is required to route the transaction to the next component and path without any independent decision and strictly in accordance with the instructions recorded in the Execution Permit.

### Phase 16: Execution Engine — Upon Receiving the Transaction Along with the Execution Permit and the Per-Permit Encryption Key, It Executes and Confirms the Transaction

The initial validation nodes, after successful verification of the Execution Permit and completion of initial validation, in accordance with the roadmap designated in the Execution Permit, send the transaction, along with the respective Execution Permit and the per-permit encryption key, to the execution domain and execution engine designated in the Execution Permit.

The execution engine designated in the Execution Permit, upon receiving the transaction along with the respective Execution Permit and the per-permit encryption key, completes the execution stages of the received transaction strictly in accordance with the instructions recorded in the Execution Permit. This execution includes state transitions, smart contract execution (if applicable), and any other native logic defined by the Network Protocol based on network policies in the Execution Permit.

During the execution of the transaction, in the event that the execution engine identifies a conflict or exceptional condition, the execution engine first re-verifies the Execution Permit received along with the transaction from the initial validation nodes. This re-verification is performed as follows:

- Decrypting the stored copy in the Provisional State: The execution engine, using the per-permit encryption key (which it received along with the transaction and the Execution Permit from the initial validation nodes), decrypts the encrypted copy of the Execution Permit stored in the Provisional State. Then, it compares the received Execution Permit accompanying the transaction line-by-line against the decrypted copy to ensure the authenticity and complete correctness of the permit.
- Reviewing the completed validation stages: After verifying the permit, the execution engine reviews the completed validation stages to ensure the correct performance of the designated components and the conformity of the roadmap with the Execution Permit instructions.

After re-verification and reviewing the completed stages, the execution engine sends the verification report and conflict information to the Network Protocol and waits to receive the final decision and instruction from the Network Protocol.

After receiving the Network Protocol's instruction regarding the identified conflict or exception, the execution engine avoids any independent decision-making and continues the execution stage in accordance with the received instruction. Decision-making regarding the continuation of the process (including re-execution in the execution engine, changing the path, or rejecting the transaction, and other cases) rests exclusively with the Network Protocol, and all relevant components — including the execution engine — are required to strictly execute the instruction and decision of the Network Protocol.

### Phase 17: Network Protocol — Mandatory Monitoring and Comparison of Expected Behavior and Outcome

After the transaction is executed and confirmed in the execution engine, and before the transaction enters the block, the Network Protocol enters the phase of monitoring the expected behavior and outcome, and compares the result obtained from the execution engine with the "expected behavior and outcome value" recorded in the Execution Permit.

- If the actual result from the execution engine matches the expected behavior and outcome recorded in the Execution Permit, the transaction is directed by the execution engine to the next member designated in the Execution Permit.
- In case of a mismatch between the execution result and the expected behavior or outcome: The Network Protocol first re-verifies the transaction's Execution Permit and reviews the completed validation and execution stages. If no cause for the mismatch is found in these reviews, the Network Protocol uses isolated simulation on a snapshot: it first takes a snapshot of the relevant state, then sends it to two different validation paths with different components and compares the three results with each other (the simulation result of path A, the simulation result of path B, and the actual execution result by the execution engine). This approach is the same for a transaction with an independent state, a shared state or root, or a transaction whose outcome depends on the outcome of an executing transaction, because a snapshot is an isolated simulation that does not change the live network state.

Decision-making regarding how to manage the mismatch — including continuing the process, rejecting the transaction, re-execution, issuing a new permit, changing the path, or re-validation via two different paths with different components and comparing their results, depending on the transaction's state (independent state, or a transaction with a shared state or root, or a transaction whose outcome depends on the outcome of an executing transaction) and/or using a snapshot (an isolated simulation) — rests exclusively with the Network Protocol, and all components are required to execute the instructions issued by the Network Protocol.

After identifying the mismatch and resolving it, the Network Protocol prepares an analytical report including the result of the Execution Permit verification, a review of the completed validation stages, the causes and supplementary information of the mismatch, and finally, the actions taken to manage and resolve the mismatch and the final result obtained. These reports are used to prevent recurrence of mismatches in future predictions and to increase certainty and accuracy in predicting the expected behavior and outcome of future transactions.

Why Should the Final Comparison Be Performed by the Network Protocol and Not the Execution Engine?

The question may arise as to why the execution engine — which has both the actual execution result and the expected behavior and outcome value recorded in the Execution Permit — does not perform this comparison itself and report the result to the Network Protocol. The answer lies in a fundamental principle: the separation of the decision-making layer from the execution layer.

The execution engine is the executor. The Network Protocol is the supervisor and decision-maker. If the execution engine itself compares the execution result with the expected value and declares "it matches," then the executor has become its own judge. This situation creates two fundamental risks:

- Risk of error concealment by a malicious or faulty execution engine: If the execution engine is malicious or suffers from a software error, it can report an incorrect result as "matching" and conceal the mismatch. In this case, a transaction whose execution result does not match the expected value enters the subsequent validation stages and causes an inconsistent state.
- Risk of lacking an independent reference for verification: Based on the AVP-DS capability, the Network Protocol is the decision-making authority and must be able to verify the correctness of the result completely independently of the execution layer. If the execution engine is the sole reference for comparison, there will be no independent layer to detect errors or violations by the execution engine.

This supervision does not create additional overhead. In simple transactions, this comparison is usually a comparison of two numerical values. In more complex transactions, such as smart contract calls, it is a comparison of a set of state changes, outputs, or conditions defined in the Execution Permit. However, in both cases, the comparison overhead is very small.

The independent supervision of the Network Protocol not only does not create additional overhead but also provides an independent layer for detecting errors or violations by network components. The final comparison of the expected behavior and outcome value with the actual execution result rests exclusively with the Network Protocol — not the execution engine. The execution engine can send the execution result to the Network Protocol, but the final judgment on conformity or non-conformity, and the decision on whether to continue or halt the process, is solely the responsibility of the Network Protocol. This principle ensures that no transaction with an inconsistent result enters the continuation of the validation process with an unhealthy state without supervision.

Why Must the Comparison After the Execution Engine and Before Consensus Be Mandatory?

The comparison of the actual execution result with the expected behavior and outcome value must be mandatory, because the monitoring of expected behavior and outcome is performed at the most precise and critical point in the transaction lifecycle: after the execution is completed in the execution engine and before the transaction enters the block. This position is not chosen randomly; rather, it stems from several fundamental principles:

- This point is the network's last opportunity to detect a mismatch before immutability.
   After the transaction enters the block and is finally confirmed in subsequent stages, the transaction's result becomes immutable and no mechanism can correct it. Therefore, comparing the result with the expected value is the network's only opportunity to prevent a transaction with an unhealthy state from occupying block space.
- Without mandatory enforcement, the "expected behavior and outcome" mechanism has no executive power.
   If the comparison of expected behavior and outcome is "optional" — meaning the Network Protocol "can" compare but is not obligated to — then the entire "expected behavior and outcome" mechanism degrades into an optional recommendation, not a protocol requirement. Transactions with mismatches can fill block space without any obstacle.
- The mandatory nature of comparing the expected behavior and outcome is aligned with the mandatory verification of the Execution Permit and the mandatory matching of the signed transaction with the verified Execution Permit.
These three are, in fact, complementary control gates at important points in the transaction validation lifecycle: mandatory verification of the Execution Permit and mandatory matching of the signed transaction with the verified Execution Permit at the very first moment of entry into the network, and mandatory monitoring of the expected behavior and outcome at the very first stage of the transaction’s entry into the block.
- Mandatory enforcement provides a structural guarantee:
   No transaction with an inconsistent result, given the Network Protocol's supervision, enters the block space.

Mismatch Prevents the Transaction from Entering Subsequent Validation Stages — Thus Freeing Up Validation Capacity for Healthy Transactions

"Mandatory comparison of expected behavior and outcome" does not mean "halting the entire network in case of a mismatch"; rather, it means preventing a transaction with a mismatch from entering subsequent validation stages, and consequently, block capacity is fully dedicated to healthy and clean transactions.

This approach is "Reducing Waste" and "Batch Preparation." By filtering out transactions with mismatches before entering the block, blocks contain a larger share of healthy transactions, block capacity efficiency increases (not raw block capacity), and validation capacity in the network is effectively optimized.

AVP-DS Does Not Oppose the Atomicity Principle; Rather, It Opposes the Waste of Resources Caused by Preventable Reverts. Each revert means the repeated return of the same transaction to the validation cycle and the occupation of network capacity without achieving a result. With network support of the AVP-DS capability, the Network Protocol strives to minimize the waste of processing power by monitoring unhealthy transactions from the moment of request and guiding healthy transactions to a result, not by removing the atomicity principle.

Other transactions in their parallel lanes are validated without stopping; each transaction has its own independent path. Therefore, a mismatch in one transaction does not halt the validation of other transactions — and this is one of the fundamental advantages based on the AVP-DS capability: as a result, the network remains fully active until the result of a transaction is obtained and the Protocol's decision is received, and it processes healthy transactions without stopping processing/execution.

More precisely: what may be time-consuming is the isolated simulation process on the snapshot. During this time, the network remains fully active and processes other transactions without stopping processing/execution. The final result is that the network's block capacity, instead of being wasted and filled with unhealthy transactions, is fully dedicated to healthy and clean transactions.

Isolated Simulation on Snapshot — A Uniform Approach for Both Types of Transactions

In case of a mismatch between the execution result and the expected behavior and outcome, the Network Protocol uses isolated simulation on a snapshot for re-examination. This approach is based on a fundamental characteristic of a snapshot: a snapshot is an isolated copy of the state, and simulation on it does not change the live network state. For this reason, unlike actual execution, which for transactions with a shared state must use the "shared path," simulation on a snapshot can be sent to two different validation paths with different components — without violating the "shared path" principle, because no conflict is created in the live state.

Isolated Simulation Process

The Network Protocol in this approach proceeds as follows:

- Taking a snapshot of the relevant state: The Network Protocol takes a snapshot of the relevant state:
   - For transactions with an independent state: a snapshot of the independent state (the relevant account or non-overlapping resource).
   - For transactions with a shared state or shared root (or dependent on the outcome of an executing transaction): a snapshot of the shared state at the correct point in the shared path — i.e., before the execution of this transaction and taking into account the order of related transactions — is taken. This snapshot records the shared state at the exact moment when the transaction in question should have been executed on it.
- Sending the snapshot to two different validation paths with different components: Each path simulates the transaction in isolation on the snapshot — without changing the live state. These two paths use different components (different validation nodes and execution engines) so that a possible error in one path is not repeated in the other.
- Triple comparison: The Network Protocol compares the three results with each other:
   - The simulation result of path A
   - The simulation result of path B
   - The actual execution result by the execution engine
- Analysis of results:
   - If all three results are identical: double confirmation of execution correctness is obtained.
   - If the two simulations are identical and differ from the actual result: the error is likely in the main executor (execution engine), and the Network Protocol can identify it as a suspicious component or one exhibiting abnormal behavior.
   - If the two simulations differ from each other: the error is in one of the simulation paths, and the Network Protocol needs further investigation (e.g., a third simulation in a third path).
   - If one of the simulations is identical to the actual result and the other differs: the error is likely in the differing simulation path.

"Network Protocol" is a logical layer, and simulation computations are performed by network components under protocol rules. To ensure correctness, the isolated simulation must be performed under the following conditions:

- Independence from the main executor: The simulation is performed by execution engines that did not execute the main transaction — so that a possible error of the main executor is not repeated in the simulation.
- Independence from initial validation nodes: The simulation is performed using a different path and combination from the initial validation nodes that validated the transaction — so that a possible error of the initial validation is not repeated in the simulation.

After receiving the simulation result, the Network Protocol compares it with the actual execution result, identifies the responsible step and component in case of deviation, and makes the final decision. Therefore, the Network Protocol is the decision-maker and comparator; however, the computation is performed by network components.

Detection of Forged, Replaced, or Manipulated Transactions Through Monitoring Expected Behavior and Outcome

In addition to the initial validation nodes, which at the very first stage of a transaction's entry into the network and before consuming processing resources identify forged, replaced, or manipulated transactions using the "mandatory verification of the Execution Permit" and "mandatory matching of the received transaction with the respective Execution Permit" mechanisms, the mandatory monitoring and comparison of the expected behavior and outcome with the result obtained from the execution engine by the Network Protocol also provides another defense layer for detecting such transactions.

Under a strict assumption, if an attacker or a malicious node obtains the private key corresponding to a transaction by recovering its signature and analyzing it, and then creates a new transaction with arbitrary content (for example, transferring assets to their own address) and replaces the original transaction with it — and this forged transaction, despite all AVP-DS protective measures (direct sending and no shared memory) and the improbability of access to all nodes (due to geographical distribution, the multiplicity of nodes, and encrypted communication) — passes through the control gates, the actual execution result after the execution engine will not match the "expected behavior and outcome value" recorded in the Execution Permit.

For example, if the Execution Permit expects that "10 TRX will be deducted from account A and added to account B," the execution engine after execution observes that:

- 10 TRX has been deducted from account A.
- 10 TRX has been added to account C.
- Account B's balance remains unchanged.

In this assumption (or any other similar assumption), the actual execution result will conflict with the expected behavior and outcome recorded in the Execution Permit, and this mismatch will be detected by the Network Protocol at this very stage.

Therefore, monitoring the expected behavior and outcome as a control gate before the transaction enters the block provides an independent and complementary defense layer against forged, manipulated, or replaced transactions. Combining this mechanism with the mandatory verification of the Execution Permit and the mandatory matching of the received transaction with the verified Execution Permit by the initial validation nodes creates a multi-layered defense mechanism for the network. Such that even if a forged, manipulated, or replaced transaction passes through the initial validation nodes layer, it will be detected in the next layer — namely, the matching of the execution engine's result with the expected behavior and outcome value recorded in the Execution Permit by the Network Protocol.

### Phase 18: Network — Transaction Entering the Block and the Start of the Consensus Process

After the Network Protocol confirms that the execution result conforms to the expected behavior and outcome, the transaction enters the consensus process upon entering the block.

The AVP-DS capability is not designed in a way that would cause any change or replacement in the network's fundamental mechanisms — including consensus layers, protocol policies, or core validation rules. This capability solely, through the separation of the decision-making layer from the execution layer, provides the possibility of dynamically utilizing new capacities using the addressing mechanism within the framework of the Execution Permit. This capability increases the final transaction confirmation capacity through the software-based creation of parallel validation paths. This capability manages the transaction from the request stage in the wallet until the final stage of the lifecycle and prevents conflicts before the transaction enters the network.

Throughout these stages, the Network Protocol remains the exclusive decision-making authority, and the components relevant to each transaction follow the instructions issued in the Execution Permit. Therefore, supporting networks can use their resources and capacities in a coordinated, dynamic, intelligent, and scalable manner, without any need for changes to the fundamental mechanisms, consensus, or core rules of the network.

The role of AVP-DS in this phase is solely to prepare an optimized output for consensus:

- Healthy and clean transactions: Transactions that have passed through the control gates of AVP-DS (admission filter, permit verification, initial validation, and mandatory comparison of expected behavior and outcome) reach consensus — as a result, blocks contain a larger share of healthy transactions, and block capacity efficiency increases.
- Reducing waste: Transactions with mismatches have been filtered out before entering the block and do not occupy block space — as a result, block capacity is fully dedicated to healthy transactions.
- Batch preparation: Since transaction dependencies and paths have already been determined in the Execution Permit, the block producer can arrange transactions more orderly in the block without the need for re-execution or repeated conflict checking.

### Phase 19: Network — Recording the Transaction and Execution Permit in the Ledger and Cleaning Up Temporary Data

In this phase, after the transaction reaches finality in the consensus process, the final result of the transaction, along with the "Execution Permit" (or its associated verifiable cryptographic commitment), is recorded in the network ledger. After final recording, the temporary data accompanying the transaction, as well as the temporary data related to the transaction that was stored in the network, are removed.

Cleaning Up Temporary Data:

- Removing the Encryption Key from the Operational Cycle: The "per-permit encryption key" (which had accompanied the transaction throughout its path) is never recorded in the ledger and, after the final recording of the transaction, is removed from the operational cycle.
- Removing the Copy Stored in the Provisional State: The encrypted copy of the Execution Permit that was retained in the Provisional State is removed from the Provisional State after the final recording of the transaction and permit in the ledger, so that the Provisional State contains only active and in-process data.

Transparency and Auditability in the Ledger

In many conventional networks, when a transaction is recorded in the network ledger, only items such as the final transaction result, the signature hash, the sender and receiver addresses, the amount and type of asset, and other public information are visible — and no information about the validation path and related components, including the responsible nodes or the execution engine, is present.

In contrast, with network support of the AVP-DS capability, it becomes possible to fully reconstruct the validation path alongside the public information. This transparency — the ability to reconstruct and audit — is among the benefits of network support of the AVP-DS capability. For this reason, the network stores the Execution Permit, or the verifiable cryptographic commitment associated with the transaction, along with other public transaction information, in the network ledger.

The information recorded in the ledger enables independent auditing, reconstruction of the transaction's execution path, verification of the performance of network components and monitoring of the behavior of related components (including nodes and engines), evaluation of validator performance, and analysis of the validation process — even years after finality.

### Overview of the Transaction Validation Path in the Network After Support of the AVP-DS Capability

```

┌───────────────────────────────────────────────────────────┐
│           1: User: Decision to submit a transaction                  │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│           2: Wallet: Initial transaction preparation                 │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 3: Wallet: Data collection and sending the transaction               │
│            request to the Network Protocol                           │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 4: Network Protocol: Receiving the transaction request               │
│                      from the wallet                                 │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 5: Network Protocol: Receiving required information                  │
│                      from network components                         │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 6: Network Protocol: Preventing Exceptions and Conflicts,            │
│    as well as Predicting Expected Behavior and Outcome               │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 7: Network Protocol: Creating parallel software                      │
│ validation lanes by selecting components and                         │
│ determining the transaction validation path                          │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│     8: Network Protocol: Issuing the Execution Permit                │
└────────┬─────────────────────────────────────────┬────────┘
          │                                                 │
          ▼                                                ▼
┌────────────────────┐          ┌──────────────────────────────────────┐
│ 9: Network Protocol    │          │ 10: Network Protocol: Sending the           │
│ Storing an encrypted   │          │ unencrypted Execution Permit along          │
│ copy of the            │          │ with the per-permit encryption key          │
│ Execution Permit       │          │ to the wallet                               │
│ using the per-permit   │          └─────────────────┬────────────────────┘
│ encryption key in      │                               │
│ the Provisional State  │                               ▼
└────────┬───────────┘          ┌──────────────────────────────────────┐
          │                         │ 11: Wallet: Displaying the                  │
          │                         │ transaction signing window to the           │
          │                         │ user and signing the transaction            │
          │                         └─────────────────┬────────────────────┘
          │                                              │
          │                                              ▼
          │                         ┌──────────────────────────────────────┐
          │                         │ 12: Wallet: Sending the signed              │
          │                         │ transaction along with the Execution        │
          │                         │ Permit and the per-permit encryption        │
          │                         │ key to the initial validation nodes         │
          │                         │ designated in the Execution Permit          │
          │                         └─────────────────┬────────────────────┘
          │                                              │
          │                                              ▼
┌───────────────────────────────────────────────────────────┐
│ 13: Initial Validation Nodes: Upon Receiving the Transaction Along   │
│ with the Execution Permit and the Per-Permit Encryption Key,         │
│ They Mandatorily Compare and Verify the Execution Permit             │
│ from the Wallet Against the Other Copy of the Same Permit Stored     │
│ in the Provisional State                                             │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 14: Initial Validation Nodes — Mandatory Matching                    │
│  of the Signed Transaction with the Verified Execution Permit        │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 15: Initial Validation Nodes: Upon Successful Verification and       │
│ Completion of Initial Validation, They Send the Transaction Along    │
│ with the Execution Permit and the Per-Permit Encryption Key          │
│ to the Execution Domain and Execution Engine Designated              │
│ in the Execution Permit                                              │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 16: Execution Engine: Upon receiving the transaction                 │
│ along with the Execution Permit and the per-permit encryption key,   │
│ It Executes and Confirms the Transaction                             │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 17: Network Protocol — Mandatory Monitoring and Comparison of        │
│                        Expected Behavior and Outcome                 │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 18: Network — Transaction Entry into the Block                       │
│               and Start of the Consensus Process                     │
└─────────────────────────────┬─────────────────────────────┘
                                   │
                                   ▼
┌───────────────────────────────────────────────────────────┐
│ 19: Network — Recording the Transaction and                          │
│  Execution Permit in the Ledger and Cleaning Up Temporary Data       │
└───────────────────────────────────────────────────────────┘

```
___
___
# Threat Model

The AVP-DS capability threat model defines the security assumptions, scope of responsibility, and the types of threats that this capability is designed to manage, mitigate, or repel.

The AVP-DS capability is a transaction lifecycle management, admission, scheduling, routing, and execution monitoring layer. This capability does not replace the consensus mechanism, validation rules, or security model of the Network Protocol. Therefore, ultimate responsibility for network security remains with the Network Protocol.

Security Assumptions

This capability is designed based on the following assumptions:

- The Network Protocol’s consensus algorithm is correctly implemented.
- The Finality mechanism is valid.
- Validators act in accordance with Network Protocol rules.
- Cryptographic algorithms and digital signatures are valid.
- Network authentication and access control mechanisms are in place.
- Communication between the wallet and the Network Protocol and validation nodes is encrypted.

If any of these assumptions is violated, responsibility for managing it rests with the Network Protocol.

Separation of Responsibilities

The AVP-DS capability is responsible for the following:

- Transaction admission management (Managed Admission)
- Issuing the Execution Permit and managing its lifecycle
- Transaction scheduling and routing
- Dynamic selection of initial validation nodes
- Selection of the execution domain and execution engine
- Two-level conflict management (prevention before entry and management after entry)
- Management of exceptions and mismatches
- Requiring mandatory verification of the Execution Permit at the first entry of the transaction into the network (performed by initial validation nodes)
- Requiring mandatory matching of the signed transaction content with the Execution Permit (performed by initial validation nodes)
- Requiring mandatory monitoring and comparison of the execution result with the expected behavior and outcome recorded in the Execution Permit (performed by the Network Protocol)
- Oversight of the correct enforcement of policies defined in the Execution Permit
- Detection of forged, manipulated, or replaced transactions (through the three control mechanisms above)

The Network Protocol is responsible for the following:

- Final validation of the transaction
- Execution of the consensus algorithm
- Block production and finalization
- Management of the global ledger
- Fundamental network security
- Mandatory comparison of the result obtained from the execution engine with the “expected behavior or outcome” recorded in the Execution Permit (as the executor of this mechanism, within the framework of the AVP-DS requirement)
- Final decision-making in case of a discrepancy or mismatch (including rejection, re-execution, re-validation, or any other action)

Threats Covered by the AVP-DS Capability

1. Attacks Based on Mempool Observation (Front-Running, Sandwich, Early Disclosure of Transaction Information, and Signature Analysis)

In conventional networks, when a transaction is sent from the wallet to the network, it enters mempool memory, is passed around among nodes, and is propagated across the entire network. As a result, as soon as transactions are propagated, they are exposed to attacks such as signature analysis, early disclosure of transaction information, Front-Running, transaction copying, and Sandwich Attacks.

With network support of the AVP-DS capability, this procedure changes fundamentally. From a hardware perspective, local memory space (mempool) still exists in each node; however, this space is no longer public and observable to all network components; rather, it is a private memory with restricted access dedicated to that specific node. The transaction, along with the Execution Permit and the per-permit encryption key, is sent directly from the wallet to the initial validation nodes designated in the Execution Permit — and not to all initial validation nodes in the network or to a memory with shared and public access.

As a result:

- There is no public transaction pool to observe.
- No global transaction queue is available for monitoring.
- No structural waiting period exists between public propagation and execution.

This change completely eliminates the attack surface arising from public observation of transactions.

2. Attacks Arising from Malicious Behavior of Network Components

Mandatory verification of the Execution Permit and mandatory matching of transaction content with the Execution Permit, at the first stage of the transaction’s entry into the network by initial validation nodes, act as an excellent point of reliance and a useful tool in the hands of the Network Protocol to facilitate the investigation and identification of unexpected behaviors of network components during transaction execution. With successful and mandatory verification of an Execution Permit, it can be ensured that:

- From the time the Execution Permit is issued by the Network Protocol until the very first moment of entry into the network, the admission of the transaction — within the framework of the roadmap, path, and permitted components recorded in accordance with the Execution Permit and the defined instructions — has reached the initial validation nodes.
- From the very first moment of entry into the network until the completion of validation stages in the execution engine, the Network Protocol, relying on mandatory monitoring and comparison of the expected behavior and outcome recorded in the Execution Permit with the validation result obtained from the execution engine, can — in the event of occurrence or identification of any change or deviation from the Execution Permit instructions — rely on these points of reliance to identify with higher precision the component exhibiting unexpected behavior.

A malicious or faulty component may attempt to:

- Send the transaction through a different path.
- Ignore the Execution Permit instructions.
- Change the order of execution stages.
- Send incorrect information to other components.
- Refuse to route the transaction to the next component.

3. Attacks Based on Changing the Path or Changing the Permit Components

After the Execution Permit is issued, no network component is permitted to independently change the following:

- The validation path
- The execution domain
- The execution engine
- Or the order of execution stages

Any independent change is detected during Execution Permit verification and leads to rejection of the transaction and submission of a violation report to the Network Protocol.

4. Attacks Arising from Conflicts in Shared State

Transactions that access a shared state (such as a liquidity pool, an exchange account, or a shared smart contract) are exposed to the risk of conflict and state inconsistency.

With network support of the AVP-DS capability, these transactions are identified before entering the network and, in accordance with the “Shared Path” policy and sequential validation simulation, are directed along a coordinated path. This approach prevents conflicts, Race Conditions, and state inconsistency.

5. Saturation and Denial-of-Service (DoS) Attacks

Sending a large volume of admission requests in order to reduce network efficiency.

The AVP-DS capability reduces such attacks through intelligent admission management, dynamic scheduling, and balanced load distribution among initial validation nodes, execution domains, and parallel execution engines. In addition, incomplete requests or requests conflicting with basic rules are filtered before occupying network resources.

6. Attacks Based on Predictable Structures

In many networks, fixed validation structures can become targets of coordinated attacks.

With network support of the AVP-DS capability, the selection of initial validation nodes, execution domains, and execution engines for each transaction is performed dynamically and based on Network Protocol policies. This feature reduces the likelihood of forming predictable structures.

7. Attacks Based on Spam Transactions

Sending large volumes of low-value or valueless transactions is usually done with the aim of occupying network capacity, creating long queues, or enabling statistical analysis by third parties.

With network support of the AVP-DS capability, the Network Protocol, by adopting a correct difficulty-oriented policy and allocating minimum resources to validating such transactions, prevents damage to real users and network validation components.

8. Mandatory Comparison of Expected Behavior and Outcome

Monitoring and comparison of expected behavior and outcome is performed at the most precise and critical point in the transaction lifecycle: after execution is completed in the execution engine and before the transaction enters the block. The Network Protocol compares the actual execution result of the transaction (after completion of execution in the execution engine) with the “expected behavior and outcome value” recorded in the Execution Permit. In the event of any deviation, the Network Protocol, for a more precise investigation, takes a snapshot of the live network state (at the moment before execution of the transaction), sends the snapshot to two different validation paths with different components, and compares the results obtained from the snapshot with the original transaction to confirm the deviation; the Network Protocol then identifies the responsible component.

### 9. Replay Attacks

Signed transactions in AVP-DS can only be used with their own dedicated Execution Permit and the per-permit encryption key specific to that permit. In addition, in combination with OTAK-NES, reuse of a Child Key is restricted by recording its consumption in the network State. As a result, replaying a transaction or an Execution Permit in other networks or at another time is not possible.

### 10. Detection of a Transaction Replacement Attack, with Network Support of the AVP-DS and OTAK-NES Capabilities, by Binding the Transaction Submission Request to Child Key n and Sending the Transaction with the Next Child Key n+1

The AVP-DS capability, in combination with the OTAK-NES security architecture, creates a multi-layered defense against this type of attack:

OTAK-NES: Preventing Operational Transactions from Being Signed by Keys with Access to Account Assets

Based on the OTAK-NES architecture:

Access Keys are never used to sign operational transactions; all transactions are signed with one-time Child Keys that are deactivated after a single use. As a result, no long-term signature from an Access Key accumulates in the network history.

- Long-term account keys (Access Keys) never sign operational transactions. These keys act only as the Root of Trust and are the basis for deriving Child Keys.
- Signing transactions is delegated solely to Child Keys, which are derived from the Access Key using HD Key Derivation based on TRC-102 and Hardened Derivation. Each Child Key has its own independent and dedicated public-private key pair that is distinct and different both from the account’s Access Key public and private keys and from other Child Keys of the account.
- Each Child Key is valid for only one transaction. After successful confirmation, its index is recorded in the network State as consumed, and reuse is rejected with the error CHILD_KEY_CONSUMED.
- Child Key derivation depends on the Seed and Chain Code, which are never published in transactions, blocks, or State and are available only to the owner and the owner’s wallet. The derivation path from Seed to private key is a one-way and non-invertible function; therefore, even if an attacker recovers the private key of a Child Key (or Access Key), the attacker cannot extract the Seed or Chain Code.
- Hardened Derivation makes recovery of the parent key from the child key impossible. In non-hardened derivation, combining the child private key with the parent public key and Chain Code can disclose the parent private key; hardened derivation closes this path.
- Cryptographic commitment through Merkle Root: Child Keys are organized in a Merkle Tree, and its Merkle Root is recorded in the account State. Each transaction must include a Merkle Proof of Child Key membership. Nodes verify this proof against the Merkle Root and the index last_used_child_index + 1, and there is no need to regenerate the derivation path.
- Bootstrap and Active Key deactivation: In networks without ZK, the wallet creates two independent keys at account creation: Owner Key and Active Key. The Active Key signs the Bootstrap transaction to register the Merkle Root related to the Owner Key, and after successful confirmation, the network automatically deactivates it.
- Rejection of Access Key transactions: After Bootstrap is completed, nodes reject any transaction directly signed with an Access Key with the error CHILD_KEY_REQUIRED.
- Independence of the Merkle Tree per Access Key: In multi-signature or multi-Active Key accounts, each Access Key has its own independent Merkle Tree, Merkle Root, and last_used_child_index; consumption of Child Keys of one Access Key does not affect the state of other Access Keys.
- As a result, after Bootstrap, Access Keys never appear on-chain as the signing identity of an operational transaction; each transaction is signed with an independent cryptographic identity; disclosure of one Child Key limits the scope of impact to that same transaction and the same asset being transferred; and the State size of each account remains constant regardless of the number of transactions.

Under a strict assumption, if an attacker intercepts the transactions of a child key sent from the wallet to the initial validation nodes designated in the Execution Permit, recovers the private key used for signing with the child key by using signature analysis algorithms, and then uses the obtained key to create new transactions and replace the previous transactions, the network — by binding the submission of the transaction request to one child key and sending the transaction with the next child key — can detect and stop the attacker’s attack. In this new approach:

one: The wallet signs the transaction submission request for receiving the Execution Permit with the child key at index n and sends the signed request only to the Network Protocol. The membership of this key is proven by a Merkle proof against the account’s registered Merkle root.

two: The Network Protocol, after registering the child key at index n as consumed, subsequently issues the respective Execution Permit and sends it to the requesting wallet.

tree: The wallet signs the transaction with the next child key at index n+1 and sends it, along with the received Execution Permit, without being placed in a public waiting layer (public mempool) and without being passed around among all initial validation nodes — directly by the wallet to the initial validation nodes designated in the Execution Permit — and not to all initial validation nodes in the network.

Now consider an attacker who has recovered the private key — the private key of child key n+1 — from the transaction signature:

- If, using the same private key, the attacker creates a new transaction and replaces the original transaction, and, based on the AVP-DS capability, sends it to all initial validation nodes designated in the Execution Permit — during mandatory verification of the Execution Permit (comparison of the permit accompanying the transaction with the copy stored in the Provisional State), mandatory matching of the received Execution Permit with the transaction content (parameter-by-parameter comparison), and in later stages during mandatory monitoring of expected behavior and outcome (comparison of the execution result with the value recorded in the Execution Permit) — the mismatch is detected and the transaction is stopped.
- If, using the same private key, the attacker sends a new transaction submission request to the network, the Network Protocol first registers the recovered child key as consumed and then issues a new Execution Permit. In this case, given the approach of sending the request signed with one child key and sending the transaction with the next child key:
  - The transaction must be sent to the network with the next child key;
  - Creating the next child key requires possession of the Seed and Chain Code;
  - The attacker cannot derive the Chain Code and Seed from the private key, because the derivation path from the Seed to the private key is designed as a one-way and non-invertible function;
  - The Seed and Chain Code are available only to the original account owner and the original account owner’s wallet.

As a result, the attack is stopped at this very stage.

In a more detailed explanation

If the attacker, considering the AVP-DS defense mechanisms — including:

- The large number and wide geographical distribution of initial validation nodes,
- The absence of a waiting space and public propagation of transactions (direct sending of the transaction from the wallet to the designated nodes, without being placed in shared memory or a public queue),
- And the direct sending of the transaction from the wallet to all initial validation nodes designated in the Execution Permit

can:

- Intercept all transactions sent to the initial validation nodes;
- Recover the private key of the sent transaction by using signature analysis;
- Then, using the obtained private key, create a new transaction, replace the previous transaction, and send it to the same initial validation nodes;

the network, by binding:

one: The sending of the transaction request by the wallet using one child key (for example, index n);

two: The issuance of the respective Execution Permit by the Network Protocol after registering the child key as consumed and sending the issued Execution Permit to the requesting wallet;

tree: The sending of the transaction by the wallet to the network using the next child key (n+1);

can detect and stop the transaction replacement attack.

- If the attacker recovers a child key, creates a new transaction, and replaces all wallet transactions sent to the initial validation nodes with his own transaction: that transaction does not match the accompanying Execution Permit, and based on the AVP-DS capability — through mandatory verification of the Execution Permit accompanying the transaction and mandatory matching of the received Execution Permit with the transaction accompanying the permit by the initial validation nodes, and in later stages during monitoring of expected behavior and outcome — it is identified and stopped.
- If the attacker uses the recovered private key to send a new transaction submission request to the network: the network issues a new Execution Permit and sends it to the attacker’s wallet. The attacker then must create the next child key to send the transaction. Creating a child key requires access to the account’s Seed and Chain Code. The attacker cannot create the next child key and send the new transaction, because the derivation path from the Seed to the private key is designed as a one-way and non-invertible function.

As a result, the attack is stopped at this very stage.

### Threats Outside the Scope of the AVP-DS Capability’s Responsibility

The following are outside the scope of the AVP-DS capability’s responsibility and are managed by the Network Protocol or network infrastructure:

- Attacks against the consensus algorithm
- Theft of users’ private keys (at the long-term key level) if the network does not support OTAK-NES
- Compromise of users’ wallets

Multi-Layered Defense in the Combination of AVP-DS and OTAK-NES

The combination of the AVP-DS capability with the OTAK-NES security architecture creates a multi-layered defense mechanism against a wide range of known and unknown threats:

- Layer One (Prevention of Key Access): OTAK-NES, using one-time Child Keys, Hardened Derivation, and protection of the Seed and Chain Code, makes it impossible for an attacker to access the operational signing key.
- Layer Two (Prevention of Observation): AVP-DS, by removing the public mempool and sending the transaction directly to the designated nodes, eliminates the possibility of transaction observation by an attacker.
- Layer Three (Permit Verification): AVP-DS, through mandatory line-by-line verification of the Execution Permit in the Provisional State, prevents acceptance of a manipulated permit.
- Layer Four (Transaction Matching with Permit): AVP-DS, through mandatory matching of the signed transaction with the Execution Permit content, prevents acceptance of a forged or manipulated transaction.
- Layer Five (Mandatory Monitoring and Comparison of Expected Behavior and Outcome): The Network Protocol, through mandatory monitoring of the transaction execution result after the execution engine against the expected behavior and outcome value recorded in the transaction’s Execution Permit, identifies and stops transactions with deviations.
- Layer Six (Conflict Management): After supporting the AVP-DS capability, the network, through proactive conflict management and sequential validation simulation, prevents state inconsistency.
- Layer Seven (Utilization of Past Experience): For each identified conflict, mismatch, exception, or conflict, the network prepares an analytical report containing the cause, manner of identification, actions taken, and final outcome, and sends it to the Network Protocol. The Network Protocol uses this information to improve Execution Permit issuance policies, selection of the validation path, validation nodes, execution domain and execution engine, and to prevent recurrence of similar issues in future transactions.

The Network Protocol makes it possible, by analyzing the network state and utilizing past experience, to select a more appropriate validation and execution path for each request and to prevent recurrence of identified deviations in the future.

These seven layers create readiness not only against current threats but also against future threats (including attacks based on quantum computers); because the combination of OTAK-NES (using one-time Child Keys and Hardened Derivation) and AVP-DS (with multi-layered verification and removal of the public mempool) preserves the other layers as backup defense even if one layer is broken.

### Summary

The AVP-DS capability, through removal of the public mempool, intelligent admission management, Execution Permit issuance, deterministic definition of the transaction execution path, mandatory verification of Execution Permits, mandatory matching of transactions with verified Execution Permits, exception management, mandatory monitoring of expected behavior and outcome by the Network Protocol, and oversight of the enforcement of defined policies, significantly reduces the attack surface at the transaction admission and execution layer.

The combination of this capability with the OTAK-NES security architecture creates a multi-layered defense mechanism in which each layer repels specific threats, and if a threat passes one layer, the subsequent layers are ready to detect and counter it. This combination enables the network to resist a wide range of known and unknown attacks, including transaction forgery and manipulation.

However, the AVP-DS capability is not responsible for the consensus algorithm or the fundamental security of the Network Protocol. This capability acts solely as a complementary layer that manages and controls the transaction lifecycle from the admission stage until final monitoring after recording in the ledger.
___
___
# Adding the AVP-DS Capability to Other Scalability Solutions

Improving scalability has long been one of the primary research objectives in blockchain technology, and numerous technical solutions have been proposed to achieve this goal. Most existing solutions increase transaction throughput by altering one or more fundamental components of the blockchain structure — such as the consensus algorithm, ledger organization, execution model, or transaction execution flow.

With network support of the AVP-DS capability, the same objective is pursued with a fundamentally different technical philosophy.

Instead of redesigning the consensus protocol, partitioning the global ledger, modifying the account model, or replacing the native validation mechanism, an integrated transaction lifecycle management mechanism is introduced that dynamically and intelligently manages transactions from admission into the network until their final recording in the global ledger. This capability remains compatible with all existing designs without changing any of the fundamental components of the network.

After receiving the required information in the form of a transaction submission request from the wallet — and after monitoring the real-time load and receiving the required and supplementary information from network components — the Network Protocol, by identifying and determining the policies related to the transaction's state (independent state, shared state or shared root, or a transaction whose outcome depends on the outcome of an executing transaction) and based on conflict prevention policies and the required difficulty level, evaluates the current operational state and issues the respective Execution Permit in two versions by creating a parallel software validation lane that includes the validation roadmap, addressing, routing, and directing the transaction to the designated components (and not the entire hardware capacity of the network).

The Network Protocol encrypts one copy of the Execution Permit using a per-permit encryption key and stores the encrypted permit in the Provisional State; then, it sends the same per-permit encryption key — with which the copy stored in the Provisional State was encrypted — along with the second unencrypted copy of the Execution Permit, to the wallet — the transaction submission requester.

Upon receiving the Execution Permit along with its per-permit encryption key, the wallet enables the user to sign the transaction. After the user signs the transaction, the wallet sends the signed transaction, along with the Execution Permit and the per-permit encryption key (which is used to decrypt the stored copy of the permit in the Provisional State), directly to the initial validation nodes designated in the Execution Permit, and not to all initial validation nodes in the network.

From this point onward, every network component — including validation nodes, execution engines, and other relevant components — executes and validates the transaction exclusively based on the information contained in the Execution Permit and the policies defined by the Network Protocol, without independently redefining or altering the transaction's execution path.

### Interoperability of Heterogeneous Components via the Execution Permit

Beyond maintaining compatibility with existing components, the AVP-DS capability creates a novel mechanism among various network components — in addition to the conventional communication layer mechanism — an interoperability that was previously impossible.

In conventional networks, each network component (validation node, execution engine, execution domain) operates independently based on its internal logic, and coordination among the components of a network — especially when a network decides to support multiple signature algorithms, various components with different processing capacities, a set of different validation and consensus mechanisms, or different functionalities — is sometimes impossible or requires complex and costly coordination mechanisms.

The AVP-DS capability determines and specifies these coordinations via the Execution Permit, per transaction, for the components related to the validation of that transaction at each stage of validation; such that:

- What must be done — specific instructions per component for each transaction, from the moment of entry until final recording in the ledger.
- Where it must be sent — precise addressing and dedicated routing per transaction; each component, in accordance with the received Execution Permit, after completing the transaction's execution, routes it along with the Execution Permit and the per-permit encryption key to the next component specified in the Execution Permit.
- Which path it must traverse — the complete validation and execution roadmap, including initial validation nodes, execution domain, execution engine, and other designated components.
- Based on what mechanism it must operate — scheduling policies, conflict management, permitted signature algorithm, influenced by the degree of certainty in predicting the expected behavior and outcome.

In this manner, the Execution Permit acts as a common language among heterogeneous components: nodes with different processing capacities, engines with different functionalities and speeds, and domains with different validation policies — all within the framework of a single Execution Permit and in a coordinated manner, serving the network's validation and on a per-transaction basis. This interoperability is achieved without the need to change the internal logic of any component, and solely through addressing, routing, and the roadmap recorded in the Execution Permit.

The result is something that was previously impossible: bringing together various components with different functionalities into a coordinated set — without redesigning them, without imposing uniformity, and without the need for costly mechanisms.

### AVP-DS: A Complement to Existing Scalable Technologies and Highly Compatible for Integration with Them

1. In Case of Integration with Sharding

Sharding enables parallel transaction execution by partitioning the network and ledger state into multiple independent or semi-independent parts. However, managing validation paths, resource allocation, and coordination among transactions involving multiple shards remain significant challenges in this structure.

With network support of the AVP-DS capability, the Network Protocol, using the Execution Permit mechanism and address-based parallel validation paths, enables the organization and routing of transactions within each shard. Additionally, the Network Protocol manages and coordinates the required execution paths for cross-shard transactions through Execution Permits.

In such a structure, the Network Protocol, based on the AVP-DS capability and the Execution Permit mechanism, assists in selecting appropriate validation paths, allocating processing resources more efficiently, and reducing interference among independent processes.

The AVP-DS capability does not replace cross-shard consensus mechanisms, state coordination, or the guarantee of atomicity for cross-shard transactions; rather, it makes the management of transactions dynamic and intelligent based on the sharding structure and the network's validation policies.

2. In Case of Integration with Layer 2 Solutions

Layer 2 solutions attempt to reduce the execution load on Layer 1 and increase the overall network capacity by moving a portion of transaction execution to environments outside the main chain.

The AVP-DS capability enables the Network Protocol to take on the responsibility of managing and directing validation paths alongside these solutions. If supported, the Network Protocol routes transactions to appropriate execution environments in Layer 1 or Layer 2 using the Execution Permit mechanism, and organizes parallel validation paths in each environment based on Execution Permits and available capabilities.

This approach assists in better managing transaction flows, more effective use of execution resources, and more orderly coordination between validation and settlement stages.

The AVP-DS capability does not replace Layer 2's specific security mechanisms, including proof systems, settlement guarantees, or their finalization mechanisms. These responsibilities remain with the Layer 2 structure and the Network Protocol.

3. In Case of Integration with Block Size Scaling

Increasing block size is one method to increase the network's nominal capacity for admitting transactions. However, larger blocks alone do not guarantee that all created capacity is utilized effectively.

The AVP-DS capability enables the Network Protocol to improve the efficiency of utilizing existing capacity by managing validation paths and identifying inconsistent, incomplete, or invalid transactions before they enter the final execution and block process.

Furthermore, by organizing independent transactions into parallel validation paths and better managing execution dependencies, the Network Protocol utilizes network resources more orderly and effectively.

Consequently, the AVP-DS capability ensures that alongside block size scaling, the operational efficiency of the created capacity is improved. Transactions pass through the control gates of AVP-DS (admission filter, permit verification, initial validation, and mandatory comparison of expected behavior and outcome) and then reach consensus — as a result, blocks contain a larger share of healthy transactions, and the efficiency of effective block capacity increases.

4. In Case of Integration with Signature Algorithm Optimization

Signature algorithm optimization, including the use of faster implementations, hardware acceleration, and new cryptographic algorithms, plays a significant role in increasing the efficiency of transaction validation.

The AVP-DS capability enables the Network Protocol to route validation paths based on the permitted signature algorithm of each transaction and the software or hardware capabilities of network nodes, using the information in the Execution Permits.

For example, if a transaction uses a specific signature algorithm, the Network Protocol, within the Execution Permit, routes the transaction to validation paths and nodes that have better implementation and compatibility with that algorithm.

Furthermore, transactions whose signature validations are independent of each other are executed via parallel paths. This capability, alongside optimized cryptographic algorithm implementations, including post-quantum algorithms, increases the efficiency of the validation process — provided that the relevant algorithms are accepted and supported as a software capability by the Network Protocol.

The AVP-DS capability is not designed to replace existing scalability technologies; rather, it functions as a complementary capability alongside them. This capability, through dynamic management of validation paths, intelligent allocation of execution resources, and routing transactions based on Execution Permits, improves the efficiency of sharding, Layer 2 solutions, block size scaling, and signature algorithm optimization.

Ultimately, the extent and manner of this integration depend on compatibility with the Network Protocol, security guarantees, and the network's operational policies.

### Technical Position of the AVP-DS Capability

From a technical perspective, the AVP-DS capability operates as an integrated transaction lifecycle management layer within Layer 1. Unlike other scalability approaches:

- Sharding increases capacity by partitioning network state and the ledger.
- Layer 2 increases capacity by moving execution outside the main chain.
- Block size scaling increases capacity by enlarging individual blocks.
- Consensus optimization, by cleansing incoming transactions. (Note: This is translated literally from the text, likely meaning "by cleansing incoming transactions")

The AVP-DS capability increases the network's operational capacity through intelligent lifecycle management, dynamic validator selection, creation of parallel validation lanes, execution domain classification, intelligent execution engine selection, Execution Permit-based validation management, and proactive conflict resolution, while leaving all fundamental components of the blockchain structure unchanged.

For this reason, the AVP-DS capability is designed as a complementary Layer 1 mechanism and coexists with future scalability technologies.

### AVP-DS: A Jack-of-All-Trades Solution

The AVP-DS capability is a jack-of-all-trades solution; because it neither replaces any existing scalability solutions nor competes with them. This capability is compatible with any network structure — centralized or decentralized, sharded or monolithic, Layer 1 or Layer 2 — and with any consensus mechanism — sequential or parallel, and with various signature models, classical or post-quantum — and increases their efficiency alongside them.
___
___
# The AVP-DS Capability Vision for the Network

"The true innovation of AVP-DS is not parallel validation of transactions itself; it is determining the routing path of transactions across the network for their confirmation, based on addressing and the components specified in the permit issued by the Network Protocol.

This capability is one of the fundamental capabilities in blockchain networks built on the separation of the Decision Layer from the Execution Layer."

Separation of the Decision Layer from the Execution Layer

One of the fundamental principles of the AVP-DS capability is the separation of the Decision Layer — responsible for deciding the routing and confirmation path of a transaction — from the Execution Layer, i.e., the components responsible for validating and confirming the transaction in the network.

In many conventional blockchain architectures, once a transaction enters the network, its validation and execution path is determined gradually and based on the internal state of the network. In this model, routing decisions are made concurrently with the transaction's entry into the network and throughout the processing stages, and different network components may make independent decisions at different stages of the process.

The AVP-DS capability fundamentally changes this approach.

In AVP-DS, before the transaction enters the network, its complete validation and execution path is determined. This path is recorded in the form of an Execution Permit, which enters the network alongside the transaction. From that moment onward, all network components are required to follow the path defined in the Execution Permit, and no independent decision-making regarding path changes or re-routing of the transaction is permitted outside the framework of the permit.

In other words, the Execution Permit is the execution blueprint of the transaction, and all network components act according to this blueprint and within the framework of the Network Protocol's rules.

### The Intelligent Decision Layer

In this approach, the AVP-DS capability provides a foundation for intelligent management and routing of transactions, enabling the determination of the appropriate execution path before the transaction enters the network.

Based on the transaction's information, the real-time state of the network, and the policies of the Network Protocol, this mechanism determines the following:

- Which initial validator nodes should perform the validation.
- Which execution domain the transaction should enter.
- Which parallel execution engine within that domain should execute the transaction.
- How the complete lifecycle of the transaction — from admission to final registration in the ledger — should proceed.

As a result, the transaction's path is determined before it enters the network, and network components subsequently act in accordance with the path specified in the Execution Permit.

### Independence from Redesign and Rework

The innovation of AVP-DS is not the creation of parallel execution engines or an increase in the number of initial validator nodes.

The core innovation is providing the capability to route transactions from the moment of entry to registration in the ledger, based on the permit issued by the Network Protocol.

For this reason, the AVP-DS capability is not limited to a specific number of initial validator nodes, execution domains, or parallel execution engines.

Whenever the Network Protocol adds new processing capacity to the network, AVP-DS can, through the addressing mechanism and the permits issued, utilize that capacity within parallel validation and execution paths.

Therefore, AVP-DS imposes no fixed ceiling on the expansion of validation and execution paths.

As network capacity grows, the possibility of dynamic and targeted expansion of parallel validation paths — through the use of additional parallel execution engines within the same domain — is provided, and this new capacity is used, based on the issued permits, to route transactions, without any need to rework the logic or base design of the network.

### Intelligent Addressing: The Core of AVP-DS

Although this capability encompasses concepts such as the Execution Permit, execution domains, parallel execution engines, conflict management, and auditing, all of these capabilities rest on a single foundational concept:

Intelligent addressing of the transaction, before it enters the network.

In essence, AVP-DS determines the execution path of each transaction before it enters the network — based on addressing and the permit issued by the Network Protocol — and communicates this path to the selected network components through the Execution Permit.

From this perspective, the Execution Permit is the precise address of the transaction and the complete navigation map of its movement within the network.

This foundational concept enables the creation of parallel validation and execution paths, conflict management, auditing, full coverage of the transaction lifecycle, and effective utilization of the network's new capacities.

### The Principle of Neutrality

The AVP-DS capability makes no change to the network's consensus mechanism, governance model, ledger structure, account model, or native validation rules.

Furthermore, this capability imposes no new role on network components.

All decisions regarding consensus, block production, finality, and the policies of transaction validation and execution remain exclusively under the authority of the Network Protocol.

The role of AVP-DS is to provide the ability to determine the appropriate execution path for each transaction before it enters the network, and to keep network components aligned with the determined path throughout the transaction's lifecycle.

### Here is the English translation of your exact text, preserving its structure and emphasis, and now also including the closing six-line statement.

### Why AVP-DS?

"It is more rational," because instead of adding new mechanisms, it does not change the native rules and laws of the Network Protocol. The Execution Permit — encompassing everything from addressing and the designation of initial validators, to the determination of the domain and the least-loaded execution engine from among the execution engines of a domain, to the registration of the transaction in the ledger — is entirely regulated by the Network Protocol and within the framework of existing policies, and no external component or new intermediary layer is imposed on the network. This means minimal implementation cost, maximal compatibility, and the elimination of any risk of incompatibility through the use of existing mechanisms.

"It is more intelligent," because the decision regarding the path of each transaction is made before the transaction enters the network — not after entry, amid crowded queues and unnecessary competition. This means that, instead of "reacting to existing conditions or conflicts," "predicting --- determining conditions or conflicts" takes place. As a result, architectural bottlenecks are eliminated, public queues disappear, and load distribution occurs in real time, based on addressing and the correct and optimal use of existing capacities.

"It is more scalable," because — it is not limited to a specific number of nodes, domains, or execution engines — based on the Execution Permit issued by the Network Protocol, each transaction is routed to the validation nodes and the least-loaded execution engine from among the execution engines of a domain. As a result, each transaction uses only the components specified in the Execution Permit — not the entire validation capacity of a network. In this manner, the allocation of resources and the execution of each transaction are carried out based on the decision of the Network Protocol. Whenever new capacity is added to the network, the AVP-DS capability causes the Network Protocol to utilize that capacity, without any change to the base logic, within parallel validation and execution paths, and to use the new capacity toward increasing the volume of validated transactions. This means that the growth of network capacity and the increase in transaction confirmation capacity proceed simultaneously and in the same direction as the increase in incoming transactions to the network.

"It is more dynamic," the AVP-DS capability provides the Network Protocol with the possibility of dynamic decision-making regarding the routing of transactions, the selection of the components responsible for execution from among all execution components, and the determination of the signature algorithm to be used. This dynamism can be expressed in four principal dimensions:

- Dynamic formation of parallel validation lanes: the Network Protocol, based on the volume of incoming transactions, forms parallel validation lanes in real time. This means that the number of active lanes is determined in real time and in proportion to the actual load of the network — not in advance or in a fixed manner. As a result, the network can, with any change in incoming volume, without the need for redesign or rework of the validation structure, align itself with the new conditions.
- Dynamic routing: the Network Protocol, through the Execution Permit, specifies the routing path of each transaction and the components designated for its validation and execution. This decision is made in real time and based on the current state of the network, and is recorded in the Execution Permit.
- Dynamic execution: the Network Protocol, by monitoring the load of the parallel engines of a domain at the moment of issuing the Execution Permit, routes and sends the transaction to the least-loaded execution engine from among the parallel execution engines of a domain. Hence, considering the volume of incoming transactions and the available processing capacity, the possibility of expanding and adjusting parallel validation paths for the network is always provided.

Dynamic selection of the signature algorithm: the principle of separating the Decision Layer from the Execution Layer provides the possibility for the network to simultaneously support multiple signature algorithms, without being obligated to use all supported algorithms simultaneously. Initially, new signature algorithms are added to the set of algorithms under the network's software support, according to the required security levels, the functional characteristics of each algorithm, and the operational conditions of the network. Then the Network Protocol, taking into account the strengths and weaknesses of the supported algorithms and based on real-time monitoring of the conditions and needs of the network, at the time of issuing the Execution Permit for each transaction, determines the permitted algorithm for signing that transaction and specifies it in the Execution Permit. The wallet also signs the transaction in accordance with the Execution Permit and using that same determined algorithm, and sends it to the network.

In this approach, the decisions regarding addressing, routing and directing, and the selection of the transaction's signature algorithm are determined by the Network Protocol in the form of the Execution Permit for each transaction, and are communicated to the wallet and the execution components. In this manner, the AVP-DS capability causes the network — without any change to the consensus mechanism, the ledger structure, the account model, or the native validation rules — to provide the possibility of a more dynamic compatibility of the transaction execution process with the capacities, security requirements, and operational conditions of the network.

### The AVP-DS capability means:

network growth,
the addition of hardware and software capacities,
and an increase in the capacity to confirm transactions through parallel validation paths;

all of this through the separation of the Decision Layer from the Execution Layer, without any change to the fundamental mechanisms of the network, and through the routing and addressing of each transaction based on the Execution Permit issued by the Network Protocol.
___
___
