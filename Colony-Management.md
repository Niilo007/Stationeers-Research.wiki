* [Home](../wiki)

------------------------------------------------------------------------------------------------------------------------------------------

# Work Types
* Mining
* Building
* Farming

# Titles
* Engineer
* Habitat Engineer
* Agricultural Technician
* Energy Technician
* Medical Officer
* Communication Specialist
* Logistics Coordinator
* Research Scientist
* Educator
* Radiation Safety Officer
* Health Physicist
* Security Officer
* Environmental Technician
* Ethics Advisor
* Programmer
* Doctor
* Mining Job Titles
  * Extraction Technician
  * Extraction Engineer
  * Extraction Expert

# Governance Structures

## Nonhierarchical

```mermaid
%%{init: {"flowchart": {"htmlLabels": true}} }%%
flowchart TD
    Fa(Farmer)
    Fa  -.- 3(["- Planting
    - Harvesting"])
    FuOp[Furnace Operator]
    Mi(Miner) -.- 5(["- Mining"])
    FuOp -.- 54(["- Alloy smelting"])
    LeAr[[Lead Architect]] -.- 1(["- Base design"])
    LeAr --> Bu(Builder) 
    ATF[Air Traffic Control] -.- 2(["- Managing landings and takeoffs"])
    Engineer
    Programmer
    Researcher
    Doctor
```

## Hierarchy

```mermaid
%%{init: {"flowchart": {"htmlLabels": true}} }%%
flowchart TD
    HyMa[Hydroponics Manager] --> Fa(Farmer)
    HyMa -.- 77(["- Monitoring of greenhouses
    - Choosing what to grow"])
    Fa  -.- 3(["- Planting
    - Harvesting"])
    PrMa --> FuOp[Furnace Operator] --> Mi(Miner) -.- 5(["- Mining"])
    FuOp -.- 54(["- Alloy smelting"])
    StCo[[Station Commander]] --> LeAr[[Lead Architect]] -.- 1(["- Base design"])
    LeAr --> Bu(Builder) 
    StCo --> ReAd[[Resource Administrator]]
    ReAd --> PrMa[[Production Manager]] --> HyMa
    TrMa[[Trade Manager]]
    ATF[Air Traffic Control] -.- 2(["- Managing landings and takeoffs"])
    ReAd --> TrMa --> ATF
    Engineer
    Programmer
    Researcher
    Doctor
```

------------------------------------------------------------------------------------------------------------------------------------------

# Colony Structures

------------------------------------------------------------------------------------------------------------------------------------------

## Commune
* **Resource Ownership:**  
  * Resources are owned collectively.  
* **Decision-Making:**
  * Decision-making is typically collective and focuses on shared goals and priorities.  
* **Ownership Structure:**
  * There is no individual ownership; everything is collectively owned.  
* **Economic System:**
  * Often operates on principles of resource equality and shared labor, with minimal or no use of traditional currency.

------------------------------------------------------------------------------------------------------------------------------------------

## Cooperative Ownership
* **Resource Ownership:**
  * Each member of the colony owns and maintains their own living spaces and personal possessions.
  * Colony resources, including production outputs, energy generation, and other shared resources, are pooled into a collective resource budget.
* **Decision-Making:**
  * Colony members vote on resource budget allocation, infrastructure development, and various colony projects. Decisions are typically made democratically.
* **Ownership Structure:**
  * A mix of individual ownership and shared ownership of specific resources.
  * Resources are collectively managed, but colony members have a say in how they are utilized.
* **Economic System:**
  * May use a combination of individual and communal economic models, with personal trade and barter alongside communal resource allocation.

------------------------------------------------------------------------------------------------------------------------------------------

## Resource-Backed Credits
* **Resource Ownership:**
  * Colony resources, including production outputs, energy generation, and other shared resources, are collectively owned by the community.
* **Decision-Making:**
  * Decisions about credit issuance, resource allocation, and colony investments are made through a combination of democratic processes and market mechanisms, providing flexibility while ensuring resource sustainability.
* **Ownership Structure:**
  * Resources are collectively owned, and the value is represented through the resource-backed credit system.
* **Economic System:**
  * Operates on a resource-backed credit system. The colony issues resource-backed credits (tokens or digital currency) based on the value of its resources.
  * Colony members use resource-backed credits for trade and transactions within the community.
  * Credits can be earned through contributing to the colony's resource production, infrastructure development, or other beneficial activities.

------------------------------------------------------------------------------------------------------------------------------------------

## Proprietor-Controlled Colony
* **Resource Ownership:**
  * One person owns all assets of the colony.
* **Decision-Making:**
  * Decision-making is typically centralized and controlled by the proprietor.
* **Ownership Structure:**
  * All colony assets are owned by a single individual.
* **Economic System:**
  * Operates under the sole proprietor's economic principles, which can vary widely from authoritarian capitalism to benevolent management.

------------------------------------------------------------------------------------------------------------------------------------------