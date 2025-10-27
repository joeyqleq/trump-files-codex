# THE TRUMP FILES - COMPLETE RECREATION MEGA PROMPT

**Purpose:** This prompt allows any AI model to recreate the entire Trump Files website from scratch, matching the current state and completing all remaining work.

**Prerequisites Before Starting:**
- Empty directory with only: `.env.local`, `fonts/` directory, `orange_hero.glb` file, `public/` directory with contents
- MCP servers running: Serena (context), MagicUI (components), Neon (database), shadcn
- Node.js 20+ and npm installed

---

## PHASE 1: PROJECT INITIALIZATION (30 minutes)

### Step 1: Create Next.js Boilerplate
```bash
npx create-next-app@latest . --typescript --tailwind --app --no-src-dir --import-alias "@/*"
```

**Configuration choices:**
- TypeScript: Yes
- ESLint: Yes
- Tailwind CSS: Yes
- App Router: Yes
- Import alias: @/*
- Turbopack: No

### Step 2: Install All Dependencies

```bash
npm install @clerk/nextjs@^6.34.0 \
  @hookform/resolvers@^5.2.2 \
  @neondatabase/serverless@^1.0.2 \
  @radix-ui/react-dialog@^1.1.15 \
  @radix-ui/react-dropdown-menu@^2.1.16 \
  @radix-ui/react-icons@^1.3.2 \
  @radix-ui/react-label@^2.1.7 \
  @radix-ui/react-navigation-menu@^1.2.14 \
  @radix-ui/react-select@^2.2.6 \
  @radix-ui/react-separator@^1.1.7 \
  @radix-ui/react-slider@^1.3.6 \
  @radix-ui/react-slot@^1.2.3 \
  @radix-ui/react-switch@^1.2.6 \
  @radix-ui/react-tabs@^1.1.13 \
  @radix-ui/react-tooltip@^1.2.8 \
  @react-three/drei@^10.7.6 \
  @react-three/fiber@^9.4.0 \
  @tanstack/react-table@^8.21.3 \
  class-variance-authority@^0.7.1 \
  clsx@^2.1.1 \
  d3@^7.9.0 \
  framer-motion@^12.23.24 \
  lucide-react@^0.546.0 \
  next@^16.0.0 \
  pg@^8.16.3 \
  react@19.2.0 \
  react-dom@19.2.0 \
  react-hook-form@^7.65.0 \
  recharts@^3.3.0 \
  tailwind-merge@^3.3.1 \
  tailwindcss-animate@^1.0.7 \
  three@^0.180.0 \
  zod@^4.1.12
```

```bash
npm install -D @types/d3@^7.4.3 \
  @types/three@^0.180.0 \
  @tailwindcss/postcss@^4 \
  cross-env@^10.1.0 \
  shadcn@^3.5.0 \
  tw-animate-css@^1.4.0
```

### Step 3: Configure shadcn/ui

Create `components.json`:
```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "app/globals.css",
    "baseColor": "neutral",
    "cssVariables": true,
    "prefix": ""
  },
  "iconLibrary": "lucide",
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  },
  "registries": {
    "@magicui": "https://magicui.design/r/{name}.json",
    "@aceternity": "https://ui.aceternity.com/r/{name}.json",
    "@originui": "https://originui.com/r/{name}.json",
    "@cult": "https://cult-ui.com/r/{name}.json",
    "@kibo": "https://www.kibo-ui.com/r/{name}.json",
    "@reui": "https://reui.io.design/r/{name}.json"
  }
}
```

**Install shadcn components:**
```bash
npx shadcn@latest add button card input select separator slider switch tabs tooltip badge skeleton dialog dropdown-menu label navigation-menu
```

**Install MagicUI components using MCP:**
Use the MagicUI MCP server to install:
- magic-card
- animated-shiny-text
- interactive-hover-button
- pulsating-button
- warp-background (note: later removed from hero)
- retro-grid

---

## PHASE 2: FONT & STYLING SETUP (20 minutes)

### Step 1: Font Configuration

The `fonts/` directory already contains:
- Arctic Guardian variants: `ArcticGuardian-Grad.otf`, `ArcticGuardian-GradientItalic.otf`, `ArcticGuardian-3D.otf`, `ArcticGuardian-Laser.otf`, etc.
- Epilogue: Regular body font files

Create `app/fonts.ts`:
```typescript
import localFont from "next/font/local";

export const arctic_guardian = localFont({
  src: [
    {
      path: "../public/fonts/ArcticGuardian-Grad.otf",
      weight: "400",
      style: "normal",
    },
  ],
  variable: "--font-arctic-grad",
});

export const arctic_guardian_3d = localFont({
  src: [
    {
      path: "../public/fonts/ArcticGuardian-3D.otf",
      weight: "400",
      style: "normal",
    },
  ],
  variable: "--font-arctic-3d",
});

export const arctic_guardian_laser = localFont({
  src: [
    {
      path: "../public/fonts/ArcticGuardian-Laser.otf",
      weight: "400",
      style: "normal",
    },
  ],
  variable: "--font-arctic-laser",
});

export const epilogue = localFont({
  src: [
    {
      path: "../public/fonts/Epilogue-Regular.ttf",
      weight: "400",
      style: "normal",
    },
    {
      path: "../public/fonts/Epilogue-Bold.ttf",
      weight: "700",
      style: "normal",
    },
  ],
  variable: "--font-epilogue",
});
```

### Step 2: Update app/layout.tsx

```typescript
import type { Metadata } from "next";
import { arctic_guardian, arctic_guardian_3d, arctic_guardian_laser, epilogue } from "./fonts";
import "./globals.css";

export const metadata: Metadata = {
  title: "The Trump Files",
  description: "A comprehensive data-driven archive",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" className="dark">
      <body
        className={`${epilogue.variable} ${arctic_guardian.variable} ${arctic_guardian_3d.variable} ${arctic_guardian_laser.variable} font-sans antialiased`}
      >
        <Navigation />
        {children}
      </body>
    </html>
  );
}
```

### Step 3: Configure Tailwind CSS

Update `app/globals.css`:
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: 0 0% 3.9%;
    --foreground: 0 0% 98%;
    --card: 0 0% 3.9%;
    --card-foreground: 0 0% 98%;
    --popover: 0 0% 3.9%;
    --popover-foreground: 0 0% 98%;
    --primary: 20.5 90.2% 48.2%;
    --primary-foreground: 60 9.1% 97.8%;
    --secondary: 0 0% 14.9%;
    --secondary-foreground: 0 0% 98%;
    --muted: 0 0% 14.9%;
    --muted-foreground: 0 0% 63.9%;
    --accent: 0 0% 14.9%;
    --accent-foreground: 0 0% 98%;
    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 0 0% 98%;
    --border: 0 0% 14.9%;
    --input: 0 0% 14.9%;
    --ring: 0 0% 83.1%;
    --radius: 0.5rem;
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground font-sans;
  }
  h1, h2, h3, h4, h5, h6 {
    @apply font-heading;
  }
}

@layer utilities {
  .font-heading {
    font-family: var(--font-arctic-grad);
  }
  .font-arctic-grad {
    font-family: var(--font-arctic-grad);
  }
  .font-arctic-3d {
    font-family: var(--font-arctic-3d);
  }
  .font-arctic-laser {
    font-family: var(--font-arctic-laser);
  }
  .font-sans {
    font-family: var(--font-epilogue);
  }
  .glass-card {
    @apply backdrop-blur-lg bg-white/5 border border-white/10;
  }
  .golden-p-5 {
    @apply py-12 md:py-16 lg:py-20;
  }
  .golden-p-8 {
    @apply py-16 md:py-20 lg:py-24;
  }
}
```

---

## PHASE 3: DATABASE CONNECTION (15 minutes)

### Step 1: Verify .env.local

The `.env.local` file should already contain:
```
DATABASE_URL=postgresql://neondb_owner:npg_UtmAiIbTx51q@ep-fancy-queen-aaooa4ag-pooler.westus3.azure.neon.tech/neondb?sslmode=require&channel_binding=require
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_Z2l2aW5nLWJlYWdsZS0yMC5jbGVyay5hY2NvdW50cy5kZXYk
CLERK_SECRET_KEY=sk_test_MHIqfFtkbT0SwRnlHmS45c2qWXbXS6bvD0WcaBzk7r
```

### Step 2: Create Database Client

Create `lib/db.ts`:
```typescript
import { Pool, neonConfig } from '@neondatabase/serverless';

neonConfig.fetchConnectionCache = true;

const pool = new Pool({ connectionString: process.env.DATABASE_URL });

export { pool };
```

### Step 3: Create TypeScript Interfaces

Create `types/database.ts`:
```typescript
export interface AICompleteTrumpData {
  entry_number: number;
  title: string;
  synopsis: string;
  category: string;
  subcategory: string;
  phase: string;
  age: number;
  start_year: number;
  date_start: string | null;
  date_end: string | null;
  duration_days: number | null;
  fucked_up_score: string; // numeric string
  fucked_up_rank: string; // numeric string
  danger: number;
  authoritarianism: number;
  lawlessness: number;
  insanity: number;
  absurdity: number;
  credibility_risk: number;
  recency_intensity: number;
  impact_scope: number;
  rationale_short: string;
  all_keywords: string[];
}
```

### Step 4: Database Information

**Neon Project Details:**
- Project ID: `orange-block-53737929`
- Project Name: `trump`
- Branch: `br-muddy-bonus-aalybvz7` (production/default)
- Database: `neondb`
- Primary View: `ai_complete_trump_data` (~700 entries)
- Individual Scores Table: `trump_individual_scores`

**Key Database Views:**
- `ai_complete_trump_data` - Complete joined data with all scores and metadata
- `trump_fucked_up_ranking` - Pre-calculated rankings

**You can use Neon MCP tools to query:**
```typescript
// Example using MCP
call_mcp_tool("run_sql", {
  params: {
    projectId: "orange-block-53737929",
    databaseName: "neondb",
    sql: "SELECT * FROM ai_complete_trump_data LIMIT 10"
  }
})
```

---

## PHASE 4: CORE COMPONENTS (45 minutes)

### Step 1: Create TrumpFilesBrand Component

Create `components/TrumpFilesBrand.tsx`:
```typescript
import { cn } from "@/lib/utils";

interface TrumpFilesBrandProps {
  className?: string;
  size?: "sm" | "md" | "lg" | "xl" | "2xl" | "3xl" | "4xl" | "5xl";
}

const ORANGE_GRADIENT = "bg-gradient-to-r from-orange-500 via-orange-400 to-red-500 bg-clip-text text-transparent";

export const TrumpFilesBrand = ({
  className,
  size = "md",
}: TrumpFilesBrandProps) => {
  const sizeClasses = {
    sm: "text-sm",
    md: "text-base",
    lg: "text-xl",
    xl: "text-2xl",
    "2xl": "text-3xl",
    "3xl": "text-4xl",
    "4xl": "text-5xl",
    "5xl": "text-7xl",
  };

  return (
    <div className={cn("flex flex-wrap gap-2 lg:gap-3", className)}>
      <span className={cn("font-arctic-grad", sizeClasses[size], ORANGE_GRADIENT)}>
        THE
      </span>
      <span className={cn("font-arctic-laser italic", sizeClasses[size], ORANGE_GRADIENT)}>
        TRUMP
      </span>
      <span className={cn("font-arctic-3d", sizeClasses[size], ORANGE_GRADIENT)}>
        FILES
      </span>
    </div>
  );
};

export const TrumpFilesHeading = ({
  className,
  ...props
}: React.HTMLAttributes<HTMLHeadingElement>) => {
  return (
    <h1
      className={cn("font-heading", ORANGE_GRADIENT, className)}
      {...props}
    />
  );
};
```

### Step 2: Create Navigation Component

Create `components/Navigation.tsx`:
```typescript
"use client";

import Link from "next/link";
import { usePathname } from "next/navigation";
import { TrumpFilesBrand } from "./TrumpFilesBrand";
import { cn } from "@/lib/utils";

export default function Navigation() {
  const pathname = usePathname();

  const links = [
    { href: "/", label: "Home" },
    { href: "/catalog", label: "Catalog" },
    { href: "/visualizer", label: "Visualizer" },
    { href: "/wtf", label: "WTF?" },
  ];

  return (
    <nav className="sticky top-0 z-50 backdrop-blur-lg bg-black/50 border-b border-white/10">
      <div className="container mx-auto px-4">
        <div className="flex items-center justify-between h-16">
          <Link href="/" className="flex items-center gap-2">
            <TrumpFilesBrand size="lg" />
          </Link>
          <ul className="flex gap-8">
            {links.map((link) => (
              <li key={link.href}>
                <Link
                  href={link.href}
                  className={cn(
                    "text-sm font-medium transition-all px-3 py-2 rounded-lg",
                    pathname === link.href
                      ? "bg-gradient-to-r from-orange-500/30 to-red-500/30 text-orange-400"
                      : "text-foreground/70 hover:text-foreground hover:bg-white/5"
                  )}
                >
                  {link.label}
                </Link>
              </li>
            ))}
          </ul>
        </div>
      </div>
    </nav>
  );
}
```

### Step 3: Create 3D Orange Hero Component

Create `components/OrangeHero.tsx`:
```typescript
"use client";

import { useRef } from "react";
import { Canvas, useFrame, useLoader } from "@react-three/fiber";
import { OrbitControls, Environment, Float } from "@react-three/drei";
import { GLTFLoader } from "three/examples/jsm/loaders/GLTFLoader.js";
import * as THREE from "three";

function OrangeModel() {
  const gltf = useLoader(GLTFLoader, "/orange_hero.glb");
  const meshRef = useRef<THREE.Group>(null);

  useFrame((state) => {
    if (!meshRef.current) return;
    
    // Gentle rotation
    meshRef.current.rotation.y += 0.002;
    
    // Subtle mouse follow
    const mouse = state.mouse;
    meshRef.current.rotation.x = mouse.y * 0.1;
  });

  return (
    <Float
      speed={2}
      rotationIntensity={0.3}
      floatIntensity={0.4}
    >
      <primitive
        ref={meshRef}
        object={gltf.scene}
        scale={3.5}
        position={[0, -1, 0]}
      />
    </Float>
  );
}

export default function OrangeHero() {
  return (
    <div className="h-full w-full">
      <Canvas
        camera={{ position: [0, 0, 5], fov: 50 }}
        gl={{ alpha: true, antialias: true }}
      >
        <ambientLight intensity={0.5} />
        <directionalLight position={[10, 10, 5]} intensity={1} />
        <pointLight position={[-10, -10, -5]} intensity={0.5} />
        <OrangeModel />
        <OrbitControls
          enableZoom={false}
          enablePan={false}
          minPolarAngle={Math.PI / 3}
          maxPolarAngle={Math.PI / 2}
        />
        <Environment preset="sunset" />
      </Canvas>
    </div>
  );
}
```

---

## PHASE 5: API ROUTES (30 minutes)

### Step 1: Catalog Data API

Create `app/api/catalog-data/route.ts`:
```typescript
import { NextResponse } from 'next/server';
import { pool } from '@/lib/db';

export async function GET() {
  try {
    const result = await pool.query(`
      SELECT * FROM ai_complete_trump_data 
      ORDER BY fucked_up_rank::numeric ASC
    `);
    
    return NextResponse.json(result.rows);
  } catch (error) {
    console.error('Database error:', error);
    return NextResponse.json({ error: 'Failed to fetch data' }, { status: 500 });
  }
}
```

### Step 2: Visualizer Data API

Create `app/api/visualizer-data/route.ts`:
```typescript
import { NextResponse } from 'next/server';
import { pool } from '@/lib/db';

export async function GET() {
  try {
    const result = await pool.query(`
      SELECT * FROM ai_complete_trump_data 
      WHERE danger IS NOT NULL 
      AND absurdity IS NOT NULL
      ORDER BY entry_number
    `);
    
    return NextResponse.json(result.rows);
  } catch (error) {
    console.error('Database error:', error);
    return NextResponse.json({ error: 'Failed to fetch data' }, { status: 500 });
  }
}
```

### Step 3: Individual Entry API

Create `app/api/entry/[entry_number]/route.ts`:
```typescript
import { NextResponse } from 'next/server';
import { pool } from '@/lib/db';

export async function GET(
  request: Request,
  { params }: { params: { entry_number: string } }
) {
  try {
    const result = await pool.query(
      'SELECT * FROM ai_complete_trump_data WHERE entry_number = $1',
      [params.entry_number]
    );
    
    if (result.rows.length === 0) {
      return NextResponse.json({ error: 'Entry not found' }, { status: 404 });
    }
    
    return NextResponse.json(result.rows[0]);
  } catch (error) {
    console.error('Database error:', error);
    return NextResponse.json({ error: 'Failed to fetch entry' }, { status: 500 });
  }
}
```

---

## PHASE 6: HOME PAGE (45 minutes)

Create `app/page.tsx`:
```typescript
"use client";

import dynamic from "next/dynamic";
import Link from "next/link";
import { motion } from "framer-motion";
import { Button } from "@/components/ui/button";
import { InteractiveHoverButton } from "@/components/ui/interactive-hover-button";
import { PulsatingButton } from "@/components/ui/pulsating-button";
import { Badge } from "@/components/ui/badge";
import { Database, BarChart3, Shield, Zap } from "lucide-react";
import { TrumpFilesHeading } from "@/components/TrumpFilesBrand";
import { MagicCard } from "@/components/ui/magic-card";

const OrangeHero = dynamic(() => import("@/components/OrangeHero"), {
  ssr: false,
  loading: () => (
    <div className="w-full h-full flex items-center justify-center">
      <div className="animate-pulse text-2xl text-primary">
        Loading 3D Model...
      </div>
    </div>
  ),
});

const features = [
  {
    icon: Database,
    title: "700+ Documented Entries",
    description: "Meticulously structured data with sources, scores, and fact-checks.",
  },
  {
    icon: BarChart3,
    title: "Interactive Visualizations",
    description: "Discover patterns and relationships with D3.js-powered charts.",
  },
  {
    icon: Shield,
    title: "Fact-Checked",
    description: "Every entry includes rigorous fact-checking and source verification.",
  },
  {
    icon: Zap,
    title: "Real-time Analysis",
    description: "Thermal scoring system for danger, lawlessness, and absurdity metrics.",
  },
];

export default function Home() {
  return (
    <div className="min-h-screen">
      {/* Hero Section */}
      <section className="relative overflow-hidden h-screen flex items-center pt-20">
        <div className="absolute inset-0 bg-gradient-to-br from-orange-500/10 via-background to-purple-500/10" />
        <div className="container mx-auto px-4 relative z-10 h-full flex items-center">
          <div className="grid lg:grid-cols-2 gap-12 items-center w-full">
            <div className="lg:col-span-1">
              <motion.div
                initial={{ opacity: 0, x: -50 }}
                animate={{ opacity: 1, x: 0 }}
                transition={{ duration: 0.8 }}
                className="space-y-6 text-center lg:text-left"
              >
                <Badge className="bg-gradient-to-r from-orange-500/20 to-red-500/20 text-orange-500 border-orange-500/30">
                  The Definitive Data-Driven Encyclopedia of Political Absurdity
                </Badge>
                <div className="flex flex-wrap gap-3 justify-center lg:justify-start">
                  <span className="font-arctic-grad text-5xl lg:text-7xl bg-gradient-to-r from-orange-500 via-orange-400 to-red-500 bg-clip-text text-transparent">THE</span>
                  <span className="font-arctic-laser italic text-5xl lg:text-7xl bg-gradient-to-r from-orange-500 via-orange-400 to-red-500 bg-clip-text text-transparent">TRUMP</span>
                  <span className="font-arctic-3d text-5xl lg:text-7xl bg-gradient-to-r from-orange-500 via-orange-400 to-red-500 bg-clip-text text-transparent">FILES</span>
                </div>
                <p className="text-base lg:text-lg text-foreground/80 max-w-xl mx-auto lg:mx-0 leading-relaxed">
                  A comprehensive, data-driven archive of the 45th U.S. President's most controversial and impactful moments. Explore, analyze, and understand the data behind the headlines.
                </p>
                <div className="flex gap-4 pt-4 justify-center lg:justify-start">
                  <Link href="/catalog">
                    <InteractiveHoverButton>
                      Explore The Files
                    </InteractiveHoverButton>
                  </Link>
                  <Link href="/visualizer">
                    <PulsatingButton>
                      Visualize The Data
                    </PulsatingButton>
                  </Link>
                </div>
              </motion.div>
            </div>

            <div className="lg:col-span-1 flex items-center justify-center">
              <motion.div
                initial={{ opacity: 0, scale: 0.9 }}
                animate={{ opacity: 1, scale: 1 }}
                transition={{ duration: 0.8, delay: 0.2 }}
                className="relative h-[350px] lg:h-[450px] w-full"
              >
                <OrangeHero />
              </motion.div>
            </div>
          </div>
        </div>
      </section>

      {/* Features Section */}
      <section className="golden-p-8 border-t border-white/10">
        <div className="container mx-auto px-4">
          <motion.div
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.6 }}
            className="text-center mb-12"
          >
            <TrumpFilesHeading className="text-3xl lg:text-4xl font-bold mb-4">
              An Unprecedented Archive of a Presidency
            </TrumpFilesHeading>
            <p className="text-lg text-foreground/70 max-w-2xl mx-auto">
              Our platform provides the tools to dissect, analyze, and comprehend the events that shaped a tumultuous era in American history.
            </p>
          </motion.div>

          <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            {features.map((feature, index) => (
              <motion.div
                key={feature.title}
                initial={{ opacity: 0, y: 20 }}
                animate={{ opacity: 1, y: 0 }}
                transition={{ duration: 0.6, delay: index * 0.1 }}
              >
                <MagicCard className="glass-card border-white/10 p-6 h-full hover:border-primary/30 transition-all duration-300">
                  <feature.icon className="h-10 w-10 text-primary mb-4" />
                  <h3 className="text-xl font-semibold mb-2 font-heading">
                    {feature.title}
                  </h3>
                  <p className="text-foreground/70">{feature.description}</p>
                </MagicCard>
              </motion.div>
            ))}
          </div>
        </div>
      </section>
    </div>
  );
}
```

---

## PHASE 7: CATALOG PAGE (1 hour)

Create `app/catalog/page.tsx` with:
- Fetch from `/api/catalog-data`
- Search filter (title, synopsis, keywords)
- Collapsible category filter buttons (8 color-coded categories)
- Phase filter dropdown
- Multi-row responsive grid (md:grid-cols-2 lg:grid-cols-3)
- Comprehensive MagicCard components showing:
  - Rank badge, phase badge
  - Title, category, synopsis (3-line clamp)
  - Date and duration
  - Fucked-up Score prominently
  - 5 animated progress bars (Danger, Authoritarianism, Lawlessness, Insanity, Absurdity)
  - Keywords (first 3 + count)
  - Copy link button

**Key Features:**
```typescript
// Category color system
const getCategoryColor = (category: string) => {
  const colors: Record<string, string> = {
    'Insurrection': 'from-orange-500/20 to-red-500/20 border-orange-500 text-orange-400',
    'Corruption': 'bg-orange-500/20 border-orange-500 text-orange-400',
    'Obstruction': 'bg-yellow-500/20 border-yellow-500 text-yellow-400',
    'Legal': 'bg-blue-500/20 border-blue-500 text-blue-400',
    'Political': 'bg-purple-500/20 border-purple-500 text-purple-400',
    'Foreign Policy': 'bg-green-500/20 border-green-500 text-green-400',
    'Ethics': 'bg-pink-500/20 border-pink-500 text-pink-400',
    'Business': 'bg-cyan-500/20 border-cyan-500 text-cyan-400',
  };
  return colors[category] || 'bg-gray-500/20';
};

// Animated progress bars
<motion.div
  initial={{ width: 0 }}
  animate={{ width: `${(danger / 10) * 100}%` }}
  transition={{ duration: 1, delay: 0.1 }}
  className="h-2 bg-gradient-to-r from-orange-500 to-red-500 rounded-full"
/>
```

---

## PHASE 8: VISUALIZER PAGE (1.5 hours)

Create `app/visualizer/page.tsx` with D3.js charts:
- Fetch from `/api/visualizer-data`
- Chart builder controls (sidebar)
- 4 chart types: Bar, Line, Scatter, Heatmap
- Dynamic X/Y axis selection
- Animated chart rendering
- Hover tooltips
- Quick insights section

**D3 Implementation Notes:**
```typescript
// Orange gradient for bars
const gradient = defs.append("linearGradient")
  .attr("id", "orange-gradient")
  .attr("x1", "0%").attr("y1", "0%")
  .attr("x2", "0%").attr("y2", "100%");
gradient.append("stop").attr("offset", "0%").attr("stop-color", "#FF8C00");
gradient.append("stop").attr("offset", "50%").attr("stop-color", "#FF6500");
gradient.append("stop").attr("offset", "100%").attr("stop-color", "#FF4500");

// Use gradient: .style("fill", "url(#orange-gradient)")
```

---

## PHASE 9: ENTRY DETAIL PAGE (45 minutes)

Create `app/entry/[entry_number]/page.tsx`:
- Fetch from `/api/entry/[entry_number]`
- Display full entry details
- All 8 AI scoring dimensions with animated displays
- Thermal coloring based on score values
- Orange gradient styling throughout
- Keywords display
- Rationale section
- Timeline information

---

## PHASE 10: WTF PAGE (30 minutes)

Create `app/wtf/page.tsx`:
- RetroGrid animated background
- Toggle between "Detailed" and "TL;DR" versions
- Content explaining the project purpose
- Magazine-style layout with Trump imagery

---

## REMAINING WORK TO COMPLETE

### CRITICAL ISSUES TO FIX:

1. **Visualizer Legend Overlap**
   - X-axis labels overlapping
   - Need rotation or stagger
   - Apply orange gradient to "DATA VISUALIZER" title

2. **Typography Consistency**
   - Apply orange gradient to ALL Arctic Guardian text site-wide
   - Random word formatting in paragraphs (bold, size, orange, animations)
   - Replace remaining red colors with orange throughout

3. **Complete Original 11 Tasks:**

**HIGH PRIORITY:**
- ✅ Task #2: Hero redesign (DONE)
- ✅ Task #5: Multi-font "THE TRUMP FILES" (DONE on hero/catalog)
- ⬜ Task #1: Complete typography audit
- ⬜ Task #6: Navigation redesign (centered glass island with hover effects)

**MEDIUM PRIORITY:**
- ⬜ Task #4: WTF section content overhaul (use new modern layout)
- ⬜ Task #10: Database preview charts (4 SVGUI charts before footer):
  - Pie chart: Categories distribution
  - Radar chart: Score metrics across phases
  - Line chart: Entries over time
  - Bar chart: Financial burden per phase
- ⬜ Task #9: Mission statement section (InteractiveGrid bg + GlowingShadow border)

**LOWER PRIORITY:**
- ⬜ Task #3: GradientBlinds background on main page
- ⬜ Task #7: Complete red → orange gradient replacement everywhere
- ⬜ Task #8: DecryptedText animation on Arctic Guardian text
- ⬜ Task #11: ASCII art footer with flickering effect

### NEW VISUALIZER REQUIREMENTS:

Add multiple chart types to visualizer:
- **Radar chart** for scoring dimensions
- **Pie chart** for category distribution  
- **Venn diagram** for category overlaps
- **Financial timeline chart**
- **Relationship mermaid diagram**
- Highlight stats + text explanations per chart
- Ensure tooltips on all datapoints
- Cross-correlate data for predictive insights

---

## DEVELOPMENT WORKFLOW

### Running the Project:
```bash
npm run dev
# Server runs on http://localhost:3000
```

### Building:
```bash
npm run build
```

### Checking Types:
```bash
npx tsc --noEmit
```

---

## CRITICAL REMINDERS

1. **Database:** Use Neon MCP or direct queries to `ai_complete_trump_data` view
2. **Colors:** ALWAYS use orange gradients, never plain red
3. **Fonts:** Only Arctic Guardian (headings/brand) and Epilogue (body)
4. **Brand Consistency:** "THE TRUMP FILES" always uses 3 Arctic Guardian variants with orange gradient
5. **Component Libraries:** Use shadcn + MagicUI MCPs for components
6. **3D Model:** Don't add `data-oid` attributes to Three.js components (causes hydration errors)
7. **Glass Effects:** Use `backdrop-blur-lg bg-white/5 border border-white/10`
8. **Orange Gradient Constant:** `bg-gradient-to-r from-orange-500 via-orange-400 to-red-500 bg-clip-text text-transparent`

---

## FILE STRUCTURE REFERENCE

```
trumpfiles.fun-warp/
├── app/
│   ├── fonts.ts
│   ├── globals.css
│   ├── layout.tsx
│   ├── page.tsx (home)
│   ├── catalog/
│   │   └── page.tsx
│   ├── visualizer/
│   │   └── page.tsx
│   ├── wtf/
│   │   └── page.tsx
│   ├── entry/
│   │   └── [entry_number]/
│   │       └── page.tsx
│   └── api/
│       ├── catalog-data/
│       │   └── route.ts
│       ├── visualizer-data/
│       │   └── route.ts
│       └── entry/
│           └── [entry_number]/
│               └── route.ts
├── components/
│   ├── Navigation.tsx
│   ├── OrangeHero.tsx
│   ├── TrumpFilesBrand.tsx
│   └── ui/ (shadcn components)
├── lib/
│   ├── db.ts
│   └── utils.ts
├── types/
│   └── database.ts
├── public/
│   ├── fonts/ (Arctic Guardian + Epilogue)
│   ├── orange_hero.glb
│   └── [other assets]
├── .env.local
├── components.json
├── package.json
├── tsconfig.json
└── PROJECT_JOURNAL.md
```

---

## SUCCESS CRITERIA

The project is complete when:

1. ✅ All pages load without errors
2. ✅ Database connection working with ~700 entries
3. ✅ Typography consistent (Arctic Guardian + Epilogue only)
4. ✅ "THE TRUMP FILES" uses 3-font combo everywhere with orange gradient
5. ✅ All text in orange gradients (no plain red)
6. ✅ 3D model loads and animates smoothly
7. ✅ Catalog shows cards with animated progress bars
8. ✅ Visualizer has multiple working chart types with tooltips
9. ✅ Entry detail pages display all data correctly
10. ⬜ Navigation is centered glass island with hover effects
11. ⬜ WTF page has modern content layout
12. ⬜ Database preview charts section exists on homepage
13. ⬜ Mission statement section with special effects
14. ⬜ Footer with ASCII art
15. ⬜ All 11 original tasks completed

---

## ESTIMATED TOTAL TIME: 8-10 hours

**Breakdown:**
- Phase 1-3: 1 hour (setup)
- Phase 4-6: 2 hours (core components + home)
- Phase 7-9: 3 hours (catalog + visualizer + entry pages)
- Phase 10: 30 min (WTF page)
- Remaining work: 3-4 hours (all tasks + polish)

---

## FINAL NOTES

- Update `PROJECT_JOURNAL.md` after each major phase
- Test in browser frequently (especially after database changes)
- Use Playwright MCP to verify visual state
- Batch file operations for efficiency
- Focus on HIGH priority tasks first
- Orange gradients everywhere!
- Keep "THE TRUMP FILES" brand consistent
- Have fun! This is a unique, data-driven political satire project

**Good luck recreating The Trump Files! 🍊**
