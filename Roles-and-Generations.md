Roles and generations play a crucial role in the revamp of our website. With our student branch being dynamic and having multiple roles that change on a yearly basis, roles and generations serve as the mechanism we have developed to effectively manage permissions for each role and keep track of who holds them now and each year. To achieve this, every role is linked to a specific generation or school year, and this information is maintained over time to create a yearbook of NIAEFEUP's members!

## Contents

- <a href="#understanding-the-model">Understanding the Model</a>
- <a href="#handling-roles">Handling Roles</a>
- <a href="#handling-generations">Handling Generations</a>
- <a href="#access-control">Access Control</a>

## Understanding the Model

In this section, we will delve into the conceptual model of the role system and its implementation within our application. The account and activity blocks are incomplete to simplify the diagram.

![roles-conceptual-model](https://github.com/NIAEFEUP/website-niaefeup-backend/assets/55768934/6d27ccb4-f748-43e8-acd0-fd613751db63)

The role system consists of the following components:

- **Permissions**: These are represented by a 64-bit number (`Long`) that contains information regarding available permissions, with one bit allocated for each permission.
- **Role**: A representation of a role within the system (e.g., President), which is associated with a specific generation and a set of permissions.
- **PerActivityRole**: As a part of a role, this component represents a set of permissions applicable exclusively to a single activity, such as a project or event.
- **Generation**: Identified by a school year, this component encompasses all the roles utilized during that academic year.

### Permissions

### Roles

### Generations

## Handling Roles

## Handling Generations

## Access Control