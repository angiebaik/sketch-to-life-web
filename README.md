# Rippling SP 2025 - Document Processor

A document processing application that converts DOCX files to HTML and provides HTML linting with AI-powered suggestions for improvement.

## Features

- Document conversion from DOCX to HTML with style preservation
- AI-powered HTML linting and cleanup
- Structure analysis for documents
- Autofixing capability for common HTML issues
- **Smart HTML Processing** - Advanced structure-aware and fixed-size chunking that preserves document structure including nested lists, tables, and complex HTML hierarchies
- **Structure Preservation** - Special handling for headings, tables, images, and interactive elements
- **Cross-Reference Support** - Maintains internal links and references
- **Metadata Extraction** - Identifies and preserves document metadata
- **Enhanced HTML Handling** - Intelligent processing of complex HTML structures with special focus on maintaining list hierarchies, proper nesting, and semantic correctness
- **Advanced List Structure Processing** - Specialized handling for ordered and unordered lists that preserves numbering styles, nesting levels, and semantic relationships
- **Complex Document Structure Support** - Maintains document integrity during processing with proper tag balancing and structural validation

## API Endpoints

### Document Upload API

**Endpoint:** `/api/upload`

**Method:** `POST`

**Form Parameters:**
- `docx`: DOCX file to convert (required)
- `lint`: Set to "true" to enable HTML linting (optional)

**Response:**
```json
{
  "success": true,
  "html": "...", // The converted HTML content
  "structure": {
    "metadata": { ... },
    "statistics": { ... },
    "styles": [ ... ],
    "numbering": [ ... ]
  },
  "warnings": [ ... ], // Any warnings from the conversion process
  "lint": { // Only present if linting was requested
    "summary": {
      "totalIssues": 10,
      "errorCount": 2,
      "warnCount": 5,
      "infoCount": 3
    },
    "issues": [ ... ], // Detailed issues found
    "annotatedHtml": "...", // HTML with issue annotations
    "fixedHtml": "..." // Auto-fixed HTML content
  }
}
```

### HTML Linting API

**Endpoint:** `/api/lint-html`

**Method:** `POST`

**Request Body:**
```json
{
  "html": "...", // HTML content to lint
  "docId": "optional-doc-identifier",
  "options": {
    // Optional linting options
  }
}
```

**Response:**
```json
{
  "success": true,
  "summary": {
    "totalIssues": 10,
    "errorCount": 2,
    "warnCount": 5,
    "infoCount": 3
  },
  "issues": [ ... ], // Detailed issues found
  "annotatedHtml": "...", // HTML with issue annotations
  "fixedHtml": "..." // Auto-fixed HTML content
}
```

## Getting Started

1. Install dependencies:
   ```
   npm install
   ```

2. Start the development server:
   ```
   npm run dev
   ```

3. Test the upload API with a DOCX file:
   ```
   npm run test-upload path/to/document.docx
   ```

## Environment Variables

Create a `.env.local` file in the root directory with the following variables:

```
# For OpenAI-based linting
OPENAI_API_KEY=your_openai_api_key

# For Anthropic-based linting (optional)
ANTHROPIC_API_KEY=your_anthropic_api_key
```

## HTML Linter Features

- **DOCX to HTML Conversion**: Convert DOCX files to semantic HTML with preserved structure
- **Intelligent Chunking**: Break HTML into manageable chunks based on token limits
- **GPT-Driven Linting**: Use GPT-4 to identify accessibility issues and best practices violations
- **Result Aggregation**: Deduplicate and prioritize issues across chunks
- **Auto-Fix Suggestions**: Generate suggested fixes for identified issues
- **Caching**: Skip unchanged chunks to reduce API costs
- **Metrics Collection**: Track performance, token usage, and costs
- **Structure-Aware HTML Processing**: Specialized handling for complex document structures
- **List Hierarchy Preservation**: Ensures nested list structures maintain proper semantics and numbering
- **Image Optimization**: Smart handling of inline images to improve token efficiency
- **Holistic Document Analysis**: Post-processing with AI to validate overall document structure
- **Complex Content Handling**: Special processing for tables, code blocks, and other complex HTML elements
- **Multi-Pass Validation**: Iterative correction approach for documents with numerous structural issues
- **Structure-Aware List Processing**: Preserves complex nested list hierarchies including proper numbering styles and patterns
- **Semantic HTML Integrity**: Ensures document structure maintains proper parent-child relationships and nesting
- **Automated Structure Correction**: Identifies and fixes common structure issues in converted documents

## Usage

### Web Interface

Visit `http://localhost:3000/html-linter` to use the HTML linter through the web interface.

### Command Line

```bash
# Lint an HTML file
npm run lint-html -- test-files/sample.html

# Lint a DOCX file
npm run lint-html -- --docx path/to/document.docx

# Generate auto-fixes for issues
npm run lint-html -- --auto-fix path/to/file.html
```

### GitHub Actions

The project includes a GitHub Action workflow that automatically lints HTML and DOCX files on push and pull requests.

## Pipeline Architecture

1. **Ingestion & HTML Rendering**
   - Convert DOCX to semantic HTML
   - Normalize and standardize HTML
   - Parse into DOM tree

2. **Intelligent Chunking**
   - Measure tokens with tiktoken
   - Budget ≈ 800 tokens per chunk
   - Overlap ≈ 50 tokens between chunks
   - Structure-aware splitting preserves HTML validity
   - Maintains nested list structures with proper numbering
   - Ensures tags are properly closed and reopened across chunks
   - Preserves document context for optimal processing
   - **NEW: DOM-based structure-preserving chunking for complex lists and tables**
   - **NEW: Content integrity validation with auto-fallback mechanisms**
   - **NEW: LLM-driven smart chunking with semantic boundary recognition**
   - **NEW: List hierarchy preservation with proper nesting and numbering continuity**
   - **NEW: Multi-strategy fallback system for handling documents of any size and complexity**
   - **NEW: Structural validation ensures chunking never breaks semantic document relationships**
   - **NEW: Advanced inline image handling with placeholder substitution to optimize token usage**
   - **NEW: Holistic document linting with specialized structure-aware AI post-processing**
   - **NEW: Fixed-size chunking with controlled overlap to maximize model context efficiency**
   - **NEW: Improved handling of complex nested lists from Word/Google Docs conversions**
   - **NEW: List structure validation with automated correction of numbering and nesting issues**
   - **NEW: Advanced HTML structure analysis to ensure document semantics are preserved**
   - **NEW: Full structure awareness with proper parent-child relationship maintenance**
   - **NEW: Enhanced list structure detection and correction for converted documents**
   - **NEW: Multi-pass intelligent chunking with document integrity verification**
   - **NEW: AI-powered semantic boundary detection for optimal chunk splitting**
   - **NEW: Adaptive chunking strategies based on document complexity**
   - **NEW: Content-aware validation with multiple fallback mechanisms**
   - **NEW: GPT-powered chunk marker placement at ideal semantic boundaries**
   - **NEW: Stream window chunking for extremely large documents with guaranteed integrity**
   - **NEW: Specialized handling for HTML tables and complex nested list structures**
   - **NEW: Tag balancing system ensuring complete HTML validity in every chunk**
   - **NEW: Conservative chunking fallbacks with ultra-reliable paragraph splitting**
   - **NEW: Document structure preservation with prefix/suffix context markers**
   - **NEW: Improved handling of document converted from Google Docs and MS Word**

3. **GPT-Driven Linting**
   - Use GPT-4-turbo (plan to switch to GPT-4.1)
   - System prompt for WCAG 2.2, ARIA, and MDN best practices
   - Few-shot examples for consistent output
   - Function calling for structured responses

4. **Aggregation & Fix Suggestions**
   - Deduplicate identical issues from overlapping chunks
   - Score and prioritize by severity
   - Generate auto-fixes using GPT-4
   - Output JSON, Markdown, and annotated HTML

5. **DevOps & Quality**
   - Caching of unchanged chunks
   - Metrics collection
   - Optional Redis integration

## Detailed Documentation

For more detailed documentation on the HTML linter, see [src/html-linter/README.md](src/html-linter/README.md).

## Enhanced HTML Processing

The document processing system includes powerful capabilities for handling HTML content:

### Multi-Strategy Chunking

Our system employs a sophisticated multi-tiered approach to HTML document chunking:

1. **AI-Powered Structure-Aware Chunking**
   - GPT-driven semantic boundary detection places chunk breaks at optimal points
   - Chunking respects HTML structure and semantic relationships
   - Special handling for tables, lists, and complex nested elements

2. **Stream Processing for Large Documents**
   - Window-based approach handles documents of unlimited size
   - Progressive processing with content validation at each step
   - Syntax and structural integrity maintained throughout

3. **Fallback Mechanisms**
   - Multi-level fallback system ensures reliability
   - Content integrity validation with automatic retry logic
   - Conservative paragraph-based chunking as ultra-reliable last resort

### Complex Structure Preservation

The system excels at maintaining structural integrity across HTML documents:

- **Nested List Preservation**: Maintains ordered/unordered list hierarchies
- **Table Structure Protection**: Prevents tables from being split inappropriately
- **Heading Hierarchy Preservation**: Maintains document outline and structural relationships
- **Context Window Management**: Strategic overlaps preserve context between chunks
- **Tag Balancing**: Ensures HTML validity with proper tag opening/closing
- **Document Prefix/Suffix Handling**: Preserves critical document infrastructure

### Document Format Handling

Special capabilities for handling complex document formats:

- **Word/Google Docs List Correction**: Repairs malformed lists from document conversions
- **Numbering Style Preservation**: Maintains Roman, decimal, alphabetic numbering in ordered lists
- **Semantic Relationship Maintenance**: Preserves parent-child relationships in complex structures
- **Structure Validation**: Multi-pass verification ensures document integrity

### Technical Implementation

The system incorporates multiple advanced technical approaches:

- **Model-Adaptive Chunking**: Automatically adjusts chunk size based on the AI model's context window
- **Protected Element Handling**: Special protections for `<pre>`, `<code>`, `<table>`, `<ul>`, `<ol>`, `<li>`, and other structural elements
- **Intelligent Tag Tracking**: Real-time analysis of HTML tag hierarchy during chunking
- **Natural Boundary Detection**: Identifies paragraph breaks and semantic boundaries as optimal splitting points
- **Auto-Correction Workflow**: Implements multi-pass correction with up to 5 attempts to resolve structural issues
- **Context Overlap Markers**: Specially formatted HTML comments identify overlap regions for the AI model
- **Content Integrity Validation**: Rejoins chunks and compares with original to ensure no content loss
- **JSON-Based Issue Tracking**: Structured format for reporting and tracking HTML structure issues
- **Chunk Visualization System**: Developer tools for inspecting chunk boundaries and overlap regions

### API Integration

The HTML processing capabilities are accessible through several API endpoints:

- **/api/lint-html**: Dedicated endpoint for pure HTML linting operations
- **/api/chat**: Primary endpoint for HTML processing with chunking and correction workflows
- **/api/upload**: Handles file uploads with integrated HTML processing

## License

MIT