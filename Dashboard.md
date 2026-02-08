# DCM Dashboard

The DCM Dashboard is a premium, real-time monitoring interface for the Data Context Manager system. Built with modern web technologies, it provides comprehensive visibility into agent activities, sessions, routing decisions, and system health metrics.

## Overview

The DCM Dashboard is deployed at `http://localhost:3848` and serves as the primary user interface for monitoring and managing the DCM platform. The interface implements glassmorphism design principles with real-time WebSocket updates, providing a responsive and visually sophisticated monitoring experience.

Key characteristics:

- **Real-time Updates**: WebSocket-powered live data streaming for instant visibility into system state
- **Premium Design**: Glassmorphism aesthetic with backdrop blur effects, gradient borders, and smooth animations
- **Responsive Layout**: Adaptive grid system supporting desktop, tablet, and mobile viewports
- **Dark Mode Native**: Built on oklch color space with optimized contrast and readability
- **Type-Safe**: Full TypeScript implementation with strict typing throughout
- **Performant**: Optimized rendering with React 19 concurrent features and lazy loading

## Tech Stack

### Core Framework

- **Next.js 16**: App Router architecture with server-side rendering, incremental static regeneration, and API routes
- **React 19**: Latest React capabilities including concurrent rendering, Suspense enhancements, and improved hooks
- **TypeScript**: Full type safety across codebase with strict configuration

### Styling & Components

- **Tailwind CSS 4**: Utility-first CSS framework with advanced features like nested grouping and CSS variables
- **shadcn/ui**: High-quality, unstyled component library built on Radix UI primitives
- **Radix UI**: Headless UI components providing accessibility and flexibility without opinionated styling

### Data Visualization

- **Recharts**: React charting library for area charts, bar charts, pie charts, and custom visualizations
- **SVG-based**: Responsive charts with smooth animations and interactive tooltips

### State Management & Networking

- **Server Components**: Next.js server components for initial data fetching and server-side rendering
- **WebSocket**: Native browser WebSocket API for real-time data streams
- **Fetch API**: Built-in HTTP client for REST API communication with DCM backend

### Styling Features

- **CSS Animations**: 8 custom animations (pulse, fade-in, slide-up, scale-in, bounce, shimmer, glow, float)
- **Backdrop Filters**: Glassmorphism effects using CSS backdrop-blur and opacity
- **CSS Grid**: Advanced grid layouts with auto-placement and responsive columns
- **CSS Variables**: Theme-aware color system with oklch color space

## Pages

### 1. Dashboard (/)

The main landing page providing at-a-glance system health and performance metrics.

**Components:**

- **Health Gauge**: Large circular gauge displaying overall system health percentage (0-100%) with color coding (red/orange/yellow/green)
- **KPI Cards**: Gridded cards showing key metrics with sparkline charts:
  - Total Sessions (current session count)
  - Total Actions (lifetime action count)
  - Average Response Time (milliseconds)
  - Success Rate (percentage)
  - Active Agents (count)
  - Tool Utilization (percentage)
- **Area Chart**: Actions over time displaying 24-hour trend with x-axis labels (hourly) and y-axis showing action count
- **Bar Chart**: Tool distribution showing usage frequency for top 10 tools
- **Live Activity Feed**: Recent 10 events in reverse chronological order with timestamps, event type, and agent name

**Real-time Updates**: Metrics refresh every 5 seconds via WebSocket

### 2. Live Activity (/live)

Real-time event streaming interface for monitoring active system operations.

**Components:**

- **Event Stream**: Scrolling list of incoming events with 500ms debouncing to prevent overwhelming updates. Each event shows:
  - Timestamp (relative, e.g., "2 seconds ago")
  - Event type badge (session-start, action-execute, tool-call, etc.)
  - Agent identifier
  - Brief event description
  - Expandable JSON payload for details
- **System Load Gauges**: Three semi-circle gauges displaying:
  - CPU Usage (0-100%)
  - Memory Usage (0-100%)
  - Active Connections (count)
  - Color-coded thresholds (green <60%, yellow 60-80%, red >80%)
- **Agent Topology Grid**: Visual representation of active agents showing:
  - Agent name and ID
  - Current status (active/idle)
  - Task count
  - Success rate percentage
  - Last activity timestamp

**Real-time Updates**: Events stream via persistent WebSocket connection

### 3. Sessions (/sessions)

Comprehensive session management interface with filtering and search capabilities.

**Features:**

- **Session List**: Table displaying:
  - Session ID (UUID)
  - Status badge (active/ended/error)
  - Start time (relative timestamp)
  - Duration (for ended sessions)
  - Agent count (number of agents involved)
  - Action count (operations performed)
  - Tool count (unique tools used)
  - Last activity timestamp
- **Filter Options**:
  - Status: Active, Ended, Error (multi-select)
  - Date range: Today, Last 7 days, Last 30 days, Custom
- **Search**: Real-time search across session ID and agent names with 300ms debouncing
- **Sorting**: Click column headers to sort (ASC/DESC) on any field
- **Pagination**: 20 items per page with navigation controls
- **Delete Action**: Bulk delete with confirmation dialog

### 4. Session Detail (/sessions/[id])

Detailed view of individual session with comprehensive activity timeline.

**Sections:**

- **Session Header**: 
  - Session ID and status badge
  - Start/end times with total duration
  - Primary agent and session metadata
- **Timeline View**: Vertical timeline showing session progression:
  - **Request Cards**: User requests with method, endpoint, parameters, timestamp
  - **Task Items**: Task assignments to agents with status (pending/running/completed)
  - **Action Entries**: Individual actions executed with tool name, parameters, result summary
  - **Activity Cards**: System events (connections, disconnections, errors)
- **Metadata Panels**:
  - Participants (agents involved with role and contribution count)
  - Summary statistics (total actions, total duration, success rate)
  - Tools used (table of tool names, call counts, success rates)
  - Errors (if any, with stack traces and timestamps)

### 5. Projects (/projects)

Project overview and management interface displaying project-level metrics.

**Features:**

- **Project List**: Table showing:
  - Project name (clickable)
  - Description
  - Environment (dev/staging/production badge)
  - KPI cards inline:
    - Session count
    - Action count
    - Agent count
  - Created date
  - Last activity
  - Actions menu (view, edit, delete)
- **Search**: Filter projects by name or description
- **Sorting**: By creation date, activity date, or session count
- **Delete**: Bulk delete with confirmation
- **Pagination**: 15 items per page

### 6. Project Detail (/projects/[id])

Project-specific monitoring dashboard with comprehensive analytics.

**Sections:**

- **Project Header**: Project name, description, environment, creation date
- **KPI Overview**: Project-level metrics (sessions, actions, agents, success rate)
- **Sessions Tab**: Filtered session list for this project only
- **Metrics Tab**:
  - Area chart showing action timeline specific to project
  - Pie chart showing tool distribution for this project
  - Agent contribution bar chart
  - Success rate trend line
- **Action History Tab**: Chronological list of all actions with filters and search
- **Settings**: Project configuration (read-only or editable by admin)

### 7. Agents (/agents)

System-wide agent statistics and monitoring interface.

**Features:**

- **Statistics Summary**:
  - Total agents registered
  - Active agents (in real-time)
  - Average success rate
  - Average response time
- **Agent List**: Table displaying:
  - Agent name and ID
  - Status (active/idle/offline)
  - Type (builtin/custom)
  - Task count (current/lifetime)
  - Success rate (percentage)
  - Last activity
  - Response time (milliseconds)
- **Type Distribution Pie Chart**: Visual breakdown of builtin vs custom agents
- **Filter & Search**: By agent type, status, name
- **Agent Click**: Navigate to agent detail view

### 8. Agent Detail (/agents/[id])

Individual agent performance and activity analysis.

**Sections:**

- **Agent Profile**:
  - Agent name and ID
  - Type (builtin/custom)
  - Status and uptime
  - Configuration (if applicable)
- **Performance Metrics**:
  - Success rate (percentage)
  - Average response time (milliseconds)
  - Total tasks executed (lifetime)
  - Active tasks (current)
  - Error count
- **Task History Timeline**:
  - Task name and parameters
  - Execution time
  - Result (success/failure)
  - Tool used
  - Timestamp
  - Expandable details for each task
- **Success Rate Trend**: Line chart showing success rate over time (7-day window)
- **Tool Usage**: Bar chart showing frequency of tools called by this agent

### 9. Tools (/tools)

Tool usage analytics and effectiveness metrics across the system.

**Features:**

- **Tool Usage Analytics**:
  - Total tools available
  - Most used tools
  - Average success rate across tools
  - Average execution time
- **Tool List**: Table displaying:
  - Tool name and ID
  - Category (builtin/custom)
  - Call count (lifetime)
  - Success rate (percentage)
  - Failure count
  - Average execution time (milliseconds)
  - Last used timestamp
- **Type Distribution Pie Chart**: Builtin vs custom tools
- **Top Tools Bar Chart**: Horizontal bar chart showing call frequency for top 15 tools
- **Success Rate Distribution**: Histogram showing tool reliability patterns
- **Filter & Search**: By category, name, or success rate range
- **Performance Ranking**: Sort by success rate, usage frequency, or execution time

### 10. Routing (/routing)

Keyword-to-tool mapping management and testing interface.

**Features:**

- **Routing Table**: Display all keyword-tool mappings:
  - Keyword (search term)
  - Assigned tool
  - Score (confidence/priority)
  - Match count (times matched)
  - Last matched timestamp
  - Edit/delete actions
- **Routing Tester**:
  - Input field for keyword query
  - Real-time routing suggestions as you type
  - Display matched tool(s) with confidence score
  - Show alternative suggestions
  - Visual feedback (match score with color coding)
- **Add/Edit Mapping**: Modal form with:
  - Keyword input
  - Tool selector dropdown
  - Score slider (0-100)
  - Save/cancel actions
- **Bulk Operations**: Import CSV, export current mappings
- **Analytics**: Bar chart showing match frequency by keyword

### 11. Messages (/messages)

Inter-agent message history and communication analysis.

**Features:**

- **Message Stream**: Chronological list of messages with:
  - Timestamp (relative)
  - From agent (sender)
  - To agent (recipient)
  - Message type (request/response/event)
  - Status badge (sent/delivered/failed)
  - Expandable payload JSON
- **Filters**:
  - By sender agent
  - By recipient agent
  - By message type
  - Date range
- **Search**: Full-text search across message payloads
- **JSON Viewer**: Expandable/collapsible JSON payload display with syntax highlighting
- **Retry**: Resend failed messages
- **Export**: Download message history as JSON or CSV

### 12. Context (/context)

Agent context state browser and management interface.

**Features:**

- **Context Stats**:
  - Total context entries
  - Total context size (bytes)
  - Average context per agent
  - Context hit rate (percentage)
- **Context Browser**:
  - By agent (dropdown/filter)
  - Tree view of context structure
  - Search within context
  - Filter by context type (state/memory/history/custom)
- **Type Distribution Pie Chart**: Visual breakdown of context types by frequency
- **Context Details**:
  - Context key/path
  - Data type
  - Value (truncated with preview)
  - Size (bytes)
  - Last updated timestamp
  - Expandable full value view
- **Timeline**: Context change history with timestamps and before/after comparisons

## Design System

### Glassmorphism Components

All cards and panels implement the glassmorphism design pattern:

- **Backdrop Blur**: `backdrop-blur-xl` (12px blur) creating frosted glass effect
- **Background**: Semi-transparent backgrounds with opacity 0.8-0.95 using oklch color space
- **Border Gradient**: Subtle gradient borders using `from-white/20 to-white/5` for elegant contrast
- **Shadow**: Soft shadows with `shadow-xl` for depth without harshness
- **Border Radius**: Consistent `rounded-2xl` for modern appearance

### CSS Animations

Eight custom animations provide smooth, sophisticated user interactions:

1. **Pulse**: Gentle pulsing effect for live indicators (2 second duration, infinite loop)
2. **Fade-in**: Smooth opacity transition from 0 to 1 (0.6 second duration, ease-in-out)
3. **Slide-up**: Elements entering from bottom with simultaneous fade (0.5 second duration)
4. **Scale-in**: Elements smoothly scaling from 0.95 to 1 (0.4 second duration)
5. **Bounce**: Playful bounce effect for notifications (0.6 second duration, cubic-bezier timing)
6. **Shimmer**: Loading skeleton shimmer effect (1.5 second duration, animated gradient)
7. **Glow**: Ambient glow effect for alerts (2 second duration, infinite loop)
8. **Float**: Subtle floating motion for dashboard cards (4 second duration, infinite loop)

### Color System

**Dark Mode Base** (oklch color space):

- **Background**: `oklch(15% 0.02 250)` - Deep blue-black
- **Surface**: `oklch(25% 0.02 250)` - Card backgrounds
- **Border**: `oklch(40% 0.01 250)` - Subtle dividers
- **Text Primary**: `oklch(95% 0.01 250)` - Main content
- **Text Secondary**: `oklch(70% 0.01 250)` - Secondary content
- **Accent**: `oklch(70% 0.25 280)` - Interactive elements
- **Success**: `oklch(65% 0.20 140)` - Positive indicators
- **Warning**: `oklch(70% 0.18 70)` - Caution indicators
- **Error**: `oklch(65% 0.22 20)` - Error states
- **Info**: `oklch(65% 0.20 270)` - Informational elements

### Responsive Grid

- **Desktop**: 12-column grid with 24px gap
- **Tablet (768px)**: 8-column grid with 20px gap
- **Mobile (640px)**: 4-column grid with 16px gap

### shadcn/ui Components Used

- **Card**: Base component for all dashboard sections
- **Button**: Interactive elements with variants (default, secondary, ghost, destructive)
- **Badge**: Status labels and category tags
- **Tabs**: Multi-section interfaces (metrics, sessions, actions)
- **Dialog**: Modals for add/edit operations
- **Input**: Text fields for search and filters
- **Select**: Dropdown menus for filters
- **Checkbox**: Multi-select options
- **Slider**: Score and range inputs
- **DatePicker**: Date range selection
- **Toast/Sonner**: Notifications for user actions
- **Tooltip**: Hover-based help text

### Typography

- **Headings**: Inter font family, weights 600-700
- **Body**: Inter font family, weight 400, line-height 1.6
- **Monospace**: JetBrains Mono for code/JSON displays, weight 400

## Configuration

### Environment Variables

Create `.env.local` in the dashboard root directory:

```bash
NEXT_PUBLIC_API_URL=http://localhost:3847
NEXT_PUBLIC_WS_URL=ws://localhost:3849
```

**Variables:**

- `NEXT_PUBLIC_API_URL`: Base URL for REST API calls to DCM backend (port 3847)
- `NEXT_PUBLIC_WS_URL`: WebSocket endpoint for real-time data streaming (port 3849)

### Build Configuration

The Next.js configuration includes:

- **Image Optimization**: Enabled with custom loader for optimized image delivery
- **Compression**: Gzip and Brotli enabled in production
- **Performance**: Code splitting, dynamic imports for route-based chunks
- **Type Checking**: TypeScript strict mode enabled
- **Linting**: ESLint integration with Next.js recommended rules

## Development

### Getting Started

See [[Getting-Started]] for initial project setup and environment configuration.

### Development Server

Start the development server with hot module reloading:

```bash
npm run dev
```

The dashboard will be available at `http://localhost:3848` with:

- Fast Refresh enabled for instant updates on file changes
- Source map generation for debugging
- Request logging in console
- Type checking on each change

### Building for Production

Create optimized production build:

```bash
npm run build
npm start
```

Production build includes:

- Minified JavaScript and CSS
- Image optimization
- Static file caching headers
- Server-side rendering optimizations

### Development Workflow

1. **Create new page**: Add file to `app/` directory with `page.tsx`
2. **Add component**: Create in `components/` with TypeScript types
3. **Style**: Use Tailwind CSS classes with custom animations
4. **Test**: Manual testing in browser, automated tests optional
5. **Deploy**: Push to repository, deployment runs automatically

### TypeScript Configuration

- **Strict Mode**: Enabled for maximum type safety
- **JSX Runtime**: React 19 with automatic JSX transform
- **Path Aliases**: `@/` maps to project root for cleaner imports
- **Module Resolution**: Node-style resolution with Next.js extensions

### Hot Reload Features

- **Fast Refresh**: Preserves component state during edits
- **CSS-in-JS**: Tailwind CSS hot reload without full page refresh
- **API Changes**: Automatic WebSocket reconnection on server restart
- **Error Overlay**: Browser overlay displays build errors instantly

## Architecture

### Page Organization

```
app/
├── layout.tsx           # Root layout with providers
├── page.tsx             # Dashboard (/)
├── live/
│   └── page.tsx         # Live Activity (/live)
├── sessions/
│   ├── page.tsx         # Sessions list (/sessions)
│   └── [id]/
│       └── page.tsx     # Session detail (/sessions/[id])
├── projects/
│   ├── page.tsx         # Projects list (/projects)
│   └── [id]/
│       └── page.tsx     # Project detail (/projects/[id])
├── agents/
│   ├── page.tsx         # Agents list (/agents)
│   └── [id]/
│       └── page.tsx     # Agent detail (/agents/[id])
├── tools/
│   └── page.tsx         # Tools (/tools)
├── routing/
│   └── page.tsx         # Routing (/routing)
├── messages/
│   └── page.tsx         # Messages (/messages)
└── context/
    └── page.tsx         # Context (/context)
```

### Component Structure

```
components/
├── dashboard/           # Dashboard-specific components
├── charts/              # Recharts wrappers
├── gauges/              # Custom gauge components
├── timeline/            # Timeline components
├── layout/              # Layout components (header, sidebar)
└── shared/              # Shared utilities
```

### Data Flow

1. **Server Components**: Initial data fetch and server-side rendering
2. **Client Components**: Interactive elements and real-time updates
3. **WebSocket**: Persistent connection for live data
4. **API Routes**: Optional backend integration points
5. **State Management**: React hooks for local component state

## Related Documentation

- [[Getting-Started]] - Initial setup and installation
- [[Configuration]] - Detailed configuration options
- [[Architecture]] - System-wide architecture overview
- [[API-Reference]] - DCM API endpoint documentation
