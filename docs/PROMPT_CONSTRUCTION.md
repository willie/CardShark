# CardShark Prompt Construction Pipeline

This document explains how prompts are assembled from characters, chat history, lore, templates, and other components before being sent to LLM providers.

## Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         FRONTEND (React)                                │
│                                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐              │
│  │  Character   │    │   Template   │    │ Chat History │              │
│  │    Data      │    │   System     │    │  (Messages)  │              │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────┘              │
│         │                   │                   │                       │
│         ▼                   ▼                   ▼                       │
│  ┌──────────────────────────────────────────────────────────┐          │
│  │              promptHandler.ts                             │          │
│  │  • createMemoryContext() - Character → Memory            │          │
│  │  • formatChatHistory() - Messages → Formatted History    │          │
│  │  • replaceVariables() - {{var}} → Values                 │          │
│  └────────────────────────────┬─────────────────────────────┘          │
│                               │                                         │
│                               ▼                                         │
│                    ┌──────────────────┐                                │
│                    │   API Payload    │                                │
│                    │  prompt + memory │                                │
│                    └────────┬─────────┘                                │
└─────────────────────────────┼───────────────────────────────────────────┘
                              │
                              ▼  POST /api/generate
┌─────────────────────────────┼───────────────────────────────────────────┐
│                         BACKEND (FastAPI)                               │
│                              │                                          │
│  ┌───────────────────────────▼────────────────────────────┐            │
│  │                   api_handler.py                        │            │
│  │  • Receives formatted prompt + memory                  │            │
│  │  • Loads character from DB (for lore)                  │            │
│  │  • Triggers lore matching                              │            │
│  └────────────────────────────┬───────────────────────────┘            │
│                               │                                         │
│                               ▼                                         │
│  ┌────────────────────────────────────────────────────────┐            │
│  │                   lore_handler.py                       │            │
│  │  • Keyword matching against chat history               │            │
│  │  • Injects matched lore into memory                    │            │
│  │  • Returns enhanced memory                             │            │
│  └────────────────────────────┬───────────────────────────┘            │
│                               │                                         │
│                               ▼                                         │
│  ┌────────────────────────────────────────────────────────┐            │
│  │              api_provider_adapters.py                   │            │
│  │  • Formats for specific provider (KoboldCPP, OpenAI)   │            │
│  │  • Handles streaming response                          │            │
│  └────────────────────────────┬───────────────────────────┘            │
└───────────────────────────────┼─────────────────────────────────────────┘
                                │
                                ▼  Streaming HTTP
                    ┌───────────────────────┐
                    │    LLM Provider       │
                    │ (OpenAI, Claude, etc) │
                    └───────────────────────┘
```

## 1. Template System

Templates define how messages are formatted for different LLM models. Each template specifies formatting patterns for system prompts, user messages, and assistant responses.

### Template Structure

```json
{
  "id": "mistral",
  "name": "Mistral (Generic)",
  "systemFormat": "[INST]{{content}}[/INST]\n",
  "userFormat": "[INST]{{content}}[/INST]\n",
  "assistantFormat": "{{char}}: {{content}}</s>",
  "memoryFormat": "[INST]{{system}}\n\nPersona: {{description}}\nPersonality: {{personality}}\n[Scenario: {{scenario}}]\n{{examples}}[/INST]\n",
  "stopSequences": ["[INST]", "User:", "{{char}}:"],
  "detectionPatterns": ["[/INST]"]
}
```

### Built-in Templates (15 available)

| Template | Target Models |
|----------|---------------|
| OpenAI Chat | GPT-4, GPT-3.5 (ChatML) |
| ChatML (Phi 4) | Microsoft Phi-4 |
| ChatML (Qwen 2.5) | Qwen 2.5 models |
| ChatML (Generic) | Any ChatML model |
| Google Gemma 2 | Gemma 2 family |
| Llama 3.x | Llama 3, 3.1, 3.2 |
| Mistral V7 | Mistral with system prompt |
| Mistral V3 | Mistral Nemo |
| Mistral (Generic) | General Mistral models |
| Phi 3.5 | Microsoft Phi-3.5 |
| Cohere (Aya Expanse) | Cohere models |
| DeepSeek V2.5 | DeepSeek models |
| Alpaca | Alpaca-style models |
| Metharme | Metharme format |

### Template Variables

| Variable | Source | Description |
|----------|--------|-------------|
| `{{system}}` | character.system_prompt | System instructions for the LLM |
| `{{description}}` | character.description | Character persona/description |
| `{{personality}}` | character.personality | Character personality traits |
| `{{scenario}}` | character.scenario | Interaction scenario/context |
| `{{examples}}` | character.mes_example | Example dialogue exchanges |
| `{{char}}` | character.name | Character's name |
| `{{user}}` | userName | User's display name |
| `{{content}}` | message.content | Message text content |

## 2. Frontend Prompt Construction

### 2.1 Memory Context Creation

**File**: `frontend/src/handlers/promptHandler.ts`

The memory context combines character data using the template's `memoryFormat`:

```typescript
function createMemoryContext(character, template, userName): string {
  if (template.memoryFormat) {
    // Use template's memory format with variable substitution
    return replaceVariables(template.memoryFormat, {
      system: character.data.system_prompt,
      description: character.data.description,
      personality: character.data.personality,
      scenario: character.data.scenario,
      examples: character.data.mes_example,
      user: userName
    });
  }

  // Fallback: default format
  return `${system_prompt}
Persona: ${description}
Personality: ${personality}
[Scenario: ${scenario}]
${mes_example}
***`;
}
```

**Example Output (Mistral template)**:
```
[INST]You are Elara, a wise elven sage.

Persona: An ancient elf with silver hair and deep knowledge of arcane mysteries.
Personality: Wise, patient, mysterious, speaks in riddles
[Scenario: The user has traveled to Elara's tower seeking answers]
User: What brings you here?
Elara: *peers at you with ancient eyes* The stars whispered of your coming...[/INST]
```

### 2.2 Chat History Formatting

**File**: `frontend/src/handlers/promptHandler.ts`

Each message in history is formatted using the appropriate template format:

```typescript
function formatChatHistory(messages, characterName, template): string {
  return messages
    .filter(m => m.role !== 'thinking')  // Exclude internal reasoning
    .map(message => {
      const content = stripHtmlTags(
        message.variations?.[message.currentVariation] || message.content
      );

      switch (message.role) {
        case 'assistant':
          return replaceVariables(template.assistantFormat, {
            content,
            char: characterName
          });
        case 'user':
          return replaceVariables(template.userFormat, { content });
        case 'system':
          return replaceVariables(template.systemFormat, { content });
      }
    })
    .join('\n');
}
```

**Example Output (Mistral template)**:
```
[INST]Hello, I'm looking for guidance.[/INST]
Elara: *smiles warmly* Welcome, seeker. What wisdom do you seek?</s>
[INST]Can you tell me about the ancient prophecy?[/INST]
Elara: *gestures to an old tome* The prophecy speaks of one who will...</s>
```

### 2.3 Context Message Building

**File**: `frontend/src/utils/contextBuilder.ts`

Builds the array of messages sent to the API:

```typescript
function buildContextMessages(
  messages: Message[],
  maxMessages: number = 20,
  excludeMessageId?: string,
  newUserMessage?: { role: string; content: string },
  reasoning?: string
): Array<{ role: string; content: string }> {

  // 1. Filter out thinking messages and excluded IDs
  let filtered = messages.filter(m =>
    m.role !== 'thinking' && m.id !== excludeMessageId
  );

  // 2. Apply context window limit (most recent N messages)
  filtered = filtered.slice(-maxMessages);

  // 3. Handle message variations
  const processed = filtered.map(m => ({
    role: m.role,
    content: m.variations?.[m.currentVariation] || m.content
  }));

  // 4. Add new user message (handles React state lag)
  if (newUserMessage) {
    processed.push(newUserMessage);
  }

  // 5. Add reasoning if present
  if (reasoning) {
    processed.push({
      role: 'assistant',
      content: `(Thinking: ${reasoning})`
    });
  }

  // 6. Filter to valid roles and sanitize
  return processed
    .filter(m => ['user', 'assistant', 'system'].includes(m.role))
    .map(m => ({
      role: m.role,
      content: sanitizeMessageContent(m.content)
    }));
}
```

### 2.4 Final API Payload

**File**: `frontend/src/handlers/promptHandler.ts`

```typescript
const payload = {
  api_config: {
    provider: 'KoboldCPP',
    url: 'http://localhost:5001',
    apiKey: '...',
    templateId: 'mistral',
    generation_settings: {
      max_length: 220,
      temperature: 1.05,
      top_p: 0.92,
      // ... other params
    }
  },
  generation_params: {
    prompt: formattedChatHistory,      // Output of formatChatHistory()
    memory: memoryContext,             // Output of createMemoryContext()
    stop_sequence: ['[INST]', 'User:', 'Elara:'],
    chat_session_uuid: 'uuid-here',
    character_data: {
      spec: 'chara_card_v2',
      data: {
        name: 'Elara',
        description: '...',
        personality: '...',
        // NOTE: character_book (lore) is NOT included
      }
    },
    chat_history: contextMessages      // Array of {role, content}
  }
};
```

## 3. Backend Processing

### 3.1 Generation Endpoint

**File**: `backend/main.py`

```python
@app.post("/api/generate")
async def generate(request: Request):
    request_data = await request.json()
    return StreamingResponse(
        api_handler.stream_generate(request_data),
        media_type="text/event-stream"
    )
```

### 3.2 Lore Integration

**File**: `backend/lore_handler.py`

Lore entries are keyword-triggered content injected into the memory context.

#### Lore Entry Structure

```python
{
    'content': 'The Crystal of Ages grants immortality to its bearer...',
    'keys': ['crystal', 'immortality', 'ages'],
    'secondary_keys': ['gem', 'eternal'],
    'enabled': True,
    'position': 0,  # Where to insert (see positions below)
    'insertion_order': 100,  # Priority (lower = earlier)
    'case_sensitive': False,
    'name': 'Crystal of Ages',
    'has_image': True,
    'image_uuid': 'uuid-here'
}
```

#### Lore Positions

| Position | Name | Description |
|----------|------|-------------|
| 0 | `before_char` | Before character description |
| 1 | `after_char` | After character description |
| 2 | `an_top` | Author's Note at top of memory |
| 3 | `an_bottom` | Author's Note at bottom |
| 4 | `at_depth` | At specific depth (not implemented) |
| 5 | `before_example` | Before example messages |
| 6 | `after_example` | After example messages |

#### Keyword Matching

```python
def match_lore_entries(lore_entries, text):
    """Match lore entries against chat history text."""
    matched = []

    # Sort by insertion_order (priority)
    sorted_entries = sorted(lore_entries, key=lambda e: e['insertion_order'])

    for entry in sorted_entries:
        if not entry['enabled']:
            continue

        for key in entry['keys']:
            # Case-insensitive search
            if key.lower() in text.lower():
                matched.append(entry)
                break  # One match per entry

    return matched
```

#### Memory Reconstruction with Lore

```python
def integrate_lore_into_prompt(character_data, matched_entries):
    """Rebuild memory with lore entries at correct positions."""

    # Group entries by position
    by_position = {i: [] for i in range(7)}
    for entry in matched_entries:
        by_position[entry['position']].append(entry['content'])

    # Build memory in order:
    memory_parts = []

    # 1. System prompt
    memory_parts.append(character_data['system_prompt'])

    # 2. Author's Note (top)
    if by_position[2]:  # an_top
        memory_parts.append(f"[Author's Note: {' '.join(by_position[2])}]")

    # 3. Before character description
    memory_parts.extend(by_position[0])  # before_char

    # 4. Character description
    memory_parts.append(f"Persona: {character_data['description']}")

    # 5. After character description
    memory_parts.extend(by_position[1])  # after_char

    # 6. Personality
    memory_parts.append(f"Personality: {character_data['personality']}")

    # 7. Scenario
    memory_parts.append(f"Scenario: {character_data['scenario']}")

    # 8. Before examples
    memory_parts.extend(by_position[5])  # before_example

    # 9. Example messages
    memory_parts.append(character_data['mes_example'])

    # 10. After examples
    memory_parts.extend(by_position[6])  # after_example

    # 11. Author's Note (bottom)
    if by_position[3]:  # an_bottom
        memory_parts.append(f"[Author's Note: {' '.join(by_position[3])}]")

    return '\n'.join(memory_parts)
```

### 3.3 API Provider Formatting

**File**: `backend/api_provider_adapters.py`

Each provider adapter formats the final request:

#### KoboldCPP Format

```python
class KoboldCppAdapter(ApiProviderAdapter):
    def prepare_request_data(self, prompt, memory, stop_sequence, settings):
        return {
            "prompt": f"{memory}\n{prompt}",
            "max_length": settings.get('max_length', 220),
            "temperature": settings.get('temperature', 1.0),
            "top_p": settings.get('top_p', 0.9),
            "stop_sequence": stop_sequence,
            "stream": True
        }

    def get_endpoint_url(self, base_url):
        return f"{base_url}/api/extra/generate/stream"
```

#### OpenAI/OpenRouter Format

```python
class OpenAIAdapter(ApiProviderAdapter):
    def prepare_request_data(self, prompt, memory, stop_sequence, settings):
        # Convert to messages array format
        messages = [
            {"role": "system", "content": memory}
        ]
        # Parse prompt into user/assistant turns
        # ... conversion logic ...

        return {
            "model": settings.get('model', 'gpt-4'),
            "messages": messages,
            "max_tokens": settings.get('max_length', 220),
            "temperature": settings.get('temperature', 1.0),
            "stream": True,
            "stop": stop_sequence
        }

    def get_endpoint_url(self, base_url):
        return f"{base_url}/v1/chat/completions"
```

## 4. Complete Example

### User sends: "Tell me about the crystal"

#### Step 1: Frontend builds context

```javascript
// Messages in state
messages = [
  { role: 'user', content: 'Hello Elara' },
  { role: 'assistant', content: 'Welcome, seeker...' },
  { role: 'user', content: 'Tell me about the crystal' }  // NEW
]

// Build context (max 20 messages)
contextMessages = [
  { role: 'user', content: 'Hello Elara' },
  { role: 'assistant', content: 'Welcome, seeker...' },
  { role: 'user', content: 'Tell me about the crystal' }
]
```

#### Step 2: Frontend formats with template

```javascript
// Memory context (Mistral format)
memory = `[INST]You are Elara, a wise elven sage.

Persona: An ancient elf with silver hair...
Personality: Wise, patient, mysterious
[Scenario: The user seeks answers][/INST]
`

// Chat history (Mistral format)
prompt = `[INST]Hello Elara[/INST]
Elara: Welcome, seeker...</s>
[INST]Tell me about the crystal[/INST]
`
```

#### Step 3: Backend matches lore

```python
# Lore entry triggers on "crystal"
matched_lore = [{
    'content': 'The Crystal of Ages grants immortality...',
    'position': 1,  # after_char
    'keys': ['crystal']
}]

# Rebuilt memory with lore
enhanced_memory = `[INST]You are Elara, a wise elven sage.

Persona: An ancient elf with silver hair...
The Crystal of Ages grants immortality...
Personality: Wise, patient, mysterious
[Scenario: The user seeks answers][/INST]
`
```

#### Step 4: Provider formats final request

**KoboldCPP**:
```json
{
  "prompt": "[INST]You are Elara...\n\n[INST]Hello Elara[/INST]\nElara: Welcome...</s>\n[INST]Tell me about the crystal[/INST]\n",
  "max_length": 220,
  "temperature": 1.05,
  "stop_sequence": ["[INST]", "User:", "Elara:"],
  "stream": true
}
```

**OpenAI**:
```json
{
  "model": "gpt-4",
  "messages": [
    {"role": "system", "content": "You are Elara..."},
    {"role": "user", "content": "Hello Elara"},
    {"role": "assistant", "content": "Welcome, seeker..."},
    {"role": "user", "content": "Tell me about the crystal"}
  ],
  "max_tokens": 220,
  "temperature": 1.05,
  "stream": true
}
```

## 5. World Cards Integration

For World Cards (dynamic environments), additional context is injected:

### World State Context

```python
# Added to memory when in World Cards mode
world_context = {
    'current_location': 'Enchanted Forest - Clearing',
    'location_description': 'A sunlit clearing with ancient oaks...',
    'npcs_present': ['Elara', 'Forest Spirit'],
    'available_exits': ['north', 'east', 'path_to_tower'],
    'active_events': ['mysterious_fog'],
    'player_inventory': ['map', 'torch']
}
```

### World-Aware Memory

```
[INST]You are running a World Cards session.

Current Location: Enchanted Forest - Clearing
Description: A sunlit clearing with ancient oaks...

NPCs Present:
- Elara (wise elven sage)
- Forest Spirit (mysterious entity)

Available Directions: north, east, path_to_tower

Active Events:
- Mysterious fog is rolling in from the east

Player has: map, torch

Respond as the world narrator and any NPCs the player interacts with.[/INST]
```

## 6. Key Files Reference

| File | Purpose |
|------|---------|
| `frontend/src/handlers/promptHandler.ts` | Variable substitution, template application, prompt formatting |
| `frontend/src/utils/contextBuilder.ts` | Context message building, filtering, variations |
| `frontend/src/services/templateService.ts` | Template loading and caching |
| `frontend/src/config/templates.json` | Built-in template definitions |
| `backend/main.py` | `/api/generate` endpoint |
| `backend/api_handler.py` | Stream generation, lore orchestration |
| `backend/lore_handler.py` | Lore extraction, matching, integration |
| `backend/api_provider_adapters.py` | Provider-specific formatting |
| `backend/template_handler.py` | Backend template management |

## 7. Design Principles

### Template-Driven Formatting
All message formatting is driven by templates, not hardcoded. This allows supporting any LLM with the right template without code changes.

### Frontend/Backend Separation
- **Frontend**: Owns template application and initial formatting
- **Backend**: Owns lore matching and provider-specific adaptation
- Clean boundary: Backend receives formatted prompt but can enhance it

### Lore as Dynamic Enhancement
Lore is not included in the initial payload. Instead:
1. Backend loads lore from database
2. Matches keywords against conversation
3. Dynamically injects relevant lore
4. Preserves prompt structure

### Context Window Management
- Hard limit: 20 messages (configurable)
- Uses `slice(-maxMessages)` to keep most recent
- Token limits enforced by provider APIs
- No explicit token counting (relies on provider limits)
