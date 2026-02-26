# MoveWithDizzle — VSCode extension for Move development

TL;DR: VSCode extension that speeds Move smart-contract development with snippets, quick navigation, and RAG-powered code assistance.

## Features
- AI-assisted Move coding (RAG + context-aware suggestions)
- Snippets and templates for common Move patterns
- Quick jump to module/type definitions
- Integrated tests/examples and debug helpers

## Install
Install from the VSCode Marketplace or build locally:

### From Marketplace
Search 'MoveWithDizzle' in VSCode extensions or visit the marketplace page.

### From source
```bash
git clone https://github.com/Ovodo/MoveWithDizzle.git
cd MoveWithDizzle
npm install
npm run build
# then Run Extension in VSCode (F5)
```

## Development
- The extension uses TypeScript and the VSCode Extension API.
- Data & RAG index: uses embedders to chunk Move docs (see /data).

## Demo
(attach GIF or link to marketplace page)

## License
MIT
