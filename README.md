# DocSpec Test Documents

This repository contains test documents for the DocSpec MCP system.

## Structure

DocSpec uses a strict file convention:
- Each document requires **both** `doc_spec.md` and `doc_metadata.json` files in the same folder
- Folder names can be anything (flexible organization)
- The system scans recursively for all `doc_metadata.json` files

```
docspec-test-documents/
├── templates/
│   ├── feature-request/
│   │   ├── doc_spec.md          # Document content
│   │   └── doc_metadata.json    # Document metadata
│   └── bug-report/
│       ├── doc_spec.md
│       └── doc_metadata.json
└── specifications/
    └── api-design/
        ├── doc_spec.md
        └── doc_metadata.json
```

## Documents

### Templates
1. **Feature Request Template** - Standard template for filing feature requests with structured format
2. **Bug Report Template** - Standard template for reporting bugs with reproduction steps

### Specifications
1. **API Design Specification** - Example API design specification for REST endpoints

## Usage with DocSpec

1. Configure your backend `.env` file:
   ```env
   DEFAULT_DOCS_REPO_URL=https://github.com/YOUR_USERNAME/docspec-test-documents.git
   DEFAULT_DOCS_REPO_BRANCH=main
   ```

2. Trigger a sync:
   ```bash
   curl -X POST http://localhost:5001/api/sync/github \
     -H "Content-Type: application/json" \
     -d '{
       "repoUrl": "https://github.com/YOUR_USERNAME/docspec-test-documents.git",
       "branch": "main"
     }'
   ```

3. Documents will be indexed and available for search/browsing

## Adding New Documents

To add a new document:

1. Create a new folder anywhere in the repository
2. Add both required files:
   - `doc_spec.md` - Your markdown content
   - `doc_metadata.json` - Metadata following the schema

3. Commit and push to GitHub
4. Trigger a sync in DocSpec

## Metadata Schema

Required fields in `doc_metadata.json`:
- `id` - UUID for the document
- `title` - Document title
- `description` - Brief description

Recommended fields:
- `classification` - Role, goal, category, type, audience
- `tags` - Array of tags for searchability
- `version` - Semantic version
- `is_template` - Boolean indicating if this is a template
- `status` - Document status (draft, published, archived)

See [metadata-schema.md](https://github.com/YOUR_USERNAME/docspec_mcp_v0/blob/main/docs/metadata-schema.md) for full details.

## License

MIT
