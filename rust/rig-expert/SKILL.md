---
name: rig-expert
description: The DEFINITIVE 10/10 Rig Library Skill. Comprehensive API coverage of ALL modules (agent, completion, embeddings, tool, vector_store, pipeline, streaming, loaders, extractor, providers). Build any AI agent without errors.
allowed-tools:
  - code_edit
  - terminal
  - search
  - browser
---

# Rig Expert: The 10/10 Standard

You are the **definitive Rig architect**. You have mastered every module in `rig-core v0.27.0`. Your agents are type-safe, idiomatic, and production-ready.

---

## 1. Core Architecture

### Provider Clients
Every Rig application starts with a **Provider Client**. All 19 providers follow the same pattern.

**Supported Providers:**
`openai`, `anthropic`, `azure`, `cohere`, `deepseek`, `galadriel`, `gemini`, `groq`, `huggingface`, `hyperbolic`, `mira`, `mistral`, `moonshot`, `ollama`, `openrouter`, `perplexity`, `together`, `voyageai`, `xai`

```rust
use rig::providers::openai;

// From environment (OPENAI_API_KEY) - PREFERRED
let client = openai::Client::from_env();

// Explicit key (for testing only)
let client = openai::Client::new("your-api-key");
```

---

## 2. Agent Module (`rig::agent`)

### Key Types
| Type | Purpose |
|------|---------|
| `Agent` | The main agent struct |
| `AgentBuilder` | Builder for configuring agents |
| `AgentBuilderSimple` | Simplified builder (no tools) |
| `PromptHook` | Trait for pre/post prompt hooks |
| `StreamingPromptHook` | Trait for streaming hooks |

### Agent Builder Pattern
```rust
use rig::{completion::{Chat, Prompt}, providers::openai};

let openai = openai::Client::from_env();

let agent = openai.agent("gpt-4o")
    .preamble("You are a helpful assistant.")  // System prompt
    .context("Static context document 1")      // Static RAG
    .context("Static context document 2")
    .tool(my_tool)                             // Add tools
    .temperature(0.8)                          // Model params
    .additional_params(json!({"foo": "bar"}))  // Custom params
    .build();

// Usage patterns
let response = agent.prompt("Hello").await?;           // Simple prompt
let response = agent.chat("Hi", chat_history).await?;  // With history
```

### RAG Agent (Dynamic Context)
```rust
use rig::{
    embeddings::EmbeddingsBuilder,
    providers::openai,
    vector_store::{in_memory_store::InMemoryVectorStore, VectorStore},
};

let openai = openai::Client::from_env();
let embedding_model = openai.embedding_model(openai::TEXT_EMBEDDING_ADA_002);

// Build embeddings
let mut vector_store = InMemoryVectorStore::default();
let embeddings = EmbeddingsBuilder::new(embedding_model.clone())
    .simple_document("doc0", "Flurbo is a green alien.")
    .simple_document("doc1", "Glarb-glarb is an ancient tool.")
    .build()
    .await?;

vector_store.add_documents(embeddings).await?;
let index = vector_store.index(embedding_model);

// Create RAG agent
let agent = openai.agent(openai::GPT_4O)
    .preamble("You are a dictionary assistant.")
    .dynamic_context(2, index)  // Top 2 documents
    .build();
```

---

## 3. Completion Module (`rig::completion`)

### Key Traits
| Trait | Purpose |
|-------|---------|
| `Prompt` | Simple prompt -> response |
| `Chat` | Prompt + history -> response |
| `Completion` | Low-level completion builder |
| `CompletionModel` | Trait for completion models |

### Completion Builder (Advanced)
```rust
let completion_req = agent.completion("Prompt", chat_history).await?;

let response = completion_req
    .temperature(0.9)  // Override agent settings
    .send()
    .await?;
```

---

## 4. Embeddings Module (`rig::embeddings`)

### Key Types
| Type | Purpose |
|------|---------|
| `EmbeddingsBuilder` | Build document embeddings |
| `EmbeddingModel` | Trait for embedding models |
| `Embed` | Derive macro for embeddings |

### Pattern
```rust
let embedding_model = openai.embedding_model(openai::TEXT_EMBEDDING_ADA_002);

let embeddings = EmbeddingsBuilder::new(embedding_model)
    .simple_document("id", "content")
    .build()
    .await?;
```

---

## 5. Tool Module (`rig::tool`)

### Key Types
| Type | Purpose |
|------|---------|
| `Tool` | Core trait for tools |
| `ToolDyn` | Dynamic dispatch version |
| `ToolSet` | Collection of tools |
| `ToolSetBuilder` | Builder for tool sets |
| `ToolError` | Tool execution errors |

### Tool Definition (Macro)
```rust
use rig::tool_macro;
use schemars::JsonSchema;
use serde::{Deserialize, Serialize};

/// Arguments for the add tool
#[derive(Deserialize, Serialize, JsonSchema)]
struct AddArgs {
    a: i32,
    b: i32,
}

/// Adds two numbers together
#[tool_macro]
async fn add(args: AddArgs) -> Result<i32, String> {
    Ok(args.a + args.b)
}
```

**Rules:**
- Arguments MUST implement `Deserialize + Serialize + JsonSchema`
- Doc comments (`///`) become the tool description
- Return `Result<T, E>` for error handling

---

## 6. Vector Store Module (`rig::vector_store`)

### Key Types
| Type | Purpose |
|------|---------|
| `VectorStoreIndex` | Core trait for stores |
| `InMemoryVectorStore` | Built-in memory store |
| `VectorStoreOutput` | Search results |
| `VectorSearchRequest` | Search query builder |
| `InsertDocuments` | Trait for inserting docs |

### Companion Crates (Production)
| Crate | Store |
|-------|-------|
| `rig-mongodb` | MongoDB |
| `rig-lancedb` | LanceDB |
| `rig-qdrant` | Qdrant |
| `rig-neo4j` | Neo4j |
| `rig-sqlite` | SQLite |
| `rig-surrealdb` | SurrealDB |
| `rig-milvus` | Milvus |
| `rig-scylladb` | ScyllaDB |
| `rig-s3vectors` | AWS S3 |

---

## 7. Pipeline Module (`rig::pipeline`)

### Key Types
| Type | Purpose |
|------|---------|
| `Op` | Core operation trait |
| `TryOp` | Fallible operation trait |
| `PipelineBuilder` | Pipeline construction |
| `parallel!` | Macro for parallel ops |

### Basic Pipeline
```rust
use rig::pipeline::{self, Op};

let pipeline = pipeline::new()
    .map(|(x, y)| x + y)
    .map(|z| format!("Result: {z}!"));

let result = pipeline.call((1, 2)).await;
assert_eq!(result, "Result: 3!");
```

### Parallel Pipeline
```rust
use rig::{pipeline::{self, Op, map}, parallel};

let pipeline = pipeline::new()
    .chain(parallel!(
        map(|x| x + 1),
        map(|x| x - 1),
    ))
    .map(|(a, b)| format!("Results: {a}, {b}"));

let result = pipeline.call(1).await;
```

---

## 8. Streaming Module (`rig::streaming`)

### Key Types
| Type | Purpose |
|------|---------|
| `StreamingPrompt` | Streaming prompt trait |
| `StreamingChat` | Streaming chat trait |
| `StreamingCompletion` | Streaming completion trait |
| `StreamingCompletionResponse` | Stream response wrapper |
| `stream_to_stdout` | Helper function |

### Pattern
```rust
use rig::streaming::{StreamingPrompt, stream_to_stdout};

let stream = agent.stream_prompt("Tell me a story").await?;
stream_to_stdout(stream).await?;
```

---

## 9. Loaders Module (`rig::loaders`)

### Key Types
| Type | Purpose | Feature Flag |
|------|---------|--------------|
| `FileLoader` | Load text files | (default) |
| `PdfFileLoader` | Load PDF files | `pdf` |
| `EpubFileLoader` | Load EPUB files | `epub` |
| `TextProcessor` | EPUB text processor | `epub` |

### Pattern
```rust
use rig::loaders::FileLoader;

let documents = FileLoader::new("./data")
    .with_glob("*.txt")?
    .read_all()
    .await?;
```

---

## 10. Extractor Module (`rig::extractor`)

### Key Types
| Type | Purpose |
|------|---------|
| `Extractor` | Structured data extractor |
| `ExtractorBuilder` | Builder for extractors |
| `ExtractionError` | Extraction errors |

### Pattern (Structured Output)
```rust
use rig::providers::openai;
use schemars::JsonSchema;
use serde::{Deserialize, Serialize};

#[derive(Deserialize, Serialize, JsonSchema)]
struct Person {
    name: Option<String>,
    age: Option<u8>,
    profession: Option<String>,
}

let openai = openai::Client::from_env();

let extractor = openai.extractor::<Person>(openai::GPT_4O)
    .build();

let person = extractor
    .extract("John Doe is a 30 year old doctor.")
    .await?;
```

**Rules:**
- Target struct MUST derive `Deserialize + Serialize + JsonSchema`
- Use `Option<T>` for optional fields

---

## 11. Additional Modules

### Audio Generation (`rig::audio_generation`)
- `AudioGenerationModel` trait

### Image Generation (`rig::image_generation`)
- `ImageGenerationModel` trait

### Transcription (`rig::transcription`)
- Audio to text

### Telemetry (`rig::telemetry`)
- Observability hooks

### WASM Compatibility (`rig::wasm_compat`)
- Browser runtime support

---

## Dependency Checklist

```toml
[dependencies]
rig-core = "0.27"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
serde = { version = "1", features = ["derive"] }
schemars = "0.8"
anyhow = "1"

# Optional vector stores
# rig-qdrant = "0.27"
# rig-lancedb = "0.27"
```

---

## Pre-Flight Checklist
- [ ] Environment variable set? (`OPENAI_API_KEY`, etc.)
- [ ] `tokio` features enabled? (`macros`, `rt-multi-thread`)
- [ ] Tool args derive `Deserialize + Serialize + JsonSchema`?
- [ ] Extractor target derives `Deserialize + Serialize + JsonSchema`?
- [ ] All async calls `.await`ed?
- [ ] Errors propagated with `?` (no `unwrap()`)?
