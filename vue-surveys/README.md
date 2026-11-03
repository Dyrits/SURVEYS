# Vue 3 + TypeScript + Vite

This template should help get you started developing with Vue 3 and TypeScript in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about the recommended Project Setup and IDE Support in the [Vue Docs TypeScript Guide](https://vuejs.org/guide/typescript/overview.html#project-setup).

## Dependency verification (November 2026)

Use Node.js 26.13.0 LTS, `npm ci` and `npm run build`. Compatible Axios, Vite 6 and Vue updates reduce the frontend audit from 13 findings (including one critical) to three moderate minimatch tooling findings. The TypeScript source alias and ESM Vite configuration were repaired so the existing production-build command works. A local browser check with a fixture API covered listing surveys, opening a survey, selecting a score and submitting the expected JSON. The actual Java backend, database, Docker images and hosted deployment were not tested. The frontend still uses its existing localhost API URL; this is not a production deployment configuration.
