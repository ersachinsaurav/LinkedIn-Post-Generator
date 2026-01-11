# Architecture Overview

> **LinkedIn Post Generator** — AI powered LinkedIn content creation platform with multi-provider support, intelligent image recommendations, and carousel generation.

*Author: [Sachin Saurav](https://sachinsaurav.dev)*

---

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [System Design Principles](#system-design-principles)
3. [Frontend Architecture](#frontend-architecture)
4. [Backend Architecture](#backend-architecture)
5. [Provider System](#provider-system)
6. [Three-Phase Generation Pipeline](#three-phase-generation-pipeline)
7. [Ollama 3-Step Pipeline](#ollama-3-step-pipeline)
8. [Session Management](#session-management)
9. [Image Generation Flow](#image-generation-flow)
10. [Post Card & Carousel Builder](#post-card--carousel-builder)
11. [Prompt Engineering System](#prompt-engineering-system)
12. [Data Flow Diagrams](#data-flow-diagrams)
13. [Error Handling Strategy](#error-handling-strategy)
14. [Logging & Observability](#logging--observability)
15. [Configuration Management](#configuration-management)
16. [Performance Considerations](#performance-considerations)

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         FRONTEND LAYER                                          │
│                    React 18 + TypeScript + Vite                                 │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │  Components                                                              │   │
│  │  ┌─────────────┐ ┌──────────────────┐ ┌─────────────────────────────────┐│   │
│  │  │ InputForm   │ │ LinkedInPreview  │ │ ImagePreview                    ││   │
│  │  │ - Idea      │ │ - Editable text  │ │ - Gallery                       ││   │
│  │  │ - Tone      │ │ - Undo/Redo      │ │ - Post Cards                    ││   │
│  │  │ - Audience  │ │ - Unicode format │ │ - AI Images                     ││   │
│  │  │ - Model     │ │ - Hashtag editor │ │ - PDF Download                  ││   │
│  │  └─────────────┘ └──────────────────┘ └─────────────────────────────────┘│   │
│  │  ┌───────────────────────┐ ┌────────────────────────────────────────────┐│   │
│  │  │ RecommendationSection │ │ PostcardCreator                            ││   │
│  │  │ - AI suggestions      │ │ - Manual postcard generation               ││   │
│  │  │ - Image type picker   │ │ - Theme selection                          ││   │
│  │  └───────────────────────┘ └────────────────────────────────────────────┘│   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│                                                                                 │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │  Hooks & State                                                           │   │
│  │  ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────────────┐  │   │
│  │  │ useGenerateText  │ │ useGenerateImages│ │ useGeneratePostCard      │  │   │
│  │  │ TanStack Query   │ │ TanStack Query   │ │ TanStack Query           │  │   │
│  │  └──────────────────┘ └──────────────────┘ └──────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │  lib/api.ts: Centralized API client with error handling                  │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────┬────────────────────────────────────────────┘
                                     │ HTTP/REST (JSON)
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                          BACKEND LAYER                                          │
│                     FastAPI + Python 3.11+                                      │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │  API Routes (FastAPI Routers)                                            │   │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐ ┌────────────┐ │   │
│  │  │ routes_text.py │ │routes_image.py │ │routes_health.py│ │routes_     │ │   │
│  │  │ /generate-text │ │/generate-images│ │    /health     │ │session.py  │ │   │
│  │  │                │ │/generate-post- │ │    /models     │ │ /session   │ │   │
│  │  │                │ │    card        │ │                │ │ /usage     │ │   │
│  │  └────────────────┘ └────────────────┘ └────────────────┘ └────────────┘ │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │  Providers (Abstract Base + Implementations)                             │   │
│  │  ┌────────────────────────────────────────────────────────────────────┐  │   │
│  │  │ TextModelProvider (ABC)          │ ImageModelProvider (ABC)        │  │   │
│  │  │ ├─ BedrockTextProvider           │ ├─ NovaCanvasProvider           │  │   │
│  │  │ │   (Claude Opus/Sonnet/Haiku)   │ │   (Amazon Nova Canvas)        │  │   │
│  │  │ └─ OllamaTextProvider            │ ├─ TitanImageProvider           │  │   │
│  │  │     (Qwen/Mistral/Llama)         │ │   (Amazon Titan Image)        │  │   │
│  │  │     [3-Step Pipeline]            │ └─ SDXLWebUIProvider            │  │   │
│  │  └────────────────────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────────────────────┐   │
│  │  Services                                                                │   │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────────────────────┐│   │
│  │  │SessionManager  │ │ ImageProcessor │ │ PostCardBuilder                ││   │
│  │  │(In-memory,     │ │ (PIL-based     │ │ (Pure code typography)         ││   │
│  │  │ Redis-ready)   │ │  processing)   │ │                                ││   │
│  │  └────────────────┘ └────────────────┘ └────────────────────────────────┘│   │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────────────────────┐│   │
│  │  │CarouselBuilder │ │PromptLogger    │ │ UsageLogger                    ││   │
│  │  │(Multi-slide    │ │(Audit trail    │ │ (Cost tracking)                ││   │
│  │  │ PDF export)    │ │ for prompts)   │ │                                ││   │
│  │  └────────────────┘ └────────────────┘ └────────────────────────────────┘│   │
│  └──────────────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────┬────────────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         AI PROVIDERS                                            │
│  ┌───────────────────┐  ┌───────────────────┐  ┌─────────────────────────────┐  │
│  │   AWS Bedrock     │  │     Ollama        │  │      SDXL WebUI             │  │
│  │  ┌─────────────┐  │  │  ┌─────────────┐  │  │  ┌─────────────────────┐    │  │
│  │  │Claude Opus  │  │  │  │ Qwen 2.5:7B │  │  │  │ Stable Diffusion XL │    │  │
│  │  │Claude Sonnet│  │  │  │ Mistral:7B  │  │  │  │ (Automatic1111)     │    │  │
│  │  │Claude Haiku │  │  │  │ Llama3:8B   │  │  │  │                     │    │  │
│  │  └─────────────┘  │  │  └─────────────┘  │  │  └─────────────────────┘    │  │
│  │  ┌─────────────┐  │  │                   │  │                             │  │
│  │  │Nova Canvas  │  │  │   3-Step Pipeline │  │         Local, Free         │  │
│  │  │Titan Image  │  │  │                   │  │                             │  │
│  │  └─────────────┘  │  │                   │  │                             │  │
│  │    Pay-per-use    │  │    Local, Free    │  │                             │  │
│  └───────────────────┘  └───────────────────┘  └─────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## System Design Principles

### 1. Provider Abstraction
The system uses abstract base classes (`TextModelProvider`, `ImageModelProvider`) to ensure provider-agnostic code. New providers can be added without modifying core logic.

```python
class TextModelProvider(ABC):
    @abstractmethod
    async def generate(self, request: TextGenerationRequest, ...) -> TextGenerationResponse:
        """Generate LinkedIn post text."""
        pass

    @abstractmethod
    async def generate_image_prompts(self, request: ImagePromptGenerationRequest, ...) -> ImagePromptGenerationResponse:
        """Generate image prompts grounded in post text."""
        pass
```

### 2. Single-Phase Response
Text generation returns **everything in one call**:
- Post text with Unicode formatting
- Short summary for post cards
- Hashtags (separate from body)
- Image recommendation (AI suggests best image type)
- Image prompts (if `generate_images=True`)
- Infographic text structure (pre-extracted for rendering)

### 3. Session-Based State
Each generation session maintains state across requests using `SessionManager`. This enables:
- Multi-step workflows (text → image → carousel)
- State persistence for image regeneration
- Reduced payload sizes (context stored server-side)

### 4. Zero-AI Post Cards
Post cards are generated using pure Python/PIL code—**no AI cost**. This provides instant typography cards for text-focused content.

---

## Frontend Architecture

### Component Hierarchy

```
App.tsx
├── Header (theme toggle, GitHub link)
├── TabLayout
│   ├── AI → Generate
│   │   ├── InputForm
│   │   │   ├── IdeaInput
│   │   │   ├── ToneSelector
│   │   │   ├── AudienceMultiSelect
│   │   │   ├── ModelSelector (Text + Image)
│   │   │   └── GenerationToggles
│   │   └── LinkedInPreview
│   │       ├── PostTextEditor (with undo/redo)
│   │       ├── HashtagEditor
│   │       ├── RecommendationSection
│   │       └── ImagePreview
│   └── Manual → Postcard
│       └── PostcardCreator
└── Footer
```

### State Management

The app uses React's built-in state with TanStack Query for server state:

```typescript
// Local UI State
const [idea, setIdea] = useState('');
const [textData, setTextData] = useState<TextGenerationResponse | null>(null);

// Server State (TanStack Query)
const textMutation = useGenerateText();  // POST /generate-text
const imageMutation = useGenerateImages();  // POST /generate-images
const postCardMutation = useGeneratePostCard();  // POST /generate-post-card
```

### Key Design Patterns

1. **Mutual Exclusivity**: Only one image mode can be active (Postcard OR AI Image OR Carousel)
2. **Auto-Generation**: After text generation, images are automatically generated based on selected mode
3. **Inline Editing**: LinkedIn preview supports live text editing with undo/redo
4. **Optimistic Updates**: UI updates immediately while mutations run

---

## Backend Architecture

### Module Structure

```
backend/
├── main.py                     # FastAPI app entry point
├── config.py                   # Pydantic settings from .env
├── api/
│   ├── routes.py               # Combined router
│   ├── routes_text.py          # Text generation endpoints
│   ├── routes_image.py         # Image generation endpoints
│   ├── routes_health.py        # Health & utility endpoints
│   ├── routes_session.py       # Session management
│   ├── provider_factory.py     # Provider instantiation
│   └── schemas.py              # Pydantic request/response models
├── providers/
│   ├── base.py                 # Abstract base classes
│   ├── bedrock_text.py         # AWS Bedrock Claude
│   ├── ollama_text.py          # Ollama (3-step pipeline)
│   ├── nova_image.py           # Amazon Nova Canvas
│   ├── titan_image.py          # Amazon Titan Image
│   └── sdxl_image.py           # SDXL WebUI
├── services/
│   ├── session_manager.py      # In-memory session storage
│   ├── image_processor.py      # Image post-processing
│   ├── post_card_builder.py    # Typography card generator
│   ├── carousel_builder.py     # Multi-slide carousel
│   ├── infographic_renderer.py # Text overlay renderer
│   ├── prompt_logger.py        # Prompt audit logging
│   └── usage_logger.py         # Cost tracking
├── prompts/
│   ├── linkedin_text.py        # Bedrock prompts
│   ├── ollama_linkedin_text.py # Ollama prompts
│   ├── pipeline_prompts.py     # 3-step pipeline prompts
│   └── image_gen/              # Modular image prompt system
└── utils/
    └── constants.py            # Enums, defaults, branding
```

### Request Flow

```
                    ┌─────────────────┐
                    │   HTTP Request  │
                    └────────┬────────┘
                             ▼
┌──────────────────────────────────────────────────────────────┐
│                    FastAPI Middleware                        │
│  - CORS handling                                             │
│  - Request validation (Pydantic schemas)                     │
│  - Global exception handlers                                 │
└────────────────────────────┬─────────────────────────────────┘
                             ▼
┌──────────────────────────────────────────────────────────────┐
│                    Route Handler                             │
│  1. Get provider via provider_factory                        │
│  2. Build generation request                                 │
│  3. Log prompt (prompt_logger)                               │
│  4. Call provider.generate()                                 │
│  5. Update session (session_manager)                         │
│  6. Log usage (usage_logger)                                 │
│  7. Return response schema                                   │
└────────────────────────────┬─────────────────────────────────┘
                             ▼
┌──────────────────────────────────────────────────────────────┐
│                    Provider Layer                            │
│  - API authentication                                        │
│  - Request formatting for specific model                     │
│  - Response parsing to standard format                       │
│  - Retry logic and error handling                            │
└──────────────────────────────────────────────────────────────┘
```

---

## Provider System

### Text Providers

| Provider | Models | Use Case | Notes |
|----------|--------|----------|-------|
| **Bedrock** | Claude Opus, Sonnet, Haiku | Best quality, cloud | Pay-per-use, complex prompts |
| **Ollama** | Qwen 2.5:7B, Mistral:7B, Llama3:8B | Local, free | Uses 3-step pipeline |

### Image Providers

| Provider | Models | Use Case | Notes |
|----------|--------|----------|-------|
| **SDXL** | sdxl | Local, free | High quality, recommended |
| **Nova** | nova-canvas | Cloud | Amazon Nova Canvas |
| **Titan** | titan-image-generator-v2 | Cloud | Amazon Titan |

### Provider Factory Pattern

```python
# provider_factory.py
def get_text_provider(provider_name: str) -> TextModelProvider:
    providers = {
        "bedrock": BedrockTextProvider,
        "ollama": OllamaTextProvider,
    }
    return providers[provider_name]()

def get_image_provider(provider_name: str) -> ImageModelProvider:
    providers = {
        "nova": NovaCanvasProvider,
        "titan": TitanImageProvider,
        "sdxl": SDXLWebUIProvider,
    }
    return providers[provider_name]()
```

---

## Three-Phase Generation Pipeline

The system uses a three-phase approach for content generation:

### Phase 1: Text Generation

```
Input: idea, tone, audience, post_length, cta_style
Output: post_text, short_post, hashtags, image_recommendation
```

- Generates LinkedIn-ready text with Unicode formatting
- Creates punchy summary for post cards
- Provides AI recommendation for best image type
- Extracts infographic text structure (if applicable)

### Phase 2: Image Prompt Generation

```
Input: post_text, tone, audience
Output: image_prompts[], image_fingerprint
```

- Prompts grounded in actual post content
- Fingerprint ensures visual consistency
- Footer-aware composition notes

### Phase 3: Image Generation

```
Input: image_prompts, image_fingerprint, image_model
Output: images[], pdf_base64 (for carousels)
```

- Actual image generation via AI provider
- Post-processing (resizing, branding)
- PDF assembly for carousels

---

## Ollama 3-Step Pipeline

For 7B/8B local models (Qwen, Mistral, Llama), a specialized 3-step pipeline achieves **95%+ success rate**:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    STEP 1: Content Generation                       │
│  Temperature: 0.6 | Max Tokens: 900 | Retries: 1                    │
│                                                                     │
│  Goal: Generate high-quality long-form content                      │
│  - Stays on the idea                                                │
│  - Respects the angle                                               │
│  - Sounds like a senior practitioner                                │
│  - IGNORES formatting, emojis, JSON, hashtags                       │
└─────────────────────────────────┬───────────────────────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    STEP 2: Style Normalization                      │
│  Temperature: 0.2 | Max Tokens: 900 | Retries: 2                    │
│                                                                     │
│  Goal: Turn Step 1 output into policy-compliant prose               │
│  - ASCII-only text                                                  │
│  - Sentence counts enforced                                         │
│  - Tone tightened                                                   │
│  - Forbidden phrases removed                                        │
│  - STILL NO JSON                                                    │
└─────────────────────────────────┬───────────────────────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    STEP 3: JSON Packaging                           │
│  Temperature: 0.1 | Max Tokens: 1200 | Retries: 3                   │
│                                                                     │
│  Goal: Wrap already-clean text into JSON                            │
│  - JSON structure                                                   │
│  - short_post creation                                              │
│  - hashtags                                                         │
│  - image metadata                                                   │
│  - emojis (ONLY added here)                                         │
└─────────────────────────────────────────────────────────────────────┘
```

### Why 3 Steps?

1. **Separation of Concerns**: Each step has a single responsibility
2. **Temperature Tuning**: Creative → Editing → Mechanical
3. **Error Isolation**: JSON failures don't lose content
4. **Retry Granularity**: Different retry strategies per step
5. **Quality Control**: Validation between steps

---

## Session Management

### SessionData Structure

```python
@dataclass
class SessionData:
    session_id: str
    created_at: float
    updated_at: float

    # Text generation results
    post_text: Optional[str]
    short_post: Optional[str]
    hashtags: Optional[list]
    image_recommendation: Optional[dict]
    image_strategy: Optional[dict]
    tone: Optional[str]
    audience: Optional[list]
    text_model_used: Optional[str]

    # Infographic text (pre-extracted)
    infographic_text: Optional[dict]

    # Image prompt results
    image_prompts: Optional[list]
    image_fingerprint: Optional[dict]

    # Image generation results
    generated_images: Optional[list]
    pdf_data: Optional[str]
    image_model_used: Optional[str]
```

### Session Lifecycle

```
1. Client sends session_id with first request
2. SessionManager.get_or_create(session_id)
3. Text generation stores results in session
4. Image generation reads context from session
5. Session expires after TTL (default: 1 hour)
6. cleanup_expired() removes stale sessions
```

### Redis Migration Path

The `SessionManager` interface is designed for easy Redis migration:

```python
# Current: In-memory
def get(self, session_id: str) -> Optional[SessionData]:
    return self._store.get(session_id)

# Future: Redis
async def get(self, session_id: str) -> Optional[SessionData]:
    data = await self.redis.get(f"session:{session_id}")
    return SessionData(**json.loads(data)) if data else None
```

---

## Image Generation Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Image Generation Request                        │
│  session_id, image_model, generate_carousel                         │
└─────────────────────────────────┬───────────────────────────────────┘
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     Load Session Context                            │
│  - post_text, short_post (from text generation)                     │
│  - image_prompts, image_fingerprint                                 │
│  - infographic_text (if applicable)                                 │
└─────────────────────────────────┬───────────────────────────────────┘
                                  ▼
              ┌───────────────────┴───────────────────┐
              ▼                                       ▼
┌─────────────────────────┐             ┌─────────────────────────────┐
│   Standard Image Gen    │             │      Carousel Mode          │
│                         │             │                             │
│  For each prompt:       │             │  1. Generate cover image    │
│  1. Call image provider │             │     (with infographic text) │
│  2. Post-process        │             │  2. Generate section cards  │
│  3. Add to response     │             │     (post card style)       │
│                         │             │  3. Generate takeaway card  │
│                         │             │  4. Assemble PDF            │
└─────────────────────────┘             └─────────────────────────────┘
```

### Carousel Generation Details

```python
# carousel_builder.py
def build_carousel(
    cover_image: Image,
    sections: List[str],
    takeaway: str,
    theme: str,
) -> bytes:
    """
    1. Cover: AI-generated with title overlay
    2. Sections: Auto-extracted from post structure
    3. Navigation: Arrows between slides
    4. Branding: Footer on all slides
    5. Output: PDF ready for LinkedIn upload
    """
```

---

## Post Card & Carousel Builder

### PostCardBuilder Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PostCardBuilder.build()                          │
│                                                                     │
│  1. Calculate dynamic height based on text content                  │
│  2. Create PIL Image with theme background                          │
│  3. Draw header: Avatar + Name + Handle + Follow button             │
│  4. Draw post text with line wrapping                               │
│  5. (If carousel) Add branded footer with icons                     │
│  6. Export as base64 PNG                                            │
└─────────────────────────────────────────────────────────────────────┘
```

### PostCardStyle Configuration

```python
@dataclass
class PostCardStyle:
    width: int = 900
    height: int = 1200
    theme: Literal['dark', 'light'] = 'dark'

    # Dark theme colors
    dark_bg: tuple = (0, 0, 0)
    dark_text: tuple = (255, 255, 255)
    dark_secondary: tuple = (113, 118, 123)

    # Typography
    name_size: int = 44
    handle_size: int = 32
    text_size: int = 48
```

---

## Prompt Engineering System

### Modular Prompt Architecture

```
prompts/
├── linkedin_text.py        # Main text generation prompts
│   └── get_linkedin_text_prompt(image_model, generate_images)
├── ollama_linkedin_text.py # Simplified prompts for 7B models
├── pipeline_prompts.py     # 3-step pipeline prompts
│   ├── get_step1_system_prompt()  # Content generation
│   ├── get_step2_system_prompt()  # Style normalization
│   └── get_step3_system_prompt()  # JSON packaging
└── image_gen/
    ├── base.py             # PromptContext, PromptBuilder
    ├── models/
    │   ├── nova.py         # Nova Canvas specific
    │   ├── sdxl.py         # SDXL specific (with negatives)
    │   └── titan.py        # Titan specific
    └── usecases/
        ├── background.py   # Background generation
        ├── carousel.py     # Carousel covers
        ├── illustration.py # AI illustrations
        └── postcard.py     # Post card overlays
```

### Prompt Composition

```python
# Dynamic prompt construction
def get_linkedin_text_prompt(image_model: str, generate_images: bool) -> str:
    base_prompt = SYSTEM_PROMPT_BASE
    format_instructions = FORMAT_INSTRUCTIONS

    if generate_images:
        image_instructions = get_image_instructions(image_model)
        return f"{base_prompt}\n\n{format_instructions}\n\n{image_instructions}"
    else:
        return f"{base_prompt}\n\n{format_instructions}"
```

---

## Data Flow Diagrams

### Complete Text-to-Image Flow

```
┌──────────┐    ┌─────────────────┐    ┌───────────────────────────────────┐
│  User    │    │    Frontend     │    │            Backend                │
└────┬─────┘    └────────┬────────┘    └─────────────────┬─────────────────┘
     │                   │                               │
     │ Enter idea, params│                               │
     ├──────────────────>│                               │
     │                   │                               │
     │                   │ POST /generate-text           │
     │                   ├──────────────────────────────>│
     │                   │                               │
     │                   │                    ┌──────────┴──────────-┐
     │                   │                    │ 1. Get text provider │
     │                   │                    │ 2. Build prompt      │
     │                   │                    │ 3. Call LLM          │
     │                   │                    │ 4. Parse response    │
     │                   │                    │ 5. Store in session  │
     │                   │                    └──────────┬──────────-┘
     │                   │                               │
     │                   │ TextGenerationResponse        │
     │                   │<──────────────────────────────┤
     │                   │                               │
     │                   │ (Auto) POST /generate-images  │
     │                   ├──────────────────────────────>│
     │                   │                               │
     │                   │                    ┌──────────┴───-───────┐
     │                   │                    │ 1. Load from session │
     │                   │                    │ 2. Get image provider│
     │                   │                    │ 3. Generate images   │
     │                   │                    │ 4. Post-process      │
     │                   │                    └──────────┬────-──────┘
     │                   │                               │
     │                   │ ImageGenerationResponse       │
     │                   │<──────────────────────────────┤
     │                   │                               │
     │ Display preview   │                               │
     │<──────────────────┤                               │
     │                   │                               │
```

---

## Error Handling Strategy

### Provider Errors

```python
class ProviderError(Exception):
    def __init__(
        self,
        message: str,
        provider: str,
        model: Optional[str] = None,
        original_error: Optional[Exception] = None,
    ):
        self.message = message
        self.provider = provider
        self.model = model
        self.original_error = original_error
```

### Error Categories

| Category | HTTP Code | Handling |
|----------|-----------|----------|
| Validation | 422 | Return field-level errors |
| Provider Unavailable | 503 | Suggest fallback provider |
| Rate Limited | 429 | Return retry-after header |
| Generation Failed | 500 | Log full context, return detail |
| Model Not Found | 404 | List available models |

### Frontend Error Handling

```typescript
export class APIError extends Error {
  constructor(
    message: string,
    public status: number,
    public detail?: string
  ) {
    super(message);
    this.name = 'APIError';
  }
}

// Error banner in App.tsx
{error && (
  <div className="bg-red-50 border border-red-200 rounded-lg p-4">
    <h3 className="font-medium text-red-800">Something went wrong</h3>
    <p className="text-sm text-red-600">{error}</p>
  </div>
)}
```

---

## Logging & Observability

### Log Files

| File | Contents | Format |
|------|----------|--------|
| `logs/usage_YYYY-MM-DD.jsonl` | API usage, tokens, duration | JSONL |
| `logs/prompts/text_prompts_*.jsonl` | Full text generation prompts | JSONL |
| `logs/prompts/image_prompts_*.jsonl` | Image generation prompts | JSONL |

### Usage Logger

```python
usage_logger.log_text_generation(
    session_id=session_id,
    provider="bedrock",
    model="claude-opus-4.5",
    tokens_used=1234,
    duration_ms=2500,
    success=True,
)
```

### Prompt Logger

```python
prompt_logger.log_text_generation(
    session_id=session_id,
    provider="ollama",
    model="qwen2.5:7b",
    system_prompt=system_prompt,
    user_input={...},
    response={...},
)

# For Ollama pipeline
prompt_logger.log_pipeline_step(
    session_id=session_id,
    step_number=1,
    step_name="Content Generation",
    system_prompt=step1_prompt,
    output=step1_output,
    tokens_used=450,
)
```

---

## Configuration Management

### Environment Variables (.env)

```bash
# App Settings
APP_NAME="LinkedIn Post Generator"
DEBUG=false
LOG_LEVEL=INFO

# Branding
BRAND_NAME=Your Name
BRAND_HANDLE=@yourusername
BRAND_WEBSITE=yourwebsite.com

# Frontend (VITE_ prefix required)
VITE_BRAND_NAME=Your Name
VITE_BRAND_HANDLE=@yourusername

# AWS Bedrock
AWS_REGION=us-east-1

# Ollama
OLLAMA_BASE_URL=http://localhost:5222

# SDXL
SDXL_WEBUI_URL=http://localhost:5223
SDXL_STEPS=25
SDXL_SAMPLER=DPM++ 2M Karras
SDXL_CFG_SCALE=6.5

# Limits
MAX_TEXT_OUTPUT_TOKENS=4000
MAX_IMAGES_PER_REQUEST=7
SESSION_TTL_SECONDS=3600
```

### Settings Class

```python
class Settings(BaseSettings):
    app_name: str = "LinkedIn Post Generator"
    debug: bool = False
    aws_region: str = "us-east-1"
    ollama_base_url: str = "http://localhost:5222"
    sdxl_webui_url: str = "http://localhost:5223"
    max_text_output_tokens: int = 4000
    session_ttl_seconds: int = 3600

    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"
```

---

## Performance Considerations

### Token Optimization

1. **Conditional Image Prompts**: Only generate image prompts when `generate_images=True`
2. **Pre-extracted Infographic Text**: Avoid second LLM call for text extraction
3. **Session Context**: Store full context server-side, send minimal payloads

### Latency Optimization

1. **Parallel Tool Calls**: Frontend batches independent requests
2. **Streaming Responses**: Available for text generation (future enhancement)
3. **Connection Pooling**: httpx client reuse for Ollama/SDXL

### Memory Management

1. **Session TTL**: Auto-expire sessions after 1 hour
2. **Image Processing**: Stream images to avoid memory spikes
3. **Lazy Loading**: Fonts loaded on first use

### Cost Controls

| Control | Value | Purpose |
|---------|-------|---------|
| Max output tokens | 4000 | Prevent runaway generation |
| Max images per request | 7 | Limit SDXL queue depth |
| Post cards | Zero AI cost | Pure code generation |
| Local models | Free | Ollama + SDXL combo |

---

## Future Architecture Considerations

### Redis Session Store

```python
# Planned migration for multi-instance deployment
class RedisSessionManager:
    async def get(self, session_id: str) -> Optional[SessionData]:
        data = await self.redis.get(f"session:{session_id}")
        return SessionData(**json.loads(data)) if data else None

    async def update(self, session_id: str, **kwargs):
        await self.redis.setex(
            f"session:{session_id}",
            self.ttl,
            json.dumps({...kwargs})
        )
```

### Streaming Text Generation

```python
# Planned for real-time text display
async def generate_stream(request: TextGenerationRequest):
    async for chunk in provider.generate_stream(request):
        yield f"data: {json.dumps({'text': chunk})}\n\n"
```

### Webhook Integration

```python
# Planned for async image generation
@router.post("/generate-images-async")
async def generate_images_async(request: ImageGenerationRequest):
    job_id = await queue.enqueue(generate_images_task, request)
    return {"job_id": job_id, "webhook_url": f"/jobs/{job_id}"}
```

---

*This architecture document is maintained by [Sachin Saurav](https://sachinsaurav.dev). For questions or contributions, see [CONTRIBUTING.md](CONTRIBUTING.md).*
