# AUF2026

Faure Framework — Relational Relativism, deterministic mathematics, formal verification, computational kernel and research documentation

“The author proposes a possible mathematical language; the structure, if real, precedes its representation and manifestation.”

“First the data speak. Then, through the data, Alain Faure speaks.”

1. Overview

AUF2026 is a version-controlled research repository containing the mathematical, formal, computational, empirical, bibliographic and archival development of the Faure Framework.

The repository is designed as a single auditable research corpus in which:

- mathematical structures;
- foundational principles;
- definitions;
- theorems and lemmas;
- Lean formalizations;
- executable computational artifacts;
- datasets;
- validation records;
- manuscripts;
- bibliographic comparisons;
- historical versions;
- applications;
- and provenance

remain separately identifiable while preserving their structural relationships.

The foundational principle of the project is Faure's Generative Relational Law, formulated through Faure — Relational Relativism.

Its central thesis is:

The relation generates both the possible realities and the internal reference structure within which those realities differ without leaving the same structure.

The repository does not treat the relational framework as an isolated philosophical interpretation. It records its mathematical formalization, formal verification, computational implementation, validation layers and applications as connected research objects.

The associated GitHub Pages interface provides a human-readable presentation layer over the same version-controlled corpus.

2. Relational Relativism

2.1 Foundational principle

The Faure formulation takes relation as the primary generative structural principle.

The central claim is not merely that relations exist between already-defined objects.

Rather:

\boxed{
R
\longrightarrow
\text{distinction}
\longrightarrow
\text{identity}
\longrightarrow
\text{configuration}
\longrightarrow
\text{reference}
\longrightarrow
\text{transformation}
\longrightarrow
\text{observation}
}

The relation is the generative structure from which the corresponding mathematical constructions arise.

The formulation addresses simultaneously:

- admissible configurations;
- transformations;
- reference structures;
- structural equivalence;
- observational equivalence;
- invariants;
- reachability;
- possibility and impossibility;
- algebraic structure;
- categorical structure;
- geometry;
- causality;
- observables;
- and dynamical closure.

The conceptual principle is:

The relation generates both the realities that can occur and the reference structure within which those realities can be distinguished, identified and transformed, without requiring an external reference structure of the same kind.

3. Faure Relational Structure

The compact signature of the Faure framework is:

\boxed{
U_F=(M,G,A,\Psi,\Lambda,\Pi)
}

The notation is intentionally compact.

The concrete interpretation of its components is determined by the corresponding formal constructions and their relationships within the framework.

The framework distinguishes between:

1. the generative structural object;
2. its mathematical representation;
3. its formal implementation;
4. its computational manifestation;
5. its observational or empirical application.

The mathematical language is a representation.

The underlying structure is the generative principle from which its mathematical representations and manifestations are derived.

4. Core Thesis

The foundational thesis can be stated as:

\boxed{
\text{Relation}
\Rightarrow
\text{Reference}
\Rightarrow
\text{Distinction}
\Rightarrow
\text{Identity}
\Rightarrow
\text{Configuration}
\Rightarrow
\text{Transformation}
\Rightarrow
\text{Observation}
}

The corresponding closure principle is:

\boxed{
\mathrm{StructEq}
\Rightarrow
\mathrm{ObservationalEq}
\Rightarrow
\mathrm{PreservedDynamics}
\Rightarrow
\mathrm{FiniteClosure}
}

In this formulation, structural equivalence is observationally invisible to invariant observations, while transformations preserving the relational structure preserve the corresponding observational structure.

5. Formal Relational Closure

The formal corpus contains definitions and theorems concerning:

- Rel
- StructEq
- ObservationalEq
- ObservationalClass
- Invariant
- Preserves
- PreservesPredicate
- Possible
- RelationalProjection
- ObservedSupport
- ObservedPossibility
- finite iteration and dynamical closure.

A central formal implication is:

text

StructEq R x y
        ↓
ObservationalEq R x y


For a transformation preserving the relational structure:

text

Preserves R f
        ↓
StructEq R x y
        ↓
StructEq R (f x) (f y)
        ↓
ObservationalEq R (f x) (f y)


The same structure extends to finite iteration:

text

StructEq R x y
        ↓
ObservationalEq R x y
        ↓
ObservationalEq R (iterate f n x)
                         (iterate f n y)


for every finite n.

The formal development records closure of the observational layer under structural equivalence and preserving dynamics.

6. Formal Closure Principle

A representative final theorem is:

lean

theorem mathlibDemo_final_closure
    {X : Type u}
    {R : Rel X}
    {f : X → X}
    {x y : X}
    (hf : Preserves R f)
    (hxy : StructEq R x y) :
    ObservationalEq R (f x) (f y) := by
  exact preserves_observationalEq hf (structEq_observationalEq hxy)


The significance of the final theorem is not its syntactic size.

The proof composes previously established structural results:

text

structural equivalence
        ↓
observational equivalence
        ↓
preserving dynamics
        ↓
observational closure


The formal corpus therefore separates foundational definitions, intermediate lemmas, structural closure and final composition.

7. Formal Verification

The formal research chain is:

text

MATHEMATICAL CLAIM
        ↓
EXACT STATEMENT
        ↓
DEFINITIONS
        ↓
ASSUMPTIONS
        ↓
DEPENDENCIES
        ↓
FORMALIZATION
        ↓
LEAN VERIFICATION
        ↓
COMPILATION STATUS
        ↓
VALIDATION RECORD


Formal artifacts may contain:

- definitions;
- theorems;
- lemmas;
- examples;
- imports;
- namespaces;
- dependencies;
- tests;
- compilation results.

For Lean material, the archive preserves where available:

text

Lean version
Mathlib revision
imports
namespace
source file
commit
compilation status


The formal corpus is intended to remain machine-checkable and reproducible in its declared environment.

8. Executable Mathematics

AUF2026 treats executable mathematics as a distinct research layer.

The computational layer is not merely a presentation or numerical illustration of the mathematics.

Where a mathematical construction has an executable realization, the repository preserves the corresponding source artifact, input configuration, output and validation information.

The intended chain is:

text

MATHEMATICAL STRUCTURE
        ↓
FORMAL DEFINITION
        ↓
EXECUTABLE REPRESENTATION
        ↓
COMPUTATION
        ↓
RESULT
        ↓
VALIDATION


The repository distinguishes:

text

mathematical identity
        ≠
implementation configuration


and:

text

formal proof
        ≠
numerical computation


while allowing the two layers to be explicitly connected.

9. Research Architecture

text

                              AUF2026
                                  │
                       FAURE GENERATIVE LAW
                                  │
              ┌───────────────────┼───────────────────┐
              │                   │                   │
          MATHEMATICAL          ALGEBRAIC           PHYSICAL
           STRUCTURES           STRUCTURES         STRUCTURES
              │                   │                   │
              └───────────────────┼───────────────────┘
                                  │
                       SPECIALIZED MODULES
                                  │
             ┌────────────────────┼────────────────────┐
             │                    │                    │
          FORMAL               COMPUTATIONAL        EMPIRICAL
         STRUCTURES              STRUCTURES          STRUCTURES
             │                    │                    │
             └────────────────────┼────────────────────┘
                                  │
                         INTEGRATED CORPUS
                                  │
                       PROOFS / VALIDATION
                                  │
                         AUDITABLE RECORD


The documentation layer does not replace the underlying evidence.

It provides the structure required to locate, relate, compare and audit that evidence.

The architecture is generative rather than merely organizational: the specialized modules document differentiated structures belonging to the same foundational framework.

10. Repository Structure

Directory | Primary role
/bibliography/ | Literature, references and bibliographic analysis
/code/ | Computational and executable research artifacts
/datasets/ | Datasets, inputs and computational source material
/docs/ | Technical documentation, registries and archival control
/pages/ | Research archive pages and web-facing resources
/papers/ | Research manuscripts and scientific documents
/pdf/ | PDF research artifacts and generated documents
/proofs/ | Formal proofs, theorem artifacts and Lean material
/validation/ | Validation, reproduction and verification records

Root-level files provide repository entry points, project metadata and archive navigation.

11. GitHub Pages Research Archive

The repository is accompanied by the public research archive:

https://auf2026.github.io/

The web archive is a presentation layer over the same repository.

Its purpose is to expose research resources without creating a second independent research corpus.

text

Git Repository
      │
      ├── bibliography/
      ├── code/
      ├── datasets/
      ├── docs/
      ├── pages/
      ├── papers/
      ├── pdf/
      ├── proofs/
      └── validation/
              │
              ▼
       GitHub Pages Archive
              │
              ├── sections
              ├── documents
              ├── source files
              ├── PDFs
              ├── formal artifacts
              └── computational resources


Repository-relative paths remain canonical.

The web interface does not replace repository identity.

12. Research Objects

The archive treats research material as identifiable objects rather than as undifferentiated files.

A research object may be:

- a mathematical definition;
- a theorem;
- a lemma;
- a proof;
- a Lean formalization;
- a manuscript;
- a dataset;
- a computational experiment;
- a source-code artifact;
- a validation record;
- a bibliographic record;
- an application record;
- a physical-model record;
- a derivation;
- an empirical comparison.

Where appropriate, objects receive stable identifiers.

Examples:

text

THM-001
THM-002
THM-003
...

PRF-001
PRF-002
PRF-003
...

APP-001
APP-002
APP-003
...


Identifiers provide archival traceability.

They do not replace descriptive mathematical names.

13. Documentation Layer

The /docs/ directory acts as the technical and archival control layer.

Typical registry documents include:

Document | Function
RESEARCH-REGISTER.md | Central research-object registry
CLAIMS.md | Claim-level evidence and status
OBJECT-REGISTRY.md | Stable identifiers for corpus objects
CORPUS-INDEX.md | Master corpus inventory
ARCHIVE-MAP.md | Repository-to-website architecture
SOURCE-MANIFEST.md | Source provenance and version information
SOURCE-INVENTORY.md | Inventory of source material
REPOSITORY-MAP.md | Repository structure and roles
EXTRACTION-STATUS.md | Corpus ingestion state
CONFIGURATION-MATRIX.md | Computational configuration tracking
CORE-GENEALOGY.md | Structural genealogy of the framework

The exact document set may evolve as the research corpus grows.

14. Mathematical Structure

14.1 Core Genealogy

CORE-GENEALOGY.md records structural relationships identified within the AUF2026 mathematical framework.

A current structural representation is:

text

K_min
  ↓
F
  ↓
U_F
  ↓
AOS144
  ↓
N_F
  ↓
μ_F
  ↓
L_F
  ↓
⊥_F
  ↓
Born


This genealogy records structural relationships between research objects.

Each relationship is interpreted through its corresponding mathematical, formal, computational and empirical evidence.

A genealogy entry by itself is not treated as a substitute for:

- formal proof;
- mathematical comparison;
- computational verification;
- empirical validation;
- bibliographic analysis;
- historical priority.

Those claims require their respective evidence.

15. Relational Relativism as the Foundational Layer

The foundational exposition:

Faure — Il relativismo relazionale

English title:

Faure — Relational Relativism

Subtitle:

A Generative Structure of Reality, Transformations and Reference

presents the foundational formulation of the Faure Generative Relational Law.

The formulation develops the proposition that relation generates simultaneously:

1. admissible configurations;
2. the reference structure in which configurations are distinguished;
3. admissible transformations;
4. structural equivalence;
5. observational equivalence;
6. invariants;
7. reachability;
8. possibility and impossibility;
9. derived logical distinctions;
10. algebraic structure;
11. categorical structure;
12. dynamical closure;
13. emergent structures.

The framework treats mathematical structures normally introduced as independent primitives as internal specializations of a common relational generative structure when the corresponding mathematical conditions are satisfied.

The exposition is a foundational scientific research object within the corpus.

It does not constitute a documentary prerequisite for the existence, originality or validity of the other specialized modules.

16. Reference Generation

A central feature of the framework is that the reference structure is not external to the reality being described.

Instead:

text

RELATION
   ↓
INTERNAL STRUCTURE
   ↓
REFERENCE
   ↓
DISTINCTION
   ↓
IDENTITY
   ↓
OBSERVATION


This is the foundational meaning of relational relativism in the present corpus.

“Relative” does not mean arbitrary.

It means that distinction is defined relative to the relational structure that makes the distinction mathematically meaningful.

17. Distinction and Identity

The framework investigates distinction and identity as derived structural concepts.

Rather than assuming fully formed objects first and relations second, the relational construction identifies which distinctions and identifications are supported by the underlying relation.

The conceptual direction is:

text

relation
    ↓
distinguishability
    ↓
identity classes
    ↓
structural equivalence
    ↓
observational equivalence


This provides the conceptual basis for the formal treatment of StructEq, ObservationalEq and observational classes.

18. Observational Structure

An observation is represented through predicates and invariant properties defined relative to the relational structure.

A representative formal pattern is:

lean

theorem structEq_invariant_observation
    {X : Type u}
    {R : Rel X}
    {x y : X}
    (hxy : StructEq R x y)
    {P : X → Prop}
    (hP : Invariant R P) :
    P x ↔ P y := by
  exact hP hxy


Thus structurally equivalent states cannot be distinguished by an observation invariant under the same relational structure.

The observational layer is internal to the relational framework.

19. Observational Equivalence

The formal corpus establishes observational equivalence as an equivalence relation:

text

reflexive
symmetric
transitive


The structural inclusion is:

text

StructEq R x y
        ↓
ObservationalEq R x y


and:

text

StructEq R x y
        ↓
ObservationalClass R x y


Observational classes are preserved by relationally preserving transformations.

20. Dynamics and Closure

For a transformation f preserving the relational structure:

text

Preserves R f


the observational structure is preserved:

text

ObservationalEq R x y
        ↓
ObservationalEq R (f x) (f y)


and by finite iteration:

text

∀ n : Nat,
  ObservationalEq R
    (iterate f n x)
    (iterate f n y)


This is the formal expression of finite observational closure.

The corresponding structural result is:

text

StructEq R x y
        ↓
StructEq R (iterate f n x) (iterate f n y)
        ↓
ObservationalEq R (iterate f n x)
                       (iterate f n y)


21. Possibility and Observed Possibility

The framework distinguishes:

- structural possibility;
- relational projection;
- observed support;
- observed possibility;
- observation itself.

Representative formal relationships include:

text

ObservedSupport
      ↓
Possible


text

RelationalProjection
      ↓
Possible


text

ObservedPossibility
      ↓
Observation


and:

text

Possible + Observation
      ↓
ObservedPossibility


These constructions represent possibility and observation inside the relational structure rather than introducing them as independent external layers.

22. Algebra, Logic and Category-Theoretic Structure

The framework investigates algebraic and categorical structures as internal specializations of relational closure.

The corresponding sections of the mathematical corpus address:

- relational algebra;
- logical distinction;
- true/false as derived structure;
- morphisms;
- categorical structure;
- transformations;
- invariants;
- closure conditions.

The claim is not that every mathematical structure is automatically identical to R.

The claim is that, where the required mathematical conditions are satisfied, these structures arise as internal representations or specializations of the relational generative framework.

23. Auto-Generation and Auto-Reproduction

The foundational formulation includes the notions of:

- auto-generation;
- auto-reproduction;
- relational self-closure.

These concepts concern the ability of the relational structure to generate or preserve its own admissible structural forms without requiring an externally imposed structure of the same type.

Their exact mathematical meaning is determined by the corresponding formal definitions and proof objects in the corpus.

24. Configuration Matrix

CONFIGURATION-MATRIX.md tracks computational and numerical variants.

The archive distinguishes mathematical identity from implementation configuration.

Relevant dimensions include:

Dimension | Examples
Mathematical definition | formal object / variant
Input | dataset / parameters
Precision | numerical precision
Algorithm | computational procedure
Implementation | software artifact
Environment | operating system / toolchain
Version | software release
Output | generated result

Different computational configurations are not automatically treated as different mathematical objects.

25. Theorem and Proof Layer

The formal research chain is:

text

MATHEMATICAL CLAIM
        ↓
EXACT STATEMENT
        ↓
DEFINITIONS
        ↓
ASSUMPTIONS
        ↓
DEPENDENCIES
        ↓
FORMALIZATION
        ↓
LEAN VERIFICATION
        ↓
VALIDATION RECORD


Formal artifacts may contain:

text

definitions
theorems
lemmas
examples
imports
namespaces
dependencies
tests
compilation results


The archive preserves the formal environment whenever possible.

For Lean artifacts this includes:

text

Lean version
Mathlib revision
imports
namespace
source file
commit
compilation status


26. Evidence States

Different forms of evidence are recorded independently.

State | Meaning
DOCUMENTED | Statement or result exists in a preserved source
FORMALLY VERIFIED | Formal artifact verifies the declared proposition in the declared environment
COMPUTATIONALLY REPRODUCED | Specified computation has been reproduced
INDEPENDENTLY REPRODUCED | Reproduction was performed independently
BIBLIOGRAPHICALLY COMPARED | Relevant literature has been examined
MATHEMATICALLY DISTINGUISHED | Concrete mathematical differences have been documented
PEER REVIEWED | External peer-review evidence exists
APPLICATION VERIFIED | Claimed application has independent supporting evidence

These states are not interchangeable.

In particular:

text

formal verification
        ≠
mathematical novelty


text

computation
        ≠
formal proof


text

bibliographic comparison
        ≠
originality


text

application claim
        ≠
application validation


The repository records the evidence state actually supported by the corresponding records.

27. Provenance

The repository preserves provenance rather than inferring it.

text

SOURCE
  ↓
REPOSITORY
  ↓
FILE
  ↓
VERSION
  ↓
COMMIT
  ↓
EXTRACTED OBJECT
  ↓
VALIDATION RECORD


Where available, provenance records include:

- source location;
- repository path;
- file name;
- version;
- commit;
- extraction procedure;
- associated object identifier;
- validation record.

28. Reproducibility

Computational results should preserve enough information to reconstruct the execution context.

Where applicable:

Parameter | Examples
Source | repository / file
Version | release / revision
Commit | Git commit
Software | implementation version
Lean | Lean version
Mathlib | Mathlib revision
Precision | numerical precision
Input | dataset / parameters
Output | generated result
Procedure | execution method
Tests | validation results

The reproducibility chain is:

text

SOURCE
  ↓
VERSION
  ↓
ENVIRONMENT
  ↓
EXECUTION
  ↓
OUTPUT
  ↓
RESULT


29. Validation

Validation records are maintained separately from authorship and from the existence of a mathematical claim.

A validation chain may take the following form:

text

DOCUMENTED
    ↓
FORMALLY VERIFIED
    ↓
COMPUTATIONALLY REPRODUCED
    ↓
INDEPENDENTLY REPRODUCED
    ↓
EXTERNALLY ASSESSED


Not every research object necessarily passes through every state.

The repository records the state supported by the available evidence.

Where independent validation exists, it is linked to the exact research object, version and computational or formal configuration that was validated.

30. Physical and Empirical Application Layer

The AUF2026 corpus contains applications of the mathematical and relational framework to physical and empirical questions.

Applications are not treated as independent from the foundational framework.

The generative relationship is:

text

FAURE GENERATIVE RELATIONAL LAW
        ↓
MATHEMATICAL STRUCTURE
        ↓
FORMAL / COMPUTATIONAL IMPLEMENTATION
        ↓
DEMONSTRATED PROPERTY
        ↓
EMPIRICAL OR PHYSICAL APPLICATION
        ↓
VALIDATION


Application records identify, where applicable:

- the underlying theorem;
- definition;
- derivation;
- implementation;
- experiment;
- dataset;
- numerical configuration;
- validation record.

The application layer includes, according to the corresponding corpus records, work concerning physical constants, quantum foundations, Born-type probability structure, light and vacuum, terrestrial and astronomical structure, deterministic physical descriptions and other empirical domains.

Each application remains linked to its actual mathematical and evidentiary objects.

31. Born and Quantum Structure

One of the application lines of the AUF2026 corpus concerns the derivation and interpretation of Born-type probabilistic structure from the underlying Faure framework.

The relevant research object is not treated merely as an alternative verbal interpretation.

The intended dependency is:

text

Faure generative relational law
        ↓
formal mathematical construction
        ↓
derived probabilistic structure
        ↓
Born-type observational rule
        ↓
comparison with quantum-mechanical predictions


The repository records the corresponding mathematical, computational and bibliographic evidence separately.

32. Physical Constants and Numerical Relations

The corpus also contains research concerning numerical constants and physical relations.

Such claims are maintained as separate research objects so that each can be connected to:

text

definition
    ↓
derivation
    ↓
computation
    ↓
reference value
    ↓
difference / agreement
    ↓
validation


A numerical agreement is not itself treated as a formal proof of the underlying theory.

Conversely, a formal derivation and an empirical comparison are preserved as distinct but connectable evidence layers.

33. Light, Vacuum and Physical Reference

The framework includes physical interpretations concerning light, vacuum and reference structure.

These applications are connected to the foundational claim that the reference structure required to distinguish physical states is generated internally by the relational structure rather than being introduced as an entirely independent primitive background.

The corresponding physical claims are maintained in their dedicated manuscripts, derivations, computations and validation records.

34. Earth and Astronomical Structure

The AUF2026 corpus includes physical research concerning terrestrial and astronomical structure, including relational, electromagnetic and dynamical descriptions.

Such applications are evaluated through their explicit mathematical models, datasets, calculations and validation records.

The repository distinguishes:

text

physical claim
      ↓
mathematical formulation
      ↓
computational implementation
      ↓
dataset
      ↓
prediction / reconstruction
      ↓
validation


The existence of an application record does not by itself replace the underlying evidence.

35. Bibliographic Control

Bibliographic analysis is maintained independently from theorem verification.

Relevant records may include:

- AUTHOR-IDENTITY.md
- BIBLIOGRAPHIC-NOVELTY-MATRIX.md
- CORE-GENEALOGY.md
- CLAIMS.md

For a mathematical claim, the comparison workflow is:

text

AUF2026 CLAIM
      ↓
CANONICAL STATEMENT
      ↓
LITERATURE SEARCH
      ↓
RELEVANT PRIOR RESULT
      ↓
MATHEMATICAL COMPARISON
      ↓
DOCUMENTED DIFFERENCES


The archive distinguishes between:

text

no prior result identified in the searched corpus


and:

text

no prior result exists


The first describes a documented search scope.

The second requires substantially broader historical evidence.

36. Corpus Layers

The repository deliberately separates evidence layers.

text

                         AUF2026 CORPUS
                                │
                       FAURE GENERATIVE LAW
                                │
          ┌─────────────────────┼─────────────────────┐
          │                     │                     │
      SCIENTIFIC              FORMAL            COMPUTATIONAL
          │                     │                     │
       papers                proofs                 code
       manuscripts           Lean                  datasets
          │                     │                     │
          └─────────────────────┼─────────────────────┘
                                │
                         SPECIALIZED MODULES
                                │
                         CONTROL LAYER
                                │
                 documentation / bibliography
                         / validation


This separation makes it possible to inspect each layer independently while retaining cross-references between them.

37. Chronology and Versioning

Historical material is preserved.

A later formulation does not silently erase an earlier one.

Where versions differ materially, the archive may preserve:

text

HISTORICAL
    ↓
REVISED
    ↓
CORRECTED / EXTENDED
    ↓
CANONICAL


Relevant historical information may include:

- publication date;
- manuscript version;
- repository commit;
- mathematical revision;
- implementation revision;
- computational configuration;
- validation event.

The version-controlled repository therefore provides both current and historical research context.

38. Formal Corpus

The formal extraction layer may record each source file together with its formal environment.

For each formal source, the archive may preserve:

text

FILE
PATH
LEAN VERSION
MATHLIB REVISION
IMPORTS
NAMESPACE
DEFINITIONS
THEOREMS
LEMMAS
EXAMPLES
DEPENDENCIES
COMPILATION STATUS


Formal artifacts receive stable identifiers where useful:

text

PRF-0001
PRF-0002
PRF-0003
...


Associated mathematical propositions may receive corresponding theorem identifiers.

39. Research Claims and Evidence

The repository follows a strict distinction between:

text

claim
proof
computation
validation
comparison
interpretation


A claim is not silently upgraded merely because it appears in a manuscript.

A formal theorem is not silently upgraded into empirical validation.

A computational result is not silently upgraded into a formal proof.

A literature search is not silently upgraded into a universal historical priority claim.

This separation is deliberate.

It allows strong claims to remain strong precisely because the evidence attached to them can be inspected independently.

40. Documentation Rules

Every new research record should preserve, where applicable:

1. source provenance;
2. canonical version;
3. evidence status;
4. relationship to other objects;
5. historical versions;
6. relevant validation information.

A new document should be created when it provides a distinct archival function.

Existing documents should be revised when their scope remains unchanged.

No mathematical statement, proof status, prior result or originality conclusion should be inferred merely to complete a registry field.

Unknown information should remain explicitly identified and resolved through the corresponding mathematical, computational, empirical or bibliographic verification.

41. Evidence Principle

The archive follows the principle:

text

CLAIM
  +
SOURCE
  +
FORMALIZATION
  +
VALIDATION
  +
PRIOR ART
  +
COMPARISON
  =
AUDITABLE RESEARCH RECORD


Every evidentiary component is linked to its corresponding research object and verification procedure.

This principle applies equally to mathematical, computational, physical, bibliographic and historical claims.

42. Current Research Workflow

text

PUBLIC CORPUS
      ↓
SOURCE INVENTORY
      ↓
OBJECT REGISTRY
      ↓
FOUNDATIONAL / RELATIONAL MAPPING
      ↓
FORMAL EXTRACTION
      ↓
THEOREM / PROOF MAPPING
      ↓
COMPUTATIONAL REPRODUCTION
      ↓
VALIDATION
      ↓
BIBLIOGRAPHIC COMPARISON
      ↓
MATHEMATICAL DISTINCTION
      ↓
APPLICATION MAPPING
      ↓
ARCHIVAL RECORD


The workflow ensures that a high-level scientific statement can be traced down to its underlying research objects.

The direction of investigation is not restricted to a single documentary sequence. Specialized modules may independently establish mathematical results, which are subsequently connected to the common generative architecture through their explicit mathematical relationships.

43. Web Archive Workflow

The public research interface follows the repository structure rather than maintaining a separate document database.

text

REPOSITORY
    │
    ├── bibliography/
    ├── code/
    ├── datasets/
    ├── docs/
    ├── pages/
    ├── papers/
    ├── pdf/
    ├── proofs/
    └── validation/
             │
             ▼
      REPOSITORY NAVIGATION
             │
             ▼
        RESOURCE PARSER
             │
       ┌─────┼──────────────┐
       │     │              │
      MD    PDF       SOURCE / FORMAL
       │     │              │
       ▼     ▼              ▼
      HTML  VIEWER      RESOURCE VIEW


The parser preserves the original repository path while presenting the resource in a readable web interface.

Supported resource types can include, depending on browser support and parser implementation:

text

Markdown
HTML
PDF
LaTeX
Lean
JSON
CSV
TXT
JavaScript
CSS
XML
YAML
TOML
images
audio
video


Unsupported formats remain downloadable as repository resources rather than being silently discarded.

44. Repository Navigation

The principal sections are:

text

/bibliography/
/code/
/datasets/
/docs/
/pages/
/papers/
/pdf/
/proofs/
/validation/


Each section may contain nested directories.

Repository-relative paths are the canonical identifiers used by the archive.

Examples:

text

proofs/example.lean
papers/faure-relational-relativism.md
datasets/example.csv
docs/RESEARCH-REGISTER.md
pdf/example.pdf


45. Source of Truth

The version-controlled repository is the primary archival source.

text

Git repository
      ↓
version
      ↓
commit
      ↓
file
      ↓
research object


GitHub Pages is the presentation layer.

The website is not a replacement for the underlying repository artifacts.

The repository remains the canonical location for:

- source files;
- formal artifacts;
- datasets;
- code;
- manuscripts;
- proofs;
- validation records;
- provenance;
- version history.

The generative law is the foundational scientific principle; the repository is the canonical documentary and technical record of its mathematical and domain-specific development.

46. Research Identity

AUF2026 is maintained as a coherent research program under the Faure framework.

The project includes:

- foundational mathematics;
- relational structure;
- deterministic mathematical constructions;
- executable mathematics;
- formal verification;
- computational research;
- empirical applications;
- bibliographic analysis;
- archival provenance.

The individual papers and applications are both independent research objects and components of the larger AUF2026 corpus.

Their scientific unity is determined by their relationship to the common generative law, not by their position in a documentary hierarchy.

47. Foundational Exposition — Relational Relativism

The foundational exposition is:

Faure — Il relativismo relazionale

A Generative Structure of Reality, Transformations and Reference

The exposition presents the foundational formulation of the Faure Generative Relational Law and develops the claim that relation generates both possible configurations and the internal reference structure within which those configurations can differ without leaving the same structural system.

The exposition develops:

1. the fundamental generative principle;
2. the fundamental relational structure;
3. the configuration space;
4. internally generated reference;
5. admissible transformations;
6. relational relativism;
7. distinction and identity;
8. orbits and reachability;
9. invariants;
10. possibility and impossibility;
11. derived truth/falsity structure;
12. relational algebra;
13. category-theoretic specialization;
14. auto-generation;
15. relational auto-reproduction;
16. observational structure;
17. dynamical closure.

The corresponding formal artifacts are maintained in the formal corpus.

Scientific positioning

The exposition is a foundational scientific research object that articulates the generative principle and its principal mathematical implications.

It is not the exclusive source document of the AUF2026 corpus.

It does not establish a documentary dependency from which every other specialized module must originate.

The mathematical and physical modules are original research objects in their respective domains. Their definitions, derivations, demonstrations, implementations and applications are preserved in their own source documents and repository locations.

The foundational exposition and the specialized modules therefore express different aspects of the same framework:

- the exposition presents the foundational generative law;
- the mathematical modules develop its mathematical structures;
- the algebraic modules develop its algebraic specializations;
- the physical modules investigate its domain-specific physical constructions;
- the formal modules establish machine-checkable propositions;
- the computational modules implement and investigate executable constructions;
- the empirical modules connect mathematical results with observations and measurements.

Their unity is structural and generative.

It is not an editorial or publication hierarchy.

48. Generative Law, Deterministic Differentiation and Distributed Scientific Corpus

48.1 Foundational priority of the generative law

The Faure Framework is founded on the Faure Generative Relational Law.

This law is the primary generative principle governing the formation, differentiation and organization of mathematical, algebraic, physical and computational structures.

The law is not merely a common principle connecting independently existing domains.

It is the generative principle from which the structures themselves arise.

The foundational relationship is:

\boxed{
\mathcal{L}_F
\longrightarrow
\mathcal{S}_F
\longrightarrow
\mathcal{D}_F
\longrightarrow
\mathcal{M}_F
}

where:

- \mathcal{L}_F denotes the Faure generative relational law;
- \mathcal{S}_F denotes the structures generated within the framework;
- \mathcal{D}_F denotes their deterministic domain differentiation;
- \mathcal{M}_F denotes the resulting specialized research modules.

The differentiation of the resulting structures into specialized domains is a deterministic consequence of the generative law.

The multiplicity of structures and research modules is therefore an expected consequence of the framework's generative architecture.

It is not a fragmentation of the foundational principle.

48.2 Deterministic structural differentiation

The framework addresses the differentiation of structures across distinct domains.

The corresponding organization is:

text

FAURE GENERATIVE RELATIONAL LAW
                │
                ▼
       GENERATIVE STRUCTURE
                │
                ▼
      MATHEMATICAL DIFFERENTIATION
                │
       ┌────────┼─────────┐
       │        │         │
       ▼        ▼         ▼
   ALGEBRA   GEOMETRY   LOGIC
       │        │         │
       └────────┼─────────┘
                │
                ▼
       PHYSICAL DIFFERENTIATION
                │
       ┌────────┼─────────┐
       │        │         │
       ▼        ▼         ▼
    QUANTUM   CLASSICAL  ASTRONOMICAL
       │        │         │
       └────────┼─────────┘
                │
                ▼
      COMPUTATIONAL DIFFERENTIATION
                │
                ▼
       SPECIALIZED MODULES
                │
                ▼
        INTEGRATED CORPUS


The diagram represents the architecture of the research program.

Each individual differentiation is documented through its corresponding mathematical definitions, constructions, dependencies and verification artifacts.

48.3 Specialized structures

The framework therefore distinguishes the following categories:

Mathematical structures

Mathematical structures are domain-specific manifestations of the generative architecture.

Algebraic structures

Algebraic structures are specialized relational constructions.

Physical structures

Physical structures are investigated as manifestations within the same generative architecture, through domain-specific mathematical models and empirical observations.

Computational structures

Computational structures provide explicit realizations of the corresponding mathematical constructions.

Formal structures

Formal structures express the mathematical relationships through definitions, propositions, theorems and machine-checkable proof artifacts.

Empirical structures

Empirical structures connect the mathematical constructions to measured physical quantities and independently accessible datasets.

48.4 The role of the foundational exposition

Faure — Il relativismo relazionale presents the foundational formulation of the generative law.

It is a foundational scientific exposition.

It is not an editorial prerequisite from which every specialized research document must be derived.

The existence and scientific identity of the Framework do not depend on the existence of a single central manuscript.

The generative law has priority over its written representations.

The exposition describes and formalizes that principle, while the specialized modules develop its differentiated structures.

48.5 Distributed scientific corpus

Each module constitutes an original research object within its respective mathematical or physical domain.

The modules retain their individual:

- definitions;
- mathematical constructions;
- derivations;
- theorems;
- proofs;
- formalizations;
- implementations;
- datasets;
- experiments;
- empirical comparisons;
- bibliographic records;
- validation artifacts.

Their individual scientific identity is preserved.

Their relationship to the larger Framework is established through the common generative architecture and the explicit mathematical relationships documented between the corresponding research objects.

The modules are not secondary documents merely because they address specialized domains.

They are the differentiated scientific development of the Framework.

48.6 Documentary traceability

The repository maintains explicit links among:

- generative principles;
- specialized mathematical structures;
- physical domain constructions;
- mathematical propositions and proofs;
- Lean formalizations;
- computational implementations;
- empirical datasets;
- validation and comparative records.

These links document the scientific relationships among the modules without confusing documentary organization with the generative law itself.

48.7 Integrated research identity

The complete AUF2026 corpus is the distributed scientific record of the Faure Framework.

Its unity is established by the common generative principle and its mathematically documented differentiations.

The repository is therefore not a collection of unrelated papers, nor a document hierarchy in which every specialized result must be derived from one central manuscript.

It is the version-controlled scientific record of a generative framework whose structures develop across multiple mathematical, algebraic, physical and computational domains.

49. What the Repository Is

AUF2026 is simultaneously:

- a mathematical research corpus;
- a formal verification corpus;
- an executable mathematics corpus;
- a computational research archive;
- an empirical research archive;
- a bibliographic research record;
- a version-controlled historical archive.

The repository is designed not merely to display conclusions, but to preserve the chain by which those conclusions are defined, formalized, computed, compared and validated.

The corpus preserves the original scientific identity of each module while connecting the modules through their common generative architecture.

50. What the Repository Does Not Assume

The archive does not assume that:

text

a formal theorem automatically proves a physical theory;


nor that:

text

a numerical match automatically proves a derivation;


nor that:

text

a literature search automatically establishes universal historical priority.


Instead, each evidentiary level is recorded explicitly.

The generative unity of the Framework and the evidentiary status of individual applications are distinct questions.

The first concerns the foundational architecture.

The second concerns the demonstrated mathematical, computational or empirical properties of particular research objects.

This distinction is essential to the auditability of the project.

51. Auditability

A reader should be able to move from a high-level claim toward its underlying evidence:

text

CLAIM
 ↓
OBJECT ID
 ↓
SOURCE FILE
 ↓
VERSION
 ↓
COMMIT
 ↓
FORMAL / COMPUTATIONAL ARTIFACT
 ↓
VALIDATION RECORD


Conversely, a reader should be able to move from a formal artifact back toward:

text

THEOREM
 ↓
MATHEMATICAL CLAIM
 ↓
GENERATIVE RELATIONSHIP
 ↓
SPECIALIZED MODULE
 ↓
APPLICATION
 ↓
EMPIRICAL / COMPUTATIONAL RECORD


This bidirectional traceability is a central design principle of AUF2026.

It preserves both the scientific autonomy of individual modules and their relationship to the generative framework.

52. Active Research Status

Project: AUF2026

Framework: Faure Framework

Foundational law: Faure Generative Relational Law

Foundational formulation: Relational Relativism

Core notation:

U_F=(M,G,A,\Psi,\Lambda,\Pi)

Repository:

AUF2026/AUF2026.github.io

Documentation layer:

/docs/

Formal layer:

/proofs/

Computational layer:

/code/

Dataset layer:

/datasets/

Validation layer:

/validation/

Manuscript layer:

/papers/

PDF layer:

/pdf/

Bibliographic layer:

/bibliography/

Web archive:

https://auf2026.github.io/

Status: Active

Primary source of truth: Version-controlled repository artifacts

Foundational architecture: Faure Generative Relational Law

Scientific organization: Distributed, domain-specialized research corpus

Structural unity: Common generative principle and documented mathematical relationships

53. Principle

Preserve the source. Identify the object. Record the provenance. Separate evidence states. Preserve the history. Make the result auditable.

And, at the foundational level:

The relation generates both the possible realities and the reference structure within which those realities differ without leaving the same structure.

AUF2026 preserves the complete research chain from foundational structure to mathematical formulation, formal statement, executable representation, computation, validation, application and historical record.

The repository grows through the development of specialized modules without requiring the underlying scientific record to be reconstructed from the website or from a single manuscript.

Each document answers a specific scientific question and provides the paths required to inspect its mathematical foundations, dependencies and evidence.

The unity of the Framework resides in its generative law.

Its multiplicity resides in the deterministic differentiation of the structures that the law generates.

54. Final Repository Statement

AUF2026 is the version-controlled scientific research record of the Faure Framework.

Its foundational law is the Faure Generative Relational Law, formulated through Relational Relativism and developed through the deterministic differentiation of mathematical, algebraic, physical and computational structures.

The law is the generative principle governing the formation and organization of the structures investigated throughout the Framework.

The multiplicity of specialized modules is a consequence of this differentiation.

Each module is an original scientific research object within its respective domain, retaining its own definitions, mathematical constructions, derivations, proofs, implementations, datasets and validation records.

The foundational exposition, Faure — Il relativismo relazionale, presents the generative formulation and its principal structural implications. It is not the exclusive documentary source of the specialized corpus.

The complete Framework is represented by the distributed and version-controlled research corpus.

Its mathematical layer expresses the generative architecture through mathematical definitions, propositions, theorems and structural relationships.

Its formal layer expresses these constructions through machine-checkable Lean artifacts and their declared dependencies.

Its computational layer provides executable implementations and reproducible configurations.

Its empirical layer connects mathematical constructions to physical and observational applications.

Its bibliographic layer records comparison with prior work.

Its validation layer records the evidence supporting each research object.

Its archival layer preserves provenance, versioning, chronology and traceability.

The repository therefore preserves the complete scientific development of the Framework through the following interconnected architecture:

text

             FAURE GENERATIVE RELATIONAL LAW
                          │
                          ▼
                GENERATIVE STRUCTURE
                          │
                          ▼
              DETERMINISTIC DIFFERENTIATION
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
     MATHEMATICAL      ALGEBRAIC         PHYSICAL
      STRUCTURES       STRUCTURES       STRUCTURES
          │               │               │
          └───────────────┼───────────────┘
                          │
                          ▼
                SPECIALIZED MODULES
                          │
             ┌────────────┼────────────┐
             │            │            │
             ▼            ▼            ▼
           FORMAL     COMPUTATIONAL  EMPIRICAL
          PROOFS       RESULTS       EVIDENCE
             │            │            │
             └────────────┼────────────┘
                          │
                          ▼
                INTEGRATED AUF2026
                          │
                          ▼
                 VALIDATION AND
                BIBLIOGRAPHIC AUDIT
                          │
                          ▼
                  ARCHIVAL RECORD


AUF2026 — Faure Framework

Faure Generative Relational Law

Relational Relativism

\boxed{
U_F=(M,G,A,\Psi,\Lambda,\Pi)
}

The structure, if real, precedes its representation and manifestation.

First the data speak. Then, through the data, Alain Faure speaks.

The Framework is the generative scientific architecture.

The specialized modules are its differentiated mathematical and scientific developments.

The repository is their integrated, version-controlled and auditable record.



Il passo scientificamente necessario è ora effettuare l'audit incrociato dei moduli: ricostruire le relazioni matematiche effettive, confrontarle con risultati pubblicati da enti e gruppi di ricerca indipendenti e aggiornare le singole prove e claims sulla base dei risultati verificati. Non sarebbe corretto dichiarare completato questo audit sulla sola base della revisione del README.
