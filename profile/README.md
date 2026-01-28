# 🎓 FYP Research: Drools CEP Process Mining

This organization contains research artifacts for a Final Year Project (FYP) focused on **process mining and community detection in Drools Complex Event Processing (CEP) systems**.

---

## 🔬 Research Overview

The project explores how **Infomap community detection** can be applied to analyze rule execution patterns in real-time event processing systems. By treating rule firing sequences as a network, we can discover natural clusters of related rules and understand system behavior.

```
                    ┌─────────────────┐
                    │  Wikimedia SSE  │
                    │     Stream      │
                    └────────┬────────┘
                             │
                             ▼
        ┌────────────────────────────────────────────────┐
        │              Drools CEP Engine                 │
        │  ┌─────────┐ ┌─────────┐ ┌─────────┐           │
        │  │ Rule A  │→│ Rule B  │→│ Rule C  │  ...      │
        │  └─────────┘ └─────────┘ └─────────┘           │
        └────────────────────┬───────────────────────────┘
                             │
                             │ mining_trace.csv
                             │
                             ▼
        ┌────────────────────────────────────────────────┐
        │           Infomap Analysis Pipeline            │
        │  create_network.py → run_infomap.py            │
        └────────────────────┬───────────────────────────┘
                             │
                             │ clusters.csv
                             │
                             ▼
                    ┌──────────────────┐
                    │ Balanced Clusters│
                    │ for Partitioning │
                    └──────────────────┘
```

---

## 📦 Repositories

### 🔷 [incubator-kie-benchmarks](https://github.com/ROM-FYP/incubator-kie-benchmarks)

Fork of Apache KIE Benchmarks with extended Drools CEP capabilities for Wikimedia event processing.

**Key Components:**
- `drools-benchmarks-cep-wikimedia` - Main CEP benchmark module
- Real-time Wikimedia SSE stream processing
- Mining trace generation for process analysis
- Semantic content moderation rulesets

**Rulesets:**

| Ruleset | Purpose |
|---------|---------|
| `wikimedia_content_moderation.drl` | Semantic pipelines for vandalism, bot monitoring, content growth |
| `new_graph_partitioning_benchmark.drl` | Balanced clusters for Infomap validation |

---

### 🔶 [FYP_Infomap](https://github.com/ROM-FYP/FYP_Infomap)

Python-based Infomap analysis pipeline for community detection in rule execution networks.

**Key Scripts:**

| Script | Purpose |
|--------|---------|
| `create_network.py` | Converts mining traces to weighted directed graphs |
| `run_infomap.py` | Runs Infomap algorithm for community detection |

**Output:**
- `clusters.csv` - Module assignments for each rule
- Network visualizations
- Community structure analysis

---

## 🚀 Quick Start

### 1. Generate Mining Trace (Drools)
```bash
cd incubator-kie-benchmarks/drools-benchmarks-parent/drools-benchmarks-cep-wikimedia
mvn compile -DskipTests
java -cp "target/classes;target/dependency/*" \
  org.kie.benchmark.cep.wikimedia.ContentModerationRunner 2
```

### 2. Run Infomap Analysis (Python)
```bash
cd FYP_Infomap
python create_network.py --input ../incubator-kie-benchmarks/.../mining_trace.csv
python run_infomap.py
```

### 3. View Results
```bash
cat clusters.csv
```

---

## 👥 Team

Research conducted as part of the Final Year Project.

---

## 📄 License

- **incubator-kie-benchmarks**: Apache License 2.0
- **FYP_Infomap**: MIT License
