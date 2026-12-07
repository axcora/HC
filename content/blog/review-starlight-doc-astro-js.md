---
layout: blog-detil.cax
title: Docus - Astro Starlight Docs Template - Documentation, Blog, Landing in 2026: What Makes It Stand Out
description: Astro Starlight docs template with documentation, blog, landing page, search, sidebar, dark mode. MDX ready, SEO auto, fast, own 100% source, one-time.
image: astro/astrodocumentationwebsite_ltdbcx.jpg
date: 2026-12-07
tags:
  - astro
  - starlight
  - documentation-template
  - docs-template
  - blog-template
  - astro-template
  - documentation-website
  - jamstackthemes
---

## Introduction

Building a modern online presence for software projects, open-source libraries, or SaaS tools frequently presents a frustrating architectural challenge. Engineering teams are forced to make uncomfortable trade-offs between speed, customization, and maintainability. In typical configurations, organizations deploy one platform for their marketing landing page, another dedicated engine for technical product documentation, and a third platform for content marketing and announcements. This fragmented approach leads to inconsistent user interfaces, split analytics, fragmented search indexes, and unnecessary software subscriptions.

When documentation sites are built independently from marketing channels, design drift occurs. Dark mode toggles behave differently across subdomains, navigation bars disconnect users from core documentation paths, and mobile navigation breaks consistency. Furthermore, popular hosted documentation services charge ongoing monthly subscription fees while locking software teams into proprietary configuration schemas and closed ecosystems.

The **Docus - Astro Starlight Docs Template - Documentation, Blog, Landing** solves this ecosystem fragmentation by unifying technical documentation, a feature-packed blog, a high-converting product landing page, and pricing tables into a single codebase. Built directly on top of the Astro framework and Starlight documentation library, it establishes a high-performance foundation designed for developers who demand complete control over their source code, zero ongoing licensing costs, and fast page delivery.

## What is Docus - Astro Starlight Docs Template - Documentation, Blog, Landing?

The [Docus - Astro Starlight Docs Template - Documentation, Blog, Landing](/themes/astro/starlight-doc-astro-js/) is a complete, production-ready website template engineered specifically for developer-focused products, API services, open-source packages, and digital software products. It combines the structured documentation mechanics of Astro Starlight with content-rich marketing components. Rather than requiring developers to piece together third-party documentation frameworks alongside standalone Astro templates, Docus delivers an all-in-one repository containing every structural layout necessary to market, document, and publish updates for a modern software product.

At its core, Docus leverages Astro's static site generation capabilities and Starlight's documentation architecture. Content across the system is organized using structured JSON configuration files and flexible MDX (Markdown with JSX) documents. This separation of layout logic and content allows software creators to edit documentation and write articles using standard Markdown syntax while embedding rich visual components directly into their pages whenever necessary.

Designed around developer ownership, Docus requires no mandatory content management system (CMS) or cloud lock-in. Purchasing the template grants full, 100% source code ownership under a single one-time payment model. Developers can host the generated static assets on any cloud provider, host locally, or connect the system to an optional headless CMS if desired. Whether you are launching an API client, maintaining a complex framework, or selling a SaaS utility, Docus establishes an integrated digital foundation.

## Key Features of Docus - Astro Starlight Docs Template - Documentation, Blog, Landing

### Native Astro Starlight Integration and Fast Static Performance

Docus is constructed directly upon Astro and its official documentation framework, Starlight. By inheriting Astro's zero-JS-by-default output model, Docus strips away unnecessary client-side runtime overhead. Documentation pages, landing sections, and blog posts render into hyper-lean HTML and inline CSS during the build process. This static output delivers ultra-fast loading times, minimal layout shifts, and exceptional scores across Lighthouse performance metrics. The integration with Starlight guarantees compliance with documentation standards, ensuring clean typographic hierarchies and reliable layout resilience across viewport sizes.

### Comprehensive MDX and JSON-Based Content Management

Managing structural content and documentation hierarchies in Docus is straightforward and predictable. Navigation trees, sidebar groups, header link arrays, and pricing structures are controlled through structured JSON files. Meanwhile, deep technical articles, documentation pages, and blog posts are written in standard MDX format. MDX allows technical writers to incorporate dynamic React, Vue, or Astro components directly inside standard Markdown text. You can render interactive alert boxes, tabbed code snippets, custom callouts, or data tables alongside basic textual content without altering the core codebase.

### Built-in Search, Theme Toggling, and Navigation Sidebar

User experience is elevated through standard UI features integrated right out of the box. Docus comes equipped with an instant search mechanism accessible via universal keyboard shortcuts (`Ctrl + K` or `Cmd + K`). Visitors can index and search across your entire documentation library and blog archives without loading external search scripts. Additionally, the template includes a theme toggle supporting Dark, Light, and System Auto modes. The multi-level navigation sidebar organizes deep documentation structures logically, providing clear indicators for active sections, collapsible categories, and responsive drawer toggles for mobile devices.

### Integrated Blog System with Tags, Categories, and Pagination

Content marketing is essential for software adoption, and Docus includes a complete blog system designed for technical publishing. The blog module supports taxonomy categorization, allowing technical writers to assign tags and categories to posts for targeted filtering. Archive layouts handle post listings cleanly with built-in pagination, preventing long lists of articles from degrading page load times. Each blog post includes metadata slots for author details, reading time estimates, publish dates, and hero images, making it ready for product changelogs, technical tutorials, and release announcements.

### Landing Page, Pricing Layout, and Group Index Cards

Docus bridges the gap between technical documentation and product marketing by providing a pre-designed product landing page and pricing table. The hero layout captures user attention with clear calls-to-action, product highlight badges, and repository link buttons. For complex documentation structures, Docus features group index pages powered by interactive card grids. Group index cards allow creators to present visual summaries of major documentation categories—such as "Getting Started", "API Reference", or "SDK Guides"—enabling readers to navigate directly to their desired topics.

### Automated SEO and Full Source Code Ownership

Search engine visibility is configured out of the box within Docus. The template automatically generates essential SEO metadata tags, OpenGraph images, Twitter cards, canonical URLs, and structured data schemas across all pages, documentation nodes, and blog articles. Search engines can index your technical content cleanly without requiring manual plugin configurations. Furthermore, buying Docus grants 100% source code ownership for a one-time fee of $65. There are no monthly billing tiers, traffic caps, or developer seat limitations.

### Static Pages and Contact Form Integration

Beyond documentation and blogging, digital products require standard static pages such as "About Us", "Terms of Service", "Order Confirmation", and support pages. Docus provides built-in page layouts tailored for these general information needs, ensuring consistent typography and structural alignment across every URL path. Additionally, an integrated contact form layout is provided to handle user inquiries, feedback submissions, or sales outreach, allowing prospective clients and developers to communicate with your team directly from the website.

## Configuring Docus - Astro Starlight Docs Template - Documentation, Blog, Landing

Understanding how to set up and configure the **Docus - Astro Starlight Docs Template - Documentation, Blog, Landing** is simple due to its clean code structure and modular file organization. The repository is organized into distinct directories for source assets, configuration, content files, and UI layouts.

```text
docus-project/
├── public/              # Static assets (images, favicon, icons)
├── src/
│   ├── components/      # UI components (Hero, Cards, ThemeToggle, Search)
│   ├── content/
│   │   ├── docs/        # MDX files for technical documentation
│   │   └── blog/        # MDX files for blog posts and changelogs
│   ├── data/            # JSON files for navigation, pricing, and site config
│   ├── layouts/         # Page templates and document wrappers
│   └── pages/           # Astro routes (index, blog, pricing, contact, static)
├── astro.config.mjs     # Astro and Starlight configuration settings
└── package.json         # Project dependencies and script declarations
```

### Installation and Local Environment Setup

To install and run Docus on your local workstation, ensure you have Node.js (v18 or higher) installed. Clone your purchased source repository, navigate to the root directory in your terminal, and execute the standard installation commands:

```bash
# Install dependencies using npm
npm install

# Alternatively, use pnpm or yarn
pnpm install

# Start the local development server
npm run dev
```

Once the development server starts, open your browser to `http://localhost:4321` to preview your site. Changes made to MDX files or JSON configs reflect instantly via Astro's fast hot module replacement (HMR).

### Sidebar Configuration and Documentation Groups

Docus separates sidebar structure from presentation. To modify documentation groups, collapsible categories, and sidebar links, edit the central JSON configuration file located at `src/data/sidebar.json`. 

```json
[
  {
    "label": "Getting Started",
    "collapsed": false,
    "items": [
      { "label": "Introduction", "link": "/docs/introduction/" },
      { "label": "Installation", "link": "/docs/installation/" },
      { "label": "Folder Structure", "link": "/docs/folder-structure/" }
    ]
  },
  {
    "label": "Core Configuration",
    "collapsed": true,
    "items": [
      { "label": "Sidebar Setup", "link": "/docs/sidebar-config/" },
      { "label": "Static Pages", "link": "/docs/static-pages/" }
    ]
  }
]
```

Modifying this structure automatically updates the rendered navigation menu across all documentation routes, ensuring zero broken links or mismatched sidebar trees.

### Building Group Index Pages with Card Grids

To help visitors navigate deep documentation sets, Docus allows you to build category index pages using card grid components. You can create a group index page inside `src/pages/docs/guides.astro` or as an `index.mdx` file within a documentation directory:

```mdx
---
title: "Developer Guides"
description: "Explore comprehensive guides for configuring and extending Docus."
---

import CardGrid from '../../components/CardGrid.astro';
import Card from '../../components/Card.astro';

?CardGrid?
  ?Card 
    title="Installation & Setup" 
    icon="rocket" 
    href="/docs/installation"
    description="Learn how to install node modules, set up environment variables, and run Docus locally."
  /?
  ?Card 
    title="Sidebar Customization" 
    icon="setting" 
    href="/docs/sidebar-config"
    description="Customize documentation groups, nested navigation links, and drawer items using JSON."
  /?
  ?Card 
    title="Blog & Content Creation" 
    icon="document" 
    href="/docs/blog-setup"
    description="Publish technical articles, handle categories, add tags, and manage post pagination."
  /?
?/CardGrid?
```

### Creating Custom Static Pages

Adding custom static pages like "About", "Order", or legal terms requires creating a standard Astro file under `src/pages/`. For example, creating `src/pages/about.astro` allows you to deliver static company information using Docus layout wrappers:

```astro
---
import MainLayout from '../layouts/MainLayout.astro';
---

?MainLayout title="About Us" description="Learn more about our team and software mission."?
  ?section class="container mx-auto py-12 px-4"?
    ?h1 class="text-4xl font-bold mb-6"?About Our Platform?/h1?
    ?p class="text-lg leading-relaxed text-gray-700 dark:text-gray-300"?
      This title about your static page article provides detailed insight into our technology stack, mission, and company background.
    ?/p?
  ?/section?
?/MainLayout?
```

### Publishing Blog Posts and Configuring Pagination

Blog posts are stored within the `src/content/blog/` directory as MDX or Markdown files. Every post includes a frontmatter block defining title, date, author, tags, and category:

```mdx
---
title: "Release v2.0: Introducing Starlight Enhancements"
pubDate: 2026-12-07
author: "Engineering Team"
tags: ["release", "astro", "starlight"]
category: "Changelog"
image: "/images/blog/release-v2.jpg"
description: "Explore the new features, performance speedups, and layout updates in version 2.0."
---

We are excited to announce the immediate availability of version 2.0. This release optimizes build times and adds dynamic card components...
```

Blog pagination settings can be customized inside `src/data/siteConfig.json`. Adjusting the `postsPerPage` parameter controls how many articles display before triggering archive pagination links:

```json
{
  "siteName": "Astro Docus",
  "blog": {
    "postsPerPage": 6,
    "showTags": true,
    "showCategories": true
  }
}
```

### Implementing the Contact Form

Docus includes a pre-styled contact form layout within `src/pages/contact.astro`. The form is built using semantic HTML markup and utility classes, allowing you to easily point the submission action to your backend endpoint, serverless function, or third-party form service (such as Formspree, FormSubmit, or Netlify Forms):

```html
?form action