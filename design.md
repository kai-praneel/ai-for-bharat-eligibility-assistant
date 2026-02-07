# Design Document: Government Scheme Eligibility & Access Assistant

## Overview

The Government Scheme Eligibility & Access Assistant is built using a Retrieval-Augmented Generation (RAG) architecture that combines structured eligibility evaluation with AI-powered document retrieval and explanation generation. The system processes official government scheme documents (PDFs), extracts eligibility criteria, evaluates user profiles against these criteria, and generates transparent, source-backed explanations.

The architecture separates concerns into distinct layers:
- **Document Processing Layer**: Ingests and indexes official scheme documents
- **Eligibility Evaluation Layer**: Applies rule-based logic to determine eligibility
- **Retrieval Layer**: Fetches relevant document sections for context
- **Generation Layer**: Creates human-readable explanations with citations
- **API Layer**: Exposes functionality through a REST API

This design prioritizes transparency, traceability, and trustworthiness by maintaining clear links between eligibility decisions and official source documents.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        API Layer                             │
│  (REST API endpoints for eligibility evaluation)             │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────────────┐
│                   Orchestration Layer                        │
│  (Coordinates evaluation, retrieval, and generation)         │
└─────┬──────────────────┬──────────────────┬─────────────────┘
      │                  │                  │
┌─────▼──────┐  ┌────────▼────────┐  ┌─────▼──────────────┐
│ Eligibility│  │    Retrieval    │  │    Explanation     │
│ Evaluator  │  │     Engine      │  │    Generator       │
└─────┬──────┘  └────────┬────────┘  └─────┬──────────────┘
      │                  │                  │
      │         ┌────────▼────────┐         │
      │         │  Vector Store   │         │
      │         │  (Embeddings)   │         │
      │         └────────┬────────┘         │
      │                  │                  │
┌─────▼──────────────────▼──────────────────▼─────────────────┐
│              Document Processing Layer                       │
│  (PDF parsing, chunking, metadata extraction)                │
└──────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

1. **Document Ingestion**: Official scheme PDFs are processed, chunked, and embedded into a vector store with metadata (scheme name, section, page number)
2. **User Request**: User submits profile through API
3. **Eligibility Evaluation**: System evaluates profile against structured criteria extracted from documents
4. **Context Retrieval**: Relevant document chunks are retrieved based on scheme and eligibility criteria
5. **Explanation Generation**: LLM generates explanation using retrieved context and eligibility decision
6. **Response**: System returns eligibility decision, explanation with citations, document checklist, and application guidance

## Components and Interfaces

### 1. Document Processing Component

**Responsibility**: Ingest official government scheme documents and prepare them for retrieval.

**Key Functions**:
- `ingest_document(pdf_path: str, scheme_metadata: SchemeMetadata) -> DocumentID`
- `extract_text_with_structure(pdf_path: str) -> List[DocumentSection]`
- `chunk_document(sections: List[DocumentSection]) -> List[Chunk]`
- `embed_chunks(chunks: List[Chunk]) -> List[EmbeddedChunk]`
- `store_in_vector_db(embedded_chunks: List[EmbeddedChunk]) -> bool`

**Interfaces**:
```python
class SchemeMetadata:
    scheme_id: str
    scheme_name: str
    issuing_authority: str
    document_version: str
    publication_date: date
    document_url: str

class DocumentSection:
    section_title: str
    section_number: str
    page_number: int
    text_content: str
    parent_section: Optional[str]

class Chunk:
    chunk_id: str
    scheme_id: str
    text: str
    section_reference: str
    page_number: int
    metadata: dict

class EmbeddedChunk(Chunk):
    embedding: List[float]
```

**Implementation Notes**:
- Use PyMuPDF or pdfplumber for PDF text extraction
- Preserve document structure (headings, sections, page numbers) for citation
- Chunk size: 500-1000 tokens with 100-token overlap
- Use sentence-transformers or OpenAI embeddings for vector representation
- Store in vector database (Pinecone, Weaviate, or ChromaDB)

### 2. Eligibility Evaluator Component

**Responsibility**: Determine user eligibility for schemes based on structured criteria.

**Key Functions**:
- `evaluate_eligibility(user_profile: UserProfile, scheme_id: str) -> EligibilityResult`
- `extract_criteria_from_chunks(chunks: List[Chunk]) -> EligibilityCriteria`
- `match_profile_to_criteria(profile: UserProfile, criteria: EligibilityCriteria) -> MatchResult`
- `determine_decision(match_result: MatchResult) -> EligibilityDecision`

**Interfaces**:
```python
class UserProfile:
    age: int
    income_range: IncomeRange
    category: Category  # SC/ST/OBC/General/EWS
    occupation: str
    state: str
    district: str
    additional_attributes: dict

class IncomeRange(Enum):
    BELOW_1_LAKH = "below_1_lakh"
    LAKH_1_TO_2_5 = "1_to_2.5_lakh"
    LAKH_2_5_TO_5 = "2.5_to_5_lakh"
    LAKH_5_TO_8 = "5_to_8_lakh"
    ABOVE_8_LAKH = "above_8_lakh"

class Category(Enum):
    GENERAL = "general"
    OBC = "obc"
    SC = "sc"
    ST = "st"
    EWS = "ews"

class EligibilityCriteria:
    age_min: Optional[int]
    age_max: Optional[int]
    income_max: Optional[IncomeRange]
    allowed_categories: List[Category]
    allowed_states: Optional[List[str]]
    occupation_requirements: Optional[List[str]]
    additional_conditions: List[str]

class MatchResult:
    criteria_met: List[str]
    criteria_not_met: List[str]
    ambiguous_criteria: List[str]

class EligibilityDecision(Enum):
    ELIGIBLE = "eligible"
    NOT_ELIGIBLE = "not_eligible"
    INSUFFICIENT_INFO = "insufficient_info"

class EligibilityResult:
    scheme_id: str
    decision: EligibilityDecision
    match_result: MatchResult
    confidence_score: float
```

**Implementation Notes**:
- Use LLM to extract structured criteria from document chunks (few-shot prompting)
- Apply deterministic rule-based matching for clear criteria (age, income, category)
- Use LLM for ambiguous criteria evaluation with confidence scoring
- Support multiple eligibility pathways (OR conditions)

### 3. Retrieval Engine Component

**Responsibility**: Retrieve relevant document sections for context and citation.

**Key Functions**:
- `retrieve_for_scheme(scheme_id: str, query: str, top_k: int) -> List[RetrievedChunk]`
- `retrieve_eligibility_sections(scheme_id: str) -> List[RetrievedChunk]`
- `retrieve_document_requirements(scheme_id: str) -> List[RetrievedChunk]`
- `retrieve_application_process(scheme_id: str) -> List[RetrievedChunk]`

**Interfaces**:
```python
class RetrievedChunk:
    chunk: Chunk
    relevance_score: float
    source_reference: SourceReference

class SourceReference:
    document_name: str
    section_title: str
    section_number: str
    page_number: int
    exact_text: str
```

**Implementation Notes**:
- Use hybrid search (vector similarity + keyword matching)
- Filter by scheme_id before retrieval
- Use metadata filtering for section-specific retrieval
- Rerank results using cross-encoder for better relevance

### 4. Explanation Generator Component

**Responsibility**: Generate human-readable explanations with source citations.

**Key Functions**:
- `generate_eligibility_explanation(result: EligibilityResult, context: List[RetrievedChunk], profile: UserProfile) -> Explanation`
- `generate_document_checklist(scheme_id: str, profile: UserProfile) -> DocumentChecklist`
- `generate_application_guidance(scheme_id: str) -> ApplicationGuidance`
- `format_with_citations(text: str, sources: List[SourceReference]) -> FormattedText`

**Interfaces**:
```python
class Explanation:
    summary: str
    detailed_reasoning: str
    criteria_analysis: List[CriterionExplanation]
    citations: List[SourceReference]
    disclaimer: str

class CriterionExplanation:
    criterion_name: str
    user_value: str
    required_value: str
    status: str  # "met", "not_met", "unclear"
    explanation: str
    source: SourceReference

class DocumentChecklist:
    mandatory_documents: List[DocumentItem]
    conditional_documents: List[DocumentItem]
    notes: str

class DocumentItem:
    document_name: str
    purpose: str
    source: SourceReference

class ApplicationGuidance:
    application_method: str  # "online", "offline", "both"
    portal_url: Optional[str]
    steps: List[ApplicationStep]
    deadline_info: Optional[str]
    contact_info: ContactInfo

class ApplicationStep:
    step_number: int
    description: str
    notes: Optional[str]

class ContactInfo:
    helpline: Optional[str]
    email: Optional[str]
    office_address: Optional[str]
```

**Implementation Notes**:
- Use LLM (GPT-4, Claude, or Llama) with structured prompting
- Include retrieved chunks in prompt context
- Use JSON mode or function calling for structured output
- Post-process to ensure all claims have citations
- Simplify language using readability metrics (Flesch-Kincaid)

### 5. API Layer Component

**Responsibility**: Expose system functionality through REST endpoints.

**Endpoints**:
```
POST /api/v1/evaluate-eligibility
  Request: { user_profile: UserProfile, scheme_ids: List[str] }
  Response: { results: List[SchemeEvaluationResult] }

GET /api/v1/schemes
  Response: { schemes: List[SchemeInfo] }

GET /api/v1/schemes/{scheme_id}
  Response: { scheme: SchemeDetail }

POST /api/v1/admin/ingest-document
  Request: { pdf_file: File, metadata: SchemeMetadata }
  Response: { document_id: str, status: str }
```

**Interfaces**:
```python
class SchemeEvaluationResult:
    scheme_info: SchemeInfo
    eligibility_result: EligibilityResult
    explanation: Explanation
    document_checklist: Optional[DocumentChecklist]
    application_guidance: Optional[ApplicationGuidance]

class SchemeInfo:
    scheme_id: str
    scheme_name: str
    issuing_authority: str
    category: str  # education, agriculture, health, etc.
    brief_description: str
```

## Data Models

### Core Entities

**Scheme**:
- scheme_id (UUID)
- scheme_name (string)
- issuing_authority (string)
- category (string)
- document_version (string)
- publication_date (date)
- document_url (string)
- status (active/inactive)

**Document Chunk**:
- chunk_id (UUID)
- scheme_id (UUID, foreign key)
- text_content (text)
- embedding (vector)
- section_title (string)
- section_number (string)
- page_number (integer)
- chunk_index (integer)
- metadata (JSON)

**Evaluation Session** (optional, for analytics):
- session_id (UUID)
- timestamp (datetime)
- user_profile_hash (string, anonymized)
- schemes_evaluated (list)
- results_summary (JSON)

### Database Schema

```sql
CREATE TABLE schemes (
    scheme_id UUID PRIMARY KEY,
    scheme_name VARCHAR(255) NOT NULL,
    issuing_authority VARCHAR(255) NOT NULL,
    category VARCHAR(100),
    document_version VARCHAR(50),
    publication_date DATE,
    document_url TEXT,
    status VARCHAR(20) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE document_chunks (
    chunk_id UUID PRIMARY KEY,
    scheme_id UUID REFERENCES schemes(scheme_id),
    text_content TEXT NOT NULL,
    section_title VARCHAR(255),
    section_number VARCHAR(50),
    page_number INTEGER,
    chunk_index INTEGER,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_chunks_scheme ON document_chunks(scheme_id);
CREATE INDEX idx_chunks_section ON document_chunks(section_title);
```

**Note**: Vector embeddings stored in specialized vector database (Pinecone/Weaviate/ChromaDB), not in relational DB.

## Error Handling

### Error Categories

1. **Document Processing Errors**:
   - PDF parsing failures
   - Corrupted or unreadable documents
   - Missing metadata

2. **Retrieval Errors**:
   - Vector database connection failures
   - No relevant chunks found
   - Embedding generation failures

3. **Evaluation Errors**:
   - Ambiguous eligibility criteria
   - Insufficient information in documents
   - Conflicting criteria

4. **Generation Errors**:
   - LLM API failures
   - Rate limiting
   - Invalid or incomplete responses

5. **Validation Errors**:
   - Invalid user input
   - Missing required fields
   - Out-of-range values

### Error Handling Strategies

**Document Processing**:
- Retry with different parsing libraries
- Log detailed error information for manual review
- Mark scheme as "unavailable" if processing fails
- Notify administrators

**Retrieval**:
- Implement circuit breaker pattern for vector DB
- Fall back to keyword search if vector search fails
- Return partial results if some chunks unavailable
- Cache frequently accessed chunks

**Evaluation**:
- Return "insufficient_info" decision for ambiguous cases
- Provide confidence scores for all decisions
- Log ambiguous cases for human review
- Suggest contacting scheme authority

**Generation**:
- Implement retry with exponential backoff for LLM APIs
- Fall back to template-based responses if LLM fails
- Validate LLM output structure before returning
- Cache common explanations

**Validation**:
- Return specific error messages for each validation failure
- Provide examples of valid input formats
- Validate on both client and server side

### Error Response Format

```python
class ErrorResponse:
    error_code: str
    error_message: str
    user_message: str  # User-friendly message
    details: Optional[dict]
    suggested_action: Optional[str]
    support_contact: Optional[str]
```

## Testing Strategy

The system will employ a dual testing approach combining unit tests for specific scenarios and property-based tests for universal correctness properties.

### Unit Testing

Unit tests will focus on:
- **Specific examples**: Test known scheme eligibility scenarios with real criteria
- **Edge cases**: Empty documents, malformed PDFs, boundary age/income values
- **Error conditions**: Network failures, invalid inputs, missing data
- **Integration points**: API endpoints, database connections, LLM API calls

### Property-Based Testing

Property-based tests will verify universal properties across randomized inputs using a property-based testing library (Hypothesis for Python, fast-check for TypeScript/JavaScript).

**Configuration**:
- Minimum 100 iterations per property test
- Each test tagged with feature name and property number
- Tests reference design document properties

**Test Libraries**:
- Python: Hypothesis
- TypeScript/JavaScript: fast-check
- Java: jqwik
- Go: gopter

Property tests will be written after completing the prework analysis in the next section.


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Complete Profile Acceptance
*For any* user profile with all required fields (age, income_range, category, occupation, state, district) populated with valid values, the system should accept the profile without validation errors.
**Validates: Requirements 1.1**

### Property 2: Missing Field Detection
*For any* user profile with one or more required fields missing, the system should reject the profile and return error messages that identify exactly the missing fields.
**Validates: Requirements 1.2**

### Property 3: Field Validation Consistency
*For any* user profile field, when provided with an invalid value (age outside 0-150, income_range not in enum, category not in enum, location missing state or district), the system should reject the input and provide a specific error message for that field.
**Validates: Requirements 1.3, 1.4, 1.5, 1.6, 1.7**

### Property 4: Multi-Scheme Evaluation Completeness
*For any* valid user profile and list of scheme IDs, the system should return evaluation results for all requested schemes (result count equals requested scheme count).
**Validates: Requirements 2.1, 7.2**

### Property 5: Eligibility Decision Validity
*For any* scheme evaluation, the eligibility decision should always be one of the three valid states: ELIGIBLE, NOT_ELIGIBLE, or INSUFFICIENT_INFO.
**Validates: Requirements 2.4**

### Property 6: Multiple Pathway Evaluation
*For any* scheme with multiple eligibility pathways (OR conditions), if a user profile satisfies at least one complete pathway, the decision should be ELIGIBLE.
**Validates: Requirements 2.5**

### Property 7: Explanation Generation Completeness
*For any* eligibility decision, the system should generate an explanation that includes: (1) at least one source reference, (2) the official scheme name, (3) the issuing authority, and (4) analysis of criteria status.
**Validates: Requirements 3.1, 3.2, 3.6**

### Property 8: Explanation Content Accuracy
*For any* eligibility decision, the explanation should mention criteria that were met (for ELIGIBLE decisions) or criteria that were not met (for NOT_ELIGIBLE decisions), with citations to source documents.
**Validates: Requirements 3.3, 3.4**

### Property 9: Document Processing Round-Trip
*For any* successfully processed PDF document, the extracted chunks should preserve section references (section title, section number, page number) that can be traced back to the original document structure.
**Validates: Requirements 4.4**

### Property 10: Document Update Propagation
*For any* scheme document, if the document is updated and reprocessed, subsequent eligibility evaluations should use the new document version (verifiable through document_version in results).
**Validates: Requirements 4.3**

### Property 11: Checklist Generation for Eligible Users
*For any* user profile that receives an ELIGIBLE decision for a scheme, the result should include a document checklist with at least one mandatory document and appropriate conditional documents based on profile attributes.
**Validates: Requirements 5.1, 5.2, 5.3**

### Property 12: Checklist Structure Completeness
*For any* document checklist item, it should include both document_name and purpose fields.
**Validates: Requirements 5.5**

### Property 13: Application Guidance for Eligible Users
*For any* user profile that receives an ELIGIBLE decision for a scheme, the result should include application guidance with either a portal URL or offline process description, and sequentially numbered steps.
**Validates: Requirements 6.1, 6.2, 6.3**

### Property 14: Source Reference Completeness
*For any* source reference in an explanation or checklist, it should include document_name, section_number, page_number, and exact_text fields.
**Validates: Requirements 8.1, 8.2, 8.4**

### Property 15: Document Version Tracking
*For any* eligibility evaluation result, it should include the document_version of the scheme document that was used for the decision.
**Validates: Requirements 8.5**

### Property 16: Error Message Specificity
*For any* validation error, the error message should mention the specific field name that failed validation.
**Validates: Requirements 9.3**

### Property 17: Graceful Degradation
*For any* multi-scheme evaluation where one scheme encounters an error, the system should still return valid results for other schemes that processed successfully.
**Validates: Requirements 9.5**

### Property 18: Disclaimer Inclusion
*For any* eligibility evaluation result, it should include disclaimer text stating that the determination is advisory, users should verify with authorities, and final eligibility is determined by the implementing authority.
**Validates: Requirements 11.1, 11.2, 11.4, 11.5**

### Property 19: Session Data Cleanup
*For any* evaluation session without explicit user authorization to store data, user profile data should not be present in persistent storage after the session ends.
**Validates: Requirements 12.2**

### Edge Cases and Examples

The following scenarios should be tested as specific examples rather than universal properties:

**Example 1: Minimum Scheme Support**
The system should have at least 5 central government schemes configured and available for evaluation.
**Validates: Requirements 7.1**

**Example 2: Document Retrieval Failure Handling**
When document retrieval fails for a scheme, the system should return an error response indicating the scheme cannot be evaluated and provide alternative contact information.
**Validates: Requirements 9.1**

**Example 3: Ambiguous Criteria Handling**
When eligibility criteria are ambiguous and cannot be definitively evaluated, the system should return INSUFFICIENT_INFO decision and suggest contacting the scheme authority.
**Validates: Requirements 9.2**

**Example 4: HTTPS Transport Security**
All API endpoints should use HTTPS/TLS for encrypted data transmission.
**Validates: Requirements 12.3**

**Example 5: Privacy Information Availability**
The system should provide accessible privacy policy information explaining what data is collected and how it is used.
**Validates: Requirements 12.5**
