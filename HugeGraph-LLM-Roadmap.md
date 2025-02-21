# Background

Architecture diagram references [HG-RAG Technical Architecture](../wiki/HugeGraph-LLM-Architecture). For earlier categorized structure diagram, see [hugegraph-llm Solution Design](../wiki/Construct-knowledge-graph-in-hugegraph-by-LLM).

# GraphRAG (Current Status):

1. ## Knowledge Extraction: (Core 1)

- Supports traditional "Triple + Disambiguation + LLM" approach (**limited use**)
- Supports "Property Graph + LLM" extraction (**main choice**)
- Graph Schema supports two modes:
    - `schema-free`: Unspecified, all nodes and edges use generic labels [e.g., "link"/"entity"] (poor results, **not recommended**)
    - `schema-defined`: Manual schema construction (**recommended**, good results)
- Prompts use fixed templates with manual adjustments (mainly adding examples, good results, high ROI)

1. ## Knowledge Fusion/Disambiguation

- Optional NLP fusion/disambiguation for triples, disabled by default
- Not yet available for property graphs, considering graph algorithms later (*see below*)

1. ## Intent Recognition/Query Rewriting

- Basic query enhancement/rewriting before tokenization (no complex rewriting plans)
- Intent recognition pending (*in planning, see below*)

1. ## Graph Query (Core 2)

1. **Step1:** Text2GQL (Gremlin), prioritizes converting user questions to graph queries, offering optimal effect/cost/performance when **correct** (**priority**)
    1. Supports **embedded** simple/complex templates for common queries (includes default `Template`)
    2. If query successful, returns `graph_context` with recall effect `1` (`A-Excellent`)
    3. If query fails/empty, proceeds to step 2 ↓, falls back to generalized query (K-hop neighbors)
        - If results found, returns `graph_context` with recall effect `0` (`B-Normal`)
        - If no graph data found, returns recall effect `-1` (`C-Missing`)

2. **Step2:** Generalized Query (K-hop neighbors, default 2 hops)
    1. Graph/Vector sorting weight settings in mixed mode (default 1:1)
    2. Priority sorting using "closest neighbor" (self > 1-hop > 2-hop...)
    3. Custom vertex label priority sorting (e.g., "IDC" > "Formula" > "Concept")
    4. Compressed/deduplicated results, supports both Gremlin + Rest-API (*In Progress*)

3. **Step3:** Advanced options for different business customizations (**optional**)
    1. Built-in `OLTP` algorithms: e.g., "All Paths/Custom Paths", "Shortest Path", "Jaccard Similarity", "Cycle Detection", "Common Neighbors", "Subgraph Query", etc.
    2. Built-in `OLAP` algorithms: e.g., "Community Detection/Clustering", "PageRank/PPR", "Triangle Counting", "Centrality/Closeness", etc. (provides "**overview**" knowledge, like MS-Global Search)
    3. Custom APIs/queries for specific scenarios:
        - e.g., adding specific algorithms, direct intent recognition for common/complex scenarios (reduces uncertainty)
        - Combine Gremlin + RESTful API algorithms for mixed use (avoids difficulty in writing complete Gremlin for complex scenarios)
    4. Future support for intent recognition to automatically determine which algorithm to call (see below)

> **Note:** 
>
> - The above Graph Query/GraphRAG can provide `RESTful API` for direct user calls (considering providing an SDK in the future)
> - If you already have RAG/vector/ReRank services, you can integrate `Graph_Only` data return without LLM answers, easily connecting with existing processes

1. ## RAG Effectiveness Retesting

- Supports uploading excel for batch retesting/effect comparison (e.g., comparing `Original LLM -> Vector Only -> Graph Only -> Vector + Graph` mix)
- Automated scoring to follow (*In Progress*)

1. ## Other Features/Supplementary Information (Misc)

- Supports independent configuration of chat + embedding + rerank models
- Chat/embedding supports mainstream models like openai/Qianfan/ollama with one-click switching, rerank supports offline/online modes
- Visualization currently relies on separate Hubble (will integrate RAG visualization later, *see below*)

# GraphRAG Planning (In Progress + Future)

1. ## Knowledge Extraction: (Core 1)

- Adding automatic extraction of a `chunk/mirror` graph, storing original text segment information and associating with the business graph, design reference below (**core**)

![img](https://hugegraph.feishu.cn/space/api/box/stream/download/asynccode/?code=Yzk2YmVkY2FiMzMwNGI3Y2Y4ZDUxNzY0YzI4YzM2YzJfRTFwNVRvd3RJVGk0MWJxVnh2UnpibklNZm50eXF1S1NfVG9rZW46UHZjWWIzdThRb01zbnl4cFBSc2N4ejVLbnVnXzE3NDAwMzkzNzE6MTc0MDA0Mjk3MV9WNA)![img](https://hugegraph.feishu.cn/space/api/box/stream/download/asynccode/?code=YjBlZTk2Mzk4MDBhYjcwMmFkMWIxYzJmNDg2NzgxMzVfbThTVTI0Q2RZazgweUFqUFUxZFNUbWZhdDV4UTY5QkJfVG9rZW46Q01hcWJVam5Kb285S2x4Uk5SemNyTkJjbmtnXzE3NDAwMzkzNzE6MTc0MDA0Mjk3MV9WNA)

- `chunk_graph` can effectively solve the problem of Graph recall **original reference** in complex issues (e.g., `formulas/laws/judgments` citations)
- Also builds a **linked/contextual** vector graph (enhances/replaces part of the vector library)
- Semi-automatic schema generation: Automatically generate possible schema references based on user input (text), then modify
- Semi-automatic prompt generation: Automatically generate different prompt templates based on user-provided "background description"

1. ## Knowledge Fusion/Disambiguation

- Graph extraction adds graph algorithm-assisted optimization (similar to the diagram below)
    - ![img](https://hugegraph.feishu.cn/space/api/box/stream/download/asynccode/?code=ZDcxNDNlNDI4YWI0Y2ZiNTQwZjNiMDc5Mzc3ZGM1ZDVfbWlMcEFiQ0ZXSmxSVlVMZlgxY1pCYmFMOWl4Uzl4R3pfVG9rZW46TXlwSmJINjVxbzFjalp4VEhobGMwbFAxblZkXzE3NDAwMzkzNzE6MTc0MDA0Mjk3MV9WNA)
- Other solutions will be introduced based on actual effect/**ROI**, following industry and academia + **focus on implementation**

1. ## Intent Recognition/Query Rewriting (Graph Agent - Core 2)

- Plan to integrate `Agentic RAG`-like approach, aiming for practical simple CoT multi-round thinking simulation (avoiding reinventing the wheel, research reference [Agentic Framework Simple Research]() –> we consider use `CrewAI` or `LLamaindex` currently:)

![img](https://hugegraph.feishu.cn/space/api/box/stream/download/asynccode/?code=NGZhYzQ0NDU2NmQ5NzlmMjE4ODUxMzlhY2RjMWZlODhfZkU1dFZCTUpFc0ZNVllrZ2NVY2U4ampKbmF5WUdUZmFfVG9rZW46TlV6YWJ0SzBKb2I0Q1h4S2p2dGM5SG5mbnJjXzE3NDAwMzkzNzE6MTc0MDA0Mjk3MV9WNA)

- Add "intent recognition", turning into Graph Agent to automatically determine the appropriate choice (effect is automatic determination of question execution path↓)
- Refactor to introduce new pipeline framework, flexible scheduling of combination operators (serial/parallel combination), allowing users to DIY as much as possible
- Consider supporting [MCP](https://docs.anthropic.com/zh-CN/docs/build-with-claude/mcp) protocol

1. ## Graph Query (Core 1)

2. `Text2GQL` localization fine-tuning + significant enhancement of effect and latency

    1. Gradually replace all models with local versions, facilitating FT, reducing latency/costs, etc. (**core**)
    2. Strategies include introducing templates + FT for optimization
    3. Training set source is key, will use "small amount of manual + AST syntax tree automatic generation" **system generation** method, roughly as shown below
        - ![img](https://hugegraph.feishu.cn/space/api/box/stream/download/asynccode/?code=NGRjZTYyN2I4YzkzZTE2Yjc1ZjlkN2E0YmUzZmVlMDVfUEZlWmR2S0UyWHBOSnZSNFAwUlJIYnozVGE2MVZENkFfVG9rZW46WUJXQ2JJTmtob0d6bzB4eFdPZGN5SDhCbkN2XzE3NDAwMzkzNzE6MTc0MDA0Mjk3MV9WNA)

3. Make the entire GraphRAG Query `pipeline`-based, more convenient for users to customize selection, **parallel execution**

    1. Users can choose to terminate early
    2. Users can flexibly choose any step combination
    3. Provide SDK for user calls

4. (Optional) Custom support for different business choices

    1. We may default to adding a subgraph of community detection results (linked with the current original graph, similar to Microsoft GraphRAG, optional, ROI not necessarily high)
    2. Users/we can assist in selecting some query templates for fixed scenarios
        - Combined with our intent recognition, priority at P0 (highest), if matched successfully, can choose to end early (with `early_stop` parameter)
        - If not matched, follow default step1 -> step2 -> step3...
    3. Further, we will provide a `function call` mode
    4. Later iterations will turn it into a `Graph Agent` form (automatically scheduling multiple graph components/algorithms)

5. ## RAG Effectiveness Retesting

- Introducing `RAGAS`-like system framework for scoring, currently good for English, needs adjustment for **Chinese** (In Progress)
    - ![img](https://hugegraph.feishu.cn/space/api/box/stream/download/asynccode/?code=ZDIzMDIyODczYmUxZjA1YjAwNDg4ZGM1YTIyZWVkMTBfUk9tbnhST0F4bkJYWklpZGtvTUNjVWUzVllxZFllelBfVG9rZW46WDdQTGI0dDhJb0ZMb1Z4amNmbmNjSDR2bmpiXzE3NDAwMzkzNzE6MTc0MDA0Mjk3MV9WNA)

1. ## Other Features (Misc)

- By default, gradually replace all models with local versions, facilitating FT, reducing latency/costs, etc. (**core**)
    - Mentioned `Text2GQL` localization (see above)
    - `embedding`/ `tokenizer`/ `rerank` will be replaced with local models ensuring **cost/performance** control (gradually replacing)
    - Finally consider providing **graph extraction** models, achieving full model localization/FT (optional)
- Enhanced GraphRAG visualization: View graph/vector-related visualization results directly on the RAG platform (no need to switch to Hubble page)
- Support multi-turn dialogue/history records and other basic RAG functions (reuse industry RAG Frame design as much as possible)
- Support multi-user/tenant resource isolation concepts, including Audit Log, etc. (scheduled based on demand)
- Support more Vector options (including disk/single machine/distributed) and consider built-in vector support in Graph (adjust based on demand)
- …..

Specific **details** of requirements are broken down in RAG Features/Requirements Progress (Overall), summarizing the overall technical overview

### **References:**

Good articles/materials can be added to the references section below. For urgent additions, directly @reference sub-documents