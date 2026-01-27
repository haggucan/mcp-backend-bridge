# Backend Developer's AI Learning Roadmap - Implementation Guide 2026

## Table of Contents
1. [Phase 1: Model Context Protocol (MCP)](#phase-1-mcp)
2. [Phase 2: Vector Databases & RAG](#phase-2-vector-dbs)
3. [Phase 3: Agentic Systems](#phase-3-agents)
4. [Phase 4: Production AI Infrastructure](#phase-4-production)
5. [Tools & Resources](#tools-resources)

---

## Phase 1: Model Context Protocol (MCP) - Weeks 1-3

### What You'll Build
A secure MCP server that lets AI assistants query your PostgreSQL database safely.

### Prerequisites
```bash
# Install Node.js (if not already installed)
brew install node

# Or Python
brew install python@3.11

# Install PostgreSQL
brew install postgresql@15
brew services start postgresql@15
```

### Step 1: Set Up Your Project

```bash
# Create project directory
mkdir mcp-backend-bridge
cd mcp-backend-bridge

# Initialize Node.js project
npm init -y

# Install dependencies
npm install @modelcontextprotocol/sdk zod
npm install --save-dev typescript @types/node tsx

# For database
npm install pg
npm install --save-dev @types/pg

# Initialize TypeScript
npx tsc --init
```

### Step 2: Configure TypeScript

Edit `tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

### Step 3: Set Up Database

```bash
# Create a test database
createdb mcp_test_db

# Connect to it
psql mcp_test_db

# Create a sample table (run this in psql)
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    product VARCHAR(100),
    amount DECIMAL(10, 2),
    created_at TIMESTAMP DEFAULT NOW()
);

# Insert sample data
INSERT INTO users (name, email) VALUES 
    ('Alice Smith', 'alice@example.com'),
    ('Bob Jones', 'bob@example.com'),
    ('Carol White', 'carol@example.com');

INSERT INTO orders (user_id, product, amount) VALUES
    (1, 'Laptop', 999.99),
    (1, 'Mouse', 29.99),
    (2, 'Keyboard', 79.99),
    (3, 'Monitor', 299.99);

# Exit psql
\q
```

### Step 4: Create Your MCP Server

Create `src/index.ts`:
```typescript
#!/usr/bin/env node
import { Server } from '@modelcontextprotocol/sdk/server/index.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
} from '@modelcontextprotocol/sdk/types.js';
import { Pool } from 'pg';
import { z } from 'zod';

// Database connection
const pool = new Pool({
  user: process.env.DB_USER || 'your_username',
  host: process.env.DB_HOST || 'localhost',
  database: process.env.DB_NAME || 'mcp_test_db',
  password: process.env.DB_PASSWORD || '',
  port: parseInt(process.env.DB_PORT || '5432'),
});

// SQL Guardrails - block dangerous operations
function validateQuery(query: string): { safe: boolean; reason?: string } {
  const dangerousPatterns = [
    /\b(DROP|DELETE|TRUNCATE|ALTER|UPDATE|INSERT)\b/gi,
    /--/g, // SQL comments
    /;.*SELECT/gi, // Multiple statements
  ];

  for (const pattern of dangerousPatterns) {
    if (pattern.test(query)) {
      return {
        safe: false,
        reason: `Query contains prohibited operation: ${pattern}`,
      };
    }
  }

  return { safe: true };
}

// Initialize MCP server
const server = new Server(
  {
    name: 'postgres-mcp-server',
    version: '1.0.0',
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// Tool: Get database schema
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: 'query_database',
        description:
          'Execute a read-only SQL query against the PostgreSQL database. Only SELECT queries are allowed.',
        inputSchema: {
          type: 'object',
          properties: {
            query: {
              type: 'string',
              description: 'The SQL SELECT query to execute',
            },
          },
          required: ['query'],
        },
      },
      {
        name: 'get_schema',
        description: 'Get the database schema including all tables and columns',
        inputSchema: {
          type: 'object',
          properties: {},
        },
      },
    ],
  };
});

// Tool execution handler
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const { name, arguments: args } = request.params;

  try {
    if (name === 'get_schema') {
      const schemaQuery = `
        SELECT 
          table_name,
          column_name,
          data_type,
          is_nullable
        FROM information_schema.columns
        WHERE table_schema = 'public'
        ORDER BY table_name, ordinal_position;
      `;

      const result = await pool.query(schemaQuery);
      return {
        content: [
          {
            type: 'text',
            text: JSON.stringify(result.rows, null, 2),
          },
        ],
      };
    }

    if (name === 'query_database') {
      const queryArgs = z.object({ query: z.string() }).parse(args);
      const validation = validateQuery(queryArgs.query);

      if (!validation.safe) {
        return {
          content: [
            {
              type: 'text',
              text: `❌ Query blocked: ${validation.reason}`,
            },
          ],
          isError: true,
        };
      }

      const result = await pool.query(queryArgs.query);
      return {
        content: [
          {
            type: 'text',
            text: JSON.stringify(result.rows, null, 2),
          },
        ],
      };
    }

    throw new Error(`Unknown tool: ${name}`);
  } catch (error) {
    return {
      content: [
        {
          type: 'text',
          text: `Error: ${error instanceof Error ? error.message : String(error)}`,
        },
      ],
      isError: true,
    };
  }
});

// Start the server
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error('PostgreSQL MCP Server running on stdio');
}

main().catch((error) => {
  console.error('Fatal error:', error);
  process.exit(1);
});
```

### Step 5: Build and Configure

```bash
# Add build script to package.json
npm pkg set scripts.build="tsc"
npm pkg set scripts.start="node dist/index.js"

# Build the project
npm run build

# Make it executable
chmod +x dist/index.js
```

### Step 6: Configure Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "postgres": {
      "command": "node",
      "args": ["/absolute/path/to/mcp-backend-bridge/dist/index.js"],
      "env": {
        "DB_USER": "your_username",
        "DB_NAME": "mcp_test_db",
        "DB_HOST": "localhost",
        "DB_PORT": "5432"
      }
    }
  }
}
```

### Step 7: Test It

1. Restart Claude Desktop
2. Start a new conversation
3. Ask: "Can you show me the schema of my database?"
4. Ask: "Show me all users"
5. Try: "DELETE FROM users" (should be blocked!)

### ✅ Phase 1 Complete When:
- [ ] MCP server runs without errors
- [ ] Claude can query your database
- [ ] Dangerous queries are blocked
- [ ] You understand JSON-RPC communication

---

## Phase 2: Vector Databases & RAG - Weeks 4-7

### What You'll Build
A semantic log search system that understands natural language queries.

### Step 1: Install pgvector

```bash
# If using Postgres 15+, pgvector might already be available
psql mcp_test_db

-- In psql:
CREATE EXTENSION IF NOT EXISTS vector;

-- Test it
CREATE TABLE test_vectors (
    id SERIAL PRIMARY KEY,
    embedding vector(1536)
);

-- Clean up test
DROP TABLE test_vectors;

\q
```

If pgvector isn't available:
```bash
# Install from source
git clone --branch v0.5.1 https://github.com/pgvector/pgvector.git
cd pgvector
make
make install  # May need sudo

# On macOS with Homebrew Postgres:
make PG_CONFIG=/opt/homebrew/opt/postgresql@15/bin/pg_config
make install PG_CONFIG=/opt/homebrew/opt/postgresql@15/bin/pg_config
```

### Step 2: Set Up Vector Search Project

```bash
mkdir vector-log-search
cd vector-log-search

npm init -y
npm install openai pg dotenv
npm install --save-dev typescript @types/node @types/pg tsx

npx tsc --init
```

### Step 3: Create Database Schema

```sql
-- Run in psql
CREATE DATABASE log_search_db;
\c log_search_db

CREATE EXTENSION vector;

CREATE TABLE application_logs (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP DEFAULT NOW(),
    level VARCHAR(20),
    message TEXT,
    user_id INTEGER,
    service VARCHAR(100),
    metadata JSONB,
    embedding vector(1536)
);

-- Create an index for fast vector search
CREATE INDEX ON application_logs USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Insert sample logs
INSERT INTO application_logs (level, message, user_id, service, metadata) VALUES
    ('ERROR', 'Payment processing failed for transaction TX-12345. Card declined by bank.', 501, 'payment-service', '{"transaction_id": "TX-12345", "error_code": "card_declined"}'),
    ('ERROR', 'Database connection timeout after 30 seconds', NULL, 'api-gateway', '{"timeout": 30}'),
    ('WARN', 'High memory usage detected: 85% of available RAM', NULL, 'monitoring', '{"memory_percent": 85}'),
    ('ERROR', 'User 501 authentication failed - invalid credentials', 501, 'auth-service', '{"reason": "invalid_password"}'),
    ('INFO', 'Payment successfully processed for user 502', 502, 'payment-service', '{"amount": 99.99}'),
    ('ERROR', 'API rate limit exceeded for user 503', 503, 'api-gateway', '{"requests_per_minute": 150}');
```

### Step 4: Create the Vector Search Service

Create `.env`:
```env
OPENAI_API_KEY=your_api_key_here
DB_HOST=localhost
DB_PORT=5432
DB_NAME=log_search_db
DB_USER=your_username
DB_PASSWORD=
```

Create `src/embeddings.ts`:
```typescript
import OpenAI from 'openai';
import { Pool } from 'pg';
import dotenv from 'dotenv';

dotenv.config();

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

const pool = new Pool({
  host: process.env.DB_HOST,
  port: parseInt(process.env.DB_PORT || '5432'),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
});

// Generate embeddings for text
export async function generateEmbedding(text: string): Promise<number[]> {
  const response = await openai.embeddings.create({
    model: 'text-embedding-3-small',
    input: text,
  });

  return response.data[0].embedding;
}

// Generate embeddings for all logs without embeddings
export async function generateAllEmbeddings() {
  const result = await pool.query(
    'SELECT id, message FROM application_logs WHERE embedding IS NULL'
  );

  console.log(`Generating embeddings for ${result.rows.length} logs...`);

  for (const row of result.rows) {
    const embedding = await generateEmbedding(row.message);

    await pool.query('UPDATE application_logs SET embedding = $1 WHERE id = $2', [
      JSON.stringify(embedding),
      row.id,
    ]);

    console.log(`✓ Generated embedding for log ${row.id}`);
  }

  console.log('✅ All embeddings generated!');
}

// Vector search function
export async function searchLogsBySemantics(
  query: string,
  limit: number = 5
): Promise<any[]> {
  const queryEmbedding = await generateEmbedding(query);

  const result = await pool.query(
    `
    SELECT 
      id,
      timestamp,
      level,
      message,
      user_id,
      service,
      metadata,
      1 - (embedding <=> $1::vector) as similarity
    FROM application_logs
    WHERE embedding IS NOT NULL
    ORDER BY embedding <=> $1::vector
    LIMIT $2
  `,
    [JSON.stringify(queryEmbedding), limit]
  );

  return result.rows;
}

// Traditional keyword search for comparison
export async function searchLogsByKeyword(
  keyword: string,
  limit: number = 5
): Promise<any[]> {
  const result = await pool.query(
    `
    SELECT 
      id,
      timestamp,
      level,
      message,
      user_id,
      service,
      metadata
    FROM application_logs
    WHERE message ILIKE $1
    ORDER BY timestamp DESC
    LIMIT $2
  `,
    [`%${keyword}%`, limit]
  );

  return result.rows;
}

// Main execution
if (require.main === module) {
  (async () => {
    console.log('🚀 Vector Log Search System\n');

    // Step 1: Generate embeddings
    await generateAllEmbeddings();

    console.log('\n--- Semantic Search Test ---');
    console.log('Query: "Why did the payment fail for user 501?"\n');

    const semanticResults = await searchLogsBySemantics(
      'Why did the payment fail for user 501?'
    );

    semanticResults.forEach((log, i) => {
      console.log(`${i + 1}. [${log.level}] ${log.message}`);
      console.log(`   Similarity: ${(log.similarity * 100).toFixed(2)}%`);
      console.log(`   Service: ${log.service}\n`);
    });

    console.log('\n--- Keyword Search Test ---');
    console.log('Query: "payment fail"\n');

    const keywordResults = await searchLogsByKeyword('payment fail');

    keywordResults.forEach((log, i) => {
      console.log(`${i + 1}. [${log.level}] ${log.message}`);
      console.log(`   Service: ${log.service}\n`);
    });

    await pool.end();
    process.exit(0);
  })();
}
```

### Step 5: Run It

```bash
# Build
npm run build

# Run the search
tsx src/embeddings.ts
```

### Step 6: Create a REST API (Optional)

Create `src/api.ts`:
```typescript
import express from 'express';
import { searchLogsBySemantics, searchLogsByKeyword } from './embeddings';

const app = express();
app.use(express.json());

app.post('/search/semantic', async (req, res) => {
  try {
    const { query, limit = 5 } = req.body;
    const results = await searchLogsBySemantics(query, limit);
    res.json({ results });
  } catch (error) {
    res.status(500).json({ error: String(error) });
  }
});

app.post('/search/keyword', async (req, res) => {
  try {
    const { query, limit = 5 } = req.body;
    const results = await searchLogsByKeyword(query, limit);
    res.json({ results });
  } catch (error) {
    res.status(500).json({ error: String(error) });
  }
});

app.listen(3000, () => {
  console.log('🚀 Log Search API running on http://localhost:3000');
});
```

Install Express:
```bash
npm install express
npm install --save-dev @types/express
```

Run the API:
```bash
tsx src/api.ts
```

Test with curl:
```bash
curl -X POST http://localhost:3000/search/semantic \
  -H "Content-Type: application/json" \
  -d '{"query": "authentication problems for user 501"}'
```

### ✅ Phase 2 Complete When:
- [ ] pgvector extension is working
- [ ] Embeddings are generated for all logs
- [ ] Semantic search returns relevant results
- [ ] You can compare semantic vs keyword search
- [ ] You understand cosine similarity

---

## Phase 3: Agentic Systems - Weeks 8-12

### What You'll Build
An autonomous agent that can fix failing tests by reading code, proposing fixes, and iterating.

### Step 1: Install LangGraph

```bash
mkdir ci-fixing-agent
cd ci-fixing-agent

# Python version (recommended for LangGraph)
python3 -m venv venv
source venv/bin/activate

pip install langgraph langchain langchain-openai python-dotenv
```

### Step 2: Set Up a Test Project

Create a simple Node.js project with a failing test:

```bash
mkdir test-project
cd test-project
npm init -y
npm install --save-dev jest @types/jest

# Create a buggy calculator
cat > calculator.js << 'EOF'
function add(a, b) {
  return a - b;  // Bug: should be a + b
}

function multiply(a, b) {
  return a * b;
}

module.exports = { add, multiply };
EOF

# Create a test file
cat > calculator.test.js << 'EOF'
const { add, multiply } = require('./calculator');

test('adds 1 + 2 to equal 3', () => {
  expect(add(1, 2)).toBe(3);
});

test('multiplies 3 * 4 to equal 12', () => {
  expect(multiply(3, 4)).toBe(12);
});
EOF

# Configure Jest
npm pkg set scripts.test="jest"

# Run tests (should fail)
npm test
```

### Step 3: Create the Agent

Create `agent.py`:
```python
import os
import subprocess
from typing import TypedDict, Annotated
from langgraph.graph import StateGraph, END
from langchain_openai import ChatOpenAI
from langchain.prompts import ChatPromptTemplate
from dotenv import load_dotenv

load_dotenv()

# Define the agent state
class AgentState(TypedDict):
    error_log: str
    file_path: str
    file_content: str
    proposed_fix: str
    test_result: str
    iteration: int
    max_iterations: int
    fixed: bool

# Initialize LLM
llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

# Node 1: Read error log
def read_error(state: AgentState) -> AgentState:
    print("\n📖 Reading error log...")
    
    # Run tests and capture output
    result = subprocess.run(
        ["npm", "test"],
        cwd="./test-project",
        capture_output=True,
        text=True
    )
    
    error_log = result.stdout + result.stderr
    print(f"Error: {error_log[:200]}...")
    
    return {
        **state,
        "error_log": error_log,
        "iteration": state.get("iteration", 0) + 1
    }

# Node 2: Identify the failing file
def identify_file(state: AgentState) -> AgentState:
    print("\n🔍 Identifying file to fix...")
    
    prompt = ChatPromptTemplate.from_messages([
        ("system", "You are a code analyzer. Given an error log, identify the file that needs to be fixed."),
        ("user", "Error log:\n{error_log}\n\nWhat file needs to be fixed? Respond with just the filename.")
    ])
    
    chain = prompt | llm
    response = chain.invoke({"error_log": state["error_log"]})
    file_path = response.content.strip()
    
    print(f"File to fix: {file_path}")
    
    return {**state, "file_path": file_path}

# Node 3: Read the file
def read_file(state: AgentState) -> AgentState:
    print(f"\n📄 Reading {state['file_path']}...")
    
    file_path = f"./test-project/{state['file_path']}"
    
    try:
        with open(file_path, 'r') as f:
            content = f.read()
        print(f"File content:\n{content}")
        return {**state, "file_content": content}
    except FileNotFoundError:
        return {**state, "file_content": f"ERROR: File {file_path} not found"}

# Node 4: Propose a fix
def propose_fix(state: AgentState) -> AgentState:
    print("\n💡 Proposing fix...")
    
    prompt = ChatPromptTemplate.from_messages([
        ("system", "You are an expert programmer. Fix the bug in the code based on the error log."),
        ("user", """
Error log:
{error_log}

Current code:
{file_content}

Provide the COMPLETE fixed code. Output ONLY the code, no explanations or markdown.
        """)
    ])
    
    chain = prompt | llm
    response = chain.invoke({
        "error_log": state["error_log"],
        "file_content": state["file_content"]
    })
    
    fixed_code = response.content.strip()
    if fixed_code.startswith("```"):
        # Remove markdown code blocks
        fixed_code = "\n".join(fixed_code.split("\n")[1:-1])
    
    print(f"Proposed fix:\n{fixed_code}")
    
    return {**state, "proposed_fix": fixed_code}

# Node 5: Apply the fix and run tests
def apply_and_test(state: AgentState) -> AgentState:
    print("\n🔧 Applying fix and running tests...")
    
    file_path = f"./test-project/{state['file_path']}"
    
    # Write the fixed code
    with open(file_path, 'w') as f:
        f.write(state["proposed_fix"])
    
    # Run tests
    result = subprocess.run(
        ["npm", "test"],
        cwd="./test-project",
        capture_output=True,
        text=True
    )
    
    success = result.returncode == 0
    test_result = result.stdout + result.stderr
    
    if success:
        print("✅ Tests passed!")
    else:
        print(f"❌ Tests still failing: {test_result[:200]}...")
    
    return {
        **state,
        "test_result": test_result,
        "fixed": success,
        "error_log": test_result  # Update error log for next iteration
    }

# Routing function
def should_continue(state: AgentState) -> str:
    if state["fixed"]:
        return "end"
    elif state["iteration"] >= state["max_iterations"]:
        print(f"\n⚠️  Max iterations ({state['max_iterations']}) reached")
        return "end"
    else:
        print(f"\n🔄 Iteration {state['iteration']}, trying again...")
        return "continue"

# Build the graph
def create_agent():
    workflow = StateGraph(AgentState)
    
    # Add nodes
    workflow.add_node("read_error", read_error)
    workflow.add_node("identify_file", identify_file)
    workflow.add_node("read_file", read_file)
    workflow.add_node("propose_fix", propose_fix)
    workflow.add_node("apply_and_test", apply_and_test)
    
    # Define the flow
    workflow.set_entry_point("read_error")
    workflow.add_edge("read_error", "identify_file")
    workflow.add_edge("identify_file", "read_file")
    workflow.add_edge("read_file", "propose_fix")
    workflow.add_edge("propose_fix", "apply_and_test")
    
    # Add conditional routing
    workflow.add_conditional_edges(
        "apply_and_test",
        should_continue,
        {
            "continue": "propose_fix",
            "end": END
        }
    )
    
    return workflow.compile()

# Run the agent
if __name__ == "__main__":
    print("🤖 Starting CI Fixing Agent\n")
    print("=" * 50)
    
    agent = create_agent()
    
    result = agent.invoke({
        "error_log": "",
        "file_path": "",
        "file_content": "",
        "proposed_fix": "",
        "test_result": "",
        "iteration": 0,
        "max_iterations": 3,
        "fixed": False
    })
    
    print("\n" + "=" * 50)
    if result["fixed"]:
        print("\n🎉 SUCCESS! Agent fixed the bug!")
    else:
        print("\n😞 Agent couldn't fix the bug within max iterations")
```

### Step 4: Create .env

```env
OPENAI_API_KEY=your_api_key_here
```

### Step 5: Run the Agent

```bash
python agent.py
```

Watch as the agent:
1. Reads the test failure
2. Identifies calculator.js as the problem
3. Reads the file
4. Proposes a fix
5. Applies it and runs tests
6. Iterates if needed

### ✅ Phase 3 Complete When:
- [ ] Agent successfully fixes the bug
- [ ] You understand state graphs
- [ ] Agent can iterate on failures
- [ ] You can extend it to other tools (git, API calls, etc.)

---

## Phase 4: Production AI Infrastructure - Weeks 13-16

### What You'll Build
An enterprise-grade LLM gateway with caching, PII scrubbing, budgeting, and observability.

### Step 1: Install Dependencies

```bash
mkdir llm-gateway
cd llm-gateway

npm init -y
npm install express openai redis dotenv
npm install --save-dev typescript @types/node @types/express @types/redis tsx

# Install OpenTelemetry
npm install @opentelemetry/api @opentelemetry/sdk-node @opentelemetry/auto-instrumentations-node
npm install @opentelemetry/exporter-prometheus

npx tsc --init
```

### Step 2: Install Redis (for caching)

```bash
brew install redis
brew services start redis

# Test it
redis-cli ping  # Should return PONG
```

### Step 3: Create the Gateway

Create `src/gateway.ts`:
```typescript
import express from 'express';
import OpenAI from 'openai';
import { createClient } from 'redis';
import crypto from 'crypto';
import dotenv from 'dotenv';

dotenv.config();

const app = express();
app.use(express.json());

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

const redis = createClient({
  url: process.env.REDIS_URL || 'redis://localhost:6379',
});

redis.connect();

// Budget tracking (in-memory for demo, use Redis in production)
let dailySpend = 0;
const DAILY_BUDGET = 5.0; // $5.00

// Cost calculator (rough estimates)
function calculateCost(model: string, inputTokens: number, outputTokens: number): number {
  const pricing: Record<string, { input: number; output: number }> = {
    'gpt-4o': { input: 2.5 / 1_000_000, output: 10 / 1_000_000 },
    'gpt-4o-mini': { input: 0.15 / 1_000_000, output: 0.6 / 1_000_000 },
    'gpt-3.5-turbo': { input: 0.5 / 1_000_000, output: 1.5 / 1_000_000 },
  };

  const modelPricing = pricing[model] || pricing['gpt-4o-mini'];
  return inputTokens * modelPricing.input + outputTokens * modelPricing.output;
}

// PII Scrubbing
function scrubPII(text: string): { scrubbed: string; hadPII: boolean } {
  let scrubbed = text;
  let hadPII = false;

  // Email addresses
  const emailRegex = /\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b/g;
  if (emailRegex.test(scrubbed)) {
    scrubbed = scrubbed.replace(emailRegex, '[EMAIL_REDACTED]');
    hadPII = true;
  }

  // API keys (common patterns)
  const apiKeyRegex = /\b(sk-[a-zA-Z0-9]{32,}|API[_-]?KEY[_-]?[a-zA-Z0-9]{16,})\b/gi;
  if (apiKeyRegex.test(scrubbed)) {
    scrubbed = scrubbed.replace(apiKeyRegex, '[API_KEY_REDACTED]');
    hadPII = true;
  }

  // Phone numbers (US format)
  const phoneRegex = /\b\d{3}[-.]?\d{3}[-.]?\d{4}\b/g;
  if (phoneRegex.test(scrubbed)) {
    scrubbed = scrubbed.replace(phoneRegex, '[PHONE_REDACTED]');
    hadPII = true;
  }

  // SSN
  const ssnRegex = /\b\d{3}-\d{2}-\d{4}\b/g;
  if (ssnRegex.test(scrubbed)) {
    scrubbed = scrubbed.replace(ssnRegex, '[SSN_REDACTED]');
    hadPII = true;
  }

  return { scrubbed, hadPII };
}

// Generate cache key
function getCacheKey(messages: any[], model: string): string {
  const content = JSON.stringify({ messages, model });
  return crypto.createHash('sha256').update(content).digest('hex');
}

// Main completion endpoint
app.post('/v1/chat/completions', async (req, res) => {
  const startTime = Date.now();

  try {
    const { messages, model = 'gpt-4o-mini', max_tokens = 1000 } = req.body;

    // 1. Budget Check
    if (dailySpend >= DAILY_BUDGET) {
      return res.status(429).json({
        error: {
          message: 'Daily budget exceeded. System overloaded.',
          type: 'budget_exceeded',
          daily_spend: dailySpend,
          daily_limit: DAILY_BUDGET,
        },
      });
    }

    // 2. PII Scrubbing
    const scrubbedMessages = messages.map((msg: any) => {
      const { scrubbed, hadPII } = scrubPII(msg.content);
      if (hadPII) {
        console.warn(`⚠️  PII detected and scrubbed in message`);
      }
      return { ...msg, content: scrubbed };
    });

    // 3. Cache Check
    const cacheKey = getCacheKey(scrubbedMessages, model);
    const cached = await redis.get(cacheKey);

    if (cached) {
      const response = JSON.parse(cached);
      console.log(`✅ Cache hit! Saved ~$${response.cost.toFixed(6)}`);

      return res.json({
        ...response,
        cached: true,
        latency_ms: Date.now() - startTime,
      });
    }

    // 4. Call OpenAI
    console.log(`🚀 Calling OpenAI (${model})...`);
    const completion = await openai.chat.completions.create({
      model,
      messages: scrubbedMessages,
      max_tokens,
    });

    // 5. Calculate cost
    const cost = calculateCost(
      model,
      completion.usage?.prompt_tokens || 0,
      completion.usage?.completion_tokens || 0
    );

    dailySpend += cost;

    const response = {
      id: completion.id,
      model: completion.model,
      choices: completion.choices,
      usage: completion.usage,
      cost: cost,
      daily_spend: dailySpend,
      cached: false,
    };

    // 6. Cache the response (expire in 1 hour)
    await redis.setEx(cacheKey, 3600, JSON.stringify(response));

    console.log(`💰 Cost: $${cost.toFixed(6)} | Daily spend: $${dailySpend.toFixed(4)}`);

    return res.json({
      ...response,
      latency_ms: Date.now() - startTime,
    });
  } catch (error: any) {
    console.error('❌ Error:', error.message);
    return res.status(500).json({
      error: {
        message: error.message,
        type: 'internal_error',
      },
    });
  }
});

// Budget status endpoint
app.get('/v1/budget', (req, res) => {
  res.json({
    daily_spend: dailySpend,
    daily_limit: DAILY_BUDGET,
    remaining: DAILY_BUDGET - dailySpend,
    percentage_used: (dailySpend / DAILY_BUDGET) * 100,
  });
});

// Reset budget (for testing)
app.post('/v1/budget/reset', (req, res) => {
  dailySpend = 0;
  res.json({ message: 'Budget reset', daily_spend: dailySpend });
});

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'ok', uptime: process.uptime() });
});

const PORT = process.env.PORT || 3001;

app.listen(PORT, () => {
  console.log(`🚀 LLM Gateway running on http://localhost:${PORT}`);
  console.log(`📊 Daily budget: $${DAILY_BUDGET}`);
});
```

### Step 4: Add OpenTelemetry Tracing

Create `src/tracing.ts`:
```typescript
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { PrometheusExporter } from '@opentelemetry/exporter-prometheus';

const prometheusExporter = new PrometheusExporter(
  {
    port: 9464,
  },
  () => {
    console.log('📊 Prometheus metrics available at http://localhost:9464/metrics');
  }
);

const sdk = new NodeSDK({
  metricReader: prometheusExporter,
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();

process.on('SIGTERM', () => {
  sdk
    .shutdown()
    .then(() => console.log('Tracing terminated'))
    .catch((error) => console.log('Error terminating tracing', error))
    .finally(() => process.exit(0));
});
```

### Step 5: Test the Gateway

Create `.env`:
```env
OPENAI_API_KEY=your_api_key_here
REDIS_URL=redis://localhost:6379
PORT=3001
```

Run it:
```bash
tsx src/gateway.ts
```

Test with curl:
```bash
# Test 1: Normal request
curl -X POST http://localhost:3001/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      {"role": "user", "content": "What is 2+2?"}
    ]
  }' | jq

# Test 2: Request with PII (should be scrubbed)
curl -X POST http://localhost:3001/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      {"role": "user", "content": "My email is john@example.com and my API key is sk-abc123xyz456"}
    ]
  }' | jq

# Test 3: Same request (should hit cache)
curl -X POST http://localhost:3001/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      {"role": "user", "content": "What is 2+2?"}
    ]
  }' | jq

# Check budget
curl http://localhost:3001/v1/budget | jq

# Check metrics
curl http://localhost:9464/metrics
```

### Step 6: Add Multiple Provider Support (Bonus)

Install additional SDKs:
```bash
npm install @anthropic-ai/sdk @google/generative-ai
```

Update gateway to support fallback between providers.

### ✅ Phase 4 Complete When:
- [ ] Gateway intercepts all LLM calls
- [ ] Caching works (second request is instant)
- [ ] PII is automatically scrubbed
- [ ] Budget limits are enforced
- [ ] OpenTelemetry metrics are exposed
- [ ] You understand the cost implications

---

## Tools & Resources

### Essential Tools
```bash
# VS Code Extensions
code --install-extension ms-python.python
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension ms-vscode.vscode-typescript-next

# CLI Tools
brew install jq          # JSON parsing
brew install httpie      # Better curl
brew install k6          # Load testing
```

### Learning Resources

**MCP:**
- Official Docs: https://modelcontextprotocol.io
- Examples: https://github.com/modelcontextprotocol/servers

**Vector DBs:**
- pgvector: https://github.com/pgvector/pgvector
- Pinecone: https://docs.pinecone.io
- Qdrant: https://qdrant.tech/documentation

**Agentic Frameworks:**
- LangGraph: https://langchain-ai.github.io/langgraph
- CrewAI: https://docs.crewai.com
- AutoGen: https://microsoft.github.io/autogen

**Observability:**
- OpenTelemetry: https://opentelemetry.io
- LangSmith: https://docs.smith.langchain.com
- Helicone: https://docs.helicone.ai

### Practice Projects

1. **MCP Server Collection**: Build 5 different MCP servers (filesystem, GitHub, Slack, Jira, Database)

2. **RAG Documentation System**: Ingest your company's docs and build a chat interface

3. **Multi-Agent System**: Create a team of specialized agents (Planner, Coder, Tester, Reviewer)

4. **Cost Optimizer**: Build a system that automatically switches between models based on complexity

5. **AI Monitoring Dashboard**: Real-time dashboard showing token usage, costs, and latency

---

## Timeline & Milestones

### Month 1 (Weeks 1-4)
- ✅ Phase 1: MCP Server complete
- ✅ Phase 2: Vector search working

### Month 2 (Weeks 5-8)
- ✅ Phase 2: RAG system complete with API
- ✅ Phase 3: Basic agent working

### Month 3 (Weeks 9-12)
- ✅ Phase 3: Complex agentic workflows
- ✅ Phase 4: Production gateway complete

### Month 4 (Weeks 13-16)
- ✅ Phase 4: Full observability stack
- ✅ Portfolio projects deployed

---

## Success Metrics

By the end of this roadmap, you should be able to:

✅ Build MCP servers that expose any backend service to AI  
✅ Implement semantic search and RAG systems from scratch  
✅ Design multi-step agentic workflows with error recovery  
✅ Deploy production-grade AI infrastructure with monitoring  
✅ Explain the cost/latency tradeoffs of different LLMs  
✅ Debug and optimize vector searches  
✅ Implement guardrails and safety measures for AI systems  
✅ Lead architecture discussions about AI-native backends  

---

## Getting Unstuck

### Common Issues

**"My MCP server isn't showing up in Claude"**
- Check the config path is absolute
- Restart Claude Desktop completely
- Check logs in `~/Library/Logs/Claude/`

**"Vector search is slow"**
- Create the IVFFlat index
- Increase `lists` parameter
- Use HNSW for production (requires pgvector 0.5+)

**"LangGraph agent loops forever"**
- Add max_iterations check
- Log state at each step
- Use breakpoints in your node functions

**"OpenAI rate limits"**
- Use gpt-4o-mini for development
- Implement exponential backoff
- Consider prompt caching

### Where to Get Help

- MCP Discord: https://discord.gg/modelcontextprotocol
- LangChain Discord: https://discord.gg/langchain
- Stack Overflow: Tag questions with [mcp], [pgvector], [langgraph]
- GitHub Discussions on relevant repos

---

## Next Steps After Completion

1. **Contribute to Open Source**: Submit MCP servers, RAG improvements, or agent templates

2. **Build a Portfolio Project**: Create something unique that showcases all 4 phases

3. **Write About It**: Blog posts and tutorials will cement your knowledge

4. **Stay Current**: Follow key people on Twitter/X:
   - @AnthropicAI
   - @LangChainAI
   - @OpenAI
   - @pgvector

5. **Consider Certifications**:
   - LangChain Certification
   - Google Cloud ML Engineer
   - AWS ML Specialty

---

**Good luck! You're investing in exactly the right skills for 2026. The backend developers who master these technologies will be the most valuable engineers in the industry.**
