# GDocs MCP Server

An MCP (Model Context Protocol) server for the Google Docs API v1. This server allows AI assistants to list, create, read, and edit Google Docs documents using OAuth 2.0 authentication.

## Features

- **List documents** with search filtering and pagination
- **Get document metadata** including headers, footers, named ranges, and structure info
- **Read document text** with table rendering
- **Create documents** with optional initial text content
- **Insert text** at any position in the document
- **Find and replace** text across the entire document (body, headers, footers, footnotes)
- **Delete content** within a range of indices
- **Format text** (bold, italic, underline, font, colors, links)
- **Format paragraphs** (headings, alignment, spacing)
- **Insert tables** at a specific position or end of document
- **Insert images** from public URLs with optional sizing

## Prerequisites

- Python 3.10+
- Google Cloud project with Google Docs API enabled
- OAuth 2.0 client ID, client secret, and refresh token

## Installation

```bash
uv sync
```

Or with pip:

```bash
pip install -e .
```

## Configuration

Set the following environment variables:

```bash
export GDOCS_CLIENT_ID=your-client-id
export GDOCS_CLIENT_SECRET=your-client-secret
export GDOCS_REFRESH_TOKEN=your-refresh-token
```

## Usage with Claude Code

```bash
claude mcp add-json google-docs '{
  "command": "uv",
  "args": ["run", "--directory", "/path/to/gdocs-mcp-server", "python", "-m", "gdocs_mcp_server.server"],
  "env": {
    "GDOCS_CLIENT_ID": "your-client-id",
    "GDOCS_CLIENT_SECRET": "your-client-secret",
    "GDOCS_REFRESH_TOKEN": "your-refresh-token"
  }
}'
```

## Available Tools

### gdocs_list_documents

List documents accessible to the authenticated user, with optional name filtering.

**Parameters:**
- `page_size`: Number of documents to return (1-100, default: 20)
- `page_token`: Token for the next page of results
- `query`: Optional search query to filter by name (e.g. `"Meeting Notes"`)

### gdocs_get_document

Get metadata for a document including title, revision, headers, footers, lists, and named ranges.

**Parameters:**
- `document_id` (required): The document ID (from the URL)

### gdocs_read_document

Read the full text content of a document. Tables are rendered with pipe-separated columns.

**Parameters:**
- `document_id` (required): The document ID

### gdocs_create_document

Create a new Google Docs document with an optional initial body text.

**Parameters:**
- `title` (required): Title for the new document
- `body_text`: Optional initial text content

### gdocs_insert_text

Insert text at a specific position in the document.

**Parameters:**
- `document_id` (required): The document ID
- `text` (required): The text to insert
- `index` (required): 1-based character index (use 1 for the beginning)
- `segment_id`: Segment ID for headers/footers (omit for main body)

### gdocs_replace_text

Find and replace all occurrences of a text string across the entire document.

**Parameters:**
- `document_id` (required): The document ID
- `find_text` (required): Text to search for
- `replace_text` (required): Replacement text
- `match_case`: Case-sensitive search (default: true)

### gdocs_delete_content

Delete content within a range of indices.

**Parameters:**
- `document_id` (required): The document ID
- `start_index` (required): Start index (1-based)
- `end_index` (required): End index (exclusive, 1-based)
- `segment_id`: Segment ID for headers/footers (omit for main body)

### gdocs_format_text

Apply character-level formatting to a range of text.

**Parameters:**
- `document_id` (required): The document ID
- `start_index` (required): Start index (1-based)
- `end_index` (required): End index (exclusive, 1-based)
- `bold`, `italic`, `underline`, `strikethrough`: Boolean toggles
- `font_size`: Size in points
- `font_family`: Font name (e.g. `"Arial"`)
- `foreground_color`: Text color as hex (e.g. `"#FF0000"`)
- `background_color`: Highlight color as hex
- `link_url`: URL to link to (empty string to remove link)

### gdocs_format_paragraph

Apply paragraph-level formatting (heading styles, alignment, spacing).

**Parameters:**
- `document_id` (required): The document ID
- `start_index` (required): Start index (1-based)
- `end_index` (required): End index (exclusive, 1-based)
- `named_style`: `"NORMAL_TEXT"`, `"TITLE"`, `"SUBTITLE"`, `"HEADING_1"` through `"HEADING_6"`
- `alignment`: `"START"`, `"CENTER"`, `"END"`, `"JUSTIFIED"`
- `line_spacing`: Percentage (100 = single, 200 = double)
- `space_above_pt`: Space above in points
- `space_below_pt`: Space below in points

### gdocs_insert_table

Insert an empty table into the document.

**Parameters:**
- `document_id` (required): The document ID
- `rows` (required): Number of rows (1-100)
- `columns` (required): Number of columns (1-26)
- `index`: Insert position (1-based). If omitted, appends at end.

### gdocs_insert_image

Insert an inline image from a public URL.

**Parameters:**
- `document_id` (required): The document ID
- `image_url` (required): Public URL of the image
- `index` (required): Insert position (1-based)
- `width_pt`: Image width in points (72pt = 1 inch)
- `height_pt`: Image height in points

## Setup Guide

### Step 1: Create a Google Cloud project

1. Go to https://console.cloud.google.com and create a new project (or select an existing one)
2. Navigate to **APIs & Services > Library**
3. Search for **Google Docs API** and click **Enable**
4. Also enable the **Google Drive API** (used for listing documents)

### Step 2: Create OAuth 2.0 credentials

1. Go to **APIs & Services > Credentials**
2. Click **Create Credentials > OAuth client ID**
3. If prompted, configure the **OAuth consent screen** first:
   - Choose **External** user type (or Internal if using Google Workspace)
   - Fill in the required app name and email fields
   - Add scopes: `https://www.googleapis.com/auth/documents` and `https://www.googleapis.com/auth/drive.readonly`
   - Add your Google account as a **test user**
4. Back in Credentials, create an **OAuth client ID**:
   - Application type: **Desktop app**
   - Name: anything (e.g. "GDocs MCP Server")
5. Note down the **Client ID** and **Client Secret**

### Step 3: Obtain a refresh token

```bash
uv sync --extra auth
GDOCS_CLIENT_ID=your-client-id GDOCS_CLIENT_SECRET=your-client-secret \
  uv run python -m gdocs_mcp_server.server --auth
```

To include additional scopes (e.g. to share a refresh token with another MCP server):

```bash
GDOCS_CLIENT_ID=your-client-id GDOCS_CLIENT_SECRET=your-client-secret \
  GDOCS_EXTRA_SCOPES="https://www.googleapis.com/auth/drive" \
  uv run python -m gdocs_mcp_server.server --auth
```

This opens a browser for OAuth consent and prints the refresh token to use.

### Step 4: Configure and run

Set environment variables and run (see [Configuration](#configuration) and [Usage with Claude Code](#usage-with-claude-code) above).

## License

MIT
