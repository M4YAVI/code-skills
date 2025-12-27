---
name: crewai-expert
description: Master-level CrewAI skill for building AI agent teams. Use when creating multi-agent systems, autonomous workflows, or any project requiring collaborative AI. Covers Agents, Tasks, Crews, Flows, Tools, Memory, Knowledge, LLMs, and production patterns.
---

# CrewAI Expert Development Skill (10/10)

CrewAI enables you to build **AI agent teams** that work together autonomously to solve complex problems. It has two main paradigms:
- **Crews**: Autonomous agent collaboration with natural delegation
- **Flows**: Event-driven, deterministic workflow orchestration

---

## 1. Installation


# Install CrewAI CLI
uv tool install crewai

# Verify installation
uv tool list

# Upgrade CrewAI
uv tool install crewai --upgrade
```

---

## 2. Project Creation

```bash
# Create a Crew project
crewai create crew my_project && cd my_project

# Create a Flow project
crewai create flow my_flow && cd my_flow
```

### Project Structure
```
my_project/
├── pyproject.toml
├── .env                    # API keys
├── knowledge/              # Knowledge files (PDF, CSV, etc.)
├── src/my_project/
│   ├── main.py            # Entry point
│   ├── crew.py            # Crew definition
│   ├── config/
│   │   ├── agents.yaml    # Agent definitions
│   │   └── tasks.yaml     # Task definitions
│   └── tools/
│       └── custom_tool.py
```

---

## 3. Agents

### YAML Configuration (Recommended)
```yaml
# config/agents.yaml
researcher:
  role: >
    Senior Research Analyst for {topic}
  goal: >
    Find comprehensive information about {topic}
  backstory: >
    You are an expert researcher with 10+ years experience
  llm: openai/gpt-4o
  verbose: true
  allow_delegation: true  # Enable collaboration

writer:
  role: >
    Content Writer for {topic}
  goal: >
    Create engaging content about {topic}
  backstory: >
    You are a skilled writer with a passion for clarity
  llm: anthropic/claude-3-5-sonnet-20241022
```

### Code Definition
```python
from crewai import Agent
from crewai_tools import SerperDevTool

agent = Agent(
    role="Senior Data Scientist",
    goal="Analyze datasets and provide insights",
    backstory="Expert with 10 years in data science",
    
    # LLM Configuration
    llm="openai/gpt-4o",
    
    # Tools
    tools=[SerperDevTool()],
    
    # Behavior
    verbose=True,
    allow_delegation=True,     # Enable collaboration
    max_iter=20,
    max_rpm=None,
    max_execution_time=None,
    
    # Advanced Features
    memory=True,
    respect_context_window=True,
    allow_code_execution=False,
    code_execution_mode="safe",
    reasoning=True,            # Enable reasoning mode
    max_reasoning_attempts=3,
    multimodal=False,          # Enable image understanding
)
```

### Key Agent Attributes
| Attribute | Type | Description |
|-----------|------|-------------|
| `role` | str | Agent's job title/function |
| `goal` | str | What the agent aims to achieve |
| `backstory` | str | Context and personality |
| `llm` | str | Model ID (e.g., "openai/gpt-4o") |
| `tools` | List | Tools the agent can use |
| `allow_delegation` | bool | Can delegate/ask other agents |
| `memory` | bool | Remember previous interactions |
| `reasoning` | bool | Enable step-by-step reasoning |
| `knowledge_sources` | List | Knowledge sources for RAG |

---

## 4. Tasks

### YAML Configuration
```yaml
# config/tasks.yaml
research_task:
  description: >
    Research the topic: {topic}
    Focus on: 1. Key concepts 2. Recent developments 3. Future trends
  expected_output: >
    A comprehensive research document with sources
  agent: researcher

writing_task:
  description: >
    Write a blog post about {topic} based on research
  expected_output: >
    A polished 800-word blog post in markdown
  agent: writer
  context:
    - research_task
  output_file: output/blog_post.md
  human_input: true  # Require human approval
```

### Code Definition
```python
from crewai import Task
from pydantic import BaseModel

class Report(BaseModel):
    title: str
    summary: str
    key_points: list[str]

task = Task(
    description="Research AI trends for 2025",
    expected_output="Detailed report with key findings",
    agent=researcher,
    context=[other_task],          # Task dependencies
    output_file="output/report.md",
    output_pydantic=Report,        # Structured output
    guardrail=validate_output,     # Validation function
    guardrail_max_retries=3,
    async_execution=False,
    human_input=False,             # Require human approval
    markdown=True,
)
```

### Task Guardrails
```python
# Function-based guardrail
def validate_length(result) -> tuple[bool, str]:
    if len(result.raw) < 100:
        return (False, "Output too short, please expand")
    return (True, result.raw)

# LLM-based guardrail (string description)
task = Task(
    description="Write article",
    expected_output="800+ word article",
    agent=writer,
    guardrail="Ensure the output contains at least 3 sections with headers",
    guardrail_max_retries=3
)
```

---

## 5. Crews

### YAML + Code Pattern (Recommended)
```python
from crewai import Agent, Crew, Process, Task
from crewai.project import CrewBase, agent, crew, task
from crewai_tools import SerperDevTool

@CrewBase
class ResearchCrew:
    """Research crew for topic analysis"""
    
    @agent
    def researcher(self) -> Agent:
        return Agent(
            config=self.agents_config['researcher'],
            tools=[SerperDevTool()],
            verbose=True
        )
    
    @agent
    def writer(self) -> Agent:
        return Agent(config=self.agents_config['writer'])
    
    @task
    def research_task(self) -> Task:
        return Task(config=self.tasks_config['research_task'])
    
    @task
    def writing_task(self) -> Task:
        return Task(
            config=self.tasks_config['writing_task'],
            output_file='output/article.md'
        )
    
    @crew
    def crew(self) -> Crew:
        return Crew(
            agents=self.agents,
            tasks=self.tasks,
            process=Process.sequential,
            verbose=True,
            memory=True,
            planning=True,
            knowledge_sources=[...]
        )
```

### Process Types
```python
# Sequential: Tasks run one after another
crew = Crew(agents=[...], tasks=[...], process=Process.sequential)

# Hierarchical: Manager agent coordinates others
crew = Crew(
    agents=[...],
    tasks=[...],
    process=Process.hierarchical,
    manager_llm="openai/gpt-4o"
)
```

### Crew Attributes
| Attribute | Description |
|-----------|-------------|
| `process` | `Process.sequential` or `Process.hierarchical` |
| `memory` | Enable short/long-term memory |
| `cache` | Cache tool results |
| `planning` | Enable task planning |
| `knowledge_sources` | RAG knowledge sources |
| `max_rpm` | Rate limit for all agents |

---

## 6. Memory System

CrewAI provides a sophisticated memory system for context retention.

### Memory Components
| Component | Description |
|-----------|-------------|
| **Short-Term** | Recent interactions (current execution) |
| **Long-Term** | Insights from past executions |
| **Entity Memory** | People, places, concepts encountered |
| **Contextual** | Combines all memory types |

### Enable Memory
```python
crew = Crew(
    agents=[...],
    tasks=[...],
    memory=True,  # Enable all memory types
    verbose=True
)
```

### Custom Embeddings
```python
crew = Crew(
    agents=[...],
    tasks=[...],
    memory=True,
    embedder={
        "provider": "openai",
        "config": {"model": "text-embedding-3-small"}
    }
)

# Or use Ollama for local embeddings
embedder = {
    "provider": "ollama",
    "config": {"model": "nomic-embed-text"}
}
```

### Reset Memory
```bash
crewai reset-memories        # Reset all
crewai reset-memories -l     # Long-term only
crewai reset-memories -s     # Short-term only
crewai reset-memories -e     # Entity memory only
```

---

## 7. Knowledge System

Knowledge allows agents to access external information during tasks.

### Knowledge Sources
```python
from crewai.knowledge.source.pdf_knowledge_source import PDFKnowledgeSource
from crewai.knowledge.source.text_file_knowledge_source import TextFileKnowledgeSource
from crewai.knowledge.source.csv_knowledge_source import CSVKnowledgeSource
from crewai.knowledge.source.json_knowledge_source import JSONKnowledgeSource

# Place files in knowledge/ directory at project root
pdf_source = PDFKnowledgeSource(file_paths=["company_report.pdf"])
text_source = TextFileKnowledgeSource(file_paths=["guidelines.txt"])
csv_source = CSVKnowledgeSource(file_paths=["data.csv"])
json_source = JSONKnowledgeSource(file_paths=["config.json"])
```

### Agent-Level Knowledge
```python
agent = Agent(
    role="Policy Expert",
    goal="Answer questions about company policies",
    backstory="HR policy specialist",
    knowledge_sources=[pdf_source, text_source]
)
```

### Crew-Level Knowledge
```python
crew = Crew(
    agents=[...],
    tasks=[...],
    knowledge_sources=[pdf_source],  # Available to all agents
    memory=True
)
```

---

## 8. Collaboration

Enable agents to delegate tasks and ask questions to each other.

### Enable Collaboration
```python
researcher = Agent(
    role="Research Specialist",
    goal="Conduct thorough research",
    backstory="Expert researcher",
    allow_delegation=True,  # Key setting
    verbose=True
)

writer = Agent(
    role="Content Writer",
    goal="Create engaging content",
    backstory="Skilled writer",
    allow_delegation=True,  # Can ask researcher questions
    verbose=True
)
```

### Collaboration Tools (Auto-Provided)
When `allow_delegation=True`, agents automatically get:
- **Delegate Work Tool**: Assign tasks to other agents
- **Ask Question Tool**: Query other agents for information

### Hierarchical Collaboration
```python
crew = Crew(
    agents=[researcher, writer, editor],
    tasks=[...],
    process=Process.hierarchical,
    manager_llm="openai/gpt-4o"  # Manager coordinates
)
```

---

## 9. Flows

Flows provide **deterministic, event-driven** workflow control.

### Basic Flow
```python
from crewai.flow.flow import Flow, listen, start, router
from pydantic import BaseModel

class MyState(BaseModel):
    topic: str = ""
    result: str = ""

class MyFlow(Flow[MyState]):
    
    @start()
    def get_input(self):
        self.state.topic = input("Enter topic: ")
        return self.state
    
    @listen(get_input)
    def process_topic(self, state):
        self.state.result = f"Processed: {state.topic}"
        return self.state.result

MyFlow().kickoff()
```

### Flow Control: and/or
```python
from crewai.flow.flow import and_, or_

# Run when BOTH complete
@listen(and_(step_a, step_b))
def after_both(self, results):
    pass

# Run when EITHER completes
@listen(or_(step_a, step_b))
def after_either(self, result):
    pass
```

### Router for Conditional Logic
```python
@router(process_data)
def route_by_type(self, data):
    if data["type"] == "urgent":
        return "urgent_handler"
    return "normal_handler"

@listen("urgent_handler")
def handle_urgent(self, data):
    pass

@listen("normal_handler")
def handle_normal(self, data):
    pass
```

### Flow Persistence
```python
from crewai.flow.flow import Flow, persist

@persist()  # Auto-save state to SQLite
class MyFlow(Flow[MyState]):
    pass

# Or method-level persistence
class MyFlow(Flow[MyState]):
    @persist()
    @listen(process)
    def save_checkpoint(self, data):
        pass
```

### Human-in-the-Loop in Flows
```python
from crewai.flow.flow import human_feedback

class ContentFlow(Flow[ContentState]):
    
    @human_feedback(
        request="Please review this content and provide feedback",
        outcomes=["approve", "reject", "revise"]
    )
    @listen(generate_content)
    def review_content(self, content):
        return content
    
    @listen("approve")
    def publish(self, content):
        pass
    
    @listen("revise")
    def revise_content(self, feedback):
        pass
```

---

## 10. Tools

### Complete Tools List
| Tool | Description |
|------|-------------|
| `SerperDevTool` | Web search (SERPER_API_KEY) |
| `DirectoryReadTool` | Read directory contents |
| `FileReadTool` | Read file contents |
| `FileWriterTool` | Write to files |
| `WebsiteSearchTool` | RAG over websites |
| `PDFSearchTool` | RAG over PDFs |
| `CSVSearchTool` | RAG over CSV files |
| `JSONSearchTool` | RAG over JSON files |
| `DOCXSearchTool` | RAG over Word docs |
| `TXTSearchTool` | RAG over text files |
| `CodeDocsSearchTool` | Search code documentation |
| `GithubSearchTool` | Search GitHub repos |
| `YoutubeVideoSearchTool` | Search YouTube videos |
| `YoutubeChannelSearchTool` | Search YouTube channels |
| `ScrapeWebsiteTool` | Scrape websites |
| `ScrapeElementFromWebsiteTool` | Scrape specific elements |
| `BrowserbaseLoadTool` | Browser automation |
| `SeleniumScrapingTool` | Selenium scraping |
| `FirecrawlCrawlWebsiteTool` | Crawl with Firecrawl |
| `FirecrawlScrapeWebsiteTool` | Scrape with Firecrawl |
| `EXASearchTool` | EXA search |
| `CodeInterpreterTool` | Execute Python code |
| `DallETool` | Generate images |
| `VisionTool` | Analyze images |
| `RagTool` | General RAG tool |

### Custom Tool with @tool
```python
from crewai.tools import tool

@tool("Calculate")
def calculate(expression: str) -> str:
    """Evaluate a math expression."""
    return str(eval(expression))
```

### Custom Tool Class
```python
from crewai.tools import BaseTool

class MyTool(BaseTool):
    name: str = "My Tool"
    description: str = "Does something useful"
    
    def _run(self, argument: str) -> str:
        return f"Processed: {argument}"
```

---

## 11. Planning & Reasoning

### Enable Planning
```python
crew = Crew(
    agents=[...],
    tasks=[...],
    planning=True,           # Enable planning
    planning_llm="openai/gpt-4o"  # Optional custom LLM
)
```

### Enable Reasoning
```python
agent = Agent(
    role="Analyst",
    goal="Solve complex problems",
    backstory="Expert problem solver",
    reasoning=True,
    max_reasoning_attempts=3
)
```

---

## 12. Testing & Training

### Test Crew
```bash
crewai test           # Run tests
crewai test -n 3      # Run 3 iterations
```

### Train Crew
```bash
crewai train -n 5 -f training_data.pkl
```

```python
# Programmatic training
crew = MyCrew().crew()
crew.train(
    n_iterations=5,
    inputs={"topic": "AI"},
    filename="training_data.pkl"
)
```

---

## 13. LLM Configuration

### Supported Providers
```python
from crewai import LLM

# OpenAI
llm = LLM(model="openai/gpt-4o")

# Anthropic
llm = LLM(model="anthropic/claude-3-5-sonnet-20241022")

# Google
llm = LLM(model="google/gemini-2.0-flash")

# Meta Llama
llm = LLM(model="meta_llama/Llama-4-Scout-17B-16E-Instruct-FP8")

# Ollama (local)
llm = LLM(model="ollama/llama3.2", base_url="http://localhost:11434")

# Azure OpenAI
llm = LLM(model="azure/gpt-4o", base_url="https://your-resource.openai.azure.com")
```

### Environment Variables
```bash
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_API_KEY=...
SERPER_API_KEY=...
```

---

## 14. CLI Commands

```bash
crewai create crew <name>     # Create crew project
crewai create flow <name>     # Create flow project
crewai install                # Install dependencies
crewai run                    # Run project
crewai test                   # Test crew
crewai train -n 5             # Train crew
crewai replay -t <task_id>    # Replay from task
crewai reset-memories         # Reset memory
crewai log-tasks-outputs      # View task logs
crewai chat                   # Interactive chat
```

---

## 15. Quick Reference

| Task | Code |
|------|------|
| Create crew | `crewai create crew name` |
| Run crew | `crew.kickoff(inputs={...})` |
| Async crew | `await crew.akickoff(inputs={...})` |
| Sequential | `process=Process.sequential` |
| Hierarchical | `process=Process.hierarchical` |
| Task dependency | `context=[other_task]` |
| Structured output | `output_pydantic=Model` |
| Enable memory | `memory=True` |
| Enable planning | `planning=True` |
| Enable reasoning | `reasoning=True` |
| Enable collaboration | `allow_delegation=True` |
| Human approval | `human_input=True` |
| Save to file | `output_file="path.md"` |

---

## Rules for This Skill

1. **Use YAML config** for agents and tasks
2. **Use `@CrewBase` decorator** for crew classes
3. **Use `context`** to chain task dependencies
4. **Use `output_pydantic`** for structured outputs
5. **Use Flows** for deterministic control
6. **Use Crews in Flows** for hybrid workflows
7. **Enable `memory=True`** for context retention
8. **Enable `allow_delegation=True`** for collaboration
9. **Use `guardrails`** to validate outputs
10. **Use `knowledge_sources`** for RAG
11. **Enable `planning=True`** for complex tasks
12. **Enable `reasoning=True`** for problem-solving
13. **Store API keys in `.env`** not in code
