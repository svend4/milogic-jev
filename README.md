# Milogic-Jev: Hierarchical Decision Systems Combining Dual Relations & Structured Questions

![Python](https://img.shields.io/badge/language-Python-3776ab?logo=python) ![AI](https://img.shields.io/badge/paradigm-Decision%20Systems-blue) ![Hierarchy](https://img.shields.io/badge/feature-Hierarchical%20Catalogs-purple) ![Dualism](https://img.shields.io/badge/foundation-Dual%20Relations-green) ![License](https://img.shields.io/badge/license-GNU%20AGPL%20v3-blue) ![Status](https://img.shields.io/badge/status-Active%20Development-brightgreen)

**Milogic-Jev** is a novel Python framework for **hierarchical decision systems** that seamlessly integrates:

1. **Milogiya (Belyaev's Dual Relations)**: Philosophical system modeling contradictory but complementary forces
2. **Jev (TypeSafe AI)**: Structured question-answer calibration ensuring human-level consistency
3. **Kryukov Structures**: Trefoil, three-spheres, and clover patterns for multi-layer refinement
4. **Alice-Snov Carriers**: Game entities with dual modes representing ambiguous choices
5. **Micro-Archetypes & Scenes**: Granular decision units combined into executable game-like scenarios

The result: A **decision-making engine that handles ambiguity, contradiction, and nuance** better than traditional classification or simple decision trees.

---

## 🎯 Core Concepts

### 1. Milogiya: Dual Relations

Borrowed from Russian philosopher Mikhail Belyaev, **Milogiya** models reality as composed of **dual, complementary forces**:

```
Every concept contains two poles:
  Pole A ←→ Pole B
  
Characteristics:
  - Neither is "right" or "wrong"
  - Both exist simultaneously
  - Tension between them creates meaning
  - Full understanding requires holding both
  - New level of consciousness emerges from integration
```

**Examples**:

| A | B | Integration | Use Case |
|---|---|---|----------|
| Rationality | Intuition | Wisdom | Business decision |
| Order | Chaos | Complexity | System design |
| Self | Other | Relationship | Negotiation |
| Growth | Stability | Maturity | Personal development |
| Machine | Nature | Sustainability | Environmental policy |

**In Code**:

```python
from milogic_jev import HierarchicalCatalog, RelationType, MonadAnswer

# Define a dual relation
monad = MonadAnswer(
    pole_a="Cost Efficiency",
    pole_b="Sustainability",
    dominant="Cost Efficiency",        # Currently dominant
    dominance_probability=0.60,        # But uncertainty
    closure=0.72,                      # Integration degree (0–1)
    generates_higher_level=True,       # Creates new understanding
    higher_level_confidence=0.85,
    relation_type=RelationType.COMPLEMENTARY
)

if monad.is_strongly_closed(threshold=0.78):
    print("Integration complete: Sustainable Cost Efficiency achieved")
else:
    print("Still deciding; more data needed")
```

### 2. Jev: Structured Questions & Calibration

**Jev** (from TypeSafe AI) brings **human calibration** to AI decision-making:

```
Question Type    | Example | Validation |
|---|---|---|
| NOUL | "What is the essence of this choice?" | Open-ended, philosophical |
| CHOICE | "Which of these options?" | Multiple-choice with ranks |
| SCORE | "Rate each pole 1–10" | Numeric with distribution |
| MONAD | "How integrated are these poles?" | Outputs MonadAnswer |
```

**Key Principle**: Humans are asked the *same question* multiple times (with time/context variation) to establish **consistent calibration**.

```python
from milogic_jev import CalibratedQuestion

# Human expert answers this question repeatedly
q = CalibratedQuestion(
    id="q_12",
    question="In product strategy, should we prioritize features or stability?",
    type="MONAD",
    
    # Three answers on different days
    expert_answers=[
        {"date": "2024-06-20", "pole_a_score": 7, "pole_b_score": 5, "closure": 0.65},
        {"date": "2024-06-25", "pole_a_score": 6, "pole_b_score": 6, "closure": 0.75},
        {"date": "2024-07-01", "pole_a_score": 7, "pole_b_score": 5, "closure": 0.68}
    ]
)

calibration = q.compute_calibration()
# Result: Average closure=0.69, consistency=high, expert reliable
```

**Why this matters**:
- Humans are inconsistent; that's OK if we know *how* inconsistent
- Calibration lets us weight expert answers
- LLMs can be "trained" similarly (consistent answers → higher weight)
- Decisions become reproducible and debuggable

---

## 🌳 Hierarchical Catalogs & Domains

### Domain Structure (10 Major Spheres)

Milogic-Jev comes pre-built with 10 major **decision domains**, each with hierarchical sub-decisions:

| Domain | Pole A | Pole B | Subdecisions |
|--------|--------|--------|---|
| **Finance** | Profit Maximization | Social Responsibility | Investment type, risk tolerance, ESG factors |
| **Trade** | Speed to Market | Quality Assurance | Supplier selection, process standards |
| **Services** | Efficiency | Personalization | Staffing models, automation level |
| **Strategy** | Growth | Consolidation | Market expansion, M&A, organic growth |
| **Culture** | Innovation | Stability | Hiring, remotes vs. office, hierarchy |
| **Technology** | Cutting-edge | Proven | Framework choice, upgrade cycle |
| **Legal** | Rights | Relationships | Litigation vs. negotiation, contract terms |
| **HR** | Performance | Wellbeing | Meritocracy vs. care, compensation models |
| **Operations** | Efficiency | Resilience | Centralization vs. distribution |
| **Marketing** | Acquisition | Retention | Channel focus, messaging tone |

### Building a Domain Catalog

```python
from milogic_jev import build_domain_catalog, DomainCatalog

# Load pre-built domain
services_catalog = build_domain_catalog("services")

# Example: Evaluate service model decision
state = {
    "business_size": "medium",
    "customer_volume": "10k/month",
    "support_budget": "2M USD"
}

advisor = SymbolicAdvisor(services_catalog)
results = advisor.catalog.evaluate(state, evaluator=my_evaluator)

# Results include monads representing:
# - Pole A: "Efficiency" (automated support, templates, AI chatbots)
# - Pole B: "Personalization" (human agents, custom solutions)
# Integration suggests: "Tiered support model"
```

---

## 🎯 Kryukov Structures: Multi-Layer Refinement

**Kryukov Structures** (named after data2 researcher) model how decisions nest and refine:

```
Level 1 (Strategic)
├─ Trefoil Pattern: 3-way tension
│  ├─ Performance
│  ├─ Cost
│  └─ Sustainability
│  └─ Integration: "Optimal Performance"
│
Level 2 (Tactical)
├─ Three Spheres Pattern: Concentric layers
│  ├─ Inner (Team motivation)
│  ├─ Middle (Organizational structure)
│  └─ Outer (Market positioning)
│  └─ Integration: "Aligned Growth"
│
Level 3 (Operational)
└─ Clover Pattern: 4-way balance
   ├─ Cost
   ├─ Quality
   ├─ Time
   └─ Safety
   └─ Integration: "Sustainable Excellence"
```

### Trefoil Example (3-Way Tension)

```python
from milogic_jev import KryukovExtension, TrefoilPattern

# Service provider deciding staffing model
pattern = TrefoilPattern(
    point_a="Performance",    # Maximize productivity
    point_b="Cost",           # Minimize overhead
    point_c="Sustainability"  # Maintain team morale
)

# Evaluate all three corners
performance_score = evaluate_productivity(current_model)      # 0.85
cost_score = evaluate_efficiency(current_model)               # 0.60
sustainability_score = evaluate_retention(current_model)      # 0.70

result = pattern.evaluate(
    {
        "performance": performance_score,
        "cost": cost_score,
        "sustainability": sustainability_score
    }
)

# Suggests: Move toward higher sustainability
# (productivity is high; cost is limiting factor)
```

### Clover Pattern (4-Way Balance)

```python
pattern = CloverPattern(
    point_a="Cost",
    point_b="Quality",
    point_c="Time",
    point_d="Safety"
)

# Manufacturing context
result = pattern.evaluate({
    "cost": 0.80,
    "quality": 0.95,
    "time": 0.65,
    "safety": 1.00
})

# Result: "Quality + Safety optimal; Time is bottleneck"
# Suggests: Invest in speed improvements without sacrificing quality/safety
```

---

## 🎮 Carriers & Scenes: Gamified Decision-Making

**Carriers** (from alice-snov) represent **ambiguous choices with two valid perspectives**:

```python
from milogic_jev import CarrierCatalog, CarrierSceneLayer

# 12 carriers for game-like decision scenarios
# Each carrier has two "readings" (interpretations)

carrier_catalog = build_carrier_catalog(max_carriers=6)

# Carrier: "The Two Doors"
# Reading 1: Green door = Known risk, proven ROI
# Reading 2: Blue door = Unknown opportunity, higher upside
# Zero state: Both doors = Balanced portfolio

advisor = SymbolicAdvisor(carrier_catalog)
c_results = advisor.catalog.evaluate(investment_state, evaluator)

# Layer on scenes (game scenarios)
scenes = CarrierSceneLayer().enrich(c_results)
for scene in scenes:
    print(f"Scenario: {scene['scene']}")
    # "You stand at a crossroads. The green door promises steady returns..."
    # "The blue door beckons with mystery and potential..."
    # Player makes meaningful choice through narrative
```

---

## 🔧 Core Layers & Modules

### Module Stack

```
Pipeline (run_domain_with_refinement)
  └─ Entry point for all workflows
  
├─ Core (core.py)
│  ├─ Monads (dual relations)
│  ├─ HierarchicalCatalog
│  └─ Closure & Integration logic
│
├─ Variants (variants.py)
│  ├─ 8+ decision variant classes
│  └─ Specialized monad types
│
├─ Domains (catalogs_extended.py)
│  ├─ 10 major domain catalogs
│  └─ Pre-configured decision hierarchies
│
├─ Symbolic (symbolic.py)
│  ├─ Tarot as business monads
│  └─ Archetypal wisdom integration
│
├─ Kryukov (kryukov_extension.py)
│  ├─ Trefoil, Three Spheres, Clover patterns
│  └─ Multi-layer structural refinement
│
├─ Refinement (refinement.py)
│  ├─ Auto-generate sub-catalogs
│  └─ Hierarchical expansion
│
├─ Micro-Archetypes (micro_archetypes.py)
│  ├─ Gear metaphors for small decisions
│  └─ Scene composition
│
├─ Carriers (carriers.py)
│  ├─ 12 alice-snov carriers
│  └─ Dual-mode entities
│
├─ Scenes (carrier_scenes.py)
│  ├─ Game scenarios with explicit zero
│  └─ Narrative decision framing
│
└─ Pipeline (pipeline.py)
   ├─ Orchestrate full workflow
   └─ Single entry point
```

---

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/svend4/milogic-jev.git
cd milogic-jev

# Install
pip install -e .

# Or, run without installation
export PYTHONPATH="milogic_jev"
```

### Basic Usage: Domain + Micro-Archetypes

```python
from milogic_jev import (
    build_domain_catalog,
    SymbolicAdvisor,
    MicroArchetypeLayer,
)

# 1. Load a domain
catalog = build_domain_catalog("services")

# 2. Create advisor
advisor = SymbolicAdvisor(catalog)

# 3. Evaluate against business state
state = {
    "team_size": 50,
    "customer_volume": "5k/month",
    "satisfaction": 0.78
}

def my_evaluator(pole_a, pole_b, context):
    """Custom scoring function"""
    if pole_a == "Efficiency":
        return 0.75  # Fairly efficient
    elif pole_b == "Personalization":
        return 0.90  # Highly personalized
    return 0.5

results = advisor.catalog.evaluate(state, evaluator=my_evaluator)

# 4. Enrich with micro-archetypes (game mechanics)
layer = MicroArchetypeLayer(max_gears=3)
for item in layer.enrich(results):
    print(f"Monad: {item['monad']}")
    print(f"Scene: {item['scene']['scene']}")
```

### Advanced: Full Pipeline with Refinement

```python
from milogic_jev import run_domain_with_refinement

result = run_domain_with_refinement(
    domain="finance",
    state="Market downturn; must cut costs without damaging innovation",
    evaluator=calibrated_expert_evaluator,
    structure="three_spheres",  # Use Kryukov's three-sphere pattern
    evaluate_sub=True            # Recursively evaluate sub-decisions
)

print(result["summary"])
# Output: "Strategic: Reduce operational costs while protecting R&D investments..."
```

### Demo Scripts

```bash
# Run all demos
python -m milogic_jev.demo_catalogs        # 10 domain overviews
python -m milogic_jev.demo_micro           # Micro-archetype scenarios
python -m milogic_jev.demo_carriers        # Alice-snov carrier decisions
python -m milogic_jev.demo_pipeline        # Full integrated pipeline
```

---

## 📚 Documentation

| File | Purpose |
|------|---------|
| `docs/CATALOGS.md` | 10 domains, decision structures, examples |
| `docs/KRYUKOV_EXTENSION.md` | Trefoil, Three Spheres, Clover patterns |
| `docs/REFINEMENT.md` | Auto-generating sub-catalogs |
| `docs/MICRO_ARCHETYPES.md` | Gear metaphors, scene composition |
| `docs/CARRIERS.md` | 12 carriers from alice-snov, mechanics |
| `docs/PIPELINE.md` | Full workflow orchestration |

---

## 🎓 Real-World Examples

### Example 1: Service Provider Choosing Support Model

```python
from milogic_jev import build_domain_catalog, SymbolicAdvisor

catalog = build_domain_catalog("services")
advisor = SymbolicAdvisor(catalog)

business_state = {
    "current_support_cost": "500k USD/year",
    "customer_satisfaction": 0.82,
    "support_volume": "10k tickets/month",
    "automation_capability": "medium",
    "team_expertise": "high"
}

result = advisor.evaluate(business_state)

# Monad Output:
# Pole A: "Efficiency" (automated support, templates, AI)
#   Score: 0.65 (possible but risky)
# Pole B: "Personalization" (human experts, custom solutions)
#   Score: 0.85 (current state)
# 
# Integration: "Tiered Support Model"
#   - Efficiency tier: FAQ + AI for 60% of tickets
#   - Personal tier: Experts for 40% of tickets
#   - Closure: 0.78 (strong integration)
#   - Confidence: 0.92
```

### Example 2: Enterprise Deciding on Technology Stack

```python
catalog = build_domain_catalog("technology")
pattern = TrefoilPattern(
    point_a="Cutting-Edge",        # Latest frameworks, languages
    point_b="Proven",              # Stable, well-tested
    point_c="Team Expertise"       # What our team knows
)

scores = {
    "cutting_edge": 0.70,          # Cool tech, but...
    "proven": 0.85,                # Stable, well-supported
    "team_expertise": 0.60         # Need training
}

result = pattern.evaluate(scores)
# Insight: "Team expertise is the bottleneck"
# Recommendation: "Adopt proven tech; train team on specific new tools"
```

### Example 3: HR Policy: Meritocracy vs. Care

```python
catalog = build_domain_catalog("hr")

# Organizational state
state = {
    "turnover_rate": 0.18,         # 18% per year (high)
    "promotion_diversity": 0.42,   # Underrepresented groups
    "salary_equity": 0.65,         # Gender/race pay gap exists
}

result = advisor.evaluate(state)

# Monad Output:
# Pole A: "Meritocracy" (measure performance, reward achievement)
#   Current: 0.80 (strong)
#   Risk: Perpetuates historical inequities
#
# Pole B: "Care" (mentorship, diversity focus, psychological safety)
#   Current: 0.60 (developing)
#   Opportunity: Increase retention, broaden talent pool
#
# Integration: "Equitable Meritocracy"
#   - Measure performance transparently (meritocracy)
#   - Provide mentoring to underrepresented groups (care)
#   - Regular audit for bias (both)
```

---

## 🧠 Philosophical Foundation

Milogic-Jev draws from:

| Source | Contribution |
|--------|---|
| **Milogiya (Belyaev)** | Dual relations, complementary poles, integration levels |
| **Jev (TypeSafe AI)** | Structured questions, calibration, human-centered AI |
| **Kryukov** | Multi-layer structural patterns (trefoil, spheres, clover) |
| **Alice-Snov** | Carriers with dual modes, zero-states, transcendence |
| **Jungian Psychology** | Archetypes, shadow work, integration |
| **Systems Thinking** | Feedback loops, emergence, holistic evaluation |

---

## 🔮 Research Directions

### Short-Term (3-6 months)
- [ ] Add Tarot-based reasoning (symbolic.py enhancement)
- [ ] Integrate with LLM fine-tuning (use calibration to train models)
- [ ] Build web UI for domain evaluation
- [ ] Create benchmark dataset for validation

### Medium-Term (6-12 months)
- [ ] Formal proof that integration levels respect Peircean semiotics
- [ ] Cross-domain pattern discovery (find meta-patterns across all domains)
- [ ] Temporal modeling (how decisions evolve over time)
- [ ] Consensus protocols (reconcile multiple expert evaluations)

### Long-Term (Year+)
- [ ] Organizational learning (extract lessons from past decisions)
- [ ] Ethical reasoning layer (integrate rights, virtues, consequences)
- [ ] Formal decision theory (prove optimality under uncertainty)
- [ ] AGI preparation (design systems to handle superintelligent agents)

---

## 📊 Testing

```bash
# Unit tests
python -m pytest tests/ -v

# Test specific layer
python -m pytest tests/test_core.py -v

# Integration tests
python -m pytest tests/test_pipeline.py -v

# Coverage
pytest --cov=milogic_jev tests/
```

---

## 🤝 Contributing

This is active research. Contributions welcome:

- **New domains**: Contribute domain catalog with dual relations
- **Validation data**: Share real-world decision evaluations
- **Psychological insights**: Help refine archetype definitions
- **Performance improvements**: Optimize hierarchy traversal
- **Integration examples**: Show how to use with existing tools

---

## 📄 License

GNU Affero General Public License v3 (AGPL-3.0)

Free to use, modify, and distribute. If you build services on top and distribute, you must share modifications.

---

## 🌱 Ecosystem Integration

Milogic-Jev is designed to work with:

- **Alice-Snov** (carriers, game scenarios)
- **AIL Runtime** (execute decision flows as Binary AST)
- **GeoWeave** (versioned decision history, spatial choices)
- **AI-Colab** (collaborative decision-making workspace)
- **Lorenzo** (Knowledge OS integration)

---

**Last Updated**: December 2024  
**Repository Owner**: svend4  
**Current Status**: Core + Demos Complete; Research Active  

*Milogic-Jev: Where contradictions are features, not bugs, and every decision integrates wisdom.*
