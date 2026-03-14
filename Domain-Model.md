# Domain Model

## Purpose
This page describes the model for the project. The Domain Model will focus and identify the key entities of the problem domain and the relationships between them.

The model is represented using a UML diagram.

---

## Domain Entities
The following classes represent the important entities of the problem domain.

### Player
Attributes:
- score
- money

### Enemy
Attributes:
- enemy type
- health
- damage

### Wave of enemy
Attributes:
- wave number
- enemy count

### Base
Attributes:
- health
- defenses

---

## Relationships

- Player **fights off** Wave of enemy
  Cardinality: many-to-one (one player will fight off many waves)
- Player **protects** Base
  Cardinality: one-to-one (single player protects one base)
- Enemy **attacks** Base
  Cardinality: many-to-one (many enemies attack one base)
- Wave of enemy **dispenses** Enemy
  Cardinality: many-to-many (many waves deploy many enemies)

---

## Domain Model Diagram
[Domain%20Model%20Diagram-2.pdf](https://github.com/user-attachments/files/25992183/Domain.20Model.20Diagram-2.pdf)
