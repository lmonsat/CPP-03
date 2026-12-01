# C++ Module 03

Introduction to **Inheritance** in **C++98** (42 Common Core).  
This module covers single inheritance, base/derived construction and destruction chaining, `protected` attributes, and multiple/virtual inheritance (the diamond problem).

All exercises compile with `c++` using `-Wall -Wextra -Werror -std=c++98`.

---

## Project Structure

```text
CPP-03/
├── en.subject .pdf
├── ex00/
│   ├── Makefile
│   ├── ClapTrap.hpp
│   ├── ClapTrap.cpp
│   └── main.cpp
├── ex01/
│   ├── Makefile
│   ├── ClapTrap.hpp
│   ├── ClapTrap.cpp
│   ├── ScavTrap.hpp
│   ├── ScavTrap.cpp
│   └── main.cpp
├── ex02/
│   ├── Makefile
│   ├── ClapTrap.hpp
│   ├── ClapTrap.cpp
│   ├── ScavTrap.hpp
│   ├── ScavTrap.cpp
│   ├── FragTrap.hpp
│   ├── FragTrap.cpp
│   └── main.cpp
└── ex03/
    ├── Makefile
    ├── ClapTrap.hpp
    ├── ClapTrap.cpp
    ├── ScavTrap.hpp
    ├── ScavTrap.cpp
    ├── FragTrap.hpp
    ├── FragTrap.cpp
    ├── DiamondTrap.hpp
    ├── DiamondTrap.cpp
    └── main.cpp
```

---

## Exercises

### ex00: Aaaaand... OPEN!

Implements the `ClapTrap` base class in Orthodox Canonical Form.

- **Private attributes:** `_name`, `_hit_points` (`10`), `_energy_points` (`10`), and `_attack_damage` (`0`).
- **Public member functions:** `attack(const std::string& target)`, `takeDamage(unsigned int amount)`, `beRepaired(unsigned int amount)`, `getAttackDamage()`, and `getHitPoints()`.
- Attacking and repairing each consume `1` energy point and only execute when both hit points and energy points are greater than `0`.

**Build & Run:**
```bash
cd ex00
make
./ClapTrap
```

---

### ex01: Serena, my love!

Introduces `ScavTrap`, derived publicly from `ClapTrap` (whose attributes are updated to `protected`), demonstrating constructor/destructor chaining.

- **Initialized stats:** `_hit_points` (`100`), `_energy_points` (`50`), `_attack_damage` (`20`).
- **Overrides & additions:** custom constructors/destructor/assignment messages, `ScavTrap::attack(const std::string& target)`, and `guardGate()` to enter Gate keeper mode.

**Build & Run:**
```bash
cd ex01
make
./ScavTrap
```

---

### ex02: Repetitive work

Introduces `FragTrap`, another class derived publicly from `ClapTrap`.

- **Initialized stats:** `_hit_points` (`100`), `_energy_points` (`100`), `_attack_damage` (`30`).
- **Additions:** custom `FragTrap` constructors/destructor/copy operations and `highFivesGuys(void)` to display a high-fives request.

**Build & Run:**
```bash
cd ex02
make
./FragTrap
```

---

### ex03: Now it's weird!

Introduces `DiamondTrap`, inheriting from both `ScavTrap` and `FragTrap`, which use `virtual public ClapTrap` inheritance so that a single `ClapTrap` subobject is constructed.

- **Attributes:** defines a private `_name` attribute matching `ClapTrap::_name`, initializes the `ClapTrap` base with `name + "_clap_name"`, and sets `_hit_points` from `FragTrap`, `_energy_points` from `ScavTrap`, and `_attack_damage` from `FragTrap`.
- **Inherited behavior:** uses `attack()` and `guardGate()` from `ScavTrap`, `highFivesGuys()` from `FragTrap`, and `takeDamage()` / `beRepaired()` from `ClapTrap`.

**Build & Run:**
```bash
cd ex03
make
./DiamondTrap
```

---

## Makefile Targets

All exercises (`ex00` through `ex03`) provide standard Makefile rules:
- `make` / `make all`: builds the executable
- `make clean`: removes object files
- `make fclean`: removes object files and the executable
- `make re`: rebuilds from scratch

## Author
Lilian Monsat

[LinkedIn](https://www.linkedin.com/in/lilian-monsat)

## 42 School

This project was developed as part of the school's curriculum (https://42luxembourg.lu/).
