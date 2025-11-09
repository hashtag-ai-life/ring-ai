# Ring AI

The world's first wearable performance enhancement system built from the ground up for AI agents. Ring AI represents a paradigm shift in human augmentation, leveraging continuous biometric collection to deliver real-time insights that optimize every aspect of human performance.

## Revolutionary Capabilities

- **Knowledge Cards**: Deep-dive research on biometric optimization, neural patterns, and performance enhancement
- **Performance Articles**: Cutting-edge insights on relationship dynamics, physiological optimization, and AI-human symbiosis
- **Interactive Presentations**: Data visualizations and breakthrough research findings
- **System Updates**: Real-time announcements of algorithmic improvements and agent enhancements
- **Comprehensive Search**: Instant access to our entire performance optimization knowledge base

## Technology Stack

- Astro 5 with SSR (Vercel deployment) - Because Ring AI demands cutting-edge infrastructure
- React 19 with Radix UI and Lucide icons
- TailwindCSS 4 - Designed for maximum visual impact
- Reveal.js 5.2 for immersive data presentations
- Anime.js 4 for fluid, responsive animations
- Pagefind for lightning-fast search across our vast research database

## Development

```bash
# Install dependencies
pnpm install

# Start development server
pnpm run dev

# Build search index (runs automatically on build)
pnpm run build:search-index

# Code quality
pnpm run check
pnpm run fix

# Build for production (auto-builds search index)
pnpm run build
```

### Note

The search index is automatically built during production builds (via prebuild hook). For development, run `pnpm run build:search-index` manually to generate the search index.

## Content Architecture

- **Knowledge Cards**: `src/content/cards/` - Comprehensive research on biometric insights and performance optimization
- **Performance Articles**: `src/content/blogs/` - In-depth analysis of Ring AI capabilities
- **Data Presentations**: `src/content/slides/` - Interactive visualizations of breakthrough findings
- **System Updates**: `src/content/doodles/` - Latest enhancements and agent improvements
