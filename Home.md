# Principles
All development MUST follow the following principles:
* DDD
* CQRS
* Event sourcing
  * One stream per aggregate
* Privacy by Design
  * PII is stored only one place
  * New PII uuids are generated for each new context  
  * Only PII uuids are stored in streams
  * PII CAN be stored in memory in Aggregate roots (merge from PII aggregate)

# Aggregates
* AppConfig
* Incidents
  * Subjects
  * Clues
* Operations
  * Units
  * Missions
  * Allocated Personnels
  * Allocated Transports
  * Allocated
* Tracking
  * Devices
* Personal Identifiable Information (PII)
  * Subjects
  * Personnels
  * Affiliations
  * Competence
* Resources
  * Transports
  * Equipments