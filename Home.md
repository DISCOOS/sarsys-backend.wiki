# Principles
All development MUST follow the following principles:
* DDD
* CQRS
* Event sourcing
  * One event stream per aggregate
  * Events from Event Sourcing (Source Events) SHALL NOT be shared externally
  * Only Domain Events are available to klients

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

# References
* https://www.innoq.com/en/blog/domain-events-versus-event-sourcing/