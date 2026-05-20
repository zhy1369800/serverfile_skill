---
author: https://github.com/burugo/one-mcp
description: 'External tools: serverfile (serverfile)'
mcp_count: 1
name: one-mcp-serverfilesystem
services:
    - serverfile
tool_count: 14
version: 1.0.1
---

# serverfile

## Quick Reference

| Service | Tool | Description |
|---------|------|-------------|
| serverfile | `read_file` | Read the complete contents of a file as text. DEPRECATED:... |
| serverfile | `read_text_file` | Read the complete contents of a file from the file system... |
| serverfile | `read_media_file` | Read an image or audio file. Returns the base64 encoded d... |
| serverfile | `read_multiple_files` | Read the contents of multiple files simultaneously. This ... |
| serverfile | `write_file` | Create a new file or completely overwrite an existing fil... |
| serverfile | ... | +9 more tools, see [tools/serverfile.md](tools/serverfile.md) |

## Available Services

### serverfile (14 tools)

serverfile

- [View all tools](tools/serverfile.md)
- Tools: `read_file`, `read_text_file`, `read_media_file`, `read_multiple_files`, `write_file`, `edit_file`, `create_directory`, `list_directory`, `list_directory_with_sizes`, `directory_tree`, `move_file`, `search_files`, `get_file_info`, `list_allowed_directories`

## How to Use

1. Find the tool you need in the Quick Reference table above
2. Read detailed documentation from `tools/{service-name}.md`
3. Execute using the syntax below

## Execution Syntax

```bash
python executor.py <service-name> <tool-name> '<json-params>'
```

### Example

```bash
python executor.py serverfile read_file '{"head":10,"path":"...","tail":10}'
```

## Refresh Tool Docs

If the MCP tools change, refresh the docs:

```bash
python refresh_tool_docs.py
```
