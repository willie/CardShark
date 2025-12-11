# CardShark Architecture

## System Overview

CardShark is a full-stack application with a React/TypeScript frontend and Python FastAPI backend. It enables interactive AI chat experiences through character-driven conversations with metadata embedded in PNG files.

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (React)                        │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐           │
│  │  Views   │ │Components│ │ Contexts │ │  Hooks   │           │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘           │
│       └────────────┴────────────┴────────────┘                  │
│                          │                                      │
│              ┌───────────┴───────────┐                         │
│              │    API Services       │                         │
│              │  (apiService, etc.)   │                         │
│              └───────────┬───────────┘                         │
└──────────────────────────┼──────────────────────────────────────┘
                           │ HTTP/SSE (ports 6969 → 9696)
┌──────────────────────────┼──────────────────────────────────────┐
│                          ▼                                      │
│  ┌───────────────────────────────────────────────────────┐     │
│  │              FastAPI Router Layer                      │     │
│  │   character_endpoints │ chat_endpoints │ world_endpoints│    │
│  └───────────────────────┬───────────────────────────────┘     │
│                          │                                      │
│  ┌───────────────────────┴───────────────────────────────┐     │
│  │              Service Layer                             │     │
│  │  CharacterService │ ChatService │ WorldStateHandler    │     │
│  └───────────────────────┬───────────────────────────────┘     │
│                          │                                      │
│  ┌───────────────────────┴───────────────────────────────┐     │
│  │         Data Layer (SQLAlchemy + File System)         │     │
│  │    SQLite DB │ PNG Files │ JSON Config │ Uploads      │     │
│  └───────────────────────────────────────────────────────┘     │
│                         Backend (FastAPI)                       │
└─────────────────────────────────────────────────────────────────┘
                           │
                           ▼ HTTP (streaming)
┌─────────────────────────────────────────────────────────────────┐
│                    External LLM Providers                       │
│     OpenAI │ Claude │ KoboldCPP │ OpenRouter │ Featherless     │
└─────────────────────────────────────────────────────────────────┘
```

## Backend Architecture

### FastAPI Application Structure

**Entry Point**: `backend/main.py`

The application initializes with a lifespan context manager that handles:
- Database initialization via `init_db()`
- Character directory synchronization via `CharacterSyncService`
- User profile synchronization via `UserProfileService`
- Handler initialization (PNG, settings, templates, backgrounds)

### Router Organization

All feature areas are modularized into separate router files:

| Router File | Prefix | Purpose |
|-------------|--------|---------|
| `character_endpoints.py` | `/api/characters` | Character CRUD, metadata, import |
| `chat_endpoints.py` | `/api/chat` | Session management, messages |
| `world_endpoints.py` | `/api/world-cards` | World state, locations, events |
| `settings_endpoints.py` | `/api/settings` | Application configuration |
| `template_endpoints.py` | `/api/templates` | Prompt template management |
| `lore_endpoints.py` | `/api/lore` | Lore entries and books |
| `room_endpoints.py` | `/api/rooms` | Chat room management |
| `background_endpoints.py` | `/api/backgrounds` | Background images |
| `content_filter_endpoints.py` | `/api/content-filters` | Content moderation |
| `user_endpoints.py` | `/api/users` | User profile management |

**Direct endpoints in main.py**:
- `POST /api/generate` - Streaming LLM response
- `POST /api/generate-greeting` - Character greeting generation
- `POST /api/upload-image` - Rich text editor images
- `GET /api/uploads/{filename}` - Serve uploaded files

### Database Schema

**SQLite with SQLAlchemy ORM** (`backend/sql_models.py`)

```
┌─────────────────┐       ┌─────────────────┐
│   Character     │       │   ChatSession   │
├─────────────────┤       ├─────────────────┤
│ character_uuid  │◄──────│ character_uuid  │
│ name            │       │ chat_session_uuid│
│ description     │       │ user_uuid       │──┐
│ personality     │       │ title           │  │
│ scenario        │       │ message_count   │  │
│ first_mes       │       │ is_archived     │  │
│ png_file_path   │       └────────┬────────┘  │
│ tags            │                │           │
│ is_incomplete   │                │           │
└────────┬────────┘                │           │
         │                         ▼           │
         │               ┌─────────────────┐   │
         │               │   ChatMessage   │   │
         │               ├─────────────────┤   │
         │               │ message_id      │   │
         │               │ chat_session_uuid│  │
         │               │ role            │   │
         │               │ content         │   │
         │               │ status          │   │
         │               │ reasoning_content│  │
         │               └─────────────────┘   │
         │                                     │
         ▼                                     ▼
┌─────────────────┐                 ┌─────────────────┐
│    LoreBook     │                 │   UserProfile   │
├─────────────────┤                 ├─────────────────┤
│ lore_book_id    │                 │ user_uuid       │
│ character_uuid  │                 │ username        │
│ name            │                 │ email           │
└────────┬────────┘                 └─────────────────┘
         │
         ▼
┌─────────────────┐
│   LoreEntry     │
├─────────────────┤
│ lore_entry_id   │
│ lore_book_id    │
│ keys            │
│ secondary_keys  │
│ content         │
│ insertion_order │
└─────────────────┘
```

**World Tables**:
- `World` - Top-level world container
- `Room` - Rooms with grid coordinates (x, y)
- `NPCInRoom` - Links characters to rooms as NPCs

### Service Layer

**Location**: `backend/services/`

| Service | Purpose |
|---------|---------|
| `CharacterService` | Character CRUD, PNG metadata, directory sync |
| `CharacterSyncService` | Startup synchronization of character directories |
| `ChatService` | Chat session/message CRUD operations |
| `UserProfileService` | User management and sync |
| `CharacterDeduplicationService` | Prevents duplicate imports |

### Handler Layer

| Handler | Purpose |
|---------|---------|
| `ApiHandler` | Central LLM API coordination |
| `PngMetadataHandler` | PNG EXIF metadata read/write |
| `TemplateHandler` | Prompt template management |
| `BackgroundHandler` | Background image metadata |
| `LoreHandler` | Lore entry processing and injection |
| `WorldStateHandler` | World JSON state management |
| `ContentFilterManager` | Word substitution and moderation |

### API Provider Integration

**Files**: `api_handler.py`, `api_provider_adapters.py`

The adapter pattern abstracts LLM provider differences:

```
ApiHandler
    │
    ▼
ApiProviderAdapter (base class)
    │
    ├── KoboldCppAdapter
    ├── OpenAIAdapter
    ├── ClaudeAdapter
    ├── OpenRouterAdapter
    └── FeatherlessAdapter
```

Each adapter implements:
- `get_endpoint_url()` - Provider-specific URL construction
- `prepare_headers()` - Authentication headers
- `prepare_request_data()` - Request payload formatting
- `parse_streaming_response()` - SSE response parsing
- `stream_generate()` - Streaming request handling

### PNG Metadata System

Characters are stored as PNG files with embedded JSON metadata:

```
PNG File
    │
    ├── Image Data (visual)
    │
    └── Metadata Chunks
        └── "Character/data" chunk
            └── Base64-encoded JSON
                └── CharacterCard v2 spec
                    ├── name
                    ├── description
                    ├── personality
                    ├── scenario
                    ├── first_mes
                    ├── mes_example
                    ├── character_uuid
                    └── extensions (lore, combat, etc.)
```

**PngMetadataHandler** handles:
- Reading metadata from PNG chunks
- Base64 decoding with fallbacks (standard, URL-safe, raw JSON)
- Encoding validation (UTF-8, latin-1)
- Writing metadata back to PNG files

## Frontend Architecture

### Application Structure

**Entry**: `frontend/src/main.tsx` → `App.tsx`

```tsx
<App>
  <Toaster />                    // Toast notifications (sonner)
  <ApiErrorBoundary>             // Error boundary
    <ResilientApiProvider>       // Retry logic wrapper
      <AppRoutes />              // React Router routes
    </ResilientApiProvider>
  </ApiErrorBoundary>
</App>
```

### Context Providers

State management uses React Context (no external state libraries):

| Context | Purpose | Key State |
|---------|---------|-----------|
| `ChatContext` | Chat state management | `messages`, `isGenerating`, `currentChatId` |
| `APIConfigContext` | API configuration | `apiConfig`, `activeApiId`, `allAPIConfigs` |
| `CharacterContext` | Selected character | `characterData`, `imageUrl`, `isLoading` |
| `SettingsContext` | Global settings | `settings`, `updateSettings()` |
| `WorldStateContext` | World simulation | `worldState`, `move()`, `pendingEvent` |
| `TemplateContext` | Prompt templates | Template CRUD operations |
| `ImageHandlerContext` | Image uploads | Upload handling |
| `ComparisonContext` | Character comparison | Comparison state |

### Custom Hooks

| Hook | Purpose |
|------|---------|
| `useChatMessages` | Message state with auto-save |
| `useContentFilter` | Client-side content filtering |
| `useApiConnection` | Connection testing |
| `useCharacterUuid` | Current character tracking |
| `useChatContinuation` | Resume generation logic |
| `useWorldSession` | World session management |
| `useStreamProcessor` | Streaming response processing |

### Frontend Services

| Service | Purpose |
|---------|---------|
| `ApiService` | Generic HTTP client wrapper |
| `ResilientApiService` | Retry logic with exponential backoff |
| `ChatStorage` | Chat persistence and auto-save |
| `ContentFilterClient` | Fetches filter rules from backend |
| `WorldDataService` | World data caching |

### Component Organization

```
frontend/src/
├── components/          # Reusable UI components
│   ├── ChatView.tsx     # Main chat interface
│   ├── CharacterGallery.tsx
│   ├── WorldMap.tsx
│   ├── APISettingsView.tsx
│   └── ...
├── views/               # Page-level components
│   ├── WorldCardsView.tsx
│   ├── WorldView.tsx
│   └── ...
├── contexts/            # React Context providers
├── hooks/               # Custom React hooks
├── api/                 # API client modules
├── services/            # Business logic services
├── types/               # TypeScript definitions
└── utils/               # Utility functions
```

## Data Flow Patterns

### Chat Message Flow

```
User types message
       │
       ▼
ChatContext.addMessage()
       │
       ▼
ChatStorage.saveMessage() ──► SQLite (via API)
       │
       ▼
fetch('/api/generate', { stream: true })
       │
       ▼
ApiHandler.stream_generate()
       │
       ▼
ApiProviderAdapter.stream_generate()
       │
       ▼
LLM Provider (OpenAI, Claude, etc.)
       │
       ▼ (SSE streaming)
Response chunks
       │
       ▼
useStreamProcessor() parses SSE
       │
       ▼
extractContentFromText()
       │
       ▼
ChatContext.updateMessage()
       │
       ▼
ChatStorage.saveMessage() ──► SQLite
       │
       ▼
UI renders updated message
```

### Character Loading Flow

```
User selects character
       │
       ▼
CharacterContext.loadCharacter(uuid)
       │
       ▼
fetch('/api/characters/{uuid}')
       │
       ▼
CharacterService.get_character_by_uuid()
       │
       ▼
Database query (sql_models.Character)
       │
       ├──► PNG file path resolved
       │
       ▼
Return CharacterCard JSON
       │
       ▼
CharacterContext updated
       │
       ▼
UI renders character info + avatar
```

### Streaming Response Handling

**Frontend** (`streamUtils.ts`):

```typescript
createKoboldStreamWrapper(stream, abortSignal)
    │
    ├── Idle timeout detection (8 seconds)
    │
    ├── Completion signal detection:
    │   ├── "finish_reason":"stop"
    │   ├── "finish_reason":"eos_token"
    │   ├── "stopped_max":true
    │   └── "stopped_word":true
    │
    └── Yields decoded content chunks
```

**Backend** (`api_provider_adapters.py`):

```python
async def stream_generate():
    response = requests.post(url, stream=True)
    for line in response.iter_lines():
        if line.startswith(b'data: '):
            data = json.loads(line[6:])
            yield format_sse_chunk(data)
    yield b'data: [DONE]\n\n'
```

## Key Integration Points

### Frontend ↔ Backend API Contracts

**Chat Endpoints**:
```
POST /api/create-new-chat
  Request: { character_id?: string }
  Response: { chat_session_uuid, character_uuid?, created_at }

POST /api/chat/{sessionId}/messages
  Request: { role, content, status? }
  Response: { message_id, created_at }

GET /api/chat/{sessionId}/messages
  Response: [{ message_id, role, content, timestamp }]
```

**Generation Endpoint** (streaming):
```
POST /api/generate
  Request: {
    api_config: { api_type, api_url, api_key, model },
    generation_params: { max_tokens, temperature, ... },
    prompt: string,
    memory?: string,
    character_data?: CharacterCard
  }
  Response: SSE stream of tokens
```

**Character Endpoints**:
```
GET /api/characters
  Response: [{ character_uuid, name, png_file_path, ... }]

GET /api/character/{uuid}
  Response: CharacterCard

POST /api/upload-character
  Request: FormData with PNG file
  Response: { character_uuid, name, ... }
```

### Dependency Injection Pattern

Backend uses FastAPI's `Depends()`:

```python
# dependencies.py
def get_character_service() -> CharacterService:
    return character_service_instance

def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# endpoint usage
@router.get("/characters/{uuid}")
async def get_character(
    uuid: str,
    service: CharacterService = Depends(get_character_service),
    db: Session = Depends(get_db)
):
    return service.get_character_by_uuid(db, uuid)
```

### Error Handling

**Backend** (`errors.py`, `error_handlers.py`):
- `CardSharkException` - Base exception
- `ValidationException` - Input validation errors
- `NotFoundException` - Resource not found
- `APIException` - External API errors
- Global exception handler returns standardized `ErrorResponse`

**Frontend**:
- `ApiErrorBoundary` wraps application
- `ResilientApiProvider` implements retry logic
- Toast notifications via `sonner` library

## File System Structure

```
CardShark/
├── backend/
│   ├── main.py              # FastAPI entry point
│   ├── *_endpoints.py       # Route handlers
│   ├── *_handler.py         # Business logic
│   ├── services/            # Service layer
│   ├── models/              # Pydantic models
│   ├── sql_models.py        # SQLAlchemy ORM
│   └── schemas.py           # API schemas
│
├── frontend/
│   ├── src/
│   │   ├── App.tsx          # React entry
│   │   ├── components/      # UI components
│   │   ├── views/           # Page components
│   │   ├── contexts/        # State providers
│   │   ├── hooks/           # Custom hooks
│   │   ├── api/             # API clients
│   │   ├── services/        # Business services
│   │   └── types/           # TypeScript types
│   └── package.json
│
├── characters/              # Character PNG files
├── worlds/                  # World state JSON files
├── templates/               # Prompt templates
├── backgrounds/             # Background images
├── users/                   # User profile PNGs
├── uploads/                 # User uploads
├── settings.json            # Global config
└── cardshark.sqlite         # SQLite database
```

## Chat Modes

### Assistant Mode
- No character context required
- Direct API communication
- Minimal payload: user message + system prompt + API config
- `chat_session_uuid` tracks session without `character_uuid`

### Character Mode
- Full character persona active
- Rich context: description, personality, scenario, lore
- `chat_session_uuid` linked to `character_uuid`
- Character-specific prompt templates applied
- Lore entries injected based on keyword triggers

## Performance Considerations

### Backend
- Async/await for all I/O operations
- Connection pooling for database
- Streaming responses to avoid memory buildup
- Debounced auto-save for settings

### Frontend
- React Context avoids prop drilling
- Debounced message saves prevent excessive API calls
- Streaming display for real-time UX
- Lazy loading for character gallery
- Memoization for expensive computations
