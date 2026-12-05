---
title: 'Apus'
tagline: 'A web platform for drone-survey businesses and their clients'
lang: en
slug: 'apus'
featured: true
order: 3
draft: false

role: 'Full-Stack Developer · UI/UX Designer · Tester · System Administrator'
periodStart: '2026-11'
periodEnd: null
status: 'in progress'
domain: 'Drone survey data delivery'
teamSize: 1
cover: null
links:
  - { label: 'Website', url: 'https://apusmaps.com' }
  - { label: 'App', url: 'https://app.apusmaps.com' }

lede: 'A multi-tenant platform where a drone-survey business uploads what a flight produced — **orthophoto maps, 3D meshes, 360° panoramas and 360 video links** — and its clients open, measure and discuss that data in the browser and get **PDF reports** built from snapshots. My own product, built solo: design, code, tests and infrastructure.'

figures:
  - label: 'Pull requests'
    value: '44'
    note: 'merged in about three weeks (numbered up to #45)'
  - label: 'Tests'
    value: '≈520'
    note: 'Vitest cases in 65 files, plus 6 SQL scripts for the access rules'
  - label: 'Models / RLS policies'
    value: '14 / 42'
    note: 'row-level security is forced on every table'
  - label: 'Domain decisions'
    value: '58'
    note: 'numbered and recorded in the domain docs'

pains:
  - pain: 'Large survey files (GeoTIFFs, meshes) are slow to send and need desktop GIS software on the client side'
    solution: 'Data is converted to web formats (PMTiles, GLB) and opened directly in the browser, streamed with HTTP range reads'
  - pain: 'Each client must see only their own projects'
    solution: 'Per-project access grants plus Postgres row-level security on every table; clients also see only deliverables that are ready'
  - pain: 'Clients need measurements but have no GIS skills'
    solution: 'Distance and area on maps (ellipsoidal, via Turf) and a point-to-point ruler on 3D meshes, right in the browser'
  - pain: 'Building a client report by hand is tedious'
    solution: '"Add to report" captures a view together with its measurements; a background job assembles the PDF'
  - pain: 'Storage cost has to stay bounded per customer'
    solution: 'A per-organization quota (50 GiB by default), reserved atomically before an upload starts and released on delete or failure'
  - pain: 'Discussion about a site is scattered across email and messengers'
    solution: 'Per-project chat and mission comments, bound to the same access rules as the data'
  - pain: 'Files must not leak through shareable URLs'
    solution: 'There is no public bucket: files go through an edge Worker that checks a short-lived token scoped to one project'

glossary:
  - term: 'Organization'
    definition: 'The tenant: one drone business. Every row carries its `organizationId`, and the database isolates tenants from each other.'
  - term: 'Mission'
    definition: 'One flight within a project, with a flight date, the deliverable types it is expected to produce, comments and reports.'
  - term: 'Deliverable'
    definition: 'One output file of a mission: orthophoto, 3D mesh, 360° tour or a YouTube 360 link. Its status moves `PENDING` → `READY` / `FAILED` and is set only by the system.'
  - term: 'Orthophoto / PMTiles'
    definition: 'A georeferenced aerial map. A GeoTIFF is converted to a single PMTiles file that the browser reads with HTTP range requests.'
  - term: 'Snapshot'
    definition: 'A captured view of a deliverable: an image, the camera or map state and any measurement. It goes into a report draft.'
  - term: 'Report'
    definition: 'A named PDF of up to 20 snapshots from one mission, built by a background job.'
  - term: 'Asset token'
    definition: 'A 10-minute JWT scoped to one `<organization>/<project>/` storage prefix. The edge Worker checks it before serving a file.'

highlights:
  - title: 'Multi-tenant security in the database'
    meta: '14 models · 42 policies'
    intro: 'Tenant isolation is enforced by Postgres, not by remembering a filter in every query.'
    points:
      - 'Every request runs its queries as a restricted database role inside a transaction that carries the user''s JWT claims; the policies read those claims'
      - 'A second, privileged client exists only for background jobs and a few documented exceptions'
      - '`organizationId` is copied onto child tables and tied by composite foreign keys, so a row cannot point at another tenant''s parent'
      - 'The application role cannot write a deliverable''s status at all; only the system sets `READY` or `FAILED`'
      - 'The policies are covered by 6 SQL test scripts'

  - title: 'Edge asset proxy'
    meta: 'Cloudflare Worker'
    intro: 'Large map tiles and 3D models are served from object storage through a stateless Worker.'
    points:
      - 'The app mints a short-lived token scoped to one project prefix after the database confirms read access; the Worker verifies it without any database lookup'
      - 'Supports HTTP range and conditional requests, which PMTiles needs'
      - 'Hardening: path traversal rejection, `nosniff`, a sandboxing CSP and a CORS allow-list'
      - 'The client retries with a fresh token on 401, so an expired token does not break the map'

  - title: 'Upload pipeline and storage quota'
    meta: 'browser → storage directly'
    intro: 'Files go from the browser straight to object storage; the server only signs and verifies.'
    points:
      - 'The quota is reserved with a single conditional `UPDATE` before a presigned upload URL is issued, so there is no race'
      - 'The server checks that the object exists with the expected size before marking a deliverable ready'
      - 'A cron job every 15 minutes releases the quota of uploads that never arrived'
      - 'A staged queue reads previews locally before upload: map bounds, mesh triangle counts, a panorama thumbnail'

  - title: 'Snapshot reports to PDF'
    meta: 'background job'
    intro: 'Users capture views in any viewer and get a generated PDF.'
    points:
      - 'A snapshot stores the image and the view state (map position or mesh camera) with measurement points, so it can be reopened'
      - 'Drafts live on the server, one per person per mission, limited to 20 snapshots, and count against the quota'
      - 'Generation is an event-driven job with two retries and a failure handler; a missing image becomes a placeholder page'
      - 'A cron every 5 minutes fails reports stuck for more than 30 minutes, and a failed report can be retried'

  - title: 'Project chat built in-house'
    meta: 'text · voice · photos'
    intro: 'Chosen over a hosted chat SDK to keep data and access rules in one place.'
    points:
      - 'Messages, reactions, replies and photos are Postgres tables under the same row-level security as projects: losing project access removes chat access'
      - 'Voice messages (up to 3 minutes) and photos reuse the existing upload and quota path'
      - 'After a write the server sends a content-free "changed" signal; open clients refetch through the API, so access checks still apply'
      - 'Covered by the largest router test file and 4 SQL test scripts'

stack:
  - group: 'Frontend'
    items:
      - { name: 'Next.js 16', key: true }
      - { name: 'React 19', key: true }
      - { name: 'TypeScript', key: true }
      - { name: 'tRPC client', key: true }
      - { name: 'Tailwind CSS 4' }
      - { name: 'shadcn / Base UI' }
      - { name: 'TanStack Query' }
      - { name: 'MapLibre GL + PMTiles' }
      - { name: 'three.js / react-three-fiber' }
      - { name: 'Photo Sphere Viewer' }
      - { name: 'Turf' }
  - group: 'Backend'
    items:
      - { name: 'tRPC 11', key: true }
      - { name: 'Inngest', key: true }
      - { name: 'Zod 4' }
      - { name: 'react-pdf' }
      - { name: 'AWS S3 SDK' }
      - { name: 'jose (JWT)' }
  - group: 'Data'
    items:
      - { name: 'PostgreSQL (Supabase)', key: true }
      - { name: 'Prisma 6', key: true }
      - { name: 'Row-level security', key: true }
      - { name: 'Cloudflare R2', key: true }
      - { name: 'Supabase Realtime' }
  - group: 'Infrastructure'
    items:
      - { name: 'Vercel', key: true }
      - { name: 'Cloudflare Workers', key: true }
      - { name: 'Cloudflare DNS / Email Routing' }
      - { name: 'Supabase Auth' }
      - { name: 'Resend' }
  - group: 'Testing & tooling'
    items:
      - { name: 'Vitest', key: true }
      - { name: 'SQL RLS tests' }
      - { name: 'pnpm' }
      - { name: 'ESLint' }

resumeBlock:
  role: 'Full-Stack Developer · UI/UX Designer · Tester · System Administrator'
  period: 'November 2026 - Present'
  summary: 'My own multi-tenant web platform for drone-survey businesses: staff upload orthophoto maps, 3D meshes and 360° panoramas, and their clients view, measure and discuss the data in the browser and receive PDF reports. Built solo, from design to infrastructure.'
  bullets:
    - 'Designed and built the whole product alone: UI/UX, a Next.js and tRPC application, the database, background jobs, an edge Worker and the infrastructure.'
    - 'Enforced **tenant isolation with Postgres row-level security** (14 models, 42 policies), covered by SQL test scripts.'
    - 'Built **in-browser viewers and measurement** for orthophoto maps (PMTiles), 3D meshes and 360° panoramas.'
    - 'Implemented a **direct-to-storage upload pipeline** with an atomic per-organization quota and an **edge Worker** that serves files only with short-lived, project-scoped tokens.'
    - 'Built **snapshot-to-PDF reports** as background jobs and an in-house **project chat** with live updates; wrote about 520 tests and documented 58 domain decisions.'
  stackLine: 'TypeScript · Next.js 16 · React 19 · tRPC · Prisma 6 · PostgreSQL · Supabase · Cloudflare R2 / Workers · Inngest · MapLibre · three.js · Tailwind CSS 4 · Vitest'

description: 'A solo-built multi-tenant platform for drone-survey businesses: browser viewers for maps, 3D meshes and panoramas, tenant isolation in Postgres and PDF reports.'
ogImage: null
---

## Who the product is for

The customer is a drone-survey business. After every flight it has large files to hand over to clients:
orthophoto maps, 3D meshes, panoramas. Without a platform that means sending archives, asking clients to
install desktop GIS software and building reports by hand.

Apus gives the business an organization with three roles (admin, operator and client) in one application.
Staff organize work into projects and missions; each client signs in and sees only the projects they were granted.

## About the numbers

The figures are counts from the working tree and the pull request history as of 5 December 2026.
The project is under active development and is not measured by users or revenue here.
