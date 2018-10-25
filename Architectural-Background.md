# DITTO Architectural Background

# DMS Architectural Background

## Architectural Constraints

The following constraints have been placed on the system

| Constraint | Architectural impacts |
|----|----|
| The system must only use open source technologies | The technologies chosen should be open source and suitable for deployment in a Linux production environment to ensure that there are not any ongoing licensing costs. |
| The system should use technologies that can be maintained by the SCD | Due to high staff turnover and the existing nature of the scientific computing cloud infrastructure, where possible we should use existing technologies/frameworks to ease maintenance - failing that we should use technologies they know how to support and only if there is a very good reason should we introduce a new technology. This will constrain the project to primarily use Python. | 
| The development will be done using Scrum | Manual testing effort is limited so we should make as much use of automated tests as possible. |
| The system should have minimal user interaction | Users may not be skilled Linux users and so we need to make as much of the system automated as possible. This will be achieved by offering a single URL for each group and setting up an automated overnight replication. |

## System Qualities

| Quality | Note |
|---------|------|
| Scalability | It is anticipated that multiple groups at CCFE will each need a copy of the system to manage data operations. |
| Security | The DITTO system will access STFC's S3 interface using access tokens: these must be kept secure. It may also be necessary to ensure that only authorised users can trigger a manual replication task. |
| Testability | Given the system will have a number of different components it is important to ensure that each is independently testable to ensure that developers can work independently. |
| Usability | While the DITTO is a predominantly automated system, it is important that the user experience when using the mounted file share is considered when designing the other parts of the system. |
| Maintainability | It is hoped that this system will be continually developed and maintained over a period of time. Given this, it is important that the code is developed to all of the appropriate coding standards and that ease of maintenance is considered during development. For example, deployments should be scripted to ensure that configuring system instance is quick. |

## Engineering Principles

| Principle | Rational | Architectural impacts |
|-----------|----------|-----------------------|
| Separation of concerns | The application should be developed with clear boundaries between different areas of responsibility. | The system will use the architectural layering defined for each component. |
| Use of frameworks and libraries | The use of standard frameworks and libraries, where appropriate, will enable efficient development and ensure that industry best practice is followed. | Where possible, third party libraries and frameworks should be used to facilitate development. They should be carefully evaluated prior to use to ensure that they are under active development, have clear documentation and a large community. |
| Error handling | The system needs to ensure that unexpected errors do not reveal details of the system’s implementation | Each component will use a consistent approach to error handling. |
| Logging | All components should implement logging appropriate to the components function. | Logging should be considered as a first class concern for all components since they will require different strategies. |
| Automated deployment | The system will need to be regularly and easily deployed to reduce maintenance. | All components should be designed to be easily deployed. |

## Architectural Styles

| Style | Description |
|-------|-------------|
| Modular architecture | Within each component a modular architecture will be used to ensure that we have clean separation between different areas of responsibility. |