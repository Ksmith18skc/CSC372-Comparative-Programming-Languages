# CSC372 - Comparative Programming Languages

This repository contains coursework and programming assignments for **CSC372: Comparative Programming Languages** at the University of Arizona, Spring 2025.

## 📚 Course Overview

This course explores various programming paradigms and languages, with hands-on programming assignments that demonstrate different approaches to computation, type systems, and problem-solving strategies.

## 🗂️ Repository Structure

This repository is organized into multiple assignment directories, each focusing on a different programming language or paradigm:

### Large Assignments

#### 📝 `la1-parser-Ksmith18skc/` - Shape to SVG Compiler (SML)
A compiler written in Standard ML that translates a text-based shape specification language into SVG (Scalable Vector Graphics) format.

**Technologies:** Standard ML (SML)

**Key Files:**
- `la1-parse.sml` - Parser implementation
- `shapes2svg.sml` - SVG conversion logic
- `compiler.sml` - Main compiler
- `la1-tests.sml` - Test suite

**Features:**
- Parses shape description language
- Generates SVG output
- Includes example shapes (`face.shapes`, `min-grammar.shapes`)

#### 🔍 `la2-infer-Ksmith18skc/` - Type Inference System (Prolog)
A type inference system implemented in Prolog that demonstrates monomorphic type checking for lambda calculus expressions.

**Technologies:** Prolog

**Key Files:**
- `la2-infer.pl` - Type inference implementation
- `la2-test.pl` - Test cases
- `README.md` - Assignment questions and analysis

**Features:**
- Lambda calculus type inference
- Fresh type variable generation
- Unification-based type checking

### Small Assignments

#### 🧮 `sa2-sml-Ksmith18skc/` - SML Programming Warmup
An introductory programming assignment in Standard ML to build familiarity with functional programming concepts.

**Technologies:** Standard ML (SML)

**Key Files:**
- `sa2.sml` - SML programming exercises
- `Unit.sml` - Unit testing framework

#### 👨‍👩‍👧‍👦 `sa4-prolog-Ksmith18skc/` - Prolog Logic Programming
Logic programming exercises in Prolog covering family relationships and social network queries.

**Technologies:** Prolog

**Key Files:**
- `sa4.pl` - Solution predicates
- `family.pl` - Family relationship facts
- `friends.pl` - Social network facts
- `test.pl` - Test suite

**Features:**
- Family tree queries
- Social network analysis
- Logic-based reasoning

#### 🖼️ `sa7-chapel-Ksmith18skc/` - Image Processing (Chapel)
Image processing application using Chapel's parallel computing capabilities for grayscale conversion and edge detection.

**Technologies:** Chapel

**Key Files:**
- `sa7.chpl` - Main image processing code
- `sa7-student-tests.chpl` - Test suite
- Sample outputs: `grayscale_output.png`, `sobel_output.png`

**Features:**
- Grayscale image conversion
- Sobel edge detection
- Parallel processing with Chapel

### Final Projects

#### 📅 `scheduler_elixir-main/` - SI Session Scheduler (Elixir)
A comprehensive scheduling system built in Elixir for assigning Supplemental Instruction (SI) sessions to workers based on availability, preferences, and room constraints.

**Technologies:** Elixir

**Key Components:**
- `RoomManager` - Room allocation and management
- `WorkerManager` - Worker availability tracking
- `Scheduler` - Core scheduling algorithm
- `TimeOps` - Time slot operations
- `Exporter` - Excel output generation

**Dependencies:**
- `jason` - JSON parsing
- `elixlsx` - Excel file generation

**To Run:**
```bash
cd scheduler_elixir-main/si_scheduler
mix deps.get
mix
```

## 🛠️ Languages & Technologies

This repository demonstrates proficiency in multiple programming paradigms:

| Language | Paradigm | Assignments |
|----------|----------|-------------|
| **Standard ML** | Functional | Parser/Compiler (LA1), Warmup (SA2) |
| **Prolog** | Logic | Type Inference (LA2), Logic Programming (SA4) |
| **Chapel** | Parallel/Imperative | Image Processing (SA7) |
| **Elixir** | Functional/Concurrent | SI Scheduler (Final Project) |

## 📖 Learning Outcomes

Through these assignments, the following concepts are explored:

- **Functional Programming**: Immutability, higher-order functions, pattern matching (SML, Elixir)
- **Logic Programming**: Unification, backtracking, declarative problem-solving (Prolog)
- **Type Systems**: Type inference, type checking, polymorphism
- **Parallel Computing**: Data parallelism, distributed computing (Chapel)
- **Concurrent Programming**: Actor model, message passing (Elixir)
- **Language Design**: Parsers, compilers, abstract syntax trees
- **Domain-Specific Applications**: Scheduling, image processing, constraint satisfaction

## 🚀 Getting Started

Each assignment directory contains its own README with specific instructions. Generally:

1. **SML Projects**: Use SML/NJ or MLton compiler
   ```bash
   sml filename.sml
   ```

2. **Prolog Projects**: Use SWI-Prolog
   ```bash
   swipl -s filename.pl
   ```

3. **Chapel Projects**: Use Chapel compiler
   ```bash
   chpl filename.chpl -o output
   ./output
   ```

4. **Elixir Projects**: Use Mix build tool
   ```bash
   mix deps.get
   mix run
   ```

## 📝 Course Information

- **Course**: CSC372 - Comparative Programming Languages
- **Institution**: University of Arizona
- **Term**: Spring 2025
- **Student**: Ksmith18skc

## 📄 License

This repository contains academic coursework. Please refer to your institution's academic integrity policies before referencing this code.

---

*Last Updated: November 2025*
