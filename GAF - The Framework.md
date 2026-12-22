![][image1]

# The Framework

## **Gitarius Automation Framework**

# **OVERVIEW**

The **Gitarius Automation Framework (GAF)** is a standardized architectural and operational system designed to build scalable, reliable, and verifiable AI-driven automations.

As organizations move from simple task automation to complex AI ecosystems, the primary risks become **data fragmentation**, **AI hallucinations**, and **technical debt**. The GAF mitigates these risks by enforcing a strict separation between business intelligence (the rules) and technical execution (the code).

### **The Three Pillars of GAF**

1. **Truth over Logic:** Every automation must be grounded in a "Unified Source of Truth" (USoT). An agent is only as good as the data it can access; therefore, the data architecture must precede the automation script.  
2. **Modular Assembly:** Complex systems are never built as a single unit. They are assembled from "Tier 1" modular tasks that are individually validated, ensuring that errors can be isolated and corrected without collapsing the entire workflow.  
3. **Declarative Governance:** By using a "Brain vs. Hands" approach, we ensure that business rules are stored centrally. If a business process changes, you update the "Brain" once, and all "Hands" (automations) immediately follow the new mandate.

### **The Core Objective**

The goal of this framework is to transition from **"Ad-Hoc Scripting"** (where every bot is a silo) to an **"Autonomous Ecosystem"** where every agent operates under a shared set of laws, schemas, and connection maps.

By following the GAF, teams can ensure that their automation library is:

* **Predictable:** Every task follows the same 4-Step Protocol.  
* **Scalable:** New modules can be added without breaking existing ones.  
* **Auditable:** Every action is mapped back to a specific entity and storage node.

# **CORE  ARCHITECTURE**

The GAF operates on a **Dual Architecture** that strictly separates "System Intelligence" from "Task Execution." This decoupling ensures that while individual automations may change, the logical rules governing the business remain centralized, consistent, and protected.

#### **1\. The Brain (core-knowledge)**

The "Brain" is the **Control Plane** of the framework. It contains no execution logic (code); instead, it houses the "Laws" and "Maps" that define how the entire ecosystem must behave. It acts as the **Unified Source of Truth (USoT)**.

* **Storage Map:** The master directory of the ecosystem. It maps every data entity to its physical location (e.g., specific Google Sheets, SQL tables, or API endpoints) and includes the metadata required to connect to them.

* **Data Dictionary:** The semantic layer. It defines exactly what every data field *means* to ensure AI agents and scripts interpret data with 100% accuracy.

* **Schema Registry:** Technical blueprints (JSON/SQL) used to validate data. Every "Hand" must check its output against these schemas before writing data to prevent system pollution.

* **Task Registry**: The central catalog of all identified tasks. It tracks IDs, versions, and dependencies, with a **Status** field indicating its lifecycle:

  * **DRAFT**: Requirements captured; not yet approved or implemented.

  * **APPROVED**: Requirements approved; ready for implementation.

  * **IN\_DEVELOPMENT**: Implementation in progress.

  * **VALIDATED**: Phase 3 validation passed; ready to deploy.

  * **ACTIVE**: Deployed to production; live and in use.

  * **DEPRECATED**: Retired or superseded; used when removing a task from active use.

  The Status is about the version that is being worked on. A deployed task also has a **production record** with the version that is live, so an update in Test never hides what runs in Production.

* **Environment Reference:** The credential mapping guide. It defines the required environment variables for each storage node, ensuring strict separation between Test and Production environments.

* **System Instructions:** The foundational operating procedures and behavioral constraints that dictate how agents initialize, validate, and execute tasks..

#### **2\. The Hands (automations library)**

The "Hands" represent the **Data Plane**. This repository contains the functional tools, scripts, and AI agents that perform specific business actions.

* **Modular Task Location:** Each automation is isolated in its own location or folder.

* **Task Manifests:** Every "Hand" must have a manifest. This explicitly declares which specific parts of the "Brain" (entities and storage nodes) the automation is authorized to touch.

* **Execution Scripts:** The actual Python, JavaScript, Node, or No-Code configurations that carry out the work.

* **Environment Segregation:** A strict boundary between the **Test Environment** (sandbox builds/validation) and the **Production Environment** (live execution of "Active" tasks).

* **The Deployment Bridge**: The standardized process for promoting a task from Test → Production. Graduation occurs only after a task passes the Phase 3: Validation gate and is marked **VALIDATED**, triggering a status update to **ACTIVE** in the Task Registry.

* **Shared Utilities:** Common connectors and helper functions that allow the "Hands" to communicate with the "Brain" securely.

#### **3\. The Operational Mandate**

The relationship between these two components is governed by a strict rule of **Declarative Access**:

* **No Ghost Data:** A "Hand" is strictly forbidden from accessing any data source not explicitly declared in its **Task Manifest**.

* **Promotion via Validation**: No script enters the Production environment until its status in the Task Registry is officially updated to **ACTIVE** following a successful Phase 3 validation and Environment Reference check.

* **Centralized Governance:** When a business rule or data structure changes, it is updated once in "The Brain." This change instantly flows down to every "Hand," ensuring the entire library remains synchronized without manual code refactoring for every individual script.

# **CORE AUTOMATION CONCEPTS**

### **1\. Architectural Grounding (The Unified Source of Truth)**

The framework operates on the principle that an automation is only as intelligent as the data it references. To prevent hallucination and data silos, every agent must be tethered to a verified dataset.

* **The Single Reference Point**: All agents, whether performing a **Simple** notification or **Complex** reasoning, must pull from and write to the USoT. Bypassing the verified architecture to use "shadow data" or local files is strictly prohibited.  
* **Architecture as a Prerequisite**: Defining the data architecture is not a side task; it is the primary requirement for building any automation. A script cannot be written until its data dependencies are mapped in the *Storage Map* and its fields are defined in the *Data Dictionary*.  
* **Scalability via Standardization**: By enforcing a unified architecture, the solution becomes horizontally scalable. New agents or automations can be "plugged in" to the existing USoT without needing to redesign the data layer, as they simply inherit the existing "Laws" and schemas from the **core-knowledge** repository.  
* **The "Source of Truth" Mandate**: If data does not exist in the USoT, it does not exist for the automation. This ensures 100% predictability and allows for centralized updates—change a schema in the "Brain," and every "Hand" across the library instantly follows the new rule.

### **2\. Incremental Modular Automation (The "Lego" Approach)**

This concept dictates that complex systems should not be automated as a single, monolithic entity. Instead, the approach is to break down a project into its smallest functional components.

* **Decomposition**: Divide complex, multi-step tasks (Tier 3 Complexity) into a series of **Simple (Tier 1\)** tasks.  
* **Bottom-Up Implementation**: Automate and validate these individual simple tasks first to ensure each granular action is 100% compliant with the USoT and the 4-Step Protocol.  
* **Orchestration**: Once the simple modules are functional and verified, "assemble" them into a complex automation by putting the small, validated automations together.  
* **Benefit**: This reduces development risk, makes troubleshooting easier, and allows for the reuse of simple "Lego-block" automations across different workflows within the framework.

### **3\. The 3-Phase Process (The Workflow)**

This is the **operational lifecycle** of an automation project. It governs the human workflow and project management stages required to move an idea from a request to a production-ready tool. It ensures that no development begins without a validated blueprint and no tool is deployed without a rigorous quality gate.

* **Phase 1: Gather & Document** (The Blueprint)  
* **Phase 2: Build** (The Implementation)  
* **Phase 3: Validate & Test** (The Quality Gate)

### **4\. The 4-Step Protocol (The Engineering Standard)**

This is the **technical procedure** followed **within the Build phase**. It is the mandatory engineering sequence used to construct a GAF-compliant automation. Rather than just "writing code," this protocol ensures the developer or AI follows a standardized method to reference the Unified Source of Truth—reading manifests, mapping storage, and interpreting entity semantics before any data processing is implemented.

* **Step 1: Identify the Task** (Read Manifest)  
* **Step 2: Locate the Data** (Consult Storage Map)  
* **Step 3: Define & Validate Data** (Semantics \+ Schema)  
* **Step 4: Construct the Script** (The Build)

## **Architectural Grounding: The Unified Source of Truth (USoT)**

The Unified Source of Truth (USoT) is the mandatory architectural foundation of the GAF. It ensures that every AI agent and automation script references a single, verified dataset, eliminating data silos and reducing the risk of "AI hallucinations". By aligning infrastructure complexity with a company’s technical maturity and budget, the USoT provides a scalable foundation for everything from simple alerts to high-context reasoning tasks.

Depending on operational needs, the USoT can be established using one of these four tiered architectures:

* **Hybrid Managed Documentation Hub (The "Manual-to-Auto" Bridge)**: A dual-layer system that uses a structured "Index" (like Notion or Airtable) for metadata and a "Repository" (like Google Drive) for complex files. This is the ideal entry point for transitioning teams, as it replaces fragmented spreadsheets with a single, AI-readable navigation map.

* **Serverless API Layer with Managed NoSQL (The "Agile" Build)**: A lightweight architecture using services like Firestore or DynamoDB. It is highly flexible for connecting fragmented data silos and is optimized for operational data used in simple to mid-complex tasks.

* **Knowledge Graph & Vector Database (The "AI-Native" Approach)**: Focuses on storing relationships between data points using Graph and Vector databases. This setup is designed for high-context tasks where the AI must understand complex relationships between products, customers, and inventory in real-time.

* **Cloud-Based Integrated Data Warehouse (The "Enterprise" Standard)**: A centralized warehouse (like BigQuery or Snowflake) serving as the core USoT for massive volumes of structured data from ERPs and CRM systems. It provides the highest level of scalability and integrity through built-in quality gates.

## **The Modular Assembly Strategy: From Simple to Complex**

To maintain system stability and reduce debugging overhead, the GAF follows a "bottom-up" construction logic. This strategy ensures that complex reasoning is built upon a foundation of simple, verified actions.

#### **Stage 1: Functional Decomposition (The Breakdown)**

**Goal:** Deconstruct a **Complex (Tier 3\)** task into its smallest, independent **Simple (Tier 1\)** components.

* **The Logic:** Before automating a multi-step orchestration, identify the individual data fetches, single-point updates, and basic notifications that comprise the whole.

* **The Golden Rule:** If a task requires more than one "decision" or references more than two disparate data schemas, it must be broken down into sub-tasks.

* **Outputs:** A "Master Task Map" that lists the sequence of simple automations required to reach the final complex objective.

#### **Stage 2: Unit Automation (The Building Blocks)**

**Goal:** Automate and validate each simple sub-task as a standalone entity in the automations library.

* **The Procedure:** Each sub-task receives its own *Task Manifest* and follows the **4-Step Protocol** independently. By treating each "Lego block" as its own automation, we ensure that the "Hands" can perform basic movements perfectly before attempting complex coordination.

* **Validation:** Each simple task must pass the **Phase 3 Quality Gate** (Schema alignment, zero hardcoded secrets) before it can be used in the next stage.

* **Constraint:** A sub-task is only considered "Done" when it consistently produces a verified output in the USoT that the next sub-task can reliably ingest.

The 4-Step Protocol is applied exclusively at the Unit level. Once a unit is 'Done,' it is a black box that can be called by higher-tier orchestrations without re-running the full protocol for the entire workflow.

#### **Stage 3: Orchestration & Assembly (The Full Build)**

**Goal:** Integrate the verified "Simple" building blocks into a single **Complex** or **Mid-Complex** workflow.

* **The Procedure:** The "Brain" (core-knowledge) is updated with the high-level logic (the "Control Plane" instructions) that tells the "Hands" how to sequence the previously built simple tasks.

* **The Synergistic Effect:** Because each individual component has already been validated against the **Storage Registry** and **Data Dictionary**, the final complex automation is inherently more robust and easier to troubleshoot.

* **Final Sign-off:** The complete end-to-end workflow undergoes a final "System Integration Test" to ensure that data flows correctly between the modular blocks without losing integrity or violating the established schemas.

## **The Automation Lifecycle: A 3-Phase Process**

To ensure consistency and data integrity, every automation follows a mandatory three-phase lifecycle. This ensures that we "measure twice and cut once."

### **Phase 1: Intake & Documentation (The Blueprint)**

**Goal:** Capture 100% of the task requirements and data dependencies before a single line of code is written.

* **The Golden Rule:** Do not move to the Build phase until the task is confirmed by the user and the documentation is complete. No assumptions are allowed.  
* **Key Inputs:** Objective, Input/Output variables, USoT data sources, verification rules, triggers, logic, hard constraints, and failure protocols.  
* **Outputs:**   
  * *Task Definition* (The "What")  
  * *Task Manifest* (The "Technical Map")  
  * Mapping of all sources to *Storage Map* and *Data Dictionary*  
* **Primary Reference:** *Task Definition Template*

### **Phase 2: Implementation (The Build)**

**Goal:** Implement the automation.

* **The Procedure:** During this phase, the developer or AI must follow the **4-Step Protocol** (Identify → Locate → Define & Validate → Construct) as the mandatory engineering standard for constructing the automation. This ensures the script is built to correctly reference manifests, storage maps, and schemas before any data is processed.  
* **Constraint:** Implementation is strictly limited to the storage nodes and entities declared in the manifest, ensuring the agent is constructed to rely solely on the Unified Source of Truth.  
* **References:** *Agent Workflow Prompts, Env Reference and Schemas*. 

### **Phase 3: Validation & Testing (The Quality Gate)**

**Goal:** Ensure the automation is safe, compliant, and performs as expected before it touches production retail data.

* **The Compliance Checklist:**  
  * Zero hardcoded secrets (all sourced via *Env Reference*, or from a git-ignored config file when running locally).  
  * Full schema alignment (verified against *Schemas*).  
  * Strict adherence to *Storage Registry* protocols.  
* **Success Verification:** The automation is tested against the specific **Success Criteria** and **Failure Protocols** defined in Phase 1\.  
* **Final Sign-off:** An automation is only "Deployment Ready" once the *Validation Checklist* is fully satisfied. Its status is then updated to **VALIDATED**.

## **The 4-Step Execution Protocol (GAF Standard)**

This protocol defines the mandatory sequence for building **Simple (Tier 1\) Tasks** or individual modular components. It is the 'Unit Standard' that ensures every building block is grounded before it is used in larger orchestrations. By consolidating data semantics and schema validation, we create a more robust "Pre-Flight" check before the script generation begins.

#### **1\. Identify the Task (The "What")**

The agent parses the task-specific *Manifest* within the automations library. This acts as the mission brief, defining scope, permissions, and high-level logic.

* **Reference:** *Task Manifest* example

#### **2\. Locate the Data (The "Where")**

Using the *Storage ID* from the manifest, the agent cross-references the *Storage Map* to identify the provider and access method.

* **Technical Guardrail:** The agent must resolve environment variables via *Env Reference* to ensure protocol alignment (e.g., S3 vs. PostgreSQL).

#### **3\. Define & Validate Data (The "Logic")**

This step unifies **Semantics** (The Why) and **Schema** (The How). The agent ensures it understands what the data represents and confirms it meets the required structural standards before any operation.

* **Semantic Mapping:** Uses *Data Dictionary* to map entities to tables or namespaces.  
* **Schema Gate:** Validates payloads against *Schemas*.  
* **Outcome:** A "Data Contract" is established, preventing data pollution or syntax errors.

#### **4\. Construct the Script (The "Build")**

The agent synthesizes the previous three steps into a functional execution script. This is the bridge between the USoT (Unified Source of Truth) and the target environment.

* **Logic Synthesis:** Combines the mission brief (Step 1), connection metadata (Step 2), and the validated schema (Step 3).  
* **Output:** Generates the raw SQL, Python/Node code, or API calls required to execute the task.  
* **Safety Check:** The script is reviewed against the *required permissions* defined in Step 1 to ensure no unauthorized operations are attempted.

# **TASK COMPLEXITY SPECTRUM**

Not all automations require the same level of architectural depth. Categorizing a task by complexity allows for better resource allocation and determines the level of validation required during the Quality Gate.

## **1\. Simple (Low Risk)**

These tasks involve a direct, linear relationship between a single data point and a single action. They typically require minimal logic and no data transformation.

* **Definition**: Single trigger –\> Single action.

* **Example**: Sending a Slack notification to a warehouse manager when a specific SKU falls below a "low stock" threshold in the USoT.

* **GAF Focus**: Ensuring the connection to the single data source is secure and consistent.

## **2\. Mid-Complex (Contextual)**

These tasks require the AI to "think," synthesize, or transform existing data from the Unified Source of Truth before performing an action.

* **Definition**: Multi-source reference –\> Data transformation/Synthesis –\> Output.

* **Example**: Generating SEO-optimized product listings by synthesizing technical spec sheets, category rules, and brand voice guidelines stored in the core-knowledge repository.

* **Composition Focus:** Orchestrating 2-3 Simple Tasks that have each independently passed the 4-Step Protocol..

## **3\. Complex (Reasoning & Multi-Step)**

These are high-stakes tasks that involve autonomous decision-making across multiple systems and logic branches.

* **Definition**: Dynamic logic –\> Multi-system orchestration –\> Conditional outcomes.

* **Example**: An autonomous customer service agent that verifies a customer's loyalty status, cross-references real-time stock levels, and applies a dynamic, one-time discount code based on internal profitability rules.

* **Orchestration Focus:** These tasks are not built as a single 4-step sequence. Instead, they represent an assembly of multiple Tier 1 modules. The focus here is on **Logic Flow** and **State Management** between the validated 'Lego blocks' produced by the protocol.

# **ARCHITECTURAL FOUNDATION SETUP**

Before the operational workflow (Intake, Implementation, etc.) can begin, the framework requires a one-time architectural setup. This ensures that all AI agents and scripts have a standardized environment and a verified "Source of Truth" to reference.

## **1\. Define the Source of Truth Architecture**

Establish the physical and logical layout of the **Unified Source of Truth (USoT)**. This involves deciding where the "verified data" lives—whether in a relational database (SQL), an object store (S3), or a vector database.

* **Goal**: Create a map that allows any agent to locate data without hardcoded paths.

* **Key Action**: Define the connection protocols and environment variables required to access these storage nodes securely.

## **2\. Document Available Data Sources**

Perform an information audit to identify and consolidate existing data silos (spreadsheets, ERPs, emails). These must be formally documented in the **core-knowledge** repository.

* **The Storage Registry**: Populate `storage-map.yaml` and `data-dictionary.yaml` (rendered to `data-dictionary.md` for humans) using core-knowledge `scripts/` — do not edit governed registry files by hand (see `docs/brain-write-policy.md`).

* **Technical Definitions**: Register technical schemas (SQL tables, allowed values) via `update-db-schema.js` and `update-allowed-values.js`; task catalog via `register-task.js`.

## **3\. Configure the Base Project Structure**

Initialize the two-component system that separates "Knowledge" from "Execution." You can use the provided base structure with generic files to accelerate this.

### **Core-knowledge (The Brain)**

* **Role**: The central source of truth for logic, rules, and definitions.

* **Core Items**:  
  * Storage Map: Registry of where data lives and how to connect.  
  * Data Dictionary: Meaning and context of data fields.  
  * Agent Workflow: System instructions for agents.  
  * Schemas: Technical definitions for validation (SQL, JSON).

### **Automations library (The Hands)**

* **Role**: The execution environment where scripts and API connectors reside.

* **Core Items**:  
  * Shared: Common utilities and clients for interacting with the storage layer.  
  * Task Location: Individual location for each automation.  
  * Task Manifest: A declaration within each task location that identifies exactly which entities and storage nodes from the "Brain" that specific task is permitted to use.

* **Build vs. Run**: When *building* an automation, use **core-knowledge** (Storage Map, Schemas, Data Dictionary, Env Reference) as the source of truth. At *run time*, the **automations library** must be able to **run any automation without needing core-knowledge**. Each task folder is self-contained; connection details come from environment variables, or from a git-ignored config file when running locally. Folder names for both repositories are project-specific. 

### **How They Work Together**

Core-knowledge defines the **rules and data model**, while the automations library runs **tasks** according to those rules. Every automation script in the library is strictly forbidden from accessing data not declared in its manifest, ensuring 100% alignment with the core-knowledge "laws".

# **THE OPERATIONAL WORKFLOW**

The framework is activated through four distinct actions. These actions govern the entire lifecycle of an automation, ensuring that every script or agent is built upon the **Unified Source of Truth**.

The Operational Workflow follows a complete five-step lifecycle:

1. **Register:** Capture requirements and initialize as **DRAFT**.  
2. **Automate:** Once **APPROVED**, transition to **IN\_DEVELOPMENT** using the **3-Phase Process**.  
3. **Improve:** Update logic or data sources as retail needs evolve.  
4. **Deploy:** Formally move the **VALIDATED** task to production and set to **ACTIVE.**  
5. **Run:** Execute the automation task and log results.

## **1\. Register a Task (The Intake)**

Before any implementation, a task must be formally onboarded.

* **Action:** The Task Owner submits a full description of requirements, including objectives, inputs/outputs, and reasoning.  
* **Result**: The task is added to the **Task Registry** with a status of **DRAFT**. Once requirements are formally signed off, the status is updated to **APPROVED**, marking it as ready for implementation.

## **2\. Automate a Task (The Implementation)**

For a registered task, the team (or AI) executes the development following the **3-Phase Process**.

* **The Procedure:** During Phase 2 (Build), the developer/AI must use the **4-Step Protocol** as the mandatory sequence for constructing the automation. This ensures that the logic is strictly mapped to the storage nodes, access methods, and entities declared in the manifest.  
* **Objective:** To transition from a "Registered Task" to a functional "GAF-Compliant Automation" by grounding the script’s logic in the verified technical definitions of the framework.  
* **Result**: The task status is updated to **IN\_DEVELOPMENT** during the build. Upon completion of Phase 2, the automation is ready for Phase 3 (Validation & Testing). Once it passes, the status is updated to **VALIDATED**.

## **3\. Improve an Automation (The Evolution)** 

Retail environments change. This action ensures that the "Source of Truth" and the automation stay synchronized.

* **Action:** Update a task automation with new restrictions, refined logic, or changes in data sources.  
* **Result:** The automation is re-processed through the build steps to ensure it remains accurate and reliable.

## **4\. Deploy a Task (The Graduation)**

After an automation has successfully passed through Phase 3 (Validation & Testing), it must be formally promoted to the production environment.

* **Action:** Transition the validated automation folder from the test environment to the production library and update its status to "Active."  
* **Result**: The task’s status in the Task Registry is updated to **ACTIVE**, signaling it is a stable, production-ready asset available for live operational use.

## **5\. Run an Automated Task (The Execution)**

This is the operational phase where the built and deployed automation is put to work to deliver business value.

* **Action:** Trigger the automation script (manually or via a scheduler) and register the result, including success/failure metadata and data lineage, in the **Automation Logs**.  
* **Result:** Real-world task completion with a full audit trail, ensuring high-fidelity execution based on the Unified Source of Truth.

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAnAAAAAHCAYAAACIq3DzAAAAQUlEQVR4Xu3WMQ0AIADAMFziCFGYgx8FLOnRZwo25l4HAICO8QYAAP5m4AAAYgwcAECMgQMAiDFwAAAxBg4AIOYClIUh9UOLBN8AAAAASUVORK5CYII=>