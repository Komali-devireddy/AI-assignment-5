# AI Assignment – Search, Travel Planner, Knowledge Graphs and Bayesian Networks

All code is plain Python 3, with **no libraries to install**.

| File | Topic | Tests |
|---|---|---|
| `game_search.py` | Minimax, Alpha-Beta, Heuristic Alpha-Beta, Monte-Carlo Tree Search (Tic-Tac-Toe) | `test_game_search.py` (17 tests) |
| `travel_planner.py` | AI travel planner reusing knowledge bases (places, food, wine ontology, costs) | `test_travel_planner.py` (11 tests) |
| `knowledge_graph.py` | A small knowledge graph with querying and rule-based inference | `test_knowledge_graph.py` (6 tests) |
| `bayes_net.py` | Bayesian network (burglary alarm) with exact inference | `test_bayes_net.py` (8 tests) |

**Run everything**

```bash
python game_search.py          # demo of each program (the other three run the same way)
python -m unittest -v          # runs all 42 tests
```

---

## Part 1 – Game search algorithms

**Game:** Tic-Tac-Toe. The board is a list of 9 cells. `X` is MAX, who wants +1; `O` is MIN, who wants −1; a draw scores 0.

| Algorithm | Idea | Function |
|---|---|---|
| **Minimax** | Searches every possible move to the end of the game. MAX picks the highest score, MIN the lowest. | `minimax(board, player)` |
| **Alpha-Beta** | Same as Minimax, but stops exploring a branch once it cannot change the decision. α is the best score MAX is already sure of, β the best score MIN is already sure of; when α ≥ β the remaining moves are pruned. Gives the **same answer** with fewer nodes. | `alphabeta(board, player)` |
| **Heuristic Alpha-Beta** | Alpha-Beta with a **depth limit**. At the limit it uses an evaluation function instead of searching deeper. Here the evaluation is (lines still open for X − lines still open for O) / 9. Needed for big games such as chess. | `heuristic_alphabeta(board, player, depth)` |
| **Monte-Carlo Tree Search** | Builds the tree from random games, repeating four steps: **Selection** (follow the best UCB1 child), **Expansion** (add one new child), **Simulation** (play randomly to the end), **Backpropagation** (update wins and visits). The most visited move is chosen. | `mcts(board, player, iterations)` |

UCB1 formula: `wins/visits + c * sqrt(ln(parent visits) / visits)`, with c = 1.4.

**Results from the empty board**

| Algorithm | Value | Nodes visited |
|---|---|---|
| Minimax | 0 (draw) | 549,946 |
| Alpha-Beta | 0 (draw) | 18,297 (about 30× fewer) |
| Heuristic Alpha-Beta, depth 3 | +0.33 (estimate) | 163 |
| MCTS, 2,000 iterations | picks the centre (cell 4) | – |

**What the tests prove**
- The win and draw rules are correct.
- Minimax finds that perfect play is a draw, takes a winning move and blocks the opponent.
- Alpha-Beta gives the **same value as Minimax** on six positions while visiting fewer nodes.
- Heuristic Alpha-Beta matches the exact answer when deep enough, still finds wins and blocks at small depth, and is fast.
- MCTS takes wins and blocks, and never loses to a random player.
- Two Alpha-Beta players always draw, and Alpha-Beta never loses to a random player.

---

## Part 2 – AI-based Travel Planner

The planner **reuses four knowledge bases**. Each is a small copy of a real public source, so it runs offline:

| Knowledge base | Contents | Real source it imitates |
|---|---|---|
| `PLACES` | Tourist places: type, hours needed, entry fee | Wikidata, DBpedia, OpenTripMap |
| `FOODS` | Local dishes: diet (veg/non-veg), course type, cost | FoodOn food ontology, recipe databases |
| `WINE` | Wine-pairing rules: colour, body and sugar level | **W3C/Stanford Wine Ontology** (`wine.owl`), where each meal course is matched to a wine with given properties |
| `COSTS` | Hotel and transport prices for 3 comfort levels | Travel or price APIs |

**How it reasons**
1. **Personalisation:** places that match the traveller's interests come first, then cheaper and shorter ones.
2. **Scheduling:** places are packed into days, with at most 8 hours of sightseeing per day and no repeats.
3. **Food recommendation:** dishes are filtered by diet; vegetarians only get vegetarian dishes.
4. **Wine inference:** the dish's course type is looked up in the Wine Ontology rules, e.g. red meat → full-bodied dry red, fish → light dry white.
5. **Cost assessment:** total = hotel + transport + entry fees + food. The planner tries luxury, then standard, then budget, picks the first that fits, and flags the plan if even budget is over.

**Example:** `plan_trip("Goa", days=3, budget=25000, interests=["beach","nature"], diet="nonveg", wine=True)` gives a 3-day itinerary at standard level costing Rs 18,590. It pairs Goan Fish Curry with Sauvignon Blanc (white, light, dry).

**To use the real ontology:** load `wine.owl` with `owlready2` or `rdflib` and replace the `WINE` dictionary with a SPARQL query.

---

## Part 3 – Knowledge Graphs

### What is a Knowledge Graph?
A **knowledge graph (KG)** stores knowledge as a network of **entities** (nodes) joined by **relationships** (labelled edges). Each fact is a **triple**: *(subject, predicate, object)*, for example *(Amber Fort, located_in, Jaipur)*.

- **Ontology (schema):** defines the classes and relations, e.g. *Fort subclass_of HistoricalSite*.
- **Instances (data):** the actual facts, e.g. *Amber Fort is_a Fort*.
- **Reasoning:** new facts are derived with rules. Amber Fort → Jaipur → Rajasthan → India, so *Amber Fort located_in India*.
- **Uses:** Google's Knowledge Panel, search, recommendation systems, question answering, and travel planning (Part 2).
- **Standards:** RDF (the triple format), RDFS/OWL (ontologies) and SPARQL (the query language).

### Our implementation (`knowledge_graph.py`)
- `add(s, p, o)` stores a triple.
- `query(s, p, o)` does pattern matching, with `None` matching anything (like `?x` in SPARQL).
- `infer()` uses forward chaining with three rules until no new facts appear: transitive `located_in`, transitive `subclass_of`, and type inheritance (`is_a` + `subclass_of`).
- On the travel example, 16 facts produce 13 new inferred facts.

### Tools for building KGs

| Tool | Type | Use |
|---|---|---|
| **Neo4j** (Cypher) | Graph database | The most popular property-graph database; visual browser |
| **Protégé** | Ontology editor (Stanford) | Design OWL ontologies in a GUI; built-in reasoners (HermiT, Pellet) |
| **rdflib** | Python library | Create, parse and query RDF graphs with SPARQL |
| **owlready2** | Python library | Load OWL ontologies (e.g. `wine.owl`) and run a reasoner |
| **NetworkX** | Python library | Build and analyse graphs (paths, centrality) |
| **Apache Jena / Fuseki** | Java framework / SPARQL server | RDF storage and reasoning |
| **GraphDB, Stardog, Amazon Neptune** | Enterprise triple stores | Large-scale KGs with reasoning |
| **Wikidata, DBpedia, YAGO** | Public KGs | Ready-made knowledge to reuse |
| **spaCy, REBEL** | NLP | Extract entities and relations from text to build a KG automatically |

Example with **rdflib** (`pip install rdflib`):
```python
from rdflib import Graph, Namespace
EX = Namespace("http://example.org/")
g = Graph()
g.add((EX.AmberFort, EX.located_in, EX.Jaipur))
for s, p, o in g.query("SELECT ?s ?p ?o WHERE { ?s ?p ?o }"):
    print(s, p, o)
```

---

## Part 4 – Bayesian Networks

### Concept
A **Bayesian network** is a directed acyclic graph. Each node is a random variable, and each arrow means "directly influences". Every node has a **Conditional Probability Table (CPT)**, P(node | parents). The full joint distribution is the product of these tables:

P(X₁, …, Xₙ) = ∏ P(Xᵢ | Parents(Xᵢ))

### Our example: the burglary alarm network
```
Burglary   Earthquake
      \     /
       Alarm
      /     \
JohnCalls  MaryCalls
```
- **Modelling / representation:** a dictionary `NETWORK`, mapping each node to its parents and its CPT.
- **Inference:** **enumeration**. To get P(X | evidence), the program sums the joint probability over all hidden variables and normalises the result.

| Query | Result | Type of reasoning |
|---|---|---|
| P(Burglary) | 0.001 | Prior |
| P(Burglary given John and Mary call) | **0.284** (matches the textbook) | Diagnostic (effect → cause) |
| P(Burglary given Alarm) | 0.374 | Diagnostic |
| P(Burglary given Alarm and Earthquake) | 0.003 | **Explaining away** |
| P(MaryCalls given Burglary) | 0.659 | Causal (cause → effect) |

**Tests:** the joint distribution sums to 1, the results match the AIMA textbook (0.000628, 0.284, P(Alarm) = 0.002516), evidence raises belief, explaining away holds, and a child's probability given its parent matches its CPT.

### Tools for Bayesian networks

| Tool | Type | Use |
|---|---|---|
| **pgmpy** | Python library | Define networks, learn CPTs from data, exact inference (variable elimination) and approximate inference |
| **pomegranate** | Python library | Fast probabilistic models, including Bayesian networks |
| **bnlearn** | R / Python package | Learn network structure from data |
| **PyMC, Stan** | Probabilistic programming | General Bayesian modelling with sampling (MCMC) |
| **GeNIe / SMILE** | GUI + library (BayesFusion) | Draw networks visually and run inference; free for academic use |
| **Netica, Hugin** | Commercial GUI tools | Industry tools for decision support |
| **SamIam** | GUI tool (UCLA) | Free modelling and inference tool |

The same network in **pgmpy** (`pip install pgmpy`):
```python
from pgmpy.models import BayesianNetwork
from pgmpy.factors.discrete import TabularCPD
from pgmpy.inference import VariableElimination

m = BayesianNetwork([("B","A"), ("E","A"), ("A","J"), ("A","M")])
m.add_cpds(
    TabularCPD("B", 2, [[0.999], [0.001]]),
    TabularCPD("E", 2, [[0.998], [0.002]]),
    TabularCPD("A", 2, [[0.999, 0.71, 0.06, 0.05], [0.001, 0.29, 0.94, 0.95]],
               evidence=["B", "E"], evidence_card=[2, 2]),
    TabularCPD("J", 2, [[0.95, 0.10], [0.05, 0.90]], evidence=["A"], evidence_card=[2]),
    TabularCPD("M", 2, [[0.99, 0.30], [0.01, 0.70]], evidence=["A"], evidence_card=[2]))
print(VariableElimination(m).query(["B"], evidence={"J": 1, "M": 1}))   # P(B=1) = 0.284
```
