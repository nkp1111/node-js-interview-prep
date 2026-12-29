# Volume 1: JavaScript, TypeScript & Node.js Interview Preparation Guide

> **100 Deep-Dive Interview Questions & Mental Models for Backend Developers**
>
> **Coverage:** 40 JavaScript · 30 TypeScript · 30 Node.js  
> **Difficulty Split:** 30% Beginner (30) · 40% Intermediate (40) · 30% Advanced (30)  
> **Format:** Analogy → Technical Answer → Practical Code Example → Common Mistakes → Memory Hook → Follow-up Question  
> **Baseline Versions:** ECMAScript 2024+ · TypeScript 5.x · Node.js 20/22 LTS (version-specific behavior noted inline)

---

## How to Use This Guide

This is **Volume 1** of a two-volume series. It focuses on building rock-solid conceptual understanding and interview-ready explanations from fundamentals to advanced backend engineering. (**Volume 2**—a separate workbook of 100+ scenario-based, debugging, and cross-concept questions—builds directly on these foundations.)

For every question, practice this three-step loop:

1. **Read the analogy** until you can picture *why* the feature exists.
2. **Cover the technical answer and explain it out loud** in 60–90 seconds, then check the exact terminology and nuances you missed.
3. **Trace the code example before reading its output note**, and try answering the follow-up question from memory.

---

## Table of Contents

- [At-a-Glance Difficulty and Section Map](#at-a-glance-difficulty-and-section-map)
- [Part 1: JavaScript (Questions 1–40)](#part-1-javascript-questions-140)
  - [JavaScript Beginner (Q1–Q12)](#javascript-beginner-q1q12)
  - [JavaScript Intermediate (Q13–Q28)](#javascript-intermediate-q13q28)
  - [JavaScript Advanced (Q29–Q40)](#javascript-advanced-q29q40)
- [Part 2: TypeScript (Questions 41–70)](#part-2-typescript-questions-4170)
  - [TypeScript Beginner (Q41–Q49)](#typescript-beginner-q41q49)
  - [TypeScript Intermediate (Q50–Q61)](#typescript-intermediate-q50q61)
  - [TypeScript Advanced (Q62–Q70)](#typescript-advanced-q62q70)
- [Part 3: Node.js (Questions 71–100)](#part-3-nodejs-questions-71100)
  - [Node.js Beginner (Q71–Q79)](#nodejs-beginner-q71q79)
  - [Node.js Intermediate (Q80–Q91)](#nodejs-intermediate-q80q91)
  - [Node.js Advanced (Q92–Q100)](#nodejs-advanced-q92q100)
- [Quick-Revision Cheat Sheet](#quick-revision-cheat-sheet)
- [Glossary of Important Terminology](#glossary-of-important-terminology)

### At-a-Glance Difficulty and Section Map

| Section | Beginner | Intermediate | Advanced | Total |
| :--- | :---: | :---: | :---: | :---: |
| **Part 1: JavaScript** | 12 (Q1–Q12) | 16 (Q13–Q28) | 12 (Q29–Q40) | **40** |
| **Part 2: TypeScript** | 9 (Q41–Q49) | 12 (Q50–Q61) | 9 (Q62–Q70) | **30** |
| **Part 3: Node.js** | 9 (Q71–Q79) | 12 (Q80–Q91) | 9 (Q92–Q100) | **30** |
| **Total** | **30 (30%)** | **40 (40%)** | **30 (30%)** | **100** |

---

### Complete Question Index (Clickable)

<details>
<summary><strong>Expand all 100 questions</strong></summary>

**Part 1: JavaScript (Q1–Q40)**
  - [Q1. How do var, let, and const differ in scope, hoisting, and reassignment?](#question-1-how-do-var-let-and-const-differ-in-scope-hoisting-and-reassignment) — *Beginner*
  - [Q2. What are JavaScript's data types, and how do typeof and null behave?](#question-2-what-are-javascripts-data-types-and-how-do-typeof-and-null-behave) — *Beginner*
  - [Q3. How does implicit and explicit type coercion work, and why should you prefer === over ==?](#question-3-how-does-implicit-and-explicit-type-coercion-work-and-why-should-you-prefer-over-) — *Beginner*
  - [Q4. What is the difference between primitive and reference types in JavaScript?](#question-4-what-is-the-difference-between-primitive-and-reference-types-in-javascript) — *Beginner*
  - [Q5. What are scope and the lexical environment in JavaScript?](#question-5-what-are-scope-and-the-lexical-environment-in-javascript) — *Beginner*
  - [Q6. What is hoisting, and what is the Temporal Dead Zone (TDZ)?](#question-6-what-is-hoisting-and-what-is-the-temporal-dead-zone-tdz) — *Beginner*
  - [Q7. What is the difference between null, undefined, and undeclared variables?](#question-7-what-is-the-difference-between-null-undefined-and-undeclared-variables) — *Beginner*
  - [Q8. How do destructuring, spread, and rest operators work for objects and arrays?](#question-8-how-do-destructuring-spread-and-rest-operators-work-for-objects-and-arrays) — *Beginner*
  - [Q9. How do arrow functions differ from regular functions?](#question-9-how-do-arrow-functions-differ-from-regular-functions) — *Beginner*
  - [Q10. What are the most important array and object methods used in everyday backend code?](#question-10-what-are-the-most-important-array-and-object-methods-used-in-everyday-backend-code) — *Beginner*
  - [Q11. How does error handling work in JavaScript with try, catch, finally, and custom Error classes?](#question-11-how-does-error-handling-work-in-javascript-with-try-catch-finally-and-custom-error-classes) — *Beginner*
  - [Q12. How do ES Modules (import/export) compare to CommonJS (require/module.exports)?](#question-12-how-do-es-modules-importexport-compare-to-commonjs-requiremoduleexports) — *Beginner*
  - [Q13. What is a closure, and how do closures power practical backend patterns?](#question-13-what-is-a-closure-and-how-do-closures-power-practical-backend-patterns) — *Intermediate*
  - [Q14. What are the execution context and the call stack, and how are they created and destroyed?](#question-14-what-are-the-execution-context-and-the-call-stack-and-how-are-they-created-and-destroyed) — *Intermediate*
  - [Q15. How does the this keyword work across different call sites?](#question-15-how-does-the-this-keyword-work-across-different-call-sites) — *Intermediate*
  - [Q16. How do call, apply, and bind work, and when would you use each?](#question-16-how-do-call-apply-and-bind-work-and-when-would-you-use-each) — *Intermediate*
  - [Q17. What is the difference between a shallow copy and a deep copy, and how does structuredClone help?](#question-17-what-is-the-difference-between-a-shallow-copy-and-a-deep-copy-and-how-does-structuredclone-help) — *Intermediate*
  - [Q18. What are Promises, their states, and how does promise chaining propagate values and errors?](#question-18-what-are-promises-their-states-and-how-does-promise-chaining-propagate-values-and-errors) — *Intermediate*
  - [Q19. How do async/await work under the hood, and when should you use Promise.all, Promise.allSettled, Promise.race, and Promise.any?](#question-19-how-do-asyncawait-work-under-the-hood-and-when-should-you-use-promiseall-promiseallsettled-promiserace-and-promiseany) — *Intermediate*
  - [Q20. What is the JavaScript Event Loop, and how does concurrency work on a single thread?](#question-20-what-is-the-javascript-event-loop-and-how-does-concurrency-work-on-a-single-thread) — *Intermediate*
  - [Q21. What is the difference between microtasks and macrotasks, and how do they affect execution order?](#question-21-what-is-the-difference-between-microtasks-and-macrotasks-and-how-do-they-affect-execution-order) — *Intermediate*
  - [Q22. What are higher-order functions, and how do they enable cleaner backend pipelines?](#question-22-what-are-higher-order-functions-and-how-do-they-enable-cleaner-backend-pipelines) — *Intermediate*
  - [Q23. What is currying, and how is it different from partial application?](#question-23-what-is-currying-and-how-is-it-different-from-partial-application) — *Intermediate*
  - [Q24. What are debouncing and throttling, and where do you use each?](#question-24-what-are-debouncing-and-throttling-and-where-do-you-use-each) — *Intermediate*
  - [Q25. What are Map and Set, and when should you choose them over plain objects and arrays?](#question-25-what-are-map-and-set-and-when-should-you-choose-them-over-plain-objects-and-arrays) — *Intermediate*
  - [Q26. How do ES6 classes and inheritance (extends, super, #private) work under the hood?](#question-26-how-do-es6-classes-and-inheritance-extends-super-private-work-under-the-hood) — *Intermediate*
  - [Q27. What are short-circuiting, nullish coalescing (??), and optional chaining (?.), and how do they prevent subtle bugs?](#question-27-what-are-short-circuiting-nullish-coalescing-and-optional-chaining-and-how-do-they-prevent-subtle-bugs) — *Intermediate*
  - [Q28. What are iterables, iterators, and generator functions (function*), and why are they useful for lazy data processing?](#question-28-what-are-iterables-iterators-and-generator-functions-function-and-why-are-they-useful-for-lazy-data-processing) — *Intermediate*
  - [Q29. How do prototypes, the prototype chain, and prototypal inheritance actually work?](#question-29-how-do-prototypes-the-prototype-chain-and-prototypal-inheritance-actually-work) — *Advanced*
  - [Q30. How do WeakMap and WeakSet differ from Map and Set, and how do they prevent memory leaks?](#question-30-how-do-weakmap-and-weakset-differ-from-map-and-set-and-how-do-they-prevent-memory-leaks) — *Advanced*
  - [Q31. How does V8 manage memory and garbage collection (heap spaces, reachability, mark-and-sweep, generational GC)?](#question-31-how-does-v8-manage-memory-and-garbage-collection-heap-spaces-reachability-mark-and-sweep-generational-gc) — *Advanced*
  - [Q32. What are the most common JavaScript memory leaks in long-running applications, and how do you avoid them?](#question-32-what-are-the-most-common-javascript-memory-leaks-in-long-running-applications-and-how-do-you-avoid-them) — *Advanced*
  - [Q33. How do JavaScript closures interact with loops, variable capture, and memory retention?](#question-33-how-do-javascript-closures-interact-with-loops-variable-capture-and-memory-retention) — *Advanced*
  - [Q34. How do Property Descriptors (writable, enumerable, configurable), Object.freeze, and Object.seal work?](#question-34-how-do-property-descriptors-writable-enumerable-configurable-objectfreeze-and-objectseal-work) — *Advanced*
  - [Q35. What are Symbols and well-known symbols (like Symbol.iterator, Symbol.toPrimitive), and when are they useful?](#question-35-what-are-symbols-and-well-known-symbols-like-symboliterator-symboltoprimitive-and-when-are-they-useful) — *Advanced*
  - [Q36. How do Proxy and Reflect work, and what practical problems do they solve?](#question-36-how-do-proxy-and-reflect-work-and-what-practical-problems-do-they-solve) — *Advanced*
  - [Q37. What are common JavaScript performance issues (hidden classes/shapes, megamorphic calls, GC churn, algorithmic mistakes, blocking loops)?](#question-37-what-are-common-javascript-performance-issues-hidden-classesshapes-megamorphic-calls-gc-churn-algorithmic-mistakes-blocking-loops) — *Advanced*
  - [Q38. How does JavaScript handle floating-point arithmetic, BigInt, and safe integers in financial/ID calculations?](#question-38-how-does-javascript-handle-floating-point-arithmetic-bigint-and-safe-integers-in-financialid-calculations) — *Advanced*
  - [Q39. What is dynamic import(), top-level await, and how do circular dependencies behave in ESM vs CJS?](#question-39-what-is-dynamic-import-top-level-await-and-how-do-circular-dependencies-behave-in-esm-vs-cjs) — *Advanced*
  - [Q40. How do you safely cancel async operations in JavaScript using AbortController and AbortSignal?](#question-40-how-do-you-safely-cancel-async-operations-in-javascript-using-abortcontroller-and-abortsignal) — *Advanced*

**Part 2: TypeScript (Q41–Q70)**
  - [Q41. Why use TypeScript, and when is it worth (or not worth) introducing?](#question-41-why-use-typescript-and-when-is-it-worth-or-not-worth-introducing) — *Beginner*
  - [Q42. How do static typing and type inference work in TypeScript?](#question-42-how-do-static-typing-and-type-inference-work-in-typescript) — *Beginner*
  - [Q43. What is the difference between interface and type aliases?](#question-43-what-is-the-difference-between-interface-and-type-aliases) — *Beginner*
  - [Q44. How do union (|) and intersection (&) types work?](#question-44-how-do-union-and-intersection-types-work) — *Beginner*
  - [Q45. What are literal types and as const, and how do they improve type safety?](#question-45-what-are-literal-types-and-as-const-and-how-do-they-improve-type-safety) — *Beginner*
  - [Q46. What are enums in TypeScript, and why do many teams prefer union types or as const objects?](#question-46-what-are-enums-in-typescript-and-why-do-many-teams-prefer-union-types-or-as-const-objects) — *Beginner*
  - [Q47. How do readonly and optional properties (?) work in TypeScript (including exactOptionalPropertyTypes)?](#question-47-how-do-readonly-and-optional-properties-work-in-typescript-including-exactoptionalpropertytypes) — *Beginner*
  - [Q48. What is the difference between unknown, any, and never?](#question-48-what-is-the-difference-between-unknown-any-and-never) — *Beginner*
  - [Q49. What are TypeScript type assertions (as, !), and why can they be dangerous?](#question-49-what-are-typescript-type-assertions-as-and-why-can-they-be-dangerous) — *Beginner*
  - [Q50. What are generics in TypeScript, and how do they prevent losing type information?](#question-50-what-are-generics-in-typescript-and-how-do-they-prevent-losing-type-information) — *Intermediate*
  - [Q51. What are generic constraints (extends), default type parameters, and how do they make APIs safer?](#question-51-what-are-generic-constraints-extends-default-type-parameters-and-how-do-they-make-apis-safer) — *Intermediate*
  - [Q52. How do keyof and typeof operators work together in TypeScript?](#question-52-how-do-keyof-and-typeof-operators-work-together-in-typescript) — *Intermediate*
  - [Q53. How do core utility types work: Partial, Required, Pick, Omit, Record, ReturnType, and Parameters?](#question-53-how-do-core-utility-types-work-partial-required-pick-omit-record-returntype-and-parameters) — *Intermediate*
  - [Q54. What is type narrowing, and how do built-in guards and custom type predicates (is) work?](#question-54-what-is-type-narrowing-and-how-do-built-in-guards-and-custom-type-predicates-is-work) — *Intermediate*
  - [Q55. What are discriminated unions, and how do you guarantee exhaustive checks with never?](#question-55-what-are-discriminated-unions-and-how-do-you-guarantee-exhaustive-checks-with-never) — *Intermediate*
  - [Q56. What are index signatures, and how do they compare to Record<K, V> and Map?](#question-56-what-are-index-signatures-and-how-do-they-compare-to-recordk-v-and-map) — *Intermediate*
  - [Q57. How do function overloads work in TypeScript, and when should you use them over union parameters?](#question-57-how-do-function-overloads-work-in-typescript-and-when-should-you-use-them-over-union-parameters) — *Intermediate*
  - [Q58. How do TypeScript classes, access modifiers (public, private, protected, readonly), and #private fields compare?](#question-58-how-do-typescript-classes-access-modifiers-public-private-protected-readonly-and-private-fields-compare) — *Intermediate*
  - [Q59. What are abstract classes vs interfaces in TypeScript, and when should you use each?](#question-59-what-are-abstract-classes-vs-interfaces-in-typescript-and-when-should-you-use-each) — *Intermediate*
  - [Q60. What are the most important tsconfig.json compiler options for a strict Node.js backend?](#question-60-what-are-the-most-important-tsconfigjson-compiler-options-for-a-strict-nodejs-backend) — *Intermediate*
  - [Q61. What is the difference between compile-time types and runtime validation (e.g., Zod), and why do backends need both?](#question-61-what-is-the-difference-between-compile-time-types-and-runtime-validation-eg-zod-and-why-do-backends-need-both) — *Intermediate*
  - [Q62. How do mapped types work (including key remapping with as and modifiers +/- readonly/?)?](#question-62-how-do-mapped-types-work-including-key-remapping-with-as-and-modifiers---readonly) — *Advanced*
  - [Q63. How do conditional types, distributivity, and the infer keyword work?](#question-63-how-do-conditional-types-distributivity-and-the-infer-keyword-work) — *Advanced*
  - [Q64. What are template literal types, and how can they model routes, events, or config keys safely?](#question-64-what-are-template-literal-types-and-how-can-they-model-routes-events-or-config-keys-safely) — *Advanced*
  - [Q65. How does structural typing ("duck typing") work in TypeScript, and how do you simulate nominal typing with branded types?](#question-65-how-does-structural-typing-duck-typing-work-in-typescript-and-how-do-you-simulate-nominal-typing-with-branded-types) — *Advanced*
  - [Q66. What are variance (covariance, contravariance, bivariance) and strictFunctionTypes in TypeScript?](#question-66-what-are-variance-covariance-contravariance-bivariance-and-strictfunctiontypes-in-typescript) — *Advanced*
  - [Q67. How do you properly configure and type an Express.js application (Request, Response, Middleware, error handler, locals/declaration merging)?](#question-67-how-do-you-properly-configure-and-type-an-expressjs-application-request-response-middleware-error-handler-localsdeclaration-merging) — *Advanced*
  - [Q68. How do you design end-to-end typed API contracts (request validation, DTOs, typed responses, error envelopes)?](#question-68-how-do-you-design-end-to-end-typed-api-contracts-request-validation-dtos-typed-responses-error-envelopes) — *Advanced*
  - [Q69. What is the satisfies operator (TS 4.9+), and how does it differ from type annotations and as?](#question-69-what-is-the-satisfies-operator-ts-49-and-how-does-it-differ-from-type-annotations-and-as) — *Advanced*
  - [Q70. How do TypeScript compilation, module resolution (NodeNext, Bundler), declaration files (.d.ts), and Node.js native type stripping (Node 22+) work?](#question-70-how-do-typescript-compilation-module-resolution-nodenext-bundler-declaration-files-dts-and-nodejs-native-type-stripping-node-22-work) — *Advanced*

**Part 3: Node.js (Q71–Q100)**
  - [Q71. What is Node.js's high-level architecture (JS layer, Node API/bindings, V8, libuv, C++ addons)?](#question-71-what-is-nodejss-high-level-architecture-js-layer-node-apibindings-v8-libuv-c-addons) — *Beginner*
  - [Q72. What role does the V8 engine play in Node.js (parsing, Ignition, TurboFan, heap)?](#question-72-what-role-does-the-v8-engine-play-in-nodejs-parsing-ignition-turbofan-heap) — *Beginner*
  - [Q73. What is libuv, and what does it handle vs what the OS kernel handles asynchronously?](#question-73-what-is-libuv-and-what-does-it-handle-vs-what-the-os-kernel-handles-asynchronously) — *Beginner*
  - [Q74. What is the difference between blocking vs non-blocking operations and synchronous vs asynchronous code?](#question-74-what-is-the-difference-between-blocking-vs-non-blocking-operations-and-synchronous-vs-asynchronous-code) — *Beginner*
  - [Q75. How do callbacks (error-first), Promises, and async/await compare in Node.js?](#question-75-how-do-callbacks-error-first-promises-and-asyncawait-compare-in-nodejs) — *Beginner*
  - [Q76. How does the fs module work (sync vs callback vs fs/promises, file descriptors, path safety)?](#question-76-how-does-the-fs-module-work-sync-vs-callback-vs-fspromises-file-descriptors-path-safety) — *Beginner*
  - [Q77. How does the built-in http module work, and what is the relationship between http.IncomingMessage, http.ServerResponse, and frameworks like Express?](#question-77-how-does-the-built-in-http-module-work-and-what-is-the-relationship-between-httpincomingmessage-httpserverresponse-and-frameworks-like-express) — *Beginner*
  - [Q78. How should environment variables and application configuration be managed and validated in Node.js?](#question-78-how-should-environment-variables-and-application-configuration-be-managed-and-validated-in-nodejs) — *Beginner*
  - [Q79. What is the process global, and how do process.env, argv, exit codes, stdin/stdout, and OS signals work?](#question-79-what-is-the-process-global-and-how-do-processenv-argv-exit-codes-stdinstdout-and-os-signals-work) — *Beginner*
  - [Q80. How does the Node.js Event Loop differ from the browser Event Loop (phases, process.nextTick, microtasks, setImmediate vs setTimeout)?](#question-80-how-does-the-nodejs-event-loop-differ-from-the-browser-event-loop-phases-processnexttick-microtasks-setimmediate-vs-settimeout) — *Intermediate*
  - [Q81. How does EventEmitter work in Node.js, including listener execution order, error events, and memory leak warnings?](#question-81-how-does-eventemitter-work-in-nodejs-including-listener-execution-order-error-events-and-memory-leak-warnings) — *Intermediate*
  - [Q82. What are Buffers, and how do Streams work in Node.js to process data efficiently?](#question-82-what-are-buffers-and-how-do-streams-work-in-nodejs-to-process-data-efficiently) — *Intermediate*
  - [Q83. What are Readable, Writable, Duplex, and Transform streams, and how do backpressure and stream.pipeline work?](#question-83-what-are-readable-writable-duplex-and-transform-streams-and-how-do-backpressure-and-streampipeline-work) — *Intermediate*
  - [Q84. How is Express.js architected, and what is the full lifecycle of an HTTP request through Express?](#question-84-how-is-expressjs-architected-and-what-is-the-full-lifecycle-of-an-http-request-through-express) — *Intermediate*
  - [Q85. How does Express middleware work, including ordering, next(), and the difference between app-level, router-level, and route-level middleware?](#question-85-how-does-express-middleware-work-including-ordering-next-and-the-difference-between-app-level-router-level-and-route-level-middleware) — *Intermediate*
  - [Q86. How does error-handling middleware work in Express (including Express 4 vs Express 5 async error handling)?](#question-86-how-does-error-handling-middleware-work-in-express-including-express-4-vs-express-5-async-error-handling) — *Intermediate*
  - [Q87. What is the difference between authentication and authorization (RBAC vs ABAC), and how do sessions compare to JWTs?](#question-87-what-is-the-difference-between-authentication-and-authorization-rbac-vs-abac-and-how-do-sessions-compare-to-jwts) — *Intermediate*
  - [Q88. How do JWT access tokens and refresh tokens work together securely (rotation, revocation, storage)?](#question-88-how-do-jwt-access-tokens-and-refresh-tokens-work-together-securely-rotation-revocation-storage) — *Intermediate*
  - [Q89. How should passwords be hashed and verified in Node.js (argon2, bcrypt, crypto.scrypt, timing-safe comparison)?](#question-89-how-should-passwords-be-hashed-and-verified-in-nodejs-argon2-bcrypt-cryptoscrypt-timing-safe-comparison) — *Intermediate*
  - [Q90. What are the core principles of production REST API design (resources, HTTP methods, idempotency, status codes, pagination, versioning, error formats)?](#question-90-what-are-the-core-principles-of-production-rest-api-design-resources-http-methods-idempotency-status-codes-pagination-versioning-error-formats) — *Intermediate*
  - [Q91. How do database connections and connection pooling work in Node.js backends?](#question-91-how-do-database-connections-and-connection-pooling-work-in-nodejs-backends) — *Intermediate*
  - [Q92. How do child_process (spawn, exec, execFile, fork), worker_threads, and cluster differ, and when should you use each?](#question-92-how-do-childprocess-spawn-exec-execfile-fork-workerthreads-and-cluster-differ-and-when-should-you-use-each) — *Advanced*
  - [Q93. How do you detect, diagnose, and fix memory leaks in a production Node.js service (heap snapshots, RSS vs heapUsed, retainers)?](#question-93-how-do-you-detect-diagnose-and-fix-memory-leaks-in-a-production-nodejs-service-heap-snapshots-rss-vs-heapused-retainers) — *Advanced*
  - [Q94. How do you design structured logging, metrics, health checks, and observability (tracing, correlation IDs) in Node.js?](#question-94-how-do-you-design-structured-logging-metrics-health-checks-and-observability-tracing-correlation-ids-in-nodejs) — *Advanced*
  - [Q95. How does rate limiting work in Node.js APIs (fixed window, sliding window, token bucket, Redis-backed distributed limits)?](#question-95-how-does-rate-limiting-work-in-nodejs-apis-fixed-window-sliding-window-token-bucket-redis-backed-distributed-limits) — *Advanced*
  - [Q96. What caching strategies should a Node.js backend engineer know (cache-aside, write-through, TTL, invalidation, stampede protection, Redis vs in-memory)?](#question-96-what-caching-strategies-should-a-nodejs-backend-engineer-know-cache-aside-write-through-ttl-invalidation-stampede-protection-redis-vs-in-memory) — *Advanced*
  - [Q97. What are the top security best practices for Node.js backends (injection, XSS, CSRF, SSRF, headers, CORS, prototype pollution, ReDoS, secrets)?](#question-97-what-are-the-top-security-best-practices-for-nodejs-backends-injection-xss-csrf-ssrf-headers-cors-prototype-pollution-redos-secrets) — *Advanced*
  - [Q98. How do you implement graceful shutdown in Node.js (SIGTERM/SIGINT, draining requests, closing pools, force-exit timeout)?](#question-98-how-do-you-implement-graceful-shutdown-in-nodejs-sigtermsigint-draining-requests-closing-pools-force-exit-timeout) — *Advanced*
  - [Q99. What are the key production deployment considerations for Node.js services (containers, NODE_ENV, non-root user, memory limits, zero-downtime deploys, horizontal scaling)?](#question-99-what-are-the-key-production-deployment-considerations-for-nodejs-services-containers-nodeenv-non-root-user-memory-limits-zero-downtime-deploys-horizontal-scaling) — *Advanced*
  - [Q100. How do AsyncLocalStorage, the libuv thread pool (UV_THREADPOOL_SIZE), and event loop lag monitoring help build resilient high-throughput Node.js services?](#question-100-how-do-asynclocalstorage-the-libuv-thread-pool-uvthreadpoolsize-and-event-loop-lag-monitoring-help-build-resilient-high-throughput-nodejs-services) — *Advanced*

</details>

---

## Part 1: JavaScript (Questions 1–40)

JavaScript is the language running underneath both TypeScript and Node.js. Backend interviewers probe JavaScript deeply because subtle bugs in closures, coercion, prototypes, and asynchronous scheduling are responsible for real production outages—and they quickly separate engineers who *use* a framework from engineers who *understand* the runtime.

### JavaScript Beginner (Q1–Q12)

---

### Question 1: How do `var`, `let`, and `const` differ in scope, hoisting, and reassignment?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Imagine labeling storage boxes in an office. `var` is like a sticky note placed on the entire floor: even if you put it inside a meeting room (`if` block), everyone on the floor sees it, and someone might accidentally overwrite it before realizing it already existed. `let` is a sticky note scoped strictly to the room you're in—you can change what's written on it, but nobody outside the room can see it. `const` is like engraving the *label* onto a permanent shelf: the label can never be moved to a different box, though if the box holds a list of items, you can still add or remove items inside the box.

**2. Technical answer**

| Feature | `var` | `let` | `const` |
| :--- | :--- | :--- | :--- |
| **Scope** | Function-scoped (or global) | Block-scoped (`{ ... }`) | Block-scoped (`{ ... }`) |
| **Hoisting** | Hoisted & initialized to `undefined` | Hoisted, uninitialized (TDZ) | Hoisted, uninitialized (TDZ) |
| **Redeclaration** | Allowed in the same scope | `SyntaxError` in the same scope | `SyntaxError` in the same scope |
| **Reassignment** | Allowed | Allowed | `TypeError` |
| **Global object property** | Creates a property on `window`/`globalThis` (in scripts, not modules) | Does not | Does not |
| **Must initialize at declaration?** | No | No | Yes (`SyntaxError` otherwise) |

- **Why `const` does not mean immutable:** `const` locks the **variable binding** (the reference stored in the environment record), not the internal contents of an object or array. To prevent mutation of properties, you need `Object.freeze()` (shallow) or an immutable data pattern.
- **Why `var` fell out of favor:** Function scoping causes loop bugs, leaking variables out of `if`/`for` blocks, and silent redeclarations. Modern JavaScript defaults to `const`, switches to `let` only when reassignment is needed, and avoids `var`.

**3. Code example**

```js
function processOrder(isPriority) {
  if (isPriority) {
    var legacyTag = "VIP";
    let queueName = "express";
    const config = { retries: 3 };

    config.retries = 5; // Allowed: mutating the object, not rebinding `config`
    console.log(queueName, config.retries); // express 5
  }

  console.log(legacyTag); // "VIP" — leaked out of the `if` block!
  // console.log(queueName); // ReferenceError: queueName is not defined
}

processOrder(true);
// Expected output:
// express 5
// VIP

// Loop capture difference:
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i), 0);
}
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log("let:", j), 0);
}
// Output:
// var: 3, var: 3, var: 3  (single shared `i`)
// let: 0, let: 1, let: 2  (fresh lexical binding per iteration)
```

In the `if` block, `legacyTag` escapes into the enclosing function scope because `var` ignores block boundaries, whereas `queueName` and `config` live strictly inside `{ ... }`. In the loops, `let` creates a new binding on every iteration, so each timer callback captures its own value of `j`.

**4. Common mistakes / tricky points**

- **Calling `const` "immutable":** Interviewers immediately test this with `const user = { name: "A" }; user.name = "B";`—which succeeds without error.
- **Thinking `let` and `const` aren't hoisted:** They *are* hoisted to the top of their block; they simply remain uninitialized in the Temporal Dead Zone (TDZ) until the declaration executes.
- **Global `var` vs Node.js modules:** In a browser `<script>`, top-level `var x = 1` attaches to `window.x`. In Node.js CommonJS or ES modules, every file has its own module scope, so top-level `var` does *not* attach to `globalThis`.

**5. Memory hook**

"`const` by default, `let` when reassigning, `var` only in legacy code—`const` locks the *arrow*, not the *box*."

**6. Follow-up interview question**

If `const` doesn't prevent object mutation, how would you ensure a deeply nested configuration object cannot be modified at runtime in JavaScript—and what are the trade-offs?

---

### Question 2: What are JavaScript's data types, and how do `typeof` and `null` behave?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Think of JavaScript values as items entering a warehouse. Most items are simple, stamped tickets with a single value on them (numbers, strings, booleans, empty tickets). One special item—a shipping crate—can hold other items inside it (objects, arrays, functions). JavaScript's `typeof` scanner inspects each item's label, and it works reliably *except* for one famous manufacturing glitch from 1995: when it scans an intentionally empty slot (`null`), the scanner misreads the barcode as `"object"`.

**2. Technical answer**

JavaScript defines **8 ECMAScript data types**: **7 primitive types** and **1 non-primitive type (`object`)**.

- **Primitives (immutable, stored conceptually as values):**
  1. `string` — UTF-16 text
  2. `number` — IEEE 754 double-precision 64-bit floating point (includes `NaN`, `Infinity`, `-0`)
  3. `bigint` — arbitrary-precision integers (e.g., `9007199254740993n`)
  4. `boolean` — `true` or `false`
  5. `undefined` — uninitialized / missing value
  6. `null` — intentional absence of any object value
  7. `symbol` — guaranteed unique, immutable identifier
- **Non-primitive (mutable, manipulated by reference):**
  8. `object` — plain objects, arrays, functions (callable objects), `Date`, `RegExp`, `Map`, `Set`, `Error`, etc.

**Notable `typeof` quirks:**
- `typeof null === "object"` — a historical bug from JavaScript's very first implementation where type tags used low-order bits and `null` had the all-zero tag matching object pointers. It was never fixed because doing so would break the web.
- `typeof function() {} === "function"` — special-cased by the spec even though functions are objects.
- `typeof [] === "object"` — use `Array.isArray(value)` to detect arrays reliably.
- `typeof NaN === "number"` — `NaN` is literally an IEEE 754 numeric sentinel ("Not-a-Number"). Use `Number.isNaN(x)` instead of global `isNaN(x)` (which coerces its input first).

**3. Code example**

```js
const samples = [
  "hello",
  42,
  NaN,
  9007199254740993n,
  true,
  undefined,
  null,
  Symbol("id"),
  { role: "admin" },
  [1, 2, 3],
  () => {},
];

for (const value of samples) {
  console.log(String(value).padEnd(20), "->", typeof value);
}
// Output:
// hello                -> string
// 42                   -> number
// NaN                  -> number
// 9007199254740993     -> bigint
// true                 -> boolean
// undefined            -> undefined
// null                 -> object   <-- historic bug!
// Symbol(id)           -> symbol
// [object Object]      -> object
// 1,2,3                -> object   <-- use Array.isArray()
// () => {}             -> function <-- callable object

// Safe runtime checks:
const isPlainObject = (v) =>
  v !== null && typeof v === "object" && !Array.isArray(v);

console.log(isPlainObject(null)); // false
console.log(isPlainObject([]));   // false
console.log(isPlainObject({}));   // true
console.log(Number.isNaN("abc")); // false (does not coerce!)
console.log(isNaN("abc"));        // true  (coerces "abc" -> NaN first)
```

**4. Common mistakes / tricky points**

- **Checking `typeof x === "object"` without `x !== null`:** Causes crashes like `TypeError: Cannot read properties of null` when reading `x.id`.
- **Using `typeof []` to detect arrays:** Always returns `"object"`; prefer `Array.isArray()`.
- **Using global `isNaN()` instead of `Number.isNaN()`:** `isNaN("hello")` returns `true` because it coerces `"hello"` to `NaN`; `Number.isNaN("hello")` returns `false` because `"hello"` is a string.
- **Forgetting `NaN !== NaN`:** `NaN` is the only JS value not equal to itself under `===`. `Object.is(NaN, NaN)` returns `true` (and distinguishes `+0` from `-0`).

**5. Memory hook**

"7 primitives plus 1 object—`typeof` gets two famous things wrong: `null` looks like an object, and arrays hide as objects too."

**6. Follow-up interview question**

How does `Object.prototype.toString.call(value)` help you distinguish `Date`, `RegExp`, `Map`, `null`, and arrays at runtime, and when would `instanceof` fail across realms or iframes?

---

### Question 3: How does implicit and explicit type coercion work, and why should you prefer `===` over `==`?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Imagine a strict bouncer (`===`) versus an overly helpful receptionist (`==`). The strict bouncer checks both your ID type and your name—if you show a plastic string badge `"42"` when the list expects numeric badge `42`, you're rejected immediately. The overly helpful receptionist tries to translate everything to match using a complicated rulebook: turning `"42"` into `42`, turning empty strings and `false` into `0`, and sometimes reaching absurd conclusions like claiming `[]` equals `![]`. In production backend code, silent guessing causes subtle auth, pricing, and validation bugs.

**2. Technical answer**

**Type coercion** is converting a value from one type to another:
- **Explicit coercion:** Intentional conversions via `Number(x)`, `String(x)`, `Boolean(x)`, `parseInt(x, 10)`, `parseFloat(x)`, etc.
- **Implicit coercion:** Automatic conversions performed by JavaScript's Abstract Operations (`ToPrimitive`, `ToNumber`, `ToString`, `ToBoolean`) during operators like `+`, `-`, `==`, `if (...)`, and template literals.

Key rules interviewers test:
- **`+` operator (dual purpose):** If *either* operand (after `ToPrimitive`) is a `string`, `+` performs **string concatenation**. Otherwise, it converts both to numbers (`1 + "2" === "12"`, `1 + true === 2`).
- **Arithmetic operators (`-`, `*`, `/`, `%`):** Always coerce operands to numbers (`"10" - 2 === 8`, `"5" * "2" === 10`).
- **Falsy values (exactly 8):** `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`. Everything else—including `[]`, `{}`, `"0"`, `"false"`, and `new Boolean(false)`—is **truthy**.
- **Strict equality (`===`) vs Loose equality (`==`):**
  - `===` checks type first; if types differ, it immediately returns `false` without coercion.
  - `==` runs the Abstract Equality Comparison algorithm: it coerces booleans to numbers, strings to numbers, objects via `ToPrimitive` (calling `valueOf()` then `toString()`), and treats `null == undefined` as `true` (and nothing else equals `null` or `undefined`).

**3. Code example**

```js
// Output-prediction classics:
console.log(1 + "2");          // "12" (string concatenation wins)
console.log("5" - 2);          // 3    (`-` forces numeric coercion)
console.log(true + true);      // 2    (true -> 1)
console.log("" == false);      // true ("" -> 0, false -> 0)
console.log(null == undefined);// true (special rule in spec)
console.log(null == 0);        // false (null only loosely equals undefined)
console.log([] == false);      // true ([] -> "" -> 0, false -> 0)
console.log(Boolean([]));      // true (all objects are truthy!)
console.log(Boolean("0"));     // true (non-empty string is truthy!)

// Backend pitfall: loose equality on query/body params
function isFreeTier(planId) {
  // BAD: "" == 0 is true, false == 0 is true!
  // return planId == 0;

  // GOOD: parse explicitly, validate, and compare strictly
  return Number.isInteger(planId) && planId === 0;
}

console.log(isFreeTier("")); // false
console.log(isFreeTier(0));  // true
```

The exact trap shown with `isFreeTier` is why `==` breaks backend logic: an empty string from a query parameter silently coerces to `0` and grants access to a branch meant for numeric ID `0`.

**4. Common mistakes / tricky points**

- **Assuming `Boolean("false")` is `false`:** It is `true` because `"false"` is a non-empty string. Always parse environment flags explicitly (e.g., `process.env.DEBUG === "true"`).
- **Forgetting the radix in `parseInt`:** Although ES5+ defaults decimal for normal digits, always pass `10` (`parseInt(val, 10)`) for clarity—and know that `parseInt("12px", 10)` returns `12`, whereas `Number("12px")` returns `NaN`.
- **Using `if (value)` when `0` or `""` are valid inputs:** A valid price of `0` or count of `0` is falsy! Use `value !== undefined && value !== null` (or `value != null`, the one widely accepted idiomatic use of `==`).

**5. Memory hook**

"`+` favors strings, `- * /` favor numbers, `===` refuses to guess—and remember the 8 falsy values: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`."

**6. Follow-up interview question**

What is the difference between `Object.is(a, b)` and `a === b`, and can you name a concrete case where `Object.is` behaves differently?

---

### Question 4: What is the difference between primitive and reference types in JavaScript?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Passing a **primitive** is like photocopying a sticky note with the number `50` and handing it to a coworker—if they scribble `100` on their copy, your sticky note still says `50`. Passing a **reference type** (an object or array) is like handing someone a copy of your **Google Doc link**—both of you have separate copies of the link, *pointing to the same document*. If your coworker edits the document through their link, you see those changes immediately. If they replace their link with a link to a *different* doc, your link still opens the original doc.

**2. Technical answer**

- **Primitives** (`string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`) are **immutable** and copied **by value**. Reassigning a primitive variable or passing it to a function copies the actual value into the new binding. Comparing two primitives with `===` compares their **values**.
- **Reference types** (objects, arrays, functions, `Date`, `Map`, `Set`) are **mutable** objects stored on the **heap**. Variables hold a **reference** (memory pointer/address) to that heap object. Copying the variable copies the **reference**—not the object itself.
- **Comparison by reference:** `{} === {}` is `false` because they are two distinct heap allocations, even if their properties are identical.
- **Pass-by-sharing (important precision!):** Strictly speaking, JavaScript always passes function arguments **by value**. For objects, the *value being copied* is the reference. That's why mutating `obj.prop` inside a function affects the caller, whereas reassigning the parameter `obj = { ... }` does *not* rebind the caller's variable.

**3. Code example**

```js
// 1. Primitive: copied by value
let a = 10;
let b = a;
b = 20;
console.log(a, b); // 10 20

// 2. Reference: copied by reference (pass-by-sharing)
const userA = { name: "Ada", roles: ["viewer"] };
const userB = userA; // Same object in heap!
userB.roles.push("admin");
console.log(userA.roles); // ["viewer", "admin"] — mutated through userB!

// 3. Reassigning parameter vs mutating property
function updateUser(u) {
  u.name = "Grace";     // Mutates caller's object
  u = { name: "Other" }; // Only rebinds local parameter `u`
  return u;
}

const returned = updateUser(userA);
console.log(userA.name);    // "Grace" (mutation persisted)
console.log(returned.name); // "Other" (new object)

// 4. Identity comparison
console.log({ id: 1 } === { id: 1 }); // false (different references)
console.log(userA === userB);         // true  (same reference)
```

Notice how `updateUser` proves JavaScript is *pass-by-sharing*, not C++-style pass-by-reference: reassigning `u` cannot change what `userA` points to in the caller.

**4. Common mistakes / tricky points**

- **Calling JavaScript "pass-by-reference":** If a parameter were truly passed by reference, reassigning `u = {}` inside the function would overwrite the caller's variable. It does not.
- **Using objects/arrays directly as React/cache defaults or shared constants:** Sharing a single mutable default object across requests in Node.js (e.g., `const defaultHeaders = { ... }`) leaks data between users if a handler mutates it!
- **Expecting `===` to perform deep equality:** Use `node:assert` (`assert.deepStrictEqual`), `util.isDeepStrictEqual`, or a dedicated helper when comparing object contents.

**5. Memory hook**

"Primitives copy the *data*; objects copy the *address*—you can edit the house through a copied address, but burning the address note doesn't burn the house."

**6. Follow-up interview question**

In Node.js, strings are immutable primitives—yet under the hood, V8 often stores large strings on the heap instead of directly inside a stack slot. Why does that not break primitive semantics?

---

### Question 5: What are scope and the lexical environment in JavaScript?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Imagine Russian nesting dolls, each with a notepad listing the variables created inside it. That notepad—plus a tiny thread tied to the parent doll surrounding it—is a **lexical environment**. Whenever code needs a variable, JavaScript looks on the current doll's notepad first. If it's not there, it follows the thread outward to the parent doll, repeating until it reaches the outermost room (global scope). Crucially, the thread is tied based on **where you physically wrote the function in your file**, not where you happened to call it later.

**2. Technical answer**

**Scope** defines the region of code where a binding (variable, function, class) is visible and accessible. JavaScript has:
- **Global scope** (top-level script/globalThis)
- **Module scope** (each ESM/CJS file has its own isolated scope)
- **Function scope** (`var`, function parameters, function declarations)
- **Block scope** (`{ ... }` for `let`, `const`, and block-scoped classes/functions in strict mode)

Under the hood, the ECMAScript specification models scope using a **Lexical Environment**, which consists of two parts:
1. **Environment Record:** Stores all identifier-to-value bindings declared in that scope.
2. **Outer Lexical Environment Reference (`[[OuterEnv]]`):** Points to the enclosing lexical environment where the code was **lexically defined** (static scoping).

When an identifier is resolved, the engine walks the **scope chain** (following `[[OuterEnv]]` references) until it finds the binding or hits `null`, throwing a `ReferenceError` if missing. Because JavaScript uses **lexical (static) scoping**—not dynamic scoping—a function always sees the variables of the place where it was *written*, regardless of where it is *invoked*.

**3. Code example**

```js
const env = "global";

function logEnv() {
  // Lexically enclosed by global/module scope, NOT by `runHandler`!
  console.log(env);
}

function runHandler() {
  const env = "handler"; // Shadows outer `env` inside runHandler only
  logEnv();              // Called here, yet resolves `env` where `logEnv` was defined
}

runHandler();
// Output: "global" (lexical scoping, NOT "handler"!)

// Block shadowing example:
const limit = 100;
{
  const limit = 10; // Inner lexical environment shadows outer `limit`
  console.log("inside:", limit);  // 10
}
console.log("outside:", limit);   // 100
```

Because `logEnv` was declared at the top level, its `[[OuterEnv]]` points to the top-level lexical environment. Even though `runHandler` defines a local `env = "handler"` and calls `logEnv()`, `logEnv` never looks up the call stack—it looks up its lexical chain and prints `"global"`.

**4. Common mistakes / tricky points**

- **Confusing the call stack with the scope chain:** The call stack tracks *who called whom* at runtime; the scope chain tracks *where code was written* at parse time.
- **Accidental global variables:** Assigning `total = 0` without `const`/`let`/`var` throws a `ReferenceError` in strict mode (and ES modules are strict automatically), but in sloppy mode it silently creates a global property.
- **Variable shadowing bugs:** Re-declaring a parameter name like `const id = transform(id)` inside a block can hide the outer variable or trigger a TDZ error if referenced on the right-hand side before initialization.

**5. Memory hook**

"Scope is decided where you *type* the function, never where you *call* it."

**6. Follow-up interview question**

How does lexical scoping directly enable closures, and why does that differ from languages with dynamic scoping?

---

### Question 6: What is hoisting, and what is the Temporal Dead Zone (TDZ)?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Before a chef starts cooking (executing a function), they read the entire recipe and reserve space on the counter for every ingredient listed—that reservation step is **hoisting**. For `var` ingredients, they place an empty bowl labeled `undefined` right away, so you can reach for it early (and get nothing). For full recipe sub-cards (`function` declarations), they write the whole card onto the counter before cooking begins. For `let` and `const` ingredients, they tape a sticky note saying *"RESERVED — DO NOT TOUCH YET"* on the spot. Trying to grab that ingredient before the line that fills it triggers a `ReferenceError`—that waiting window is the **Temporal Dead Zone (TDZ)**.

**2. Technical answer**

**Hoisting** is the mental model for what happens during the **creation phase** of an execution context: before executing code line by line, the JS engine scans the scope and allocates bindings in the Lexical Environment.

How each declaration behaves during the creation phase:
- **Function declarations (`function foo() {}`):** Hoisted *and* fully initialized with the function object. They can be called before their line appears in the file.
- **`var` declarations:** Hoisted and immediately initialized to `undefined`. Reading them early returns `undefined` (not an error); calling them as a function throws `TypeError: foo is not a function`.
- **`let`, `const`, and `class` declarations:** Hoisted into the scope's Environment Record, **but left uninitialized**.
- **Function expressions / arrow functions (`const fn = () => {}`):** Follow the hoisting rules of the variable keyword (`var`, `let`, or `const`) used to declare them.

The **Temporal Dead Zone (TDZ)** is the period from **entering the scope** until the **declaration line finishes evaluating**. It is *temporal* (time-based), not strictly spatial (line-number-based)—for instance, a function declared above a `let` can safely reference it as long as it is *called* after the `let` executes.

**3. Code example**

```js
// 1. Function declaration: works before its definition
console.log(greet()); // "hi"
function greet() {
  return "hi";
}

// 2. var vs let/const before declaration
console.log(oldWay);  // undefined (hoisted + initialized to undefined)
var oldWay = "ready";

// console.log(newWay); // ReferenceError: Cannot access 'newWay' before initialization
let newWay = "ready";

// 3. TDZ is TEMPORAL, not purely positional:
const readConfig = () => config; // Defined BEFORE `config` — completely fine!
const config = { port: 3000 };
console.log(readConfig());       // { port: 3000 } — called AFTER initialization!

// 4. Shadowing triggers TDZ on the inner binding:
let count = 10;
function demo() {
  // console.log(count); // ReferenceError! Inner `let count` shadows outer `count`
  let count = 20;        // and is in its TDZ until this line runs.
  return count;
}
console.log(demo()); // 20
```

Example #4 is a favorite interview curveball: even though an outer `count = 10` exists, hoisting the inner `let count` shadows it for the entire body of `demo()`, placing the commented-out line inside the inner TDZ.

**4. Common mistakes / tricky points**

- **Saying "`let` and `const` are not hoisted":** They *are* hoisted—example #4 proves it! If `let count` weren't hoisted inside `demo()`, `console.log(count)` would have printed the outer `10`.
- **Confusing TDZ errors with undeclared errors:** `typeof undeclaredVar` safely returns `"undefined"`, whereas `typeof tdzVar` **throws a `ReferenceError`**!
- **Calling a `var`-declared function expression early:** `myFn(); var myFn = () => {};` throws `TypeError: myFn is not a function`, because `myFn` is `undefined` at call time.

**5. Memory hook**

"Hoisting reserves the seat during setup: `function` sits down fully ready, `var` puts down an `undefined` placeholder, and `let`/`const`/`class` put up a 'TDZ — Do Not Touch' sign."

**6. Follow-up interview question**

Why did TC39 introduce the Temporal Dead Zone for `let`, `const`, and `class` instead of initializing them to `undefined` like `var`?

---

### Question 7: What is the difference between `null`, `undefined`, and undeclared variables?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Picture a row of office mailboxes. An **undeclared** variable is a mailbox that doesn't exist at all—trying to open it throws an error (`ReferenceError`). `undefined` is a mailbox that *does* exist, has your name on it, and nobody has dropped anything inside yet. `null` is a mailbox where someone deliberately placed a printed slip saying *"Intentionally empty."*

**2. Technical answer**

| State | Meaning | `typeof` | Example |
| :--- | :--- | :--- | :--- |
| **`undefined`** | Variable exists (or property is absent), but no value has been assigned | `"undefined"` | `let x;`, missing param, function with no `return`, `obj.missing` |
| **`null`** | Explicit, intentional assignment representing "no value / empty object" | `"object"` | `user.deletedAt = null`, `document.getElementById("none")` |
| **Undeclared** | Identifier does not exist in any reachable scope | `"undefined"` (via `typeof` only!) | Reading `nonExistentVar` throws `ReferenceError` |

Key behavioral differences:
- **Default parameters** trigger **only** for `undefined`—never for `null` (`function f(x = 5) {}`: `f(undefined)` gets `5`, `f(null)` gets `null`!).
- **JSON serialization (`JSON.stringify`):**
  - Object properties set to `undefined` are **omitted** completely.
  - Object properties set to `null` are **preserved** as `"key": null`.
  - Array elements that are `undefined` become `null` in JSON.
- **Database semantics (huge for backend devs):** `null` usually maps cleanly to SQL `NULL` (explicitly clearing a column in a `PATCH` payload), whereas `undefined` means "field not provided—leave it unchanged."

**3. Code example**

```js
// 1. Default parameters only catch `undefined`
function setPageSize(size = 20) {
  return size;
}
console.log(setPageSize(undefined)); // 20
console.log(setPageSize(null));      // null  <-- NOT replaced by default!

// 2. JSON.stringify behavior (crucial for PATCH APIs!)
const patchPayload = {
  nickname: "neo",
  bio: undefined,      // Dropped during serialization (don't touch)
  avatarUrl: null,     // Preserved (explicitly remove avatar)
};
console.log(JSON.stringify(patchPayload));
// Output: '{"nickname":"neo","avatarUrl":null}'

// 3. Undeclared vs undefined
let declared;
console.log(declared);             // undefined
console.log(typeof declared);      // "undefined"
console.log(typeof neverDeclared); // "undefined" (safe special case of typeof)
// console.log(neverDeclared);     // ReferenceError: neverDeclared is not defined

// 4. Nullish vs equality check
console.log(null == undefined);  // true
console.log(null === undefined); // false
```

Notice how understanding the difference between `null` and `undefined` directly informs how you design `PATCH` endpoints in REST APIs: omitted/`undefined` leaves the existing database value untouched, while `null` explicitly clears it.

**4. Common mistakes / tricky points**

- **Writing `return undefined` explicitly or assigning `x = undefined`:** Prefer letting JavaScript produce `undefined` naturally and using `null` when you intentionally want to clear a value.
- **Expecting default parameters to guard against `null`:** `function greet(name = "Guest")` prints `"Hello, null"` if called with `greet(null)`. Use `name ?? "Guest"` inside if you want to treat both as missing.
- **Using `obj.prop === undefined` to test key existence:** If `{ a: undefined }` exists as an own property, `Object.hasOwn(obj, "a")` is `true` while `obj.a === undefined` is also `true`. Use `Object.hasOwn(obj, "a")` (ES2022 / Node 16.9+).

**5. Memory hook**

"`undefined` means *nobody filled it in yet*; `null` means *I intentionally emptied it*; undeclared means *it doesn't even exist*."

**6. Follow-up interview question**

How do `null` and `undefined` differ when combined with arithmetic operators (`Number(null)` vs `Number(undefined)`)?

---

### Question 8: How do destructuring, spread, and rest operators work for objects and arrays?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Imagine unpacking a shipment box. **Destructuring** is pulling out just the items you care about and putting them straight onto labeled shelves (`const { host, port } = config`). The **rest** operator (`...` on the receiving side) sweeps *"everything left over in the box"* into one smaller box. The **spread** operator (`...` on the sending side) does the opposite—it dumps the contents of a box out into a new box or passes each item individually as arguments.

**2. Technical answer**

Although rest and spread share the same `...` syntax, they operate in opposite directions:
- **Destructuring:** Unpacks values from arrays (by **position**) or objects (by **property name**) into distinct variables. Supports default values (triggered only on `undefined`), renaming (`{ id: userId }`), and nesting.
- **Rest (`...rest`):** **Collects** remaining elements into a real `Array` (in function parameters or array destructuring) or remaining own enumerable properties into a new object (in object destructuring). Must always be the **last** element/parameter.
- **Spread (`...iterable` / `...obj`):** **Expands** an iterable into array elements or function arguments, or copies own enumerable properties of an object into a new object literal (shallow copy!). Later keys overwrite earlier keys.

**3. Code example**

```js
// 1. Object destructuring: rename, default, nested, and rest
const reqBody = {
  id: 42,
  email: "ada@example.com",
  passwordHash: "secret-hash",
  profile: { city: "London" },
};

const {
  id: userId,
  role = "member",
  profile: { city },
  passwordHash, // extracted so we can omit it cleanly below
  ...safeExtras
} = reqBody;

console.log(userId, role, city); // 42 "member" "London"
console.log(safeExtras);         // { email: "ada@example.com", profile: { city: "London" } }

// 2. Spread for shallow immutable updates (order matters!)
const defaults = { timeout: 5000, retries: 2 };
const options = { ...defaults, retries: 5 }; // overrides retries
console.log(options); // { timeout: 5000, retries: 5 }

// 3. Array destructuring + rest
const [first, , third, ...others] = [10, 20, 30, 40, 50];
console.log(first, third, others); // 10 30 [40, 50]

// 4. Rest parameters (replaces legacy `arguments`)
function sumAll(initial, ...nums) {
  return nums.reduce((acc, n) => acc + n, initial);
}
console.log(sumAll(10, 1, 2, 3)); // 16
```

Extracting `passwordHash` and gathering `...safeExtras` is an idiomatic backend pattern for stripping sensitive fields before returning an object (though for strict security, an explicit allow-list is even safer than omitting fields).

**4. Common mistakes / tricky points**

- **Assuming object spread does a deep copy:** `{ ...reqBody }` shares the nested `profile` object reference! Mutating `copy.profile.city` mutates `reqBody.profile.city`.
- **Destructuring `null` or `undefined`:** `const { a } = null` throws a `TypeError` even if you provide a default like `const { a = 1 } = null`. Guard the outer value (`const { a = 1 } = input ?? {}`).
- **Spreading inside a tight loop:** `arr = arr.reduce((acc, x) => [...acc, x], [])` turns an $O(n)$ loop into $O(n^2)$ allocations and triggers heavy garbage collection!
- **Putting default before thinking about `null`:** Just like default parameters, destructuring defaults only fire for `undefined`, not `null`.

**5. Memory hook**

"Same `...` dots, opposite jobs: **spread** *unpacks* into a call/literal; **rest** *packs* leftovers at the end of a pattern."

**6. Follow-up interview question**

What happens if you spread `null` or `undefined` inside an object literal (`{ ...null, a: 1 }`) versus inside an array literal (`[...null]`)?

---

### Question 9: How do arrow functions differ from regular functions?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

A regular function is like a contractor who brings their own toolbox: they get their own `this` (based on who hired them at call time), their own `arguments` bag, and they can construct new objects with `new`. An arrow function is like a lightweight inline assistant who borrows the `this` and `arguments` directly from the manager sitting right next to them—so they're awesome for callbacks (`items.map(...)`, `setTimeout`), because they never accidentally lose track of who they're working for.

**2. Technical answer**

| Feature | Regular Function | Arrow Function (`=>`) |
| :--- | :--- | :--- |
| **`this` binding** | Dynamic (depends on call site) | Lexical (inherits from enclosing scope) |
| **`arguments` object** | Has its own `arguments` | No own `arguments` (use `...args` rest) |
| **Constructor (`new`)** | Can be called with `new` | Cannot (`TypeError: not a constructor`) |
| **`prototype` property** | Has `.prototype` | Does not (`fn.prototype === undefined`) |
| **`call` / `apply` / `bind`** | Can override `this` | Cannot change `this` (arg is ignored) |
| **`yield` (generator)** | Supports `function*` | Cannot be a generator |
| **Hoisting** | Declarations are fully hoisted | Follows `const`/`let`/`var` rules |
| **Implicit return** | No (always needs `return`) | Yes for single expression bodies |

Because arrow functions lack `[[Construct]]`, `[[ThisBinding]]`, and `super` of their own, they are not just shorter syntax—they behave fundamentally differently inside object methods, class prototypes, and constructors.

**3. Code example**

```js
class OrderService {
  constructor(taxRate) {
    this.taxRate = taxRate;
  }

  calculateTotals(prices) {
    // Arrow function captures `this` from `calculateTotals` (the instance)
    return prices.map((p) => Number((p * (1 + this.taxRate)).toFixed(2)));
  }
}

const service = new OrderService(0.1);
console.log(service.calculateTotals([100, 200])); // [110, 220]

// Trap: using an arrow function as an object method!
const user = {
  name: "Ada",
  greetRegular() {
    return `Hi, ${this.name}`;
  },
  greetArrow: () => {
    return `Hi, ${this?.name}`; // `this` is outer/module scope, NOT `user`!
  },
};

console.log(user.greetRegular()); // "Hi, Ada"
console.log(user.greetArrow());   // "Hi, undefined"

// Returning an object literal implicitly requires parentheses:
const makeUser = (name) => ({ name, active: true });
console.log(makeUser("Grace"));   // { name: "Grace", active: true }
```

In `OrderService`, the arrow callback inside `.map()` correctly preserves `this` as the `OrderService` instance without needing `.bind(this)`. Conversely, `user.greetArrow` fails because object literals `{}` do **not** create a `this` scope—its arrow inherits the outer module/global `this`.

**4. Common mistakes / tricky points**

- **Using arrow functions for object methods or prototype methods:** `obj.method = () => this.x` won't see `obj` as `this`.
- **Trying to `.bind()` an arrow function:** `(() => this).bind({ a: 1 })()` silently ignores `{ a: 1 }` and returns the lexically captured `this`.
- **Forgetting parentheses around returned object literals:** `() => { a: 1 }` parses `{ ... }` as a function block with a label `a:` and returns `undefined`!
- **Using arrow class fields excessively for thousands of instances:** `class Foo { bar = () => {} }` allocates a brand-new closure on *every* instance, consuming more memory than a shared prototype method `bar() {}`.

**5. Memory hook**

"Arrow functions have *no* `this`, *no* `arguments`, *no* `new`, and *no* `prototype`—they borrow `this` from where they were born."

**6. Follow-up interview question**

Why does defining a method as an arrow function class field (`handleClick = () => {}`) fix detached-callback `this` bugs in JavaScript, yet increase per-instance memory usage?

---

### Question 10: What are the most important array and object methods used in everyday backend code?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Think of your array and object utilities as a kitchen prep line. Instead of writing messy manual `for` loops with index counters and temp variables for every recipe, you pick the right station: `map` transforms every dish without changing the count, `filter` keeps only the orders that pass inspection, `reduce` folds all ingredients into one total or lookup table, and `Object.entries`/`fromEntries` convert between a keyed cabinet and a conveyor belt of `[key, value]` pairs so you can run those same array tools on objects.

**2. Technical answer**

**Key non-mutating Array methods:**
- `map(fn)` — transforms each element 1-to-1 into a new array.
- `filter(fn)` — returns a subset matching a predicate.
- `reduce(fn, init)` — folds an array into any single value (number, object, Map, grouped structure).
- `find(fn)` / `findIndex(fn)` — returns the first match (or `undefined` / `-1`), short-circuiting early.
- `some(fn)` / `every(fn)` — boolean existence / universal checks, short-circuiting early.
- `flatMap(fn)` — maps and flattens by one level (great for expanding/filtering in one pass).
- **ES2023+ copying methods (Node 20+):** `toSorted()`, `toReversed()`, `toSpliced()`, `with(index, val)`—avoid mutating the original array!
- **ES2024 grouping (Node 21+):** `Object.groupBy(items, keyFn)` and `Map.groupBy(items, keyFn)`.

**Key mutating Array methods (be careful!):** `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill`. Note that `Array.prototype.sort()` converts elements to **strings** by default—always pass `(a, b) => a - b` for numbers!

**Key Object static methods:**
- `Object.keys(obj)` / `Object.values(obj)` / `Object.entries(obj)` — own enumerable string-keyed properties.
- `Object.fromEntries(entries)` — converts `[key, value]` pairs back into an object.
- `Object.hasOwn(obj, key)` (ES2022 / Node 16.9+) — safer replacement for `obj.hasOwnProperty(key)`.
- `Object.assign(target, ...sources)` — shallow copy/merge (mutates `target`!).

**3. Code example**

```js
const orders = [
  { id: 1, customer: "ada", total: 120, paid: true },
  { id: 2, customer: "grace", total: 50, paid: false },
  { id: 3, customer: "ada", total: 80, paid: true },
];

// 1. Revenue per paid customer using filter + reduce
const revenueByCustomer = orders
  .filter((o) => o.paid)
  .reduce((acc, o) => {
    acc[o.customer] = (acc[o.customer] ?? 0) + o.total;
    return acc;
  }, {});
console.log(revenueByCustomer); // { ada: 200 }

// 2. Transform an object's values cleanly with entries + fromEntries
const formatted = Object.fromEntries(
  Object.entries(revenueByCustomer).map(([user, sum]) => [user, `$${sum.toFixed(2)}`])
);
console.log(formatted); // { ada: "$200.00" }

// 3. Classic sort trap vs numeric non-mutating sort
const scores = [10, 2, 100, 25];
console.log([...scores].sort());               // [10, 100, 2, 25]  <-- lexicographic!
console.log(scores.toSorted((a, b) => a - b)); // [2, 10, 25, 100]  <-- ES2023+ safe!
console.log(scores);                           // [10, 2, 100, 25]  <-- untouched
```

**4. Common mistakes / tricky points**

- **Numeric sorting without a comparator:** `[10, 2, 1].sort()` returns `[1, 10, 2]` because items are sorted as UTF-16 strings—and `sort()` mutates the array in place!
- **Using `forEach` when you want `await` or early exit:** `return` inside `forEach` only skips the current callback, and `forEach` ignores returned Promises. Use `for...of` for sequential `await` or `break`.
- **Chaining `map().filter()` unnecessarily on huge datasets or using `reduce` with spread:** `acc = { ...acc, [k]: v }` inside `reduce` is $O(n^2)$! Mutate the freshly created accumulator inside `reduce` (`acc[k] = v; return acc;`) so it stays $O(n)$.
- **Calling `obj.hasOwnProperty(k)` directly:** Breaks if `obj` was created with `Object.create(null)` or has a property named `hasOwnProperty`. Use `Object.hasOwn(obj, k)`.

**5. Memory hook**

"`map` transforms, `filter` shrinks, `reduce` summarizes, `sort()` defaults to *strings*, and `toSorted()` leaves the original safe."

**6. Follow-up interview question**

If you need to look up users by `id` inside a loop over 50,000 orders, why is converting `users` to a `Map` or plain object lookup dictionary first dramatically faster than calling `users.find(...)` inside `orders.map(...)`?

---

### Question 11: How does error handling work in JavaScript with `try`, `catch`, `finally`, and custom `Error` classes?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Think of `try / catch / finally` like working on a trapeze with a safety net and a cleanup crew. `try` is the risky stunt. If you slip, `catch` is the net that catches you and decides whether you can recover or need to call for help (rethrow). `finally` is the crew that sweeps the floor and unlocks the exit doors *no matter what happened*—even if the stunt succeeded, failed, or jumped straight to a `return` statement. Custom `Error` classes are color-coded incident reports so your error handler knows immediately whether it's looking at a `ValidationError` (400) or a `DatabaseTimeoutError` (503).

**2. Technical answer**

- **Throwing errors:** In JavaScript you can technically `throw` any value, **but you should always throw an `Error` instance** (or subclass) so you capture a `message`, `name`, and `stack` trace.
- **`try / catch / finally` flow:**
  - `catch (err)` executes only if an exception is thrown synchronously inside `try` (or rejected inside an `await`ed expression in an `async` function).
  - **ES2019 optional catch binding:** `catch { ... }` is valid when you don't need `err`.
  - `finally` *always* runs—even if `try` or `catch` executes `return` or `throw`. However, a `return` or `throw` inside `finally` **overrides** the pending return value or error from `try`/`catch`!
- **Custom error classes & Error `cause` (ES2022 / Node 16.9+):** Extend `Error`, set `this.name`, add domain fields (like `statusCode` or `code`), and pass `{ cause: originalErr }` to `super(message, { cause })` so the original stack trace isn't lost when wrapping low-level errors.
- **Synchronous boundary limitation:** `try / catch` does *not* catch exceptions thrown asynchronously inside `setTimeout` callbacks or unawaited Promises—it only wraps the current call stack (or `await`ed Promises).

**3. Code example**

```js
class AppError extends Error {
  constructor(message, { statusCode = 500, code = "INTERNAL", cause } = {}) {
    super(message, { cause });
    this.name = this.constructor.name;
    this.statusCode = statusCode;
    this.code = code;
  }
}

class NotFoundError extends AppError {
  constructor(resource, id) {
    super(`${resource} ${id} not found`, { statusCode: 404, code: "NOT_FOUND" });
  }
}

async function fetchUserProfile(db, id) {
  try {
    const user = await db.findById(id);
    if (!user) throw new NotFoundError("User", id);
    return user;
  } catch (err) {
    if (err instanceof AppError) throw err; // Re-throw known domain error as-is
    // Wrap unexpected low-level failure while preserving original cause:
    throw new AppError("Database lookup failed", { statusCode: 503, cause: err });
  } finally {
    // Runs on both success and failure (e.g., release a lock or record metrics)
    console.log("lookup completed for id:", id);
  }
}

// Demo:
fetchUserProfile({ findById: async () => null }, "u_42").catch((e) => {
  console.log(e.name, e.statusCode, e.code, "-", e.message);
  // Output:
  // lookup completed for id: u_42
  // NotFoundError 404 NOT_FOUND - User u_42 not found
});
```

**4. Common mistakes / tricky points**

- **Swallowing errors silently:** An empty `catch (e) {}` hides bugs and turns outages into mysterious missing data. Always log, handle specifically, or rethrow.
- **Returning or throwing inside `finally`:** `try { return 1; } finally { return 2; }` silently returns `2` and even swallows an uncaught exception from `try`!
- **Losing the original stack trace when re-wrapping:** Always pass `{ cause: err }` instead of throwing `new Error("failed: " + err.message)`.
- **Wrapping `setTimeout` in `try/catch`:** `try { setTimeout(() => { throw new Error("boom"); }, 0); } catch {}` will *not* catch `"boom"`—the callback runs in a later turn of the event loop.

**5. Memory hook**

"`try` runs, `catch` decides (recover or rethrow), `finally` always cleans up—and always wrap lower-level errors with `{ cause }`."

**6. Follow-up interview question**

In a backend API, what is the difference between an **operational error** (e.g., invalid input, DB timeout) and a **programmer error** (e.g., `TypeError: Cannot read properties of undefined`), and should your server try to recover from both?

---

### Question 12: How do ES Modules (`import`/`export`) compare to CommonJS (`require`/`module.exports`)?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

CommonJS (`require`) is like ordering tools over the phone while you're already in the middle of building a house—you can ask for any tool conditionally inside an `if` statement, you get a snapshot copy handed to you right then, and everything stops until it arrives. ES Modules (`import`/`export`) are like submitting a complete blueprint before construction starts—the builder inspects every single dependency statically upfront, links shared live pipes between rooms (so if one module updates an exported counter, importers see the updated value), and can even remove unused branches (**tree-shaking**).

**2. Technical answer**

| Aspect | CommonJS (CJS) | ES Modules (ESM) |
| :--- | :--- | :--- |
| **Syntax** | `require()` / `module.exports` | `import` / `export` |
| **Loading** | Synchronous, runtime, dynamic | Asynchronous parsing/loading; static structure |
| **Bindings** | Copies exported value (references still point to same object) | **Live read-only bindings** to the exporter's variable |
| **Strict mode** | Opt-in (`"use strict"`) | Always strict mode automatically |
| **Top-level `this`** | Points to `module.exports` | `undefined` |
| **Top-level `await`** | Not supported | Supported (Node 14.8+) |
| **Tree-shaking** | Hard (dynamic `require`) | Native (static imports/exports) |
| **Node.js globals** | Has `__filename`, `__dirname`, `require` | Use `import.meta.filename`/`import.meta.dirname` (Node 20.11+/22) or `fileURLToPath(import.meta.url)` |
| **File extensions** | Optional (`require("./db")`) | Mandatory for relative imports (`import "./db.js"`) |

**Node.js configuration:** Node treats `.js` files as CJS by default unless `package.json` sets `"type": "module"`. You can also disambiguate explicitly using `.mjs` (ESM) and `.cjs` (CJS). Modern Node 22 also supports `require(esm)` behind/evolving flags (unflagged in Node 22.12+ for synchronous ESM graphs without top-level `await`).

**3. Code example**

```js
// --- counter.mjs (ESM) ---
export let count = 0;
export function increment() {
  count += 1;
}

// --- app.mjs (ESM) ---
import { count, increment } from "./counter.mjs";
console.log(count); // 0
increment();
console.log(count); // 1  <-- LIVE binding! (Would still be 0 in CJS destructuring!)

// Compare CommonJS equivalent:
// const { count, increment } = require("./counter.cjs");
// console.log(count); // 0
// increment();
// console.log(count); // 0  <-- copied primitive at require-time!
```

This single example highlights the most frequently asked semantic difference: destructuring a primitive from `require()` freezes a copy of `0`, whereas importing a binding in ESM creates a live read-only view into `counter.mjs`'s variable.

**4. Common mistakes / tricky points**

- **Forgetting `.js` extensions in ESM relative imports:** Even in TypeScript with `"moduleResolution": "NodeNext"`, relative imports must end in `.js` (matching the emitted JS filename), or Node throws `ERR_MODULE_NOT_FOUND`.
- **Mixing `module.exports = ...` and `exports = ...` in CJS:** Reassigning `exports = { foo }` breaks the reference link to `module.exports`, so consumers receive `{}`! Always assign to `module.exports`.
- **Trying to reassign an imported ESM binding:** `import { count } from "./counter.mjs"; count = 5;` throws `TypeError: Assignment to constant variable`—live bindings are read-only from the importer's side.
- **Expecting `__dirname` in ESM:** In Node 20.11+ / 22 LTS, use `import.meta.dirname` and `import.meta.filename`; on older Node versions, derive them from `import.meta.url` with `node:url`.

**5. Memory hook**

"CJS is *runtime & copied* (`require`); ESM is *static, live, and strict* (`import`/`export`)."

**6. Follow-up interview question**

If you're maintaining a Node.js library consumed by both CommonJS and ES Module users, what are the key `package.json` `exports` fields and pitfalls (like the dual-package hazard) you need to watch out for?

### JavaScript Intermediate (Q13–Q28)

---

### Question 13: What is a closure, and how do closures power practical backend patterns?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine a worker leaving an office building after the office closes for the night. Normally, everything on the office desks gets packed up and thrown out. But if that worker takes a **backpack** containing the specific notebook pages they still need to finish their job tomorrow, those pages survive even though the office itself is gone. A **closure** is a function paired with that backpack: it remembers and keeps alive the exact variables from the outer scope where it was born, long after that outer function has returned.

**2. Technical answer**

A **closure** is the combination of a **function** and its **lexical environment** (the outer variable bindings captured via `[[Environment]]` when the function was created). Every JavaScript function is technically a closure, though we typically talk about closures when an inner function outlives its outer function and still accesses those outer variables.

Key properties:
- Closures capture **live bindings** (references to the variables), *not* frozen value snapshots from creation time.
- Because the inner function holds a reference to those bindings, the garbage collector **cannot reclaim** the closed-over environment until the inner function itself becomes unreachable.
- **Practical backend uses:**
  - Data privacy / encapsulation (hiding secrets or internal state without exposing properties)
  - Middleware and route handler factories (e.g., `requireRole("admin")`)
  - Rate limiters, caches, memoization, and retry wrappers
  - Dependency injection (closing over a DB pool, logger, or config once at startup)

**3. Code example**

```js
// Practical backend pattern: Express-style authorization middleware factory
function requireRole(allowedRoles) {
  const roleSet = new Set(allowedRoles); // Closed-over & computed ONCE at startup!

  return function roleMiddleware(req, res, next) {
    if (!req.user || !roleSet.has(req.user.role)) {
      return res.status(403).json({ error: "Forbidden" });
    }
    return next();
  };
}

const adminOnly = requireRole(["admin", "superadmin"]);

// Simulate invoking the middleware long after `requireRole` returned:
let nextCalled = false;
adminOnly(
  { user: { role: "admin" } },
  { status: () => ({ json: console.log }) },
  () => { nextCalled = true; }
);
console.log("Allowed:", nextCalled); // Allowed: true

// Private counter using closure:
function createRequestCounter() {
  let count = 0; // Truly private — unreachable from outside
  return {
    increment: () => ++count,
    get: () => count,
  };
}
const hits = createRequestCounter();
hits.increment();
hits.increment();
console.log(hits.get()); // 2
```

Notice how `requireRole` turns a one-time setup into a reusable middleware: `roleSet` is allocated once when the route is registered, yet every incoming HTTP request accesses it seamlessly via closure.

**4. Common mistakes / tricky points**

- **Thinking closures copy variable *values*:** They capture the *binding*. If the outer variable changes later, the closure sees the updated value.
- **Unintended memory retention:** In V8, if one closure inside a function retains a huge object (`const bigBuffer = ...`)—or shares a context record with another closure that references it—that buffer stays pinned in memory for the lifetime of the returned function. Explicitly clear large temporary references (`bigBuffer = null`) when finished.
- **Creating unnecessary closures inside hot loops:** Closures are cheap, not free; avoid capturing giant request payloads inside long-lived caches or `EventEmitter` listeners.

**5. Memory hook**

"A closure is a function plus a *backpack* of live references from where it was born."

**6. Follow-up interview question**

If a single outer function creates two inner functions—one small long-lived callback and one unused helper that references a 50 MB array—can V8 still keep the 50 MB array alive in memory? Why?

---

### Question 14: What are the execution context and the call stack, and how are they created and destroyed?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine a busy restaurant chef working from a stack of paper tickets on a spike (the **call stack**). Only the ticket on the very top is actively being cooked right now. Each ticket has its own prep station (**execution context**) with local ingredients (variables), a note pointing back to its parent recipe (lexical environment), and who ordered it (`this`). When a recipe calls a sub-recipe, the chef pins a new ticket on top and pauses the old one. When the sub-recipe finishes, its ticket is torn off the spike (**popped**), and the chef resumes the ticket underneath. If a recipe calls itself infinitely with no exit condition, the spike overflows—a `RangeError: Maximum call stack size exceeded`.

**2. Technical answer**

An **Execution Context (EC)** is the abstract environment in which JavaScript code is evaluated. There are three kinds: Global EC, Function EC (created on every function call), and Eval EC.

Each Execution Context has two lifecycle phases:
1. **Creation Phase:**
   - Creates the **Lexical Environment** and **Variable Environment** (hoists `var` as `undefined`, function declarations as full objects, and `let`/`const`/`class` as uninitialized in the TDZ).
   - Binds **`this`** according to the call site (or inherits it for arrow functions).
   - Links `[[OuterEnv]]` to form the scope chain.
2. **Execution Phase:**
   - Runs code line by line, assigns values to variables, and invokes other functions (pushing new ECs).

The **Call Stack** is a LIFO (Last-In, First-Out) data structure managing active execution contexts. JavaScript has **one call stack** per thread—meaning only one synchronous frame executes at a time (run-to-completion semantics). When a function returns (or throws an uncaught error), its EC is popped and control returns to the caller.

**3. Code example**

```js
function validateToken(token) {
  if (!token) throw new Error("Missing token");
  return token.startsWith("tok_");
}

function authenticate(req) {
  return validateToken(req.token);
}

function handleRequest(req) {
  console.log("1. entering handleRequest");
  const ok = authenticate(req);
  console.log("2. auth result:", ok);
}

handleRequest({ token: "tok_abc" });
// Call stack growth & unwinding:
// [] -> [global]
//    -> [global, handleRequest]
//    -> [global, handleRequest, authenticate]
//    -> [global, handleRequest, authenticate, validateToken]
//    -> [global, handleRequest, authenticate]  (validateToken returned true)
//    -> [global, handleRequest]                (authenticate returned true)
//    -> [global]                               (handleRequest finished)

// Expected output:
// 1. entering handleRequest
// 2. auth result: true

// Stack overflow example (infinite recursion):
function recurse() {
  return recurse();
}
// recurse(); // RangeError: Maximum call stack size exceeded
```

If `validateToken` throws `new Error("Missing token")`, the engine captures the current call stack as `err.stack`—literally showing the stacked execution contexts from top (`validateToken`) down to bottom (`handleRequest`).

**4. Common mistakes / tricky points**

- **Confusing synchronous call stack with async callbacks:** When `setTimeout(cb, 0)` runs `cb`, the original caller is *no longer* on the call stack—which is why stack traces across async boundaries used to be truncated (modern V8/Node supports *async stack traces* for `async`/`await`!).
- **Assuming ES6 tail-call optimization (TCO) works in Node.js/Chrome:** Although ES6 specified proper tail calls in strict mode, V8 deliberately never shipped TCO due to debugging/stack-trace concerns (Safari/JavaScriptCore is the main engine that supports it). Deep recursion in Node.js will still overflow the stack—convert to iteration when depth is unbounded!

**5. Memory hook**

"One spike, LIFO order: *Creation* sets up the room (`this`, hoisting, outer link), *Execution* runs lines, and popping cleans up the frame."

**6. Follow-up interview question**

Since V8 does not implement tail-call optimization, how would you refactor a deeply recursive tree traversal (say, 100,000 nodes deep) in Node.js so it never throws `Maximum call stack size exceeded`?

---

### Question 15: How does the `this` keyword work across different call sites?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

In regular functions, `this` is like the word **"I"** in English. If Ada says *"I am busy"*, "I" means Ada. If Grace reads the exact same sentence aloud, "I" means Grace. The meaning of `this` doesn't depend on who *wrote* the sentence—it depends on **who is speaking right now** (the call site). The one exception is an arrow function, which acts like a quoted note signed by its author: `"I" (meaning Ada)` forever.

**2. Technical answer**

For regular functions, JavaScript determines `this` dynamically using **4 binding rules** (listed from **highest** to **lowest** precedence):

1. **`new` binding:** Calling `new Fn()` creates a fresh object linked to `Fn.prototype` and binds `this` to it.
2. **Explicit binding (`call`, `apply`, `bind`):** Explicitly sets `this` to the provided object (in strict mode, primitives aren't boxed; `null`/`undefined` stay `null`/`undefined`).
3. **Implicit binding (method call):** In `obj.method()`, `this` is `obj` (the object directly before the dot at the call site).
4. **Default binding (standalone call):** `fn()` sets `this` to `undefined` in **strict mode** (and all ES modules/classes), or `globalThis` in sloppy mode.

**Exception — Arrow functions:** Ignore all 4 rules above and inherit `this` lexically from the enclosing scope where they were defined.

**3. Code example**

```js
"use strict";

const service = {
  prefix: "[API]",
  log(msg) {
    console.log(`${this.prefix} ${msg}`);
  },
};

// 1. Implicit binding: object before the dot is `service`
service.log("started"); // "[API] started"

// 2. Lost `this` (classic interview & backend bug!)
const detachedLog = service.log;
try {
  detachedLog("oops"); // Default binding in strict mode -> `this` is undefined!
} catch (e) {
  console.log("Error:", e.message); // Cannot read properties of undefined (reading 'prefix')
}

// 3. Explicit binding fixes it
detachedLog.call(service, "fixed with call"); // "[API] fixed with call"
const boundLog = service.log.bind(service);
boundLog("fixed with bind");                  // "[API] fixed with bind"

// 4. `new` beats `bind`!
function User(name) {
  this.name = name;
}
const BoundUser = User.bind({ name: "Ignored" });
const u = new BoundUser("Ada");
console.log(u.name); // "Ada" — `new` takes precedence over `bind`!
```

**4. Common mistakes / tricky points**

- **Passing a method directly as a callback:** `setTimeout(service.log, 100)` or `app.get("/x", controller.getUsers)` detaches the method from `service`/`controller`, causing `this` to become `undefined`! Fix with `.bind(controller)` or an arrow wrapper `(req, res) => controller.getUsers(req, res)`.
- **Assuming `this` refers to the function itself or its object literal definition:** `this` is determined *only* at invocation time (for non-arrow functions).
- **Sloppy-mode surprises:** Without `"use strict"`, `detachedLog()` binds `this` to `globalThis` instead of throwing loudly—silently masking bugs.

**5. Memory hook**

"Precedence of `this`: **new** > **explicit** (`call`/`apply`/`bind`) > **dot** (`obj.fn()`) > **default** (`undefined` in strict mode)—and **arrows** ignore all four."

**6. Follow-up interview question**

What is the value of `this` inside a `class` method when it is destructured (`const { save } = repo; save();`), and why?

---

### Question 16: How do `call`, `apply`, and `bind` work, and when would you use each?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

All three are ways to lend a function a specific `this` badge.
- **`call`** says: *"Run right now with this badge, and here are your arguments one by one."*
- **`apply`** says: *"Run right now with this badge, and here are your arguments packed in an array."*
- **`bind`** says: *"Don't run yet—make me a new copy of yourself with this badge permanently glued on (and optionally some preset arguments), so I can hand you off and call you later."*

**2. Technical answer**

Every regular function inherits `call`, `apply`, and `bind` from `Function.prototype`:

| Method | Executes immediately? | Arguments format | Returns |
| :--- | :---: | :--- | :--- |
| `fn.call(thisArg, a, b)` | Yes | Comma-separated list | Return value of `fn` |
| `fn.apply(thisArg, [a, b])` | Yes | Array (or array-like) | Return value of `fn` |
| `fn.bind(thisArg, a)` | No | Comma-separated (partial application!) | New permanently bound function |

Modern notes:
- Since ES6 spread (`...args`), `apply` is used far less often (`Math.max(...nums)` replaced `Math.max.apply(null, nums)`), though `apply` is still useful in wrappers/proxies (e.g., `fn.apply(this, args)` or `Reflect.apply`) and when forwarding an existing array. Note: spreading a *huge* array (100k+ items) into `Math.max(...huge)` can blow the call stack—use a loop or `reduce` instead!
- **`bind` is irreversible:** Calling `boundFn.bind(otherObj)` or `boundFn.call(otherObj)` cannot change the already-bound `this` (only `new` overrides `bind`).

**3. Code example**

```js
function formatLog(level, message) {
  return `[${this.service}] [${level.toUpperCase()}] ${message}`;
}

const authCtx = { service: "auth-service" };

// 1. call — invoke immediately with individual args
console.log(formatLog.call(authCtx, "info", "User logged in"));
// "[auth-service] [INFO] User logged in"

// 2. apply — invoke immediately with an array of args
console.log(formatLog.apply(authCtx, ["warn", "Rate limit near"]));
// "[auth-service] [WARN] Rate limit near"

// 3. bind — defer execution + partial application (preset `level = "error"`)
const authError = formatLog.bind(authCtx, "error");
console.log(authError("JWT signature invalid"));
// "[auth-service] [ERROR] JWT signature invalid"

// 4. Hard-binding cannot be overridden by subsequent call/bind:
console.log(authError.call({ service: "billing" }, "test"));
// "[auth-service] [ERROR] test"  <-- still auth-service!

// 5. Borrowing a built-in method safely:
const slice = Function.prototype.call.bind(Array.prototype.slice);
console.log(slice({ 0: "a", 1: "b", length: 2 })); // ["a", "b"]
```

**4. Common mistakes / tricky points**

- **Calling `fn.bind(ctx)` expecting it to execute:** It returns a *new function*—forgetting to invoke it or save it makes it a silent no-op.
- **Re-binding inside loops/render/request handlers:** Creating a fresh `.bind()` wrapper repeatedly allocates new functions every time; bind once in a constructor or setup phase.
- **Trying to use `call`/`apply`/`bind` to change an arrow function's `this`:** Arrow functions ignore `thisArg`, though `bind` *can* still partially apply arguments to an arrow function!
- **Stack overflow with `Math.max.apply(null, bigArr)`:** Just like `...bigArr`, every element becomes a stack argument.

**5. Memory hook**

"**C**all = **C**ommas (now), **A**pply = **A**rray (now), **B**ind = **B**uild a new function (later)."

**6. Follow-up interview question**

How would you write a minimal polyfill for `Function.prototype.bind` (handling both `thisArg`, preset arguments, and arguments passed at call time—and even the bonus `new` edge case)?

---

### Question 17: What is the difference between a shallow copy and a deep copy, and how does `structuredClone` help?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine photocopying a folder full of documents where some pages are just sticky notes saying *"See Binder B in the cabinet."* A **shallow copy** gives you a new folder with copies of the top-level sheets—but the sticky note still points to the *same* Binder B. Editing Binder B affects both folders! A **deep copy** walks into every cabinet, photocopies Binder B, Binder C, and every sub-binder inside them so the two folders are completely independent.

**2. Technical answer**

- **Shallow copy** (`{ ...obj }`, `Object.assign({}, obj)`, `[...arr]`, `arr.slice()`): Allocates a new top-level container and copies property values. Primitive values are copied by value, **nested objects/arrays are copied by reference** (shared!).
- **Deep copy:** Recursively clones nested objects/arrays so mutating any level in the copy never mutates the original.

Comparison of deep-cloning techniques in modern JavaScript / Node.js:

| Technique | Dates / RegExp / Map / Set / TypedArray | Circular refs | Functions / Symbols | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `{ ...obj }` / `Object.assign` | Shallow only | Shallow | Copies ref | Fast, top-level only |
| `JSON.parse(JSON.stringify(x))` | Loses `Date`→string, `RegExp`→`{}`, `Map`/`Set`→`{}`, drops `undefined`/`NaN`→`null`/`Infinity`→`null` | Throws `TypeError` | Silently drops | Legacy hack; avoid for rich data |
| **`structuredClone(x)`** (ES/Node 17+) | **Preserved accurately** | **Supported!** | Throws `DataCloneError` | Built-in standard deep clone |
| Custom recursive / `lodash.cloneDeep` | Depends on impl | Supported with `WeakMap` | Usually copies ref | Needed for class prototypes or functions |

**3. Code example**

```js
const original = {
  id: 1,
  createdAt: new Date("2026-01-01T00:00:00Z"),
  tags: new Set(["backend", "node"]),
  meta: { retries: 3 },
};
original.self = original; // Circular reference!

// 1. Shallow copy shares nested objects:
const shallow = { ...original };
shallow.meta.retries = 99;
console.log(original.meta.retries); // 99 <-- mutated original!
original.meta.retries = 3; // reset

// 2. JSON trick fails on circular refs (and ruins Date/Set):
try {
  JSON.parse(JSON.stringify(original));
} catch (e) {
  console.log("JSON failed:", e.message); // Converting circular structure to JSON
}

// 3. structuredClone (Node 17+ / modern browsers):
const deep = structuredClone(original);
deep.meta.retries = 50;
deep.tags.add("ts");

console.log(original.meta.retries);        // 3   <-- isolated!
console.log(original.tags.has("ts"));      // false
console.log(deep.createdAt instanceof Date); // true!
console.log(deep.self === deep);           // true! (circular ref preserved)
```

**4. Common mistakes / tricky points**

- **Expecting `structuredClone` to preserve class prototypes or methods:** It clones *plain data* (and built-ins like `Date`, `Map`, `Set`, `ArrayBuffer`, `Error` in modern runtimes)—custom class instances lose their prototype chain and become plain objects, and functions throw `DataCloneError`.
- **Using `JSON.parse(JSON.stringify())` on payloads with `BigInt`:** Throws `TypeError: Do not know how to serialize a BigInt`.
- **Using `Object.assign(original, updates)` instead of `Object.assign({}, original, updates)`:** Mutates `original` in place!

**5. Memory hook**

"Spread copies *one level deep*; `JSON` loses types and chokes on cycles; `structuredClone` deep-clones real data structures—just not functions or class prototypes."

**6. Follow-up interview question**

How would you write a small recursive `deepClone(value, seen = new WeakMap())` function that handles circular references safely without causing infinite recursion?

---

### Question 18: What are Promises, their states, and how does promise chaining propagate values and errors?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Ordering food at a coffee shop gives you a **buzzing pager**—that's a **Promise**. You don't have your coffee yet, and you don't stand frozen at the counter blocking the line. The pager has three states: **pending** (still brewing), **fulfilled** (coffee is ready—buzz!), or **rejected** (out of beans—sorry!). Once it settles (fulfilled or rejected), it can never switch back. Chaining `.then()` calls is like handing the cup down an assembly line: barista 1 adds espresso, hands it to barista 2 who adds milk, and if *any* station runs out of ingredients, the order skips straight down to the `.catch()` manager at the end.

**2. Technical answer**

A **Promise** is an object representing the eventual completion or failure of an asynchronous operation.

**States (immutable once settled):**
1. `pending` — initial state.
2. `fulfilled` — operation succeeded with a value.
3. `rejected` — operation failed with a reason (preferably an `Error`).

A promise is **settled** when it is either fulfilled or rejected; it can never transition again.

**How chaining works (crucial mechanics):**
- Every `.then()`, `.catch()`, and `.finally()` **returns a brand-new Promise**!
- Returning a plain value inside `.then()` **fulfills** the next promise with that value.
- Returning a Promise inside `.then()` **adopts** (unwraps/flattens) that promise—the next `.then()` waits for it to settle.
- Throwing an error (or returning a rejected Promise) inside `.then()` **rejects** the next promise and skips ahead to the nearest `.catch()`.
- `.catch()` recovers the chain: if it returns normally, the *next* `.then()` runs with that recovered value!
- `.finally()` runs on both outcomes and **passes through** the previous value/rejection untouched (unless `.finally()` itself throws or returns a rejected promise).
- **Important execution detail:** The **executor function** `new Promise((resolve, reject) => { ... })` runs **synchronously** immediately when `new Promise(...)` is called! Only `.then`/`.catch`/`.finally` handlers execute asynchronously (as microtasks).

**3. Code example**

```js
console.log("A: start");

const p = new Promise((resolve) => {
  console.log("B: executor runs synchronously!");
  resolve(10);
});

p.then((val) => {
  console.log("D: step 1 =", val);
  return val * 2;               // fulfills next promise with 20
})
  .then((val) => {
    console.log("E: step 2 =", val);
    throw new Error("boom");    // rejects next promise
  })
  .then(() => {
    console.log("SKIPPED");     // bypassed because chain is rejected
  })
  .catch((err) => {
    console.log("F: caught =", err.message);
    return 99;                  // RECOVERS chain!
  })
  .finally(() => {
    console.log("G: cleanup (value passes through)");
  })
  .then((val) => {
    console.log("H: after recovery =", val);
  });

console.log("C: end of sync script");

// Exact output:
// A: start
// B: executor runs synchronously!
// C: end of sync script
// D: step 1 = 10
// E: step 2 = 20
// F: caught = boom
// G: cleanup (value passes through)
// H: after recovery = 99
```

**4. Common mistakes / tricky points**

- **Forgetting `return` inside `.then()`:** The next `.then()` receives `undefined` and doesn't wait for the inner async operation ("floating promise").
- **Nesting `.then()` inside `.then()` (Promise hell):** Instead of nesting, *return* the inner Promise to keep the chain flat and let one `.catch()` handle errors.
- **Passing a value instead of a function to `.then()`:** `Promise.resolve(1).then(2).then(console.log)` logs `1`! Non-function arguments are ignored (value pass-through).
- **Assuming `resolve()` stops executing the executor:** `resolve(1); console.log("still runs!");` *still logs*! Add `return resolve(1);` if you want to exit early.
- **Unhandled rejections in Node.js 15+:** Unhandled promise rejections crash the Node.js process by default (`--unhandled-rejections=throw`).

**5. Memory hook**

"Executors run *now*; `.then` handlers run *later* as microtasks—always **return** the promise in a chain, and `.catch` **recovers** the stream."

**6. Follow-up interview question**

What is the subtle difference between `.then(onFulfilled, onRejected)` and `.then(onFulfilled).catch(onRejected)` when `onFulfilled` itself throws an error?

---

### Question 19: How do `async`/`await` work under the hood, and when should you use `Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any`?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

`async`/`await` is like pressing **pause** on one video tab while the rest of your computer keeps running smoothly—you write async code that *reads* top-to-bottom like a story. When you need to fetch multiple independent things (user profile, notifications, cart), awaiting them one-by-one is like waiting for pizza to arrive *before* even ordering the drinks. Promise combinators let you fire requests **in parallel** with different finish rules:
- `Promise.all`: Everyone must succeed; one failure cancels the party.
- `Promise.allSettled`: Wait for everyone and give me a full report card (pass or fail).
- `Promise.race`: First one to cross the finish line wins (whether success *or* failure—great for timeouts!).
- `Promise.any`: First one to *succeed* wins (great for redundant replicas/mirrors).

**2. Technical answer**

**Under the hood of `async`/`await`:**
- `async`/`await` is syntactic sugar built on top of **Promises** (conceptually similar to generators paused on promises).
- An `async` function **always returns a Promise**: returning a value wraps it in a fulfilled Promise; throwing wraps it in a rejected Promise.
- `await expr` wraps `expr` in `Promise.resolve(expr)` (if not already a promise), **suspends only that `async` function** (never blocking the thread or event loop!), and schedules the continuation after `await` as a **microtask**.

**Combinator comparison:**

| Combinator | Resolves when | Rejects when | Typical backend use case |
| :--- | :--- | :--- | :--- |
| `Promise.all` | **All** fulfill | **First** rejects (fail-fast) | Fetching required independent data in parallel |
| `Promise.allSettled` | **All** settle (fulfilled or rejected) | Never | Sending batch emails/webhooks, partial-success dashboards |
| `Promise.race` | **First** settles (fulfill or reject) | **First** settles as rejection | Enforcing a request timeout against a slow call |
| `Promise.any` | **First** fulfills | **All** reject (`AggregateError`) | Querying multiple mirror endpoints/caches |

**3. Code example**

```js
const delay = (ms, val, shouldFail = false) =>
  new Promise((resolve, reject) =>
    setTimeout(() => (shouldFail ? reject(new Error(val)) : resolve(val)), ms)
  );

async function loadDashboard() {
  // BAD: sequential (takes 100 + 100 = ~200ms)
  // const user = await delay(100, "user");
  // const cart = await delay(100, "cart");

  // GOOD: parallel (takes ~100ms total!)
  const [user, cart] = await Promise.all([
    delay(100, "user"),
    delay(100, "cart"),
  ]);
  console.log("all:", user, cart); // all: user cart

  // Partial failure tolerant:
  const report = await Promise.allSettled([
    delay(50, "email-sent"),
    delay(50, "sms-down", true),
  ]);
  console.log("allSettled:", report);
  // [
  //   { status: "fulfilled", value: "email-sent" },
  //   { status: "rejected", reason: Error("sms-down") }
  // ]

  // First success wins (ignores earlier rejection!):
  const fastest = await Promise.any([
    delay(20, "replica-1-down", true),
    delay(60, "replica-2-ok"),
  ]);
  console.log("any:", fastest); // any: replica-2-ok

  // Timeout via race:
  try {
    await Promise.race([
      delay(200, "slow-db"),
      delay(50, "timeout", true),
    ]);
  } catch (e) {
    console.log("race caught:", e.message); // race caught: timeout
  }
}

loadDashboard();
```

**4. Common mistakes / tricky points**

- **`return await` vs `return` inside `try/catch`:**
  ```js
  try { return asyncFn(); } catch (e) { /* NEVER catches rejection! */ }
  try { return await asyncFn(); } catch (e) { /* Catches properly! */ }
  ```
  Always use `return await` inside a `try/catch` (and modern V8 has negligible overhead and preserves better async stack traces).
- **Forgetting `Promise.all` doesn't cancel the other requests:** When one promise rejects, `Promise.all` rejects immediately, but the other in-flight fetches/queries *keep running* in the background unless cancelled with `AbortController`.
- **Sequential `await` in a loop when work is independent:** Accidentally creates N+1 latency waterfalls. On the flip side, firing `Promise.all` over 10,000 items can overwhelm your DB pool—use bounded concurrency (e.g., `p-limit`)!

**5. Memory hook**

"`all` = all succeed, `allSettled` = full report, `race` = first to finish (win or lose), `any` = first to *win*."

**6. Follow-up interview question**

If you pass an empty array `[]` to `Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any`, what does each one return (or do)?

---

### Question 20: What is the JavaScript Event Loop, and how does concurrency work on a single thread?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine a super-fast solo barista (**the single JS thread / call stack**). Instead of staring at the espresso machine for 2 minutes while the shot pulls, the barista hits *"brew"* (delegating I/O or timers to the browser Web APIs or Node.js/libuv), immediately serves the next customer in line, and keeps an eye on the pickup bell. Whenever the machine dings, the barista puts a sticky note in a **callback queue**. The **Event Loop** is the barista's simple rule: *"Whenever my hands are completely empty (call stack is empty), grab the next ready task from the highest-priority queue and run it."* That's how one barista serves hundreds of customers concurrently without ever standing idle.

**2. Technical answer**

JavaScript executes user code on a **single main thread** (one call stack, one heap), yet supports non-blocking **concurrency** through the **runtime environment** (browser Web APIs or Node.js + libuv) and the **Event Loop**.

**Concurrency vs Parallelism:**
- **Concurrency:** Dealing with many tasks at once by interleaving their waiting/execution (what the Event Loop does with I/O).
- **Parallelism:** Literally executing multiple JS instructions simultaneously on multiple CPU cores (requires Web Workers in browsers or `worker_threads`/`cluster` in Node.js).

**How one tick works conceptually:**
1. Execute all synchronous code on the **Call Stack** until it is empty.
2. Async operations (timers, `fetch`, disk/network I/O) are offloaded to the host runtime; when they complete, their callbacks are placed in task queues.
3. Drain **all** tasks in the **Microtask Queue** (Promise callbacks, `queueMicrotask`, `MutationObserver`)—including any *new* microtasks enqueued during draining!
4. Run one task from the **Macrotask (Task) Queue** (e.g., `setTimeout`, `setInterval`, I/O callbacks) — (and in browsers, perform rendering between turns if needed).
5. Repeat continuously.

*(Important runtime distinction: Node.js has an extra **multi-phase** loop driven by libuv plus `process.nextTick` and `setImmediate`, covered in detail in Q80!)*

**3. Code example**

```js
console.log("1. sync start");

setTimeout(() => {
  console.log("4. timer callback (after stack & microtasks clear)");
}, 0);

// Even a 0ms timer must wait if the call stack is busy!
const start = Date.now();
while (Date.now() - start < 50) {
  // Blocking busy loop: freezes the event loop for 50ms!
}

Promise.resolve().then(() => {
  console.log("3. promise microtask");
});

console.log("2. sync end");

// Expected output:
// 1. sync start
// 2. sync end
// 3. promise microtask
// 4. timer callback (after stack & microtasks clear)
// (Notice the timer fired after >= 50ms, NOT 0ms!)
```

Even though `setTimeout(..., 0)` requests a `0 ms` delay, the `0` is a **minimum** delay—not a guarantee. The callback cannot run until both the blocking synchronous loop finishes *and* the microtask queue is drained.

**4. Common mistakes / tricky points**

- **Calling JavaScript "single-threaded" without nuance:** JS *execution* is single-threaded per event loop, while the *runtime* (browser/libuv/OS kernel) uses multiple threads/kernel async APIs under the hood for I/O, DNS, crypto, and compression.
- **Confusing `setTimeout(fn, 0)` with "run immediately":** It schedules a macrotask after current sync code and all microtasks finish (and browsers clamp nested timers to ≥4ms).
- **Blocking the event loop with CPU-heavy work:** A single `JSON.parse()` of a 50 MB payload, catastrophic regex, or synchronous `for` loop stalls *every* concurrent user's request on that server!

**5. Memory hook**

"**Call stack** empties → **Microtasks** drain completely → **One Macrotask** runs → repeat."

**6. Follow-up interview question**

If you schedule `setTimeout(fn, 100)` inside a Node.js server that gets hit by a 500 ms synchronous CPU spike at `t = 20 ms`, approximately when does `fn` actually execute—and why?

---

### Question 21: What is the difference between microtasks and macrotasks, and how do they affect execution order?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine an ER doctor finishing with a patient (the call stack). Before stepping out to pick up the next patient from the regular waiting room (**macrotask queue**: timers, I/O, UI events), the doctor *always* clears every urgent follow-up note on their clipboard (**microtask queue**: Promise `.then`/`.catch`/`.finally`, `queueMicrotask`). And if handling one urgent note creates *another* urgent note, the doctor finishes that one too before ever returning to the waiting room!

**2. Technical answer**

| Queue | Examples | Draining rule |
| :--- | :--- | :--- |
| **Microtask Queue** (Jobs) | `Promise.then/catch/finally`, `await` continuations, `queueMicrotask()`, `MutationObserver` (browser) | **Completely drained** (FIFO) after the call stack empties and after *every* macrotask—including microtasks queued *during* draining! |
| **Macrotask Queue** (Tasks) | `setTimeout`, `setInterval`, UI events (browser), `setImmediate` & I/O callbacks (Node.js) | **One** task dequeued per event loop turn (in Node.js, phase-based) |

*(Node.js addendum: `process.nextTick` sits in a separate queue that drains **even before** Promise microtasks—covered in Q80.)*

**Starvation hazard:** Because the microtask queue drains *completely* before the event loop moves on, a recursive microtask loop (`function loop() { queueMicrotask(loop); }`) **starves timers, I/O, and rendering indefinitely**—unlike recursive `setTimeout(loop, 0)`, which yields back to the event loop on every turn!

**3. Code example**

```js
// Classic interview output-prediction challenge:
console.log("1");

setTimeout(() => {
  console.log("2");
  Promise.resolve().then(() => console.log("3"));
}, 0);

setTimeout(() => {
  console.log("4");
}, 0);

Promise.resolve().then(() => {
  console.log("5");
  Promise.resolve().then(() => console.log("6"));
});

queueMicrotask(() => console.log("7"));

console.log("8");

// Trace:
// Sync:          "1", "8"  (queues: micro=[p5, q7], macro=[t1, t2])
// Drain micros:  "5" (enqueues p6), "7", "6"
// Macro 1 (t1):  "2" (enqueues p3)
// Drain micros:  "3"  <-- runs BEFORE Macro 2 (t2)!
// Macro 2 (t2):  "4"

// Exact output:
// 1, 8, 5, 7, 6, 2, 3, 4
```

Look closely at why **`3` prints before `4`**: after the first `setTimeout` callback prints `"2"`, the runtime drains the microtask queue *again* before pulling the second `setTimeout` callback (`"4"`).

**4. Common mistakes / tricky points**

- **Assuming `await` runs the next line synchronously even when awaiting a literal:** `await 1` still yields to the microtask queue! Code *after* `await` always runs asynchronously as a microtask.
- **Expecting a `Promise.then` queued inside a `setTimeout` to wait behind other queued `setTimeout`s:** Wrong—it drains immediately after the current timer callback finishes.
- **Microtask starvation:** Accidentally writing an unbounded recursive promise chain starves I/O health checks and freezes the process, even though CPU might not look "stuck" in a traditional `while (true)` loop.

**5. Memory hook**

"Microtasks cut the line *and* invite their friends—the whole microtask line empties between every single macrotask."

**6. Follow-up interview question**

What happens to the output order if you replace `setTimeout(..., 0)` in Node.js with `queueMicrotask` vs `setImmediate` when reading a file with `fs.readFile`?

---

### Question 22: What are higher-order functions, and how do they enable cleaner backend pipelines?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

A normal function takes ingredients and returns a dish. A **higher-order function (HOF)** is like a kitchen *appliance* (an oven, a blender, a timer): you plug in *another recipe* (a function) and it either applies that recipe for you (`array.map(recipe)`), or hands you back an upgraded version of that recipe (like wrapping any API call inside a `withRetry` or `withTiming` wrapper).

**2. Technical answer**

A **higher-order function** is a function that does at least one of the following:
1. **Takes one or more functions as arguments** (e.g., `map`, `filter`, `sort`, `addEventListener`).
2. **Returns a new function as its result** (e.g., middleware factories, decorators, `withRetry`, `memoize`).

JavaScript supports HOFs naturally because functions are **first-class citizens**—they can be stored in variables, passed as arguments, returned from functions, and attached as object properties.

In backend engineering, HOFs eliminate duplicated cross-cutting boilerplate (logging, retries, error wrapping, authorization, caching, metrics) without deeply nested inheritance hierarchies.

**3. Code example**

```js
// HOF: wraps any async function with automatic exponential-backoff retries
function withRetry(fn, { retries = 3, baseDelayMs = 50 } = {}) {
  return async function retried(...args) {
    let lastError;
    for (let attempt = 1; attempt <= retries; attempt++) {
      try {
        return await fn(...args);
      } catch (err) {
        lastError = err;
        if (attempt === retries) break;
        const wait = baseDelayMs * 2 ** (attempt - 1);
        await new Promise((r) => setTimeout(r, wait));
      }
    }
    throw lastError;
  };
}

// Simulating a flaky external payment call
let calls = 0;
async function chargeCard(amount) {
  calls++;
  if (calls < 3) throw new Error("Transient 503");
  return { status: "charged", amount, attempt: calls };
}

const reliableCharge = withRetry(chargeCard, { retries: 3, baseDelayMs: 10 });
reliableCharge(49.99).then(console.log);
// Expected output:
// { status: "charged", amount: 49.99, attempt: 3 }
```

**4. Common mistakes / tricky points**

- **Losing `this` inside wrapper HOFs:** If wrapping an object method, forwarding with `fn(...args)` drops `this`. Use `fn.apply(this, args)` inside a regular (non-arrow) returned function if `this` matters.
- **Losing function metadata (`name`, `length`):** Wrapped functions report `retried` in stack traces; for debugging clarity, you can assign `Object.defineProperty(retried, "name", { value: fn.name })`.
- **Over-retrying non-idempotent operations:** Wrapping `POST /charge` with `withRetry` without an idempotency key can double-charge a customer! Always pair retries with idempotency.

**5. Memory hook**

"HOF = function *in*, function *out*, or both—wrap cross-cutting logic once instead of copy-pasting it everywhere."

**6. Follow-up interview question**

How does composing two HOFs—`withLogging(withTimeout(handler))` vs `withTimeout(withLogging(handler))`—change what gets logged when a request times out?

---

### Question 23: What is currying, and how is it different from partial application?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Ordering a custom coffee normally takes all details at once: `makeDrink("latte", "oat", "iced")`. **Currying** turns that into a sequence of single-question kiosks: pick your drink → get a kiosk asking for milk → get a kiosk asking for temperature → finally get your drink: `makeDrink("latte")("oat")("iced")`. **Partial application** is simply pre-filling *any number* of questions on the order form right now and handing the half-filled form to someone else to finish later.

**2. Technical answer**

- **Currying:** Transforming a function of arity $n$ (`f(a, b, c)`) into a chain of **unary** functions (each taking **1** argument): `f(a)(b)(c)`. It relies on **closures** to remember previously supplied arguments.
- **Partial application:** Fixing **one or more** arguments of a function up front and returning a new function that accepts the **remaining** arguments (which may be multiple at once): e.g., `const addTax = calcTotal.bind(null, 0.1)`.

| Concept | Call shape for 3-arg function | Always 1 arg per call? |
| :--- | :--- | :---: |
| Normal | `f(a, b, c)` | No |
| **Currying** | `f(a)(b)(c)` | Yes (strictly unary steps) |
| **Partial application** | `const g = partial(f, a); g(b, c)` | No (can fix 1 or more, pass rest at once) |

**Why it matters practically:** Currying lets you specialize generic helpers (loggers, validators, price calculators, Express middleware factories) cleanly and compose them in functional pipelines.

**3. Code example**

```js
// Generic curry utility (works for functions with fixed parameter counts)
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return (...nextArgs) => curried.apply(this, args.concat(nextArgs));
  };
}

// Practical backend example: structured logger builder
const createLog = (service, level, message) => ({
  ts: new Date().toISOString(),
  service,
  level,
  message,
});

const log = curry(createLog);
const billingLog = log("billing");
const billingError = billingLog("error");

console.log(billingError("Invoice PDF failed"));
// { ts: "...", service: "billing", level: "error", message: "Invoice PDF failed" }

// Still supports multi-arg calls because of `concat`:
console.log(billingLog("info", "Payment received"));
// { ts: "...", service: "billing", level: "info", message: "Payment received" }
```

**4. Common mistakes / tricky points**

- **Forgetting `fn.length` breaks with default or rest parameters:** `(a, b = 1) => ...` has `.length === 1` (parameters after the first default aren't counted!), and `(...args) => ...` has `.length === 0`.
- **Confusing currying with partial application in interviews:** Saying "currying is fixing some arguments" is imprecise—strict currying transforms an $n$-arg function into $n$ single-arg functions; partial application fixes any subset and returns a function taking the rest.
- **Over-engineering readability:** In typical Node.js/TS backends, a single-level factory (`(config) => (req, res) => ...`) is super clear, while 5-level deep currying hurts readability and debugging.

**5. Memory hook**

"**C**urrying = **1** argument at a time (`a → b → c`); **Partial application** = pre-fill *some* arguments now, supply the rest together later."

**6. Follow-up interview question**

How would you implement an infinite currying function `sum(1)(2)(3)()` that returns `6` when called with no argument?

---

### Question 24: What are debouncing and throttling, and where do you use each?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine holding an elevator door open (**debouncing**): every time a new person walks in, the *"wait 3 seconds then close"* timer resets from zero—the doors only close once *nobody* has entered for a full 3 seconds. Now imagine a nightclub bouncer letting **at most 1 person inside every 2 seconds** (**throttling**): no matter how huge the crowd rushing the door is, guests enter at a steady, capped pace.

**2. Technical answer**

Both are **rate-limiting wrappers** implemented with closures and timers to prevent high-frequency events from overloading handlers, APIs, or CPU:

| Pattern | Execution rule | Classic Frontend Uses | Classic Backend Uses |
| :--- | :--- | :--- | :--- |
| **Debouncing** | Delays invocation until **N ms of silence** after the *last* call (timer resets on every call) | Search-as-you-type autocomplete, window resize end | Coalescing rapid config-file reloads (`fs.watch`), flushing batched analytics after a burst ends |
| **Throttling** | Guarantees execution **at most once every N ms** during continuous bursts | Scroll position, mousemove, button spam | Capping outbound webhook bursts, progress-log emission during huge file uploads |

*(Both can support **leading**—run immediately on first call—and **trailing**—run after the interval—modes.)*

**3. Code example**

```js
// 1. Debounce (trailing edge): resets timer on every call
function debounce(fn, delayMs) {
  let timerId = null;
  const debounced = function (...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => {
      timerId = null;
      fn.apply(this, args);
    }, delayMs);
  };
  debounced.cancel = () => clearTimeout(timerId);
  return debounced;
}

// 2. Throttle (leading + trailing minimal version: leading only here for clarity)
function throttle(fn, intervalMs) {
  let lastRun = 0;
  return function (...args) {
    const now = Date.now();
    if (now - lastRun >= intervalMs) {
      lastRun = now;
      fn.apply(this, args);
    }
  };
}

// Demo: bursts of 3 rapid config reload events
const reload = debounce((file) => console.log("Reloaded:", file), 100);
reload("config.json");
reload("config.json");
reload("config.json");
// Only logs ONCE ~100ms after the 3rd call: "Reloaded: config.json"

const emitProgress = throttle((pct) => console.log(`Progress: ${pct}%`), 100);
emitProgress(10); // Logs immediately: "Progress: 10%"
emitProgress(20); // Dropped (within 100ms window)
emitProgress(30); // Dropped (within 100ms window)
```

**4. Common mistakes / tricky points**

- **Using leading-only throttle when the final state matters:** If the upload hits `100%` inside the cooldown window, a leading-only throttle drops the final `100%`! Add a trailing timer if the last update must always fire.
- **Debouncing inside a loop / recreating the debounced function per request:** Each call creates a *brand-new* `timerId` closure, so nothing ever debounces! Create the debounced/throttled function **once** outside the handler.
- **Forgetting to `.cancel()` timers on shutdown or unmount:** Leaving a pending timer prevents clean process exit or fires on a destroyed resource.
- **Using `throttle` as a substitute for server-side API rate limiting:** Client-side debounce/throttle improves UX and cuts traffic, but attackers can bypass it with `curl`—always enforce rate limits server-side too!

**5. Memory hook**

"**Debounce** waits for *silence*; **throttle** enforces a *speed limit*."

**6. Follow-up interview question**

If a user types steadily every 200 ms for 10 seconds into a search box with a 300 ms debounce, how many API calls are sent? What about with a 300 ms throttle?

---

### Question 25: What are `Map` and `Set`, and when should you choose them over plain objects and arrays?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Using a plain `{}` object as a dynamic dictionary is like using a bookshelf that came with pre-printed hidden manuals (`toString`, `constructor`, `__proto__`)—you might accidentally overwrite one, and every label must be converted to text. **`Map`** is a clean, purpose-built filing cabinet that accepts *any* key (objects, numbers, functions), tracks its exact count instantly, and stays in insertion order. **`Set`** is a VIP guest list where duplicates are automatically ignored and checking *"is Ada on the list?"* happens instantly instead of reading every name from top to bottom.

**2. Technical answer**

| Feature | Plain Object (`{}`) | `Map` |
| :--- | :--- | :--- |
| **Allowed keys** | Strings & Symbols only (numbers coerce to strings) | **Any value** (objects, primitives, functions) |
| **Prototype key collision** | Vulnerable (`"toString"`, `"__proto__"`) unless `Object.create(null)` | **Immune** (no inherited keys) |
| **Size** | `Object.keys(obj).length` ($O(n)$) | `map.size` ($O(1)$) |
| **Iteration** | Not directly iterable (`Object.entries`) | Directly iterable in strict insertion order |
| **Frequent add/delete** | Slower (deoptimizes V8 hidden class!) | Optimized hash-table performance |
| **JSON serialization** | Native (`JSON.stringify`) | Not directly (`Object.fromEntries(map)`) |

| Operation | `Array` | `Set` |
| :--- | :---: | :---: |
| Membership check (`includes` / `has`) | $O(n)$ | **$O(1)$ avg** |
| Deduplication | Manual | Built-in (uses **SameValueZero**: `NaN === NaN`, `+0 === -0`) |
| Set algebra (ES2025 / Node 22+) | Manual | `.union()`, `.intersection()`, `.difference()` |

**3. Code example**

```js
// 1. Counting frequencies safely with Map (immune to "__proto__" / "constructor" keys!)
const rawEvents = ["click", "constructor", "click", "__proto__", "scroll"];
const counts = new Map();

for (const event of rawEvents) {
  counts.set(event, (counts.get(event) ?? 0) + 1);
}
console.log(counts.size);                 // 3
console.log(counts.get("constructor"));   // 1 (safe! plain object could collide!)

// 2. Object keys in Map (attach metadata without mutating the object):
const reqA = { id: 1 };
const reqB = { id: 2 };
const timings = new Map();
timings.set(reqA, 42);
timings.set(reqB, 17);
console.log(timings.get(reqA)); // 42

// 3. Fast deduplication & O(1) lookup with Set:
const blockedIps = new Set(["10.0.0.1", "10.0.0.2", "10.0.0.1"]);
console.log(blockedIps.size);            // 2
console.log(blockedIps.has("10.0.0.2")); // true — O(1)

// Deduplicating an array cleanly:
const uniqueTags = [...new Set(["node", "ts", "node", "sql"])];
console.log(uniqueTags); // ["node", "ts", "sql"]
```

**4. Common mistakes / tricky points**

- **Using bracket notation on a `Map`:** `map["foo"] = 1` sets an ordinary object property—it does **not** add an entry to the `Map` (`map.size` stays `0` and `map.get("foo")` is `undefined`)! Always use `.set()` / `.get()` / `.has()` / `.delete()`.
- **Passing objects to a `Set` expecting value deduplication:** `new Set([{ a: 1 }, { a: 1 }]).size` is `2` because two separate object literals have different references!
- **Calling `JSON.stringify(new Map([["a", 1]]))`:** Returns `"{}"`! Convert with `Object.fromEntries(map)` (or `[...set]` for Sets) before serializing.

**5. Memory hook**

"`Map` for dynamic dictionaries (any key, safe keys, `.size` in $O(1)$); `Set` for unique lists and instant `.has()` checks—never use `map[key]`!"

**6. Follow-up interview question**

Why does `Map` use **SameValueZero** equality for keys (meaning `map.get(NaN)` works), and how does that differ from `===` and `Object.is`?

---

### Question 26: How do ES6 classes and inheritance (`extends`, `super`, `#private`) work under the hood?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

ES6 `class` syntax is like a sleek modern dashboard built on top of JavaScript's classic **prototype engine**. Under the hood, methods you write inside a class live once on the shared blueprint (`ClassName.prototype`) instead of being photocopied onto every object you create. `extends` links the child blueprint directly to the parent blueprint, `super()` runs the parent's setup before you touch `this`, and `#private` fields are true locked drawers—nobody outside the class can pry them open at runtime.

**2. Technical answer**

JavaScript classes are largely **syntactic sugar over constructor functions and prototypal inheritance**, with a few real semantic upgrades:
- Body runs **strict mode** automatically.
- **Not hoisted for use** (classes live in the TDZ until evaluated).
- Must be called with `new` (calling without `new` throws a `TypeError`).
- Methods are **non-enumerable** and placed on `Class.prototype`.
- **`extends` & `super`:**
  - Sets up two prototype links: `Sub.prototype.__proto__ === Base.prototype` (for instances) and `Sub.__proto__ === Base` (for static methods!).
  - In a subclass `constructor`, you **must call `super()` before referencing `this`** (because the base constructor actually allocates/initializes `this`).
- **Private fields (`#field`, ES2022):** True **runtime-enforced** privacy (stored in internal private slots)—cannot be accessed via bracket notation, `Object.keys`, or subclasses. Trying to read `obj.#secret` outside the class is a **`SyntaxError`**.

**3. Code example**

```js
class Repository {
  #connection; // True runtime-private field

  constructor(connection) {
    this.#connection = connection;
  }

  query(sql) {
    return this.#connection.execute(sql);
  }
}

class UserRepository extends Repository {
  constructor(connection, table = "users") {
    super(connection); // MUST be called before accessing `this`!
    this.table = table;
  }

  findById(id) {
    return super.query(`SELECT * FROM ${this.table} WHERE id = ${id}`);
  }
}

const mockDb = { execute: (sql) => `RAN: ${sql}` };
const repo = new UserRepository(mockDb);
console.log(repo.findById(7)); // "RAN: SELECT * FROM users WHERE id = 7"

// Under the hood, it's still prototypes!
console.log(typeof UserRepository); // "function"
console.log(Object.getPrototypeOf(UserRepository.prototype) === Repository.prototype); // true
console.log(Object.getPrototypeOf(UserRepository) === Repository); // true (static inheritance!)
console.log(repo.hasOwnProperty("findById")); // false (lives on prototype!)
// console.log(repo.#connection); // SyntaxError: Private field '#connection' must be declared in an enclosing class
```

**4. Common mistakes / tricky points**

- **Using `this` before `super()` in a subclass constructor:** Throws `ReferenceError: Must call super constructor in derived class before accessing 'this'`.
- **Confusing TypeScript's `private` with JavaScript's `#private`:** TS `private` disappears completely at runtime (you can still access `obj["secret"]` in JS!), whereas JS `#private` is enforced by the engine itself.
- **Forgetting `#private` fields do not work with `Proxy` naively:** If a method reads `this.#x` via a `Proxy`, `this` is the Proxy (which lacks the private slot!), throwing a `TypeError` unless the method is bound to the target.

**5. Memory hook**

"`class` is prototype sugar with strict guardrails: call `super()` before `this`, methods live on `.prototype`, and `#private` locks the drawer at runtime."

**6. Follow-up interview question**

How does `this` initialization differ in a derived class constructor (`extends Base`) compared to a base class constructor, and how does `new.target` work?

---

### Question 27: What are short-circuiting, nullish coalescing (`??`), and optional chaining (`?.`), and how do they prevent subtle bugs?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine looking up a user's city inside a nested shipping form: `order.customer.address.city`. If `address` is missing, your code crashes. **Optional chaining (`?.`)** says *"check if this folder exists before opening the next one—if not, politely return `undefined`."* **Nullish coalescing (`??`)** is the careful fallback: unlike the older `||` operator (which panics and replaces valid falsy values like `0` or `""` or `false`), `??` only falls back when the value is genuinely missing (`null` or `undefined`).

**2. Technical answer**

- **Short-circuiting (`&&`, `||`, `??`):** Return one of the **actual operand values** (not necessarily a boolean!) and stop evaluating the right side as soon as the outcome is determined.
  - `a || b`: returns `a` if **truthy**, else evaluates and returns `b`.
  - `a && b`: returns `a` if **falsy**, else evaluates and returns `b`.
  - `a ?? b` (ES2020): returns `a` if **neither `null` nor `undefined`**, else evaluates and returns `b`.
- **Logical assignment operators (ES2021):** `??=`, `||=`, `&&=` assign only when the condition triggers (e.g., `cache[key] ??= compute()` avoids calling `compute()` if cached—even if the cached value is `0` or `false`!).
- **Optional chaining (`?.`, ES2020):** Safely accesses nested properties (`obj?.a?.b`), dynamic keys (`obj?.[key]`), or optional calls (`fn?.(arg)`). Short-circuits immediately to `undefined` if the left-hand side is `null` or `undefined`. Note: it evaluates the base **once**.

**3. Code example**

```js
// 1. Classic `||` bug vs `??` fix on valid falsy config values:
const config = {
  port: 0,           // OS picks an ephemeral port — VALID!
  prefix: "",        // No route prefix — VALID!
  featureOn: false,  // Explicitly disabled — VALID!
};

console.log(config.port || 3000);          // 3000  <-- BUG! Overrode valid 0!
console.log(config.port ?? 3000);          // 0     <-- CORRECT!
console.log(config.prefix || "/api");      // "/api" <-- BUG!
console.log(config.prefix ?? "/api");      // ""    <-- CORRECT!
console.log(config.featureOn ?? true);     // false <-- CORRECT!

// 2. Optional chaining for properties, brackets, and callbacks:
const payload = { user: { name: "Ada" } };
const city = payload?.user?.address?.city ?? "Unknown";
console.log(city); // "Unknown"

payload.onComplete?.("done"); // Does nothing safely (not defined)

// 3. Logical nullish assignment (`??=`):
const cache = { hits: 0 };
cache.hits ??= 10;     // Already 0 (not nullish), NOT overwritten!
cache.misses ??= 10;   // undefined, assigned 10!
console.log(cache);    // { hits: 0, misses: 10 }
```

**4. Common mistakes / tricky points**

- **Mixing `??` with `&&` or `||` without parentheses:** `a || b ?? c` is a **`SyntaxError`** by design—always add explicit parentheses `(a || b) ?? c`.
- **Overusing `?.` everywhere (hiding real bugs):** If `req.user.id` is *supposed* to exist on an authenticated route, writing `req?.user?.id` silently turns a broken auth invariant into `undefined` instead of failing loudly.
- **Forgetting `?.` only checks `null` and `undefined`:** If `obj.cb` is `"not-a-function"` (a string), `obj.cb?.()` still throws `TypeError: obj.cb is not a function`!

**5. Memory hook**

"`||` fears all 8 falsy values; `??` only fears `null` and `undefined`; `?.` stops safely instead of crashing on `null`/`undefined`."

**6. Follow-up interview question**

What is the output of `0 ?? console.log("ran")` vs `null ?? console.log("ran")`, and why is short-circuit evaluation important for performance?

---

### Question 28: What are iterables, iterators, and generator functions (`function*`), and why are they useful for lazy data processing?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Reading a 10-million-row file into an array is like dumping an entire warehouse into your living room before looking for one box. A **generator** is like a warehouse worker who brings you **one box at a time** only when you shout *"next!"*—pausing right where they stood in the aisle until you ask again. That lazy, pull-based contract works across `for...of`, spread (`...`), and destructuring.

**2. Technical answer**

- **Iterator protocol:** Any object with a `.next()` method returning `{ value, done }`.
- **Iterable protocol:** Any object implementing `[Symbol.iterator]()` that returns an iterator. Built-in iterables include `Array`, `String`, `Map`, `Set`, and TypedArrays (**not** plain `{}` objects!).
- **Generator function (`function*`):** Calling it does *not* run its body—it returns a **Generator object** (which is both an iterator and an iterable). Each `.next()` call executes until the next `yield`, pauses, preserves its local execution state, and returns `{ value, done: false }`.
- **Async generators (`async function*` + `for await...of`):** Combine lazy iteration with Promises—used heavily in Node.js for consuming Streams, paginated APIs, and database cursors without exhausting RAM!

**3. Code example**

```js
// Practical backend pattern: lazy paginated fetching (never holds all pages in RAM)
async function* fetchAllPages(fetchPage) {
  let cursor = null;
  do {
    const { items, nextCursor } = await fetchPage(cursor);
    for (const item of items) {
      yield item; // Pauses here until consumer asks for the next item!
    }
    cursor = nextCursor;
  } while (cursor);
}

// Simulated paginated API (3 pages)
const pages = {
  null: { items: [{ id: 1 }, { id: 2 }], nextCursor: "p2" },
  p2: { items: [{ id: 3 }, { id: 4 }], nextCursor: "p3" },
  p3: { items: [{ id: 5 }], nextCursor: null },
};

async function findFirstOverTwo() {
  const api = async (c) => {
    console.log("fetching page:", c);
    return pages[String(c)];
  };

  for await (const user of fetchAllPages(api)) {
    if (user.id > 2) {
      console.log("Found:", user);
      break; // Stops early! Page "p3" is NEVER fetched!
    }
  }
}

findFirstOverTwo();
// Output:
// fetching page: null
// fetching page: p2
// Found: { id: 3 }
```

Look how clean that is: breaking out of `for await...of` early prevents ever calling page `"p3"`, saving both network requests and memory.

**4. Common mistakes / tricky points**

- **Trying to use `for...of` on a plain object `{}`:** Throws `TypeError: obj is not iterable`. Use `for (const [k, v] of Object.entries(obj))`.
- **Re-iterating an exhausted generator:** A generator is single-use! Once `done: true`, calling `.next()` again keeps returning `{ value: undefined, done: true }`.
- **Thinking `yield` works inside a nested regular callback:** `arr.forEach(x => yield x)` is a **`SyntaxError`**—use `for...of` or `yield*`.
- **Note on Node.js Streams:** Readable streams implement `[Symbol.asyncIterator]`, so `for await (const chunk of stream)` works out of the box in Node.js!

**5. Memory hook**

"Iterators say `.next()` → `{ value, done }`; generators pause at `yield`—pull one item at a time so you never blow up RAM."

**6. Follow-up interview question**

In ES2025 / Node.js 22, how do native **Iterator Helpers** (like `iter.filter(...).take(5).toArray()`) compare to chaining array methods on large datasets?

### JavaScript Advanced (Q29–Q40)

---

### Question 29: How do prototypes, the prototype chain, and prototypal inheritance actually work?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Imagine asking your desk mate for a stapler. If they don't have one, they ask their team lead. If the team lead doesn't have one, they ask the office manager. If even the office manager doesn't have one, the answer is *"no stapler exists"* (`undefined`). That delegation chain is JavaScript's **prototype chain**. Objects don't copy methods from a class template; instead, every object keeps a hidden link (`[[Prototype]]`) pointing to a fallback object where shared methods live.

**2. Technical answer**

Every JavaScript object has an internal slot **`[[Prototype]]`** pointing to either another object or `null` (which terminates the chain, e.g., `Object.prototype`'s prototype is `null`).

**Property lookup (reads):**
- When you read `obj.foo`, the engine checks `obj`'s **own** properties first.
- If missing, it follows `[[Prototype]]` up the chain until it finds `foo` or hits `null` (returning `undefined`).

**Property writes (shadowing):**
- Writing `obj.foo = bar` normally creates or updates an **own** property on `obj`—it does *not* overwrite the property on the prototype! (Exceptions: if the prototype defines `foo` as non-writable or has a setter.)

**Key distinction interviewers love:**
- **`Object.getPrototypeOf(obj)`** (preferred standard; legacy getter/setter `__proto__`) → the **actual prototype link** of an instance `obj`.
- **`Fn.prototype`** → a normal property on constructor functions/classes that becomes the **`[[Prototype]]`** of objects created via `new Fn()`.

**3. Code example**

```js
// Prototype chain with Object.create() (pure prototypal inheritance):
const baseLogger = {
  format(level, msg) {
    return `[${this.name}] ${level}: ${msg}`;
  },
};

const apiLogger = Object.create(baseLogger);
apiLogger.name = "api-gateway";

console.log(apiLogger.format("INFO", "up")); // "[api-gateway] INFO: up"
console.log(Object.getPrototypeOf(apiLogger) === baseLogger); // true
console.log(Object.hasOwn(apiLogger, "name"));   // true  (own property)
console.log(Object.hasOwn(apiLogger, "format")); // false (inherited!)

// Prototype-less dictionary (immune to prototype pollution/collisions):
const safeDict = Object.create(null);
console.log(Object.getPrototypeOf(safeDict)); // null
console.log(safeDict.toString);               // undefined

// Checking `Fn.prototype` vs `[[Prototype]]`:
function Token(val) { this.val = val; }
const t = new Token("abc");
console.log(Object.getPrototypeOf(t) === Token.prototype);     // true
console.log(Object.getPrototypeOf(Token) === Function.prototype); // true
console.log(Object.getPrototypeOf(Object.prototype));          // null
```

**4. Common mistakes / tricky points**

- **Confusing `obj.__proto__` with `Fn.prototype`:** `obj.__proto__` is the instance's link up the chain; `Fn.prototype` is the object assigned as the link for future `new Fn()` instances.
- **Mutating built-in prototypes (`Array.prototype.myFn = ...`):** Pollutes every array in the entire process (including third-party libraries), risks naming collisions with future ECMAScript features (famous SmooshGate/MooTools bug), and can deoptimize engines.
- **Using `Object.setPrototypeOf()` on hot objects:** Mutating an object's prototype at runtime destroys V8's inline caches and hidden class optimizations. Prefer `Object.create(proto)` at creation time.
- **Thinking `in` only checks own properties:** `"toString" in {}` is `true`! Use `Object.hasOwn(obj, key)` to check own properties only.

**5. Memory hook**

"`Fn.prototype` is the *blueprint*; `Object.getPrototypeOf(obj)` is the *link* upward—reads walk up the chain, writes shadow on the instance."

**6. Follow-up interview question**

What exact four steps does JavaScript execute when you call `new Constructor(arg1, arg2)`—and what happens if `Constructor` explicitly returns a non-primitive object vs a primitive?

---

### Question 30: How do `WeakMap` and `WeakSet` differ from `Map` and `Set`, and how do they prevent memory leaks?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Imagine attaching a sticky note to a guest's coat. With a normal **`Map`**, you keep a master ledger listing every guest who ever visited—even after they leave the building, your ledger keeps their coat locked inside the closet forever (a **memory leak**). With a **`WeakMap`**, the note is clipped *directly onto the coat with dissolving string*: the moment the guest leaves and nobody else is holding onto their coat, the garbage collector throws away both the coat **and** the sticky note automatically.

**2. Technical answer**

| Feature | `Map` / `Set` | `WeakMap` / `WeakSet` |
| :--- | :--- | :--- |
| **Allowed keys / values** | Any value (primitives or objects) | **Objects** (and non-registered Symbols in ES2023+/Node 20+) only |
| **GC behavior** | **Strong** reference — prevents garbage collection | **Weak** reference — allows GC once no other references exist |
| **Iterable / `.size` / `.clear()`** | Yes | **No** (would expose nondeterministic GC timing!) |
| **Common use cases** | General dictionaries, caches with explicit eviction, deduplication | Per-object metadata, private instance state, memoization caches keyed by object, visited-object sets for circular graph traversal |

**Why they are not iterable:** Because garbage collection runs asynchronously and unpredictably, letting code iterate keys or read `.size` would leak GC timing details and produce flaky behavior.

**3. Code example**

```js
// Practical backend pattern: attaching computed metadata or auth state to a request
// or domain object WITHOUT mutating it and WITHOUT leaking memory!
const requestMetadata = new WeakMap();

function tagRequest(req, traceId) {
  requestMetadata.set(req, { traceId, startedAt: performance.now() });
}

function getDuration(req) {
  const meta = requestMetadata.get(req);
  return meta ? performance.now() - meta.startedAt : null;
}

let req = { url: "/orders" };
tagRequest(req, "tr_991");
console.log("Duration tracked:", getDuration(req) !== null); // true

// Once `req` goes out of scope (or is set to null), the entry becomes eligible
// for garbage collection automatically — zero manual `.delete()` needed!
req = null;

// WeakSet example: tracking seen objects without leaking them
const validatedPayloads = new WeakSet();
function validateOnce(payload) {
  if (validatedPayloads.has(payload)) return true;
  // ...run expensive validation...
  validatedPayloads.add(payload);
  return true;
}
```

**4. Common mistakes / tricky points**

- **Passing a string/number key to `WeakMap`:** `wm.set("user_1", data)` throws `TypeError: Invalid value used as weak map key`! Primitives cannot be weakly referenced because they aren't garbage-collected by object identity.
- **Expecting `WeakMap` to act as a bounded LRU cache for HTTP responses:** If you store entries keyed by an object you *also* keep in a global array/map, the object never becomes unreachable—so it still leaks! Use an explicit LRU cache (with TTL/max-size) for string-keyed caching.
- **Holding a reference to the key *inside* the WeakMap value isn't safe if it forms an external strong ref:** Actually modern ephemeron GC handles `key -> value` cycles where `value` references `key` *inside* the WeakMap, as long as nothing outside holds a strong reference to `key`.

**5. Memory hook**

"`WeakMap`/`WeakSet`: **objects-only keys**, **no `.size` or loops**, **auto-cleaned by GC** when the key dies."

**6. Follow-up interview question**

In modern JavaScript, how do `WeakRef` and `FinalizationRegistry` differ from `WeakMap`, and why should backend engineers be cautious before relying on `FinalizationRegistry` to close DB connections or file handles?

---

### Question 31: How does V8 manage memory and garbage collection (heap spaces, reachability, mark-and-sweep, generational GC)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Imagine a busy kitchen with two trash systems. On the main counter (**New Space / Young Generation**), small scraps like vegetable peels pile up fast—most of them are thrown away seconds later (**the generational hypothesis**: *"most objects die young"*). So a quick helper sweeps the counter constantly, copying the few items still in use onto a clean tray and dumping everything else at once (**Scavenge / Minor GC**). Items that survive several cleanups get moved to the permanent pantry (**Old Space / Old Generation**), which is huge and only deep-cleaned occasionally (**Major GC: Mark-Sweep-Compact**) so the kitchen rarely pauses.

**2. Technical answer**

V8 divides memory roughly into:
- **Stack:** Fixed-size call frames, primitive slots, and pointers to heap objects.
- **Heap (managed by GC):**
  - **New Space (Young Generation / Semi-spaces: From-space & To-space):** Stores newly allocated short-lived objects (e.g., request objects, temp arrays). Collected via **Scavenge (Minor GC)** using Cheney's copying algorithm—fast, O(live objects), runs frequently.
  - **Old Space (Old Generation):** Objects that survive ~2 scavenges are promoted here. Collected via **Major GC (Mark-Sweep-Compact)**—tracks reachability from **GC roots** (global object, active call stack frames, handles), sweeps dead objects, and compacts memory to fight fragmentation.
  - **Large Object Space / Code Space / Map Space:** Specialized regions (objects above a threshold bypass copying).
- **Modern V8 optimizations (Orinoco):** To avoid long "stop-the-world" freezes that stall Node.js requests, V8 performs **incremental marking**, **concurrent marking** (on background helper threads), and **parallel sweeping/compacting**.
- **Core rule — Reachability (NOT reference counting!):** An object is kept alive iff it is reachable from a GC root. That's why **circular references** between unreachable objects (`a.b = b; b.a = a;`) are *no problem* for V8's tracing GC!

**3. Code example**

```js
// Inspecting V8 memory usage & proving circular refs are collectable:
function createCycle() {
  const a = {};
  const b = {};
  a.ref = b;
  b.ref = a;
  // Once `createCycle()` returns, neither `a` nor `b` is reachable from GC roots!
  // V8's mark-and-sweep collects BOTH despite their circular references.
}

for (let i = 0; i < 10_000; i++) createCycle();

const mem = process.memoryUsage();
console.log({
  rssMB: (mem.rss / 1024 / 1024).toFixed(1),
  heapTotalMB: (mem.heapTotal / 1024 / 1024).toFixed(1),
  heapUsedMB: (mem.heapUsed / 1024 / 1024).toFixed(1),
  externalMB: (mem.external / 1024 / 1024).toFixed(1), // e.g. C++ objects / Buffers
});
```

Notice `process.memoryUsage()` distinguishes **JS heap** (`heapUsed`) from **`external`** (off-heap memory such as Node `Buffer`s / `ArrayBuffer`s) and **`rss`** (total Resident Set Size allocated by the OS).

**4. Common mistakes / tricky points**

- **Saying "JavaScript uses reference counting GC":** False—pure reference counting breaks on circular references. V8 uses **tracing, generational garbage collection** based on reachability.
- **Ignoring allocation rate ("GC churn"):** Even without a leak, creating millions of throwaway objects/strings per second forces frequent Minor/Major GC cycles, spiking p99 latency and CPU!
- **Assuming `delete obj.prop` frees memory immediately:** `delete` removes the key (and can deoptimize the object's hidden class); memory is reclaimed *only* during a future GC cycle if nothing else references the value.

**5. Memory hook**

"Most objects die young: fast **Scavenge** clears the New Space; **Mark-Sweep-Compact** cleans the Old Space—**reachability** rules, not reference counts."

**6. Follow-up interview question**

What is the difference between `heapUsed` growing continuously vs `external` (or `arrayBuffers`) growing continuously in `process.memoryUsage()`, and what kind of bug does each point to?

---

### Question 32: What are the most common JavaScript memory leaks in long-running applications, and how do you avoid them?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

A memory leak in a garbage-collected language isn't *"I forgot to call `free()`"*—it's *"I accidentally left a wire connected from the wall outlet (a GC root) to garbage I meant to throw away."* Because that wire still connects it, the garbage collector politely assumes you still need it and refuses to clean it up, until your container crashes with **OOM (Out of Memory)**.

**2. Technical answer**

The **6 most common JS/Node.js memory leak sources**:
1. **Unbounded in-memory caches/arrays/Maps:** Storing session data, user lookups, or logs in a module-level `Map` or `array` with no **max size (LRU)** or **TTL eviction**.
2. **Forgotten timers (`setInterval`, long `setTimeout`):** Active timers are GC roots—their closures keep every referenced object alive until `clearInterval`/`clearTimeout` is called.
3. **Unremoved event listeners:** Repeatedly calling `emitter.on("data", handler)` per request without `.off()` or `.once()` pins every closure (and often `req`/`res` objects!).
4. **Closures capturing large outer scopes:** Returning a small callback from a function that also held a huge buffer/array in a shared lexical context.
5. **Accidental globals:** Assigning variables without `const`/`let` in sloppy mode or attaching per-request data to `globalThis` / `process`.
6. **Detached DOM nodes (browsers) / unclosed resources & streams (Node.js):** Holding references to DOM elements removed from the document, or open sockets/DB cursors/streams that never emit `close`/`end`.

**3. Code example**

```js
// LEAK: Unbounded cache grows forever on every unique request key!
// const badCache = new Map();
// function cacheUser(id, profile) { badCache.set(id, profile); }

// FIX: Bounded LRU cache using Map's insertion-order guarantee!
class LRUCache {
  #maxSize;
  #map = new Map();

  constructor(maxSize = 1000) {
    this.#maxSize = maxSize;
  }

  get(key) {
    if (!this.#map.has(key)) return undefined;
    const value = this.#map.get(key);
    // Refresh recency: delete and re-insert at the end
    this.#map.delete(key);
    this.#map.set(key, value);
    return value;
  }

  set(key, value) {
    if (this.#map.has(key)) this.#map.delete(key);
    this.#map.set(key, value);
    if (this.#map.size > this.#maxSize) {
      const oldestKey = this.#map.keys().next().value; // First key = LRU!
      this.#map.delete(oldestKey);
    }
  }
}

const userCache = new LRUCache(2);
userCache.set("u1", { name: "A" });
userCache.set("u2", { name: "B" });
userCache.get("u1"); // Marks u1 as recently used!
userCache.set("u3", { name: "C" }); // Evicts u2 (oldest!)
console.log(userCache.get("u2"), userCache.get("u1")); // undefined { name: "A" }
```

*(Note: in production, prefer battle-tested libraries like `lru-cache` with TTL + byte-size limits—or Redis for shared multi-instance caches!)*

**4. Common mistakes / tricky points**

- **Calling `console.log(hugeObj)` in some environments or keeping debug arrays:** Even "temporary" debug arrays pushed per request leak rapidly under load.
- **Forgetting to remove `AbortSignal` listeners:** Attaching `signal.addEventListener("abort", fn)` to a *long-lived* parent `AbortSignal` leaks `fn` unless you pass `{ once: true }` or clean it up with `removeEventListener`.
- **Mistaking rising `rss` during warmup for a leak:** V8 eagerly keeps freed pages briefly to avoid OS thrashing; a real leak shows a **monotonically rising baseline *after* forced/natural Major GCs** (sawtooth pattern trending upward).

**5. Memory hook**

"GC leaks = accidental live wires: **unbounded caches**, **dangling timers**, **forgotten listeners**, **fat closures**, **accidental globals**."

**6. Follow-up interview question**

How does `MaxListenersExceededWarning` (default: 10 listeners) in Node.js `EventEmitter` help catch memory leaks—and why is blindly calling `emitter.setMaxListeners(0)` usually a bad idea?

---

### Question 33: How do JavaScript closures interact with loops, variable capture, and memory retention?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Imagine three photo frames being filled in a loop. With **`var`**, there is only **one shared whiteboard** outside the loop—every callback takes a photo of *that same whiteboard*, so by the time they look at the photo later, the loop has already written `3` on it! With **`let`**, the engine hands each loop iteration its own **fresh sticky note**, so callbacks see `0`, `1`, `2`. And when it comes to **memory**, if one closure lives forever while another sibling closure touches a giant photo album, V8 historically may bundle shared scope variables into one context object—keeping the giant album alive too!

**2. Technical answer**

**Part A — Loop variable capture:**
- `for (var i = 0; i < 3; i++)`: `i` is **function-scoped** (one single binding shared by all iterations). By the time async callbacks run, `i === 3`.
- `for (let i = 0; i < 3; i++)`: The ECMAScript spec explicitly creates a **per-iteration lexical environment**, copying the previous iteration's value so each closure captures its own independent `i` (`0`, `1`, `2`).
- Classic pre-ES6 fixes: IIFE `(function (j) { ... })(i)` or `arr.forEach` / `.bind()`.

**Part B — Shared Closure Context Trap (V8 internals):**
- In V8, if an outer function has multiple inner closures, V8 optimizes by placing **variables captured by *any* inner closure** into a single shared **`Context` object** allocated on the heap!
- Consequence: If `closureA` (long-lived) references nothing big, while `closureB` (short-lived) references `hugeBuffer`, **`closureA` can keep `hugeBuffer` pinned in memory** if `hugeBuffer` ended up in the shared Context!

**3. Code example**

```js
// 1. Classic output prediction: var vs let vs IIFE
const fnsVar = [];
for (var i = 0; i < 3; i++) {
  fnsVar.push(() => i);
}
console.log("var:", fnsVar.map((fn) => fn())); // var: [3, 3, 3]

const fnsLet = [];
for (let j = 0; j < 3; j++) {
  fnsLet.push(() => j);
}
console.log("let:", fnsLet.map((fn) => fn())); // let: [0, 1, 2]

// 2. Subtle closure-mutation surprise (shared `let` OUTSIDE loop):
let shared;
const fnsShared = [];
for (shared = 0; shared < 3; shared++) {
  fnsShared.push(() => shared);
}
console.log("shared let:", fnsShared.map((fn) => fn())); // [3, 3, 3] !!

// 3. Shared Context retention pitfall (classic Meteor.js / V8 leak pattern):
let retained = null;
function runStep() {
  const previous = retained;
  function unused() {
    if (previous) console.log("touches previous"); // Captures `previous` in Context!
  }
  retained = {
    bigData: new Array(100_000).fill("x"),
    noop() {}, // Shares the SAME outer Context holding `previous`!
  };
}
// Calling `runStep()` repeatedly creates a linked list of `bigData` arrays
// kept alive by `noop` -> Context -> `previous` -> `bigData`!
// Fix: set `previous = null` or avoid referencing it in unused closures.
```

**4. Common mistakes / tricky points**

- **Assuming `let` *always* fixes loop capture:** Look at Example #2! Declaring `let shared;` *before* the `for` header creates **one** binding outside the loop—producing `[3, 3, 3]` just like `var`!
- **Underestimating the V8 shared-context leak:** It's famous precisely because it's invisible in code review (`noop` never even mentions `previous`!). When returning long-lived closures/methods from functions that also touch large buffers, null out references or isolate the helper in a separate scope.

**5. Memory hook**

"`for (let i...)` gives each lap its own *ticket*; declaring outside shares one whiteboard—and sibling closures can share one V8 *Context* backpack."

**6. Follow-up interview question**

How can you rewrite `for (var i = 0; i < 3; i++) { setTimeout(() => console.log(i), 0); }` *without* using `let` so that it prints `0`, `1`, `2` (give at least two ways)?

---

### Question 34: How do Property Descriptors (`writable`, `enumerable`, `configurable`), `Object.freeze`, and `Object.seal` work?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Every property on a JavaScript object comes with an invisible sticky label of rules:
- `writable`: Can I erase and rewrite its value?
- `enumerable`: Does it show up on roll call (`for...in`, `Object.keys`, `JSON.stringify`)?
- `configurable`: Can I delete it or change the rules on this label later?

`Object.seal()` is like laminating the folder so nobody can add or remove pages, though you can still write on existing blank lines. `Object.freeze()` goes one step further—it also locks every existing value against rewriting (though only on the top layer, *shallowly*).

**2. Technical answer**

There are two kinds of property descriptors:
- **Data descriptor:** `{ value, writable, enumerable, configurable }`
- **Accessor descriptor:** `{ get, set, enumerable, configurable }` (cannot combine `get`/`set` with `value`/`writable`).

Note: `Object.defineProperty(obj, "k", { value: 1 })` defaults `writable`, `enumerable`, and `configurable` to **`false`** (unlike normal assignment `obj.k = 1`, which defaults all three to **`true`**!).

| Operation | Add new prop | Delete existing prop | Edit existing value | Change descriptor flags |
| :--- | :---: | :---: | :---: | :---: |
| Normal object | Yes | Yes | Yes | Yes |
| `Object.preventExtensions(obj)` | **No** | Yes | Yes | Yes |
| `Object.seal(obj)` | **No** | **No** | Yes (if writable) | **No** (`configurable: false`) |
| `Object.freeze(obj)` | **No** | **No** | **No** (`writable: false`) | **No** (`configurable: false`) |

All three are **shallow**—nested objects inside a frozen object remain mutable unless recursively frozen!

**3. Code example**

```js
const config = { apiUrl: "https://api.example.com", nested: { retries: 3 } };

// 1. Define a hidden, read-only property
Object.defineProperty(config, "internalSecret", {
  value: "s3cr3t",
  writable: false,
  enumerable: false,     // Hidden from Object.keys / JSON.stringify / spread!
  configurable: false,
});

console.log(Object.keys(config));   // ["apiUrl", "nested"]
console.log(JSON.stringify(config)); // '{"apiUrl":"https://api.example.com","nested":{"retries":3}}'
console.log(config.internalSecret);  // "s3cr3t"

// 2. Shallow freeze trap:
Object.freeze(config);
config.apiUrl = "https://evil.com"; // Fails silently in sloppy mode; throws TypeError in strict mode!
config.nested.retries = 999;        // SUCCEEDS! Freeze is shallow!
console.log(config.nested.retries); // 999

// 3. Deep freeze helper (handles cycles in real code with a WeakSet):
function deepFreeze(obj) {
  if (obj === null || typeof obj !== "object") return obj;
  Object.freeze(obj);
  for (const val of Object.values(obj)) {
    if (val && typeof val === "object" && !Object.isFrozen(val)) deepFreeze(val);
  }
  return obj;
}
```

**4. Common mistakes / tricky points**

- **Assuming `Object.freeze()` throws everywhere:** In strict mode (ESM/classes), mutating a frozen object throws a `TypeError`. In sloppy mode, it **fails silently**!
- **Forgetting `Object.freeze()` is shallow:** Top-level keys are locked, nested objects/arrays inside them are still freely mutable!
- **Forgetting `defineProperty` defaults are `false`:** If you define a property without specifying `enumerable: true`, it disappears from `Object.keys()`, `{ ...obj }`, and `JSON.stringify()`.

**5. Memory hook**

"`preventExtensions` blocks *adding*; `seal` blocks *adding & deleting*; `freeze` blocks *adding, deleting, & editing* (all shallowly)."

**6. Follow-up interview question**

How do `const` and `Object.freeze()` differ, and why would a frozen object still fail to protect a `Map` or `Date` stored inside it?

---

### Question 35: What are `Symbol`s and well-known symbols (like `Symbol.iterator`, `Symbol.toPrimitive`), and when are they useful?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

String property names on an object are like writing your name in pencil—someone else's library might pick the exact same label (`"id"` or `"meta"`) and accidentally overwrite yours. A **`Symbol`** is like a **guaranteed-unique holographic sticker** minted on the spot: even if two stickers share the same description text (`Symbol("id")`), they are *never* equal to each other. **Well-known symbols** are special standardized stickers that JavaScript itself looks for to hook into language syntax—like telling `for...of` how to loop over your custom object (`Symbol.iterator`).

**2. Technical answer**

`Symbol` (ES6) is a **primitive** type whose value is guaranteed unique and immutable.
- `Symbol("desc") === Symbol("desc")` is always **`false`**.
- **Global symbol registry:** `Symbol.for("app.key")` returns the same symbol across realms/modules for a given key; `Symbol.keyFor(sym)` retrieves the key name.
- Symbol-keyed properties are **invisible** to `for...in`, `Object.keys()`, `Object.getOwnPropertyNames()`, and `JSON.stringify()`—use `Object.getOwnPropertySymbols(obj)` or `Reflect.ownKeys(obj)` to inspect them. (Note: Symbols are *collision-free*, **not** cryptographically secret!)

**Important Well-Known Symbols:**
- `Symbol.iterator` — makes an object work with `for...of`, `[...obj]`, destructuring.
- `Symbol.asyncIterator` — enables `for await...of` (used by Node.js Streams!).
- `Symbol.toPrimitive` — customizes conversion to string/number/default during coercion.
- `Symbol.toStringTag` — customizes `Object.prototype.toString.call(obj)` (e.g., `"[object CustomRange]"`).
- `Symbol.hasInstance` — customizes `instanceof` behavior.

**3. Code example**

```js
// 1. Uniqueness & collision-free metadata
const TRACE_ID = Symbol("traceId");
const obj = { id: 1, [TRACE_ID]: "tr_abc" };
console.log(Symbol("traceId") === TRACE_ID); // false
console.log(Object.keys(obj));               // ["id"] (TRACE_ID skipped)
console.log(obj[TRACE_ID]);                  // "tr_abc"

// 2. Well-known Symbol: making a custom Range iterable with `for...of` & spread!
class Range {
  constructor(start, end) {
    this.start = start;
    this.end = end;
  }

  *[Symbol.iterator]() {
    for (let i = this.start; i <= this.end; i++) yield i;
  }

  [Symbol.toPrimitive](hint) {
    if (hint === "number") return this.end - this.start + 1;
    return `Range(${this.start}..${this.end})`;
  }
}

const r = new Range(1, 4);
console.log([...r]);    // [1, 2, 3, 4]
console.log(`${r}`);    // "Range(1..4)"
console.log(Number(r)); // 4
```

**4. Common mistakes / tricky points**

- **Treating `Symbol` properties as "private security secrets":** Anyone can call `Object.getOwnPropertySymbols(obj)` or `Reflect.ownKeys(obj)` and read them! Use `#private` fields for true runtime encapsulation.
- **Calling `new Symbol()`:** Throws `TypeError: Symbol is not a constructor`—always call `Symbol()` without `new`.
- **Implicit string concatenation:** `` `id: ${Symbol("x")}` `` throws `TypeError: Cannot convert a Symbol value to a string`! Use `sym.description` or `String(sym)`.

**5. Memory hook**

"Symbols prevent *name collisions*, not *snooping*—and well-known symbols (`Symbol.iterator`, `Symbol.toPrimitive`) plug your objects straight into JS syntax."

**6. Follow-up interview question**

In Node.js, how does `util.inspect.custom` (a well-known Node symbol) improve debugging and security when logging domain objects that hold secrets like API keys?

---

### Question 36: How do `Proxy` and `Reflect` work, and what practical problems do they solve?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

A **`Proxy`** is like a **smart concierge** standing in front of an office. Every time someone tries to read a property (`get`), write a property (`set`), check a key (`has`), or call a function (`apply`), they must go through the concierge first—who can validate, log, rate-limit, block, or compute the response on the fly. **`Reflect`** is the concierge's official manual providing clean, default ways to forward each request straight to the real office while keeping `this` and edge cases correct.

**2. Technical answer**

- **`new Proxy(target, handler)`:** Wraps `target` and intercepts fundamental object operations through **traps** (`get`, `set`, `has`, `deleteProperty`, `ownKeys`, `apply`, `construct`, etc.).
- **`Reflect`:** A built-in namespace containing static methods matching every Proxy trap **1-to-1** (`Reflect.get`, `Reflect.set`, etc.). Why use `Reflect` inside traps instead of `target[prop]`?
  1. Preserves **`receiver`** so inherited getters/setters receive the right `this` (`proxy`, not `target`).
  2. Returns **booleans** (`true`/`false`) for mutating operations (`Reflect.set`, `Reflect.defineProperty`) matching the trap contract!
- **Real-world uses:** Reactive state systems (Vue 3, MobX), strict config objects (throwing on typos like `config.PORTT`), lazy ORM/query builders, mocking/spying in test frameworks, validation schemas, access-control wrappers.

**3. Code example**

```js
// Practical backend pattern: strict environment config that fails fast on typos
// and blocks accidental mutation at runtime!
function createStrictConfig(raw) {
  return new Proxy(Object.freeze({ ...raw }), {
    get(target, prop, receiver) {
      if (typeof prop === "string" && !Object.hasOwn(target, prop)) {
        // Avoid tripping on Promise/util.inspect checks like `then`
        if (prop === "then" || prop === "toJSON") return undefined;
        throw new Error(`Unknown config key: "${prop}"`);
      }
      return Reflect.get(target, prop, receiver);
    },
    set(_target, prop) {
      throw new TypeError(`Cannot mutate read-only config key "${String(prop)}"`);
    },
  });
}

const config = createStrictConfig({ PORT: 3000, NODE_ENV: "production" });
console.log(config.PORT); // 3000
try {
  console.log(config.PORRT); // typo caught immediately!
} catch (e) {
  console.log("Caught typo:", e.message); // Caught typo: Unknown config key: "PORRT"
}
```

**4. Common mistakes / tricky points**

- **Forgetting `set` trap must return `true`:** Returning `false` or `undefined` from a `set` trap throws a `TypeError` in strict mode! Always return `Reflect.set(target, prop, value, receiver)`.
- **Performance overhead on hot paths:** Proxies bypass several V8 inline-cache optimizations—never wrap giant arrays or hot inner-loop objects in a Proxy unless measured and justified.
- **Built-in internal slot failures (`Date`, `Map`, `Set`, `#private`):** Methods like `proxyOfMap.get("k")` fail with `TypeError: Method Map.prototype.get called on incompatible receiver` because `this` is the Proxy, not the real `Map`! Forward bound functions (`value.bind(target)`) if wrapping them.
- **Accidental "thenable" trap:** Returning a non-undefined value for `prop === "then"` makes `async`/`await` treat your Proxy as a Promise and hang!

**5. Memory hook**

"**Proxy** intercepts the door with traps; **Reflect** cleanly forwards the call with the right `receiver` and boolean return."

**6. Follow-up interview question**

If you wrap a `Map` instance in a `Proxy` for logging every `.get()`/`.set()`, why does `Reflect.get(target, prop, receiver)` crash when calling `proxiedMap.get("a")`, and how do you fix it in one line?

---

### Question 37: What are common JavaScript performance issues (hidden classes/shapes, megamorphic calls, GC churn, algorithmic mistakes, blocking loops)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Modern V8 is like a pit crew that memorizes the exact bolt layout of every race car model (**hidden classes / shapes**). If every `User` object arrives with `{ id, name, email }` in that exact order, the crew swaps tires blindly at lightning speed (**monomorphic inline cache**). If every object arrives with properties in random orders, or properties get added/deleted later, the crew loses its shortcut sheet and has to inspect every car from scratch (**megamorphic / dictionary mode**). Still—before tuning pit-crew microseconds, always check if your code is driving in circles ($O(n^2)$ loops or blocking the whole track with synchronous work)!

**2. Technical answer**

Ranked roughly from **biggest real-world impact** to **engine-level optimizations**:

1. **Algorithmic complexity ($O(n^2)$ traps):** Nested `arr.find()` / `arr.includes()` inside loops, or spreading arrays/objects inside `reduce()` (`{ ...acc, [k]: v }`). Fix with `Map`/`Set` ($O(1)$ lookups) and in-place accumulator mutation.
2. **Blocking the event loop:** Huge `JSON.parse`/`JSON.stringify`, catastrophic backtracking regexes (**ReDoS**), synchronous `fs.*Sync`, or CPU-heavy loops.
3. **Excessive allocations / GC churn:** Creating millions of temporary objects, closures, or intermediate arrays (e.g., chaining `.map().map().filter().reduce()` over huge datasets) drives up pause time and CPU.
4. **Hidden class (Map/Shape) instability in V8:** Adding properties dynamically in different orders, adding properties after construction, or using `delete obj.prop` (switches object into slow dictionary mode; prefer `obj.prop = undefined` or `Map` for dynamic keys!).
5. **Polymorphic / megamorphic call sites:** A hot helper function called with 5+ different object shapes busts V8's Inline Cache (IC).
6. **Dense vs holey/mixed arrays:** Mixing floats and objects or creating sparse holes (`arr[1000] = 1`) forces V8 out of fast `PACKED_SMI_ELEMENTS` representation.

**3. Code example**

```js
// 1. BAD: O(n * m) lookup! For 10,000 orders x 10,000 users = 100,000,000 ops
function enrichOrdersSlow(orders, users) {
  return orders.map((order) => ({
    ...order,
    userName: users.find((u) => u.id === order.userId)?.name ?? "Unknown",
  }));
}

// 2. GOOD: O(n + m) with Map lookup! ~1000x faster on large lists
function enrichOrdersFast(orders, users) {
  const userById = new Map();
  for (const u of users) userById.set(u.id, u.name);

  return orders.map((order) => ({
    ...order,
    userName: userById.get(order.userId) ?? "Unknown",
  }));
}

// 3. Hidden-class consistency: always initialize ALL fields in the same order
class OrderRecord {
  constructor(id, total, coupon = null) { // `null` instead of conditionally adding `this.coupon`
    this.id = id;
    this.total = total;
    this.coupon = coupon;
  }
}

console.log(
  enrichOrdersFast(
    [{ id: 1, userId: "u2", total: 50 }],
    [{ id: "u1", name: "Ada" }, { id: "u2", name: "Grace" }]
  )
);
// [{ id: 1, userId: "u2", total: 50, userName: "Grace" }]
```

**4. Common mistakes / tricky points**

- **Micro-optimizing before profiling:** Replacing readable `.map()` with hand-rolled loops before measuring flamegraphs wastes time while ignoring a 200 ms unindexed DB query or an $O(n^2)$ `.find()` inside a loop.
- **Using `delete` to clean dynamic keys on plain objects:** Turns V8 fast-property objects into slow hash-table mode; use `Map` for dynamic add/delete workloads.
- **Ignoring ReDoS:** A single nested quantifier regex like `/^(a+)+$/` can lock a Node.js event loop for minutes on a 35-character malicious input!

**5. Memory hook**

"Fix **Big-O and blocking** first, **GC churn** second, and keep V8 **shapes consistent** (same property order, avoid `delete`)."

**6. Follow-up interview question**

How would you profile a CPU-bound bottleneck in a live Node.js service (e.g., using `--prof`, Chrome DevTools Inspector, `clinic.js`, or `node:perf_hooks`) before deciding what to optimize?

---

### Question 38: How does JavaScript handle floating-point arithmetic, `BigInt`, and safe integers in financial/ID calculations?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Imagine trying to write the fraction `1/3` exactly in decimal—you get `0.333333...` and have to round it eventually. Computers count in **binary**, where `0.1` and `0.2` are repeating fractions just like `1/3` is in decimal! Adding the rounded binary versions produces `0.30000000000000004`. For money, you never store rounded dollars as floats—you store exact **integer cents** (or a decimal library). And for giant 64-bit database IDs that don't fit inside standard JS numbers (`> 2^53 - 1`), you use **`BigInt`** (or keep them as **strings** in JSON!).

**2. Technical answer**

- **IEEE 754 Double-Precision (64-bit) `number`:**
  - 1 sign bit, 11 exponent bits, 53 bits of significand precision.
  - Exact integer range: **`Number.MIN_SAFE_INTEGER`** ($-(2^{53}-1)$) to **`Number.MAX_SAFE_INTEGER`** ($2^{53}-1 = \mathbf{9,007,199,254,740,991}$). Beyond that, consecutive integers silently lose precision (`9007199254740992 === 9007199254740993` is **`true`**!).
  - Decimal fractions like `0.1` and `0.2` have no exact binary representation, causing `0.1 + 0.2 === 0.30000000000000004`.
- **`BigInt` (ES2020):** Arbitrary-precision integers (`123n`, `BigInt("9223372036854775807")`).
  - Cannot mix `BigInt` and `number` in arithmetic (`1n + 2` throws `TypeError`).
  - Integer division **truncates toward zero** (`5n / 2n === 2n`).
  - **`JSON.stringify(10n)` throws `TypeError`**—serialize as strings!
- **Backend best practices:**
  - **Money:** Store minor units as integers (cents/paise) or use arbitrary-precision decimal types (`DECIMAL`/`NUMERIC` in SQL + `decimal.js` / `big.js` in Node).
  - **64-bit IDs (Snowflake IDs, Postgres `BIGINT`):** Return and handle as **`string`** across JSON APIs (most drivers like `pg` return `BIGINT` as strings for this exact reason!).

**3. Code example**

```js
// 1. Floating-point trap
console.log(0.1 + 0.2);          // 0.30000000000000004
console.log(0.1 + 0.2 === 0.3);  // false

// Financial fix: compute in integer minor units (cents)
const priceCents = 10 + 20;      // 30 (exact!)
console.log(`$${(priceCents / 100).toFixed(2)}`); // "$0.30"

// 2. MAX_SAFE_INTEGER silent corruption (classic Twitter Snowflake / BIGINT bug!)
console.log(Number.MAX_SAFE_INTEGER);       // 9007199254740991
console.log(9007199254740992 === 9007199254740993); // true!! (SILENT BUG!)

// 3. BigInt handles 64-bit integers accurately
const idA = BigInt("9007199254740992");
const idB = BigInt("9007199254740993");
console.log(idA === idB);     // false (exact!)
console.log(5n / 2n);         // 2n (truncates)
console.log(JSON.stringify({ id: idB.toString() })); // '{"id":"9007199254740993"}'
```

**4. Common mistakes / tricky points**

- **Using `Number.parseFloat(amount.toFixed(2))` everywhere as a "money library":** `.toFixed()` itself uses binary floating-point rounding quirks (`(1.005).toFixed(2)` returns `"1.00"` in IEEE 754!). Use integer minor units or `decimal.js`.
- **Parsing 64-bit IDs with `JSON.parse()` directly:** If an API returns `{ "id": 9007199254740993 }` as a JSON number instead of a string, `JSON.parse()` silently rounds it to `9007199254740992` before your code ever sees it!
- **Calling `JSON.stringify()` on a `BigInt`:** Throws `TypeError`—convert to string explicitly (or handle in a replacer).

**5. Memory hook**

"`0.1 + 0.2 !== 0.3` and numbers lose precision past $2^{53}-1$—use **integer cents** (or Decimal) for money, and **strings/`BigInt`** for 64-bit IDs."

**6. Follow-up interview question**

Why does `(0.1 + 0.2) - 0.3 < Number.EPSILON` work for approximate float comparison in graphics/science—and why is it still the *wrong* approach for accounting ledgers?

---

### Question 39: What is dynamic `import()`, top-level `await`, and how do circular dependencies behave in ESM vs CJS?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Static `import` is like packing every tool you *might* need into your backpack before leaving home. **Dynamic `import()`** is like ordering a rare specialized tool only on the job site where you actually need it—reducing startup time and memory. **Top-level `await`** lets a module pause its own setup until a resource (like a DB config) finishes loading before any importer uses it. And **circular dependencies** (Module A imports B, B imports A) are like two coworkers starting at the same time: CommonJS hands B a **half-filled photocopy** of A's exports, whereas ES Modules hand B a **live window** into A's variables (which may still be in their TDZ if read too early!).

**2. Technical answer**

- **Dynamic `import(specifier)` (ES2020):**
  - Function-like syntax returning a **Promise** resolving to the module namespace object.
  - Works in **both ESM and CommonJS** (huge in Node.js CJS projects needing to load ESM-only packages like `chalk` v5 or `nanoid` v5!).
  - Supports runtime paths (lazy loading, plugins, conditional adapters).
- **Top-level `await` (ES2022 / Node 14.8+):**
  - Available **only in ES Modules** (not CJS).
  - Pauses execution of the module *and* any parent modules waiting on it (parallel sibling modules can still evaluate).
  - Caveat: slow top-level `await` delays startup; circular graphs containing top-level `await` can **deadlock**!
- **Circular dependencies:**
  - **CJS:** Returns the **partial `module.exports` object** populated so far—anything assigned *after* the `require()` call is missing from destructured bindings!
  - **ESM:** Uses **hoisted live bindings**:
    - Hoisted `function` declarations work immediately even across cycles.
    - `let`/`const`/`class` bindings exist, **but reading them before their module finishes executing throws a `ReferenceError` (TDZ)!**

**3. Code example**

```js
// 1. Dynamic import for lazy loading or loading ESM-only deps from CJS:
async function renderChart(type, data) {
  if (type === "pdf") {
    const { generatePdf } = await import("./pdf-renderer.js"); // Loaded only when needed!
    return generatePdf(data);
  }
  return JSON.stringify(data);
}

// 2. Top-level await in an ESM bootstrap module (`config.mjs`):
// const secrets = await fetchSecrets();
// export const dbUrl = secrets.DB_URL;

// 3. Circular dependency contrast (conceptual trace):
// --- a.mjs ---
// import { getB } from "./b.mjs";
// export const nameA = "ModuleA";
// console.log("In A, calling getB:", getB()); // Works? Depends!
//
// --- b.mjs ---
// import { nameA } from "./a.mjs";
// export function getB() { return `B sees ${nameA}`; }
//
// Because `a.mjs` imports `b.mjs`, `b.mjs` runs first. When `a.mjs` runs,
// `nameA` is initialized BEFORE `getB()` is called -> prints "B sees ModuleA"!
// If `b.mjs` read `nameA` at top level (synchronously before `a.mjs` reached
// `export const nameA`), ESM would throw ReferenceError (TDZ), whereas CJS
// would silently print `undefined`!
```

**4. Common mistakes / tricky points**

- **Forgetting ESM fails loudly on premature circular reads, while CJS silently gives `undefined`:** Actually loud TDZ errors are safer to catch than silent `undefined` bugs—still, the best fix is breaking the cycle by extracting shared code into a third module `c.js` or using dependency injection.
- **Using unvalidated user input in `import(userInput)`:** Massive security vulnerability (arbitrary module execution / path traversal)! Always validate against an explicit allow-list.
- **Deadlocking top-level `await`:** If A imports B and B imports A and both use top-level `await` waiting on each other's initialization, Node.js hangs or exits with a warning about unsettled top-level await.

**5. Memory hook**

"Dynamic `import()` loads *on demand* and returns a Promise; CJS cycles give *partial copies* (`undefined`), ESM cycles give *live bindings* (watch the TDZ)."

**6. Follow-up interview question**

In Node.js 22+, why can `require()` load some ES Modules cleanly while throwing `ERR_REQUIRE_ASYNC_MODULE` on modules that use top-level `await`?

---

### Question 40: How do you safely cancel async operations in JavaScript using `AbortController` and `AbortSignal`?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Imagine calling a slow delivery restaurant while a customer is already leaving the building. Even if you stop staring at the door (`Promise.race` with a timeout), the kitchen still cooks and bills you for the meal! **`AbortController`** is a **cancel button** you hand to the kitchen as a read-only ticket (**`AbortSignal`**). If the customer leaves or a 3-second timer expires, you press `controller.abort()`, the ticket turns red, and every kitchen station holding that ticket (`fetch`, streams, `fs`, event listeners, timers) immediately drops the work and frees resources.

**2. Technical answer**

`AbortController` (standard in modern browsers & Node.js 15+, built-in `fetch` in Node 18+) provides cooperative cancellation across async APIs:
- `controller.abort(reason?)` sets `signal.aborted = true`, sets `signal.reason`, and dispatches an `"abort"` event on `signal`.
- **Hand only `controller.signal`** (read-only) to downstream functions so callers can listen/react without triggering cancellation themselves.
- **Built-in helpers (Node 18–20+):**
  - `AbortSignal.timeout(ms)` — auto-aborts after `ms` with a `TimeoutError` (no manual `setTimeout` + `clearTimeout` boilerplate!).
  - `AbortSignal.any([signal1, signal2])` (Node 20.3+) — combines multiple signals (e.g., **client disconnect** *OR* **5s timeout**!).
  - `signal.throwIfAborted()` — clean guard at checkpoints inside custom loops/async steps.
- **Supported Node.js APIs:** `fetch`, `fs.readFile`, `stream.pipeline`, `timers/promises` (`setTimeout`), `EventEmitter.on`/`once`, `addEventListener`, `http.request`, database drivers (e.g., MongoDB, some SQL clients).

**3. Code example**

```js
// Production pattern: combine client disconnect signal + 3s timeout!
async function fetchWithDeadline(url, externalSignal, timeoutMs = 3000) {
  const timeoutSignal = AbortSignal.timeout(timeoutMs);
  const signal = externalSignal
    ? AbortSignal.any([externalSignal, timeoutSignal])
    : timeoutSignal;

  try {
    const res = await fetch(url, { signal });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    if (err.name === "TimeoutError") {
      throw new Error(`Upstream request timed out after ${timeoutMs}ms`, { cause: err });
    }
    if (err.name === "AbortError") {
      throw new Error("Upstream request cancelled by caller", { cause: err });
    }
    throw err;
  }
}

// Custom cooperative async task respecting AbortSignal:
async function processBatch(items, signal) {
  const results = [];
  for (const item of items) {
    signal?.throwIfAborted(); // Stops immediately between items if aborted!
    results.push(await Promise.resolve(item * 2));
  }
  return results;
}

// Demo with manual abort:
const ac = new AbortController();
ac.abort(new Error("Client closed connection"));
processBatch([1, 2, 3], ac.signal).catch((e) =>
  console.log("Stopped cleanly:", e.message)
);
// Output: Stopped cleanly: Client closed connection
```

**4. Common mistakes / tricky points**

- **Using `Promise.race` timeouts without `AbortController`:** Rejects the caller's promise, **but leaks the underlying HTTP request, socket, and memory** until the upstream finally responds!
- **Forgetting `clearTimeout()` when using manual `AbortController` timeouts:** Always clear the timer in `finally`—or just use `AbortSignal.timeout(ms)`!
- **Checking only `err.name === "AbortError"`:** `AbortSignal.timeout()` rejects with `err.name === "TimeoutError"`, and custom `abort(new MyError())` rejects with `MyError`! Check `signal.aborted` and inspect `signal.reason` / `err.name`.
- **Leaking listeners on a shared signal:** Passing a long-lived signal to `signal.addEventListener("abort", fn)` without `{ once: true }` (or removing it in `finally`) leaks closures.

**5. Memory hook**

"`controller.abort()` pulls the fire alarm; pass only the read-only `signal`, and combine deadlines with `AbortSignal.any([client, timeout])`."

**6. Follow-up interview question**

In an Express/HTTP server, why is propagating the incoming request's disconnect signal (`res.on("close", ...)` when `!res.writableEnded`) to downstream `fetch()` calls important during traffic spikes?

---

## Part 2: TypeScript (Questions 41–70)

TypeScript adds a structural static type system on top of JavaScript that disappears completely at runtime. Backend interviews test whether you know how to **model real domains cleanly**, **avoid unsafe escape hatches**, **configure `tsconfig.json` strictly**, and **bridge compile-time types with runtime validation** at network boundaries.

### TypeScript Beginner (Q41–Q49)

---

### Question 41: Why use TypeScript, and when is it worth (or not worth) introducing?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Writing plain JavaScript on a growing backend is like wiring an entire building without labeling any cables—it's super fast on day one when there are three wires, and terrifying on day 200 when pulling one wire crashes production. **TypeScript** adds a **live label-maker and pre-flight inspector**: before your code ever ships, it warns you if you plug a 220V cable into a 5V socket, gives you instant autocomplete across every module, and makes big refactors safe. Yet if you're writing a 20-line throwaway script for yourself, full labeling overhead might slow you down without much payoff.

**2. Technical answer**

**Key benefits of TypeScript:**
- **Earlier bug detection:** Catches `null`/`undefined` dereferences, wrong argument shapes, typos, and missing `switch` cases at **compile time** instead of in production logs.
- **Self-documenting contracts & refactoring confidence:** Renaming a DTO field updates/flags every affected service, controller, and test immediately via the compiler.
- **Developer experience:** Rich IDE autocomplete, inline docs, and safe navigation across large teams.
- **Zero runtime overhead:** Types are **erased** during compilation—TypeScript emits plain JavaScript (with rare exceptions like `enum`, `namespace`, and parameter properties).

**When TypeScript might NOT be worth it:**
- Very small one-off scripts, quick prototypes, or tiny utilities where setup/build complexity outweighs safety benefits.
- Teams with zero TS familiarity under a rigid emergency deadline (though incremental adoption with `allowJs` + `checkJs` mitigates this!).

**3. Code example**

```ts
// Plain JS can silently pass `undefined` or wrong shapes and fail at runtime:
// function calcTotal(order) { return order.items.reduce((s, i) => s + i.price, 0); }

// TypeScript catches contract mismatches BEFORE the server even starts:
interface OrderItem {
  sku: string;
  priceCents: number;
  qty: number;
}

interface Order {
  id: string;
  items: OrderItem[];
}

function calcTotalCents(order: Order): number {
  return order.items.reduce((sum, item) => sum + item.priceCents * item.qty, 0);
}

console.log(calcTotalCents({ id: "ord_1", items: [{ sku: "A", priceCents: 500, qty: 2 }] })); // 1000
// calcTotalCents({ id: "ord_2", items: [{ sku: "A", price: 500 }] });
// ^ Compile-time error: Property 'priceCents' is missing in type ...
```

**4. Common mistakes / tricky points**

- **Thinking TypeScript validates runtime JSON/API input:** TypeScript **does not exist at runtime**! An external client can still send `{ priceCents: "free" }` and break your server unless you validate at runtime (see Q61).
- **Saying TypeScript makes JavaScript "faster":** It does *not* generate optimized machine code like Rust/Go—it compiles to normal JS (though predictable object shapes can indirectly help V8).
- **Turning off `strict` mode:** Using TS without `"strict": true` misses half the value (especially `strictNullChecks`!).

**5. Memory hook**

"TypeScript is a **compile-time blueprint checker**—it catches wiring mistakes before launch, then vanishes completely when JS runs."

**6. Follow-up interview question**

How would you incrementally migrate a 100,000-line legacy JavaScript Express backend to TypeScript without freezing feature development for months?

---

### Question 42: How do static typing and type inference work in TypeScript?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Static typing is like telling a warehouse system upfront *"this shelf holds only books."* **Type inference** means the system is smart enough that when you put a novel onto an unlabeled variable (`const count = 42`), it automatically stamps `number` on it—you don't need to waste breath writing `const count: number = 42` everywhere! You only write explicit labels where the compiler can't guess (like function parameters, empty arrays, or public API boundaries).

**2. Technical answer**

- **Static typing:** Types are checked **before execution** (at compile time). TypeScript uses **structural typing** (shape compatibility, not class names).
- **Type inference:** The compiler deduces types automatically from:
  - Variable initializers (`let x = "hi"` → `string`; **`const y = "hi"` → literal type `"hi"`**!).
  - Default parameter values (`function f(limit = 20)` → `limit: number`).
  - Function return expressions.
  - **Contextual typing:** Typing callback parameters automatically from surrounding context (`[1, 2, 3].map((n) => n * 2)` infers `n: number`).
- **Best practice:** Let inference handle obvious locals; explicitly annotate **function parameters**, **exported/public API return types** (prevents accidental contract drift and speeds up `tsc`!), and **empty containers** (`const users: User[] = []`).

**3. Code example**

```ts
// 1. Widening difference: `let` vs `const` inference!
let statusLet = "active";     // inferred as `string` (could be reassigned)
const statusConst = "active"; // inferred as literal `"active"` (cannot change!)

// 2. Contextual typing in callbacks:
const ids = [101, 102, 103];
const labels = ids.map((id) => `user_${id}`); // `id` inferred as `number`, `labels` as `string[]`

// 3. Explicit annotation needed for empty arrays & function params:
interface User {
  id: number;
  email: string;
}

const cache: User[] = []; // Without `: User[]`, TS infers `never[]` or `any[]` depending on config!

// Explicit return type protects public service boundaries:
function findUserById(id: number): User | undefined {
  return cache.find((u) => u.id === id);
}

console.log(statusLet, statusConst, labels, findUserById(1));
```

**4. Common mistakes / tricky points**

- **Over-annotating everything:** Writing `const name: string = "Ada"` adds visual noise without extra safety.
- **Letting `let x;` stay uninitialized without annotation:** Can infer `any` (evolving type) in strict code and confuse readers—annotate `let user: User | null = null`.
- **Object literal widening surprise:** `const req = { method: "GET" }` infers `{ method: string }`, **not** `{ method: "GET" }`—because object properties are mutable! Fix with `as const` or `satisfies` (Q45, Q69).

**5. Memory hook**

"Annotate **inputs & boundaries**; let TypeScript **infer the inside**—and remember `const` keeps literal types while `let` widens."

**6. Follow-up interview question**

Why does `const config = { mode: "prod" }` infer `mode: string` instead of `mode: "prod"`, and what happens if you pass `config.mode` to a function expecting `"dev" | "prod"`?

---

### Question 43: What is the difference between `interface` and `type` aliases?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Both describe the shape of data, like two styles of blueprints. An **`interface`** is like a **contract for an object or class** that other teams can legally attach addenda to later (**declaration merging**—how Express lets you add `req.user`!). A **`type` alias** is a **general-purpose nickname** that can name *anything*—an object shape, a union (`"admin" | "user"`), a tuple, a function, or a mapped/conditional type—and once written, it's sealed (no unexpected merging).

**2. Technical answer**

| Feature | `interface` | `type` alias |
| :--- | :--- | :--- |
| Object shapes & functions | Yes | Yes |
| Primitives, unions (`\|`), tuples, mapped/conditional types | **No** | **Yes** |
| Extending | `extends` (single or multiple) | Intersection (`&`) |
| **Declaration merging** (same name twice) | **Yes** (merges automatically!) | **No** (duplicate identifier error) |
| Class `implements` | Yes | Yes (if statically known object shape) |
| Error messages & large-codebase `tsc` perf | Often slightly cleaner/faster for deep object hierarchies | Can expand inline in tooltips/errors |

**Practical rule of thumb:**
- Use **`interface`** for public object contracts, class contracts, and anything meant to be augmented via declaration merging (e.g., `Express.Request`).
- Use **`type`** for unions, intersections, tuples, function signatures, utility/mapped/conditional transformations, and API response variants.
- Most importantly: **pick a consistent convention inside your repo.**

**3. Code example**

```ts
// 1. `type` can express unions, tuples, and primitives (interface cannot!):
type Role = "admin" | "editor" | "viewer";
type Coordinates = [lat: number, lng: number];
type ApiResult<T> = { ok: true; data: T } | { ok: false; error: string };

// 2. `interface` supports declaration merging (great for Express augmentation!):
interface RequestContext {
  requestId: string;
}
interface RequestContext {
  userId?: string; // Automatically merged into RequestContext!
}

const ctx: RequestContext = { requestId: "req_1", userId: "u_9" };

// 3. Extending vs Intersection:
interface BaseEntity {
  id: string;
  createdAt: Date;
}
interface Invoice extends BaseEntity {
  amountCents: number;
}

type Payment = BaseEntity & { method: "card" | "bank" };

const sample: ApiResult<Invoice> = {
  ok: true,
  data: { id: "inv_1", createdAt: new Date(), amountCents: 2500 },
};
console.log(ctx, sample);
```

**4. Common mistakes / tricky points**

- **Accidental declaration merging with `interface`:** Declaring two interfaces with the same name in the same scope silently merges them instead of erroring (can surprise beginners).
- **Conflicting property types with `extends` vs `&`:**
  - `interface B extends A { id: number }` when `A` has `id: string` → **immediate error on `B`**.
  - `type B = A & { id: number }` → silently creates `id: never` (`string & number`), failing only when you try to instantiate `B`!
- **Saying "use `interface` for objects because `type` can't be extended":** False—`type` composes cleanly with `&`, and `interface` can even `extends` a static `type` alias!

**5. Memory hook**

"`interface` **merges** and describes *object shapes*; `type` **seals** and describes *anything* (unions, tuples, mapped types)."

**6. Follow-up interview question**

If you define `type Config = { host: string } & { host: number }`, what type does TypeScript assign to `Config["host"]`, and why does it differ from `interface` extension?

---

### Question 44: How do union (`|`) and intersection (`&`) types work?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Think of Venn diagrams—with one classic twist that trips people up!
- A **union (`A | B`)** means *"a value can be **either** an `A` **or** a `B`"* (like a ticket that accepts either a passport OR a driver's license). Because you don't know which one arrived, TypeScript only lets you read properties **guaranteed to exist on BOTH** until you check which one it is!
- An **intersection (`A & B`)** means *"a value must satisfy **both** `A` **and** `B` at the same time"* (like combining `Timestamped` + `User` fields into one object that has *all* properties from both).

**2. Technical answer**

- **Union (`A | B`):** Represents the set-theoretic **union of possible values**.
  - Before narrowing, you can only access **common** members present on every constituent type.
  - Perfect for finite states, optional errors, polymorphic inputs (`string | number`), and discriminated unions.
- **Intersection (`A & B`):** Combines types so a value must conform to **every** member simultaneously.
  - For object types: merges properties from both (`{ a: string } & { b: number }` has both `a` and `b`).
  - For incompatible primitives: `string & number` collapses to **`never`** (no value can be both!).
- **Subtle set-theory takeaway:** For objects, `keyof (A | B)` is the **intersection** of keys (only shared keys), whereas `keyof (A & B)` is the **union** of keys (all keys from both)!

**3. Code example**

```ts
// 1. Union: access only shared members until narrowed
type EmailUser = { kind: "email"; email: string; verified: boolean };
type PhoneUser = { kind: "phone"; phone: string; verified: boolean };
type AnyUser = EmailUser | PhoneUser;

function formatContact(user: AnyUser): string {
  // user.verified is OK (present on both!)
  // user.email -> ERROR until narrowed!
  if (user.kind === "email") {
    return `${user.email} (verified: ${user.verified})`;
  }
  return `${user.phone} (verified: ${user.verified})`;
}

// 2. Intersection: composing mixins / cross-cutting backend metadata
type WithTimestamps = { createdAt: Date; updatedAt: Date };
type WithSoftDelete = { deletedAt: Date | null };
type Account = { id: string; email: string } & WithTimestamps & WithSoftDelete;

const acct: Account = {
  id: "acc_1",
  email: "ada@example.com",
  createdAt: new Date(),
  updatedAt: new Date(),
  deletedAt: null,
};

console.log(formatContact({ kind: "email", email: acct.email, verified: true }));
```

**4. Common mistakes / tricky points**

- **Flipping `|` and `&` mentally for objects:** Many devs assume `A | B` lets them access *all* properties of A and B. Actually **`A & B`** has all properties of both; **`A | B`** only exposes shared properties before narrowing!
- **Conflicting field types in intersections:** `{ status: "ok" } & { status: "error" }` produces `{ status: never }`—making the object impossible to construct.
- **Forgetting excess property checks on fresh literals:** Assigning `{ a: 1, b: 2, c: 3 }` directly to `A | B` works differently than assigning a variable—watch for unexpected structural matches!

**5. Memory hook**

"**Union (`|`)** = *either* (safely see only **shared** keys until narrowed); **Intersection (`&`)** = *both* (**all** keys combined)."

**6. Follow-up interview question**

Given `type A = { id: string; name: string }` and `type B = { id: string; age: number }`, what are `keyof (A | B)` and `keyof (A & B)`?

---

### Question 45: What are literal types and `as const`, and how do they improve type safety?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

A normal `string` type lets *any* sentence in the universe pass—`"GET"`, `"get"`, `"GTE"`, or `"banana"`. A **literal type** is like a **dropdown menu**: only `"GET" | "POST" | "PUT" | "DELETE"` are allowed, catching typos instantly! Adding **`as const`** freezes an entire object or array into its exact literal values and marks every layer `readonly`—so TypeScript remembers `"GET"` instead of watering it down to `string`.

**2. Technical answer**

- **Literal types:** Exact constant values used as types—strings (`"prod"`), numbers (`200 | 404 | 500`), booleans (`true`), and bigints (`0n`).
- **Type widening:** By default, mutable values widen (`let x = "GET"` → `string`; `{ method: "GET" }` → `{ method: string }`).
- **`as const` (const assertion, TS 3.4+):**
  1. Prevents literal widening (`"GET"` stays `"GET"`).
  2. Marks all object properties **`readonly`** recursively (compile-time only!).
  3. Turns arrays into **`readonly` tuples** (`["a", "b"] as const` → `readonly ["a", "b"]`).
- **Bonus combo:** `(typeof ROLES)[number]` extracts the exact union `"admin" | "member" | "guest"` directly from a runtime array—single source of truth!

**3. Code example**

```ts
// Single source of truth for BOTH runtime validation AND compile-time types!
const HTTP_METHODS = ["GET", "POST", "PUT", "DELETE"] as const;
type HttpMethod = (typeof HTTP_METHODS)[number]; // "GET" | "POST" | "PUT" | "DELETE"

const ROLE_LEVELS = {
  viewer: 1,
  editor: 2,
  admin: 3,
} as const;

type Role = keyof typeof ROLE_LEVELS;         // "viewer" | "editor" | "admin"
type RoleLevel = (typeof ROLE_LEVELS)[Role];  // 1 | 2 | 3

function registerRoute(method: HttpMethod, path: string, minRole: Role) {
  console.log(`${method} ${path} (min: ${minRole} -> lvl ${ROLE_LEVELS[minRole]})`);
}

registerRoute("GET", "/orders", "viewer");
// registerRoute("GTE", "/orders", "viewer"); // Compile error: '"GTE"' not assignable!
// ROLE_LEVELS.admin = 99;                    // Compile error: Cannot assign to 'admin' (readonly)
```

**4. Common mistakes / tricky points**

- **Thinking `as const` freezes at runtime:** It is *only* a compile-time assertion! Mutating via `Object.assign` or in emitted JS still succeeds unless you also call `Object.freeze()`.
- **Passing a `readonly` tuple to a function expecting mutable `string[]`:** `HTTP_METHODS` is `readonly ["GET", ...]`, so a function taking `string[]` (mutable) rejects it—type the parameter `readonly string[]`!
- **Using `as const` on an expression that isn't a literal:** Only works on literals, arrays, objects, and enum members—not arbitrary function calls.

**5. Memory hook**

"`as const` = *no widening, all `readonly`, exact tuples*—pair with `(typeof ARR)[number]` for one source of truth."

**6. Follow-up interview question**

If you derive a config object using `as const` vs `satisfies Record<string, number>`, which one catches a typoed value type right at the definition site while still preserving literal keys?

---

### Question 46: What are enums in TypeScript, and why do many teams prefer union types or `as const` objects?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

A TypeScript **`enum`** is like adding a tiny custom mini-machine to your JavaScript output—it generates extra runtime code, creates weird two-way lookup tables for numbers, and sometimes behaves differently than plain JS objects. That's why modern TypeScript teams often skip `enum` and just use **plain string unions** (`"pending" | "paid"`) or **`as const` objects**—which emit zero weird wrapper code and work seamlessly with Node.js's native type-stripping!

**2. Technical answer**

TypeScript `enum`s come in three forms:
- **Numeric enums** (default): Auto-increment (`0, 1, 2...`), generate **reverse mappings** (`Status[0] === "Pending"`).
- **String enums:** Explicit string values (readable in logs/DB, no reverse mapping).
- **`const enum`:** Inlined at compile time—**breaks** under `isolatedModules`, Babel/esbuild/swc, and Node.js type-stripping!

**Why many teams prefer `as const` objects + union types:**
1. **Zero extra runtime code** (just a normal JS object or completely erased union).
2. **No numeric enum unsafety:** Historically (improved in TS 5.0, though nuances persist with reverse mappings/bitflags), numeric enums accepted weird assignments and leaked numeric keys during `Object.values(Status)`.
3. **Structural vs Nominal:** String enums are **nominally typed**—you can't pass the literal `"paid"` directly to a parameter expecting `OrderStatus.Paid`!
4. **Node.js 22+ native type stripping (`--experimental-strip-types` / Node 23.6+ default):** Rejects `enum` by default because enums require *code generation*, not just stripping types (`erasableSyntaxOnly` in TS 5.8+)!

**3. Code example**

```ts
// 1. Numeric enum generates reverse mappings (surprising Object.keys length!)
enum LegacyStatus {
  Pending, // 0
  Paid,    // 1
}
console.log(Object.keys(LegacyStatus)); // ["0", "1", "Pending", "Paid"] <-- 4 keys!

// 2. String enum is nominal (literal string rejected):
enum OrderEnum {
  Pending = "pending",
  Paid = "paid",
}
const checkEnum = (s: OrderEnum) => s;
// checkEnum("paid"); // ERROR! Must pass OrderEnum.Paid

// 3. Modern preferred alternative: `as const` object + derived union
const OrderStatus = {
  Pending: "pending",
  Paid: "paid",
  Failed: "failed",
} as const;

type OrderStatus = (typeof OrderStatus)[keyof typeof OrderStatus]; // "pending" | "paid" | "failed"

const checkModern = (s: OrderStatus) => s;
console.log(checkModern("paid"));            // Works! (ergonomic with JSON/DB strings)
console.log(checkModern(OrderStatus.Paid));  // Works! (discoverable autocomplete)
console.log(Object.values(OrderStatus));     // ["pending", "paid", "failed"] (clean!)
```

**4. Common mistakes / tricky points**

- **Using `const enum` in published npm libraries or Vite/esbuild/Node strip-types projects:** Fails or causes subtle bundling mismatches when consumers use single-file transpilers.
- **Iterating `Object.values(NumericEnum)`:** Returns *both* string names and numeric values (`["Pending", "Paid", 0, 1]`)!
- **Forgetting TS 5.8's `erasableSyntaxOnly` flag:** Disallows `enum`, `namespace` with runtime code, and constructor parameter properties so your code runs cleanly under Node.js native type stripping.

**5. Memory hook**

"`enum` emits runtime code (and numeric enums double their keys); `as const` + union type stays **pure JS**, ergonomic, and strip-types safe."

**6. Follow-up interview question**

In what specific situation (e.g., bitmasks or strict nominal tokens) might a developer still deliberately choose a TypeScript `enum` over a union type?

---

### Question 47: How do `readonly` and optional properties (`?`) work in TypeScript (including `exactOptionalPropertyTypes`)?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Marking a property **`readonly`** puts a *"DO NOT REWRITE"* sticker on that field—it protects you from accidentally doing `user.id = "other"`. Marking a property **optional (`?`)** says *"this field might not be on the form."* Normally, TypeScript blurs the line between *"field omitted from the form"* and *"field present with value `undefined`"*—turning on `exactOptionalPropertyTypes` makes TypeScript strictly tell those two apart (super helpful for `PATCH` APIs!).

**2. Technical answer**

- **`readonly`:** Prevents reassignment of a property (or array mutation via `readonly T[]` / `ReadonlyArray<T>`) **at compile time**. Like `as const`, it is **shallow** and **erased at runtime**.
- **Optional properties (`prop?: T`):**
  - Default behavior (`exactOptionalPropertyTypes: false`): `prop?: string` allows both omitting `prop` *and* explicitly setting `{ prop: undefined }`.
  - **Strict behavior (`exactOptionalPropertyTypes: true`):** `prop?: string` means `prop` may be **omitted**, *or* if present must be a `string` (NOT explicitly `undefined`—unless you write `prop?: string | undefined`).
- **Distinction from `prop: T | undefined`:** Without `?`, the key **must** be explicitly present on the object literal (you just may pass `undefined` as its value).

**3. Code example**

```ts
interface UpdateUserDto {
  readonly id: string; // Cannot be reassigned once created
  name?: string;       // May be omitted
  avatarUrl?: string | null;
}

const dto: UpdateUserDto = {
  id: "u_42",
  name: "Ada",
};

// dto.id = "u_99"; // Compile error: Cannot assign to 'id' because it is read-only.

// With `exactOptionalPropertyTypes: true`:
// const bad: UpdateUserDto = { id: "u_42", name: undefined }; // ERROR!
// Because in a PATCH update, `{ name: undefined }` vs `{}` behave differently
// with `Object.keys(dto)` and `"name" in dto`!

// `readonly` array prevents mutating methods (.push, .pop, .splice, .sort):
function sumPrices(prices: readonly number[]): number {
  // prices.push(10); // Compile error: Property 'push' does not exist on type 'readonly number[]'
  return prices.reduce((a, b) => a + b, 0);
}
console.log(dto, sumPrices([100, 250])); // 350
```

**4. Common mistakes / tricky points**

- **Assuming `readonly` stops mutation through an alias:** A `readonly` object type can legally be passed to a parameter typed without `readonly`! TypeScript allows `{ readonly x: number }` to be assigned to `{ x: number }` (a known soundness trade-off!).
- **Calling `.sort()` or `.reverse()` on a `readonly T[]`:** Rejected at compile time—use ES2023+ `.toSorted()` or `[...arr].sort()`.
- **Using `prop?: T` when you actually meant `prop: T | undefined` (required key):** Think about whether forgetting the key at a call site should be a compile error!

**5. Memory hook**

"`readonly` locks reassignment at compile time (shallow); `?` allows omission—and `exactOptionalPropertyTypes` separates *missing* from *explicit `undefined`*."

**6. Follow-up interview question**

Why does TypeScript allow passing a `Readonly<{ count: number }>` to a function expecting a mutable `{ count: number }`—and how does that affect immutability guarantees?

---

### Question 48: What is the difference between `unknown`, `any`, and `never`?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Imagine three mystery boxes arriving at your office:
- **`any`** says *"don't even check it—let me call `.explode()` on it and hope for the best!"* It turns off TypeScript's alarm system completely.
- **`unknown`** says *"I don't know what's inside yet—you **must** inspect it safely (`typeof`, `instanceof`, Zod) before touching anything."* It's the type-safe twin of `any`!
- **`never`** represents the **impossible box**—a value that can *never* exist (like the return type of a function that always throws an error or loops forever, or the leftover branch after checking every member of a union).

**2. Technical answer**

| Type | Set-theory role | Accepts any value? | Assignable to other types without check? | Typical use case |
| :--- | :--- | :---: | :---: | :--- |
| **`any`** | Escape hatch (disables checking) | Yes | **Yes (unsafe!)** | Gradual JS→TS migration (last resort) |
| **`unknown`** | **Top type** (all possible values) | Yes | **No** (must narrow first!) | `catch (err)`, `JSON.parse()`, untrusted API inputs |
| **`never`** | **Bottom type** (empty set) | **No** (only `never`) | Yes (assignable to anything) | Functions that always throw/never return, exhaustive `switch` checks, filtering types in conditional types |

*(Note: `useUnknownInCatchVariables` is enabled by default under `"strict": true` since TS 4.4, making `catch (err)` typed as `unknown` instead of `any`!)*

**3. Code example**

```ts
// 1. `unknown` forces safe narrowing (great for catch blocks & JSON.parse!)
function parseErrorMessage(err: unknown): string {
  // err.message; // ERROR: 'err' is of type 'unknown'
  if (err instanceof Error) return err.message;
  if (typeof err === "string") return err;
  return "Unknown error";
}

// 2. `never` for functions that never return normally:
function fail(message: string): never {
  throw new Error(message);
}

// 3. `never` for exhaustive union checking:
type PaymentEvent =
  | { type: "succeeded"; amount: number }
  | { type: "failed"; reason: string };

function handlePayment(event: PaymentEvent): string {
  switch (event.type) {
    case "succeeded":
      return `Paid ${event.amount}`;
    case "failed":
      return `Failed: ${event.reason}`;
    default: {
      // If a new variant is added later, THIS LINE fails to compile!
      const _exhaustive: never = event;
      return fail(`Unhandled event: ${String(_exhaustive)}`);
    }
  }
}

console.log(parseErrorMessage(new Error("DB down")));
console.log(handlePayment({ type: "succeeded", amount: 50 }));
```

**4. Common mistakes / tricky points**

- **Letting `any` silently spread ("any pollution"):** Returning `any` from one helper quietly disables type-checking across every caller downstream—prefer `unknown`.
- **Typing `catch (err: any)` out of habit:** Hides crashes when a library throws a non-`Error` string or object! Keep `unknown` and narrow with `instanceof Error`.
- **Confusing `void` with `never`:** A `void` function **returns normally** (with `undefined`); a `never` function **never finishes returning** (always throws or loops infinitely).

**5. Memory hook**

"`any` turns the **safety switch off**; `unknown` says **prove it first**; `never` means **impossible / unreachable**."

**6. Follow-up interview question**

What is `any | string`, `unknown | string`, `unknown & string`, and `never | string` in TypeScript—and why?

---

### Question 49: What are TypeScript type assertions (`as`, `!`), and why can they be dangerous?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

A type assertion (`value as User`) is like slapping a **fake ID badge** onto an unverified stranger and telling the security guard (*"trust me, I know this guy"*). TypeScript trusts you and stops checking—**but it does NOT change or validate the value at runtime**. If you lied (or an API changed shape), the app explodes when running. The non-null assertion (`value!`) is the same trick for `null`/`undefined`: *"trust me, it's definitely not null."*

**2. Technical answer**

- **Type assertion (`expr as Type`):** Overrides TypeScript's inferred type during compile time **with zero runtime effect** (no conversion, no check!). TS only allows assertions between *overlapping* types; otherwise you'd have to double-assert (`expr as unknown as Target`, a major code smell!).
- **Non-null assertion (`expr!`):** Strips `null` and `undefined` from the type at compile time—still crashes with `TypeError` if `expr` actually is `null`/`undefined` at runtime.
- **When `as` IS reasonable:**
  - Narrowing DOM APIs you genuinely know (e.g., `document.getElementById("root") as HTMLElement` after checking or in a guaranteed template).
  - Test mocks (`const mockRepo = { findById: vi.fn() } as unknown as UserRepo`)—acceptable *only* in tests.
  - `as const` (actually *narrows* literals safely—not a lie!).
- **Better alternatives in production code:** Type guards (`typeof`, `instanceof`, custom `is`), runtime schema validation (Zod/Valibot), and the **`satisfies`** operator.

**3. Code example**

```ts
interface User {
  id: string;
  email: string;
}

// BAD: trusting raw JSON blindly with `as`!
function unsafeGetEmail(rawJson: string): string {
  const user = JSON.parse(rawJson) as User; // Zero runtime check!
  return user.email.toLowerCase(); // Crashes at runtime if `email` is missing!
}

// GOOD: parse as `unknown`, then validate structurally at runtime
function isUser(val: unknown): val is User {
  return (
    typeof val === "object" &&
    val !== null &&
    "id" in val && typeof val.id === "string" &&
    "email" in val && typeof val.email === "string"
  );
}

function safeGetEmail(rawJson: string): string {
  const parsed: unknown = JSON.parse(rawJson);
  if (!isUser(parsed)) throw new Error("Invalid user payload");
  return parsed.email.toLowerCase();
}

console.log(safeGetEmail('{"id":"1","email":"ADA@EXAMPLE.COM"}')); // "ada@example.com"
// unsafeGetEmail('{"id":"1"}'); // TypeError: Cannot read properties of undefined!
```

**4. Common mistakes / tricky points**

- **Using `as` to silence compiler errors instead of fixing the design:** Every `as` (other than `as const`) is a spot where you took responsibility away from the compiler—audit them in code reviews!
- **Confusing `as number` with `Number(x)`:** `("42" as unknown as number)` is **still the string `"42"`** at runtime!
- **Overusing `!` on `map.get(key)!` or `arr.find(...)!`:** Instead, narrow with `if (!item) throw new Error(...)` so failures are explicit and debuggable.

**5. Memory hook**

"`as` tells TypeScript **'trust me'**, *not* **'convert it'**—prefer runtime checks at boundaries and `satisfies` for literals."

**6. Follow-up interview question**

How do TypeScript **assertion functions** (`asserts val is User`) give you the ergonomics of early-exit validation without using unsafe `as` casts?

### TypeScript Intermediate (Q50–Q61)

---

### Question 50: What are generics in TypeScript, and how do they prevent losing type information?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine a shipping box labeled **`any`**—whatever you put inside loses its label when it comes out the other side, so you forget whether it was fragile glass or bricks. **Generics (`<T>`)** are like a **clear glass container**: it works for *any* item you want to ship (a `User`, an `Order`, a `string[]`), **while remembering the exact type inside** so when you pull it out later, TypeScript still knows every single property on it!

**2. Technical answer**

**Generics** let you parameterize **types** over functions, interfaces, type aliases, and classes—preserving the relationship between input types and output types without duplicating code or falling back to `any`/`unknown`.

- **Why not `any`?** `function first(arr: any[]): any` erases the element type.
- **Why not `unknown`?** `function first(arr: unknown[]): unknown` forces callers to manually narrow every single return value.
- **With generics:** `function first<T>(arr: readonly T[]): T | undefined` automatically infers `T` from the caller's argument and returns the exact type!
- **Backend staples:** Generic API envelopes (`ApiResponse<T>`), paginated results (`Page<T>`), repository interfaces (`Repository<TEntity, TId>`), event emitters, and cache helpers.

**3. Code example**

```ts
// Generic API response wrapper reused across every endpoint
interface PaginatedResponse<T> {
  items: T[];
  total: number;
  nextCursor: string | null;
}

// Generic helper that preserves exact type of `items`
function mapPage<TInput, TOutput>(
  page: PaginatedResponse<TInput>,
  transform: (item: TInput) => TOutput
): PaginatedResponse<TOutput> {
  return {
    items: page.items.map(transform),
    total: page.total,
    nextCursor: page.nextCursor,
  };
}

interface UserRow { id: string; email: string; passwordHash: string }
const dbPage: PaginatedResponse<UserRow> = {
  items: [{ id: "u1", email: "ada@example.com", passwordHash: "hash" }],
  total: 1,
  nextCursor: null,
};

// `TInput` inferred as `UserRow`, `TOutput` inferred as `{ id: string; email: string }`!
const publicPage = mapPage(dbPage, ({ id, email }) => ({ id, email }));
console.log(publicPage.items[0].email); // Strongly typed as `string`!
// publicPage.items[0].passwordHash;    // Compile error: property does not exist!
```

**4. Common mistakes / tricky points**

- **Unnecessary type parameters:** A generic `<T>` that appears *only once* in the signature (`function log<T>(x: T): void`) provides zero benefit over `unknown`! Generics earn their keep when `<T>` **links** at least two positions (input ↔ output, two inputs, etc.).
- **Passing explicit `<T>` when inference works better:** Usually let TS infer `<T>`—explicitly specifying `<User>` can occasionally widen or hide a mismatch.
- **Returning `T` when the value might be `undefined`:** `first<T>(arr: T[]): T` lies when `arr` is empty! Return `T | undefined` (and turn on `noUncheckedIndexedAccess`!).

**5. Memory hook**

"Generics are **type variables** that link *inputs to outputs*—reusable like `any`, safe like concrete types."

**6. Follow-up interview question**

In a generic arrow function inside a `.tsx` file, why does `<T>(x: T) => x` cause a syntax error—and how do you fix it?

---

### Question 51: What are generic constraints (`extends`), default type parameters, and how do they make APIs safer?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

An unconstrained generic `<T>` is like hiring a mover who might bring literally *anything*—you can't safely assume the item even has a handle to lift! A **generic constraint (`<T extends { id: string }>`)** sets a minimum requirement: *"I don't care what extra stuff this object has—as long as it has a string `id`, I can index it safely and still hand you back the exact original object type."* **Default type parameters** (`<T = string>`) are just default values for types when a caller omits them.

**2. Technical answer**

- **Generic constraints (`T extends Constraint`):** Restrict allowed types for `T` so the function/class body can safely read required properties or operations on `T`, while still preserving the caller's full subtype on return!
- **`K extends keyof T`:** The single most important constraint in backend TypeScript—guarantees `key` is a valid property name of `obj`, and `T[K]` returns that exact property's type!
- **Default type parameters (`<TData = unknown, TError = Error>`):** Make generic interfaces/classes ergonomic for common cases while remaining customizable.

**3. Code example**

```ts
// 1. Constraint guarantees every item has a string/number `id`
function indexById<T extends { id: string | number }>(items: readonly T[]): Map<T["id"], T> {
  const map = new Map<T["id"], T>();
  for (const item of items) map.set(item.id, item);
  return map;
}

const users = [
  { id: "u1", name: "Ada", role: "admin" as const },
  { id: "u2", name: "Grace", role: "editor" as const },
];
const userMap = indexById(users);
// userMap is Map<string, { id: string; name: string; role: "admin" | "editor" }>!

// 2. Classic `K extends keyof T` type-safe property picker:
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const role = getProp(users[0], "role"); // type: "admin" | "editor"
// getProp(users[0], "nonexistent");    // Compile error!

// 3. Default type parameter:
interface ApiError<TDetails = Record<string, string[]>> {
  code: string;
  message: string;
  details?: TDetails;
}
const err: ApiError = { code: "VALIDATION", message: "Bad input", details: { email: ["Invalid"] } };
console.log(userMap.get("u1")?.name, role, err.code);
```

**4. Common mistakes / tricky points**

- **Returning the constraint type instead of `T`:** Writing `function touch<T extends Entity>(e: T): Entity` throws away all extra properties of `e`! Return `T`.
- **Trying to assign a concrete object literal directly to `T` inside a generic function:** `function make<T extends { id: string }>(): T { return { id: "1" }; }` errors because the caller could specify a *narrower* subtype `{ id: string; extra: number }`!
- **Confusing `extends` in generics with class inheritance:** In `<T extends U>`, `extends` means *"is assignable to"* (structural constraint), not OOP inheritance.

**5. Memory hook**

"`<T extends Shape>` says **'at least `Shape`, and keep everything else'**—and `<K extends keyof T>` makes property lookups typo-proof."

**6. Follow-up interview question**

Why does `function merge<T extends object, U extends object>(a: T, b: U): T & U` work safely for callers, yet what happens if both `a` and `b` share a key with different types (e.g., `id: number` vs `id: string`)?

---

### Question 52: How do `keyof` and `typeof` operators work together in TypeScript?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine you have a real configuration object sitting on your desk (`const STATUS_CODES = { ok: 200, notFound: 404 } as const`).
- TypeScript's **`typeof`** takes a *blueprint photo* of that live JavaScript value so the type system can inspect it.
- **`keyof`** reads the list of *all drawer labels* off that blueprint (`"ok" | "notFound"`).
Together, **`keyof typeof OBJ`** lets you derive strict union types **directly from real runtime objects** so your code and types never drift apart!

**2. Technical answer**

- **`keyof T`:** Produces a union of all public property keys of type `T`. (For `{ a: number; b: string }`, `keyof` is `"a" | "b"`; for an index signature `{ [k: string]: number }`, `keyof` is `string | number` because JS coerces numeric object keys to strings!)
- **`typeof value` (type position vs JS expression position!):**
  - **Runtime JS `typeof x`** returns a string (`"string"`, `"object"`, etc.).
  - **Compile-time TS `typeof x`** extracts the **static TypeScript type** of a variable, constant, or function (erased at runtime).
- **`keyof typeof obj`:** Extracts the literal key union of a runtime constant object (pair with `as const` when values must stay literal too!).

**3. Code example**

```ts
// Runtime source of truth:
const ERROR_HTTP_MAP = {
  BAD_REQUEST: 400,
  UNAUTHORIZED: 401,
  FORBIDDEN: 403,
  NOT_FOUND: 404,
  RATE_LIMITED: 429,
} as const;

// 1. Extract union of keys:
type ErrorCode = keyof typeof ERROR_HTTP_MAP;
// "BAD_REQUEST" | "UNAUTHORIZED" | "FORBIDDEN" | "NOT_FOUND" | "RATE_LIMITED"

// 2. Extract union of values:
type ErrorHttpStatus = (typeof ERROR_HTTP_MAP)[ErrorCode];
// 400 | 401 | 403 | 404 | 429

function statusFor(code: ErrorCode): ErrorHttpStatus {
  return ERROR_HTTP_MAP[code];
}

// 3. `typeof` on a function (no need to duplicate its signature type!):
function createLogger(service: string) {
  return {
    info: (msg: string) => console.log(`[${service}] ${msg}`),
  };
}
type Logger = ReturnType<typeof createLogger>;

const logger: Logger = createLogger("orders");
logger.info(`HTTP ${statusFor("NOT_FOUND")}`);
```

**4. Common mistakes / tricky points**

- **Calling `keyof myObject` directly instead of `keyof typeof myObject`:** `myObject` is a *value*, not a type! Always use `keyof typeof myObject`.
- **Confusing JS `typeof` (in an `if` check) with TS `typeof` (in a type annotation):** They share the keyword but exist in different worlds (runtime vs compile time).
- **Forgetting `Object.keys(obj)` returns `string[]`, NOT `(keyof T)[]`:** TypeScript does this intentionally because structural typing allows extra runtime properties on `obj` that aren't declared in `T`!

**5. Memory hook**

"**`typeof`** turns a *value* into a *type*; **`keyof`** turns a *type* into its *keys*—together they eliminate duplicate unions."

**6. Follow-up interview question**

Why does `Object.keys(user)` in TypeScript return `string[]` instead of `(keyof User)[]`, and what is the safest way to iterate over a known `const` map?

---

### Question 53: How do core utility types work: `Partial`, `Required`, `Pick`, `Omit`, `Record`, `ReturnType`, and `Parameters`?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Instead of rewriting slightly different copies of `User` for creation, updates, public responses, and caches, TypeScript gives you a **set of cookie cutters** (utility types) that reshape an existing type automatically. Whenever you add a new field like `phone` to `User`, every derived DTO (`UpdateUserDto`, `PublicUser`, etc.) updates itself immediately!

**2. Technical answer**

| Utility Type | What it does | Typical backend use case |
| :--- | :--- | :--- |
| **`Partial<T>`** | Makes all top-level properties optional (`?`) | `PATCH` update payloads, test overrides |
| **`Required<T>`** | Makes all top-level properties required (`-?`) | Validated config after merging defaults |
| **`Pick<T, K>`** | Keeps **only** keys `K` from `T` | Public DTO (`Pick<User, "id" \| "name">`) |
| **`Omit<T, K>`** | Removes keys `K` from `T` | Create DTO (`Omit<User, "id" \| "createdAt">`) or stripping `passwordHash` |
| **`Record<K, V>`** | Constructs an object mapping keys `K` to values `V` | Role permission tables, lookup maps |
| **`ReturnType<Fn>`** | Extracts the return type of a function type | Inferring service/client/factory return shapes |
| **`Parameters<Fn>`** | Extracts a function's parameter types as a tuple | Wrapping or forwarding args to third-party functions |

*(Bonus: `Awaited<T>` unwraps nested `Promise<T>`, and `Readonly<T>` adds `readonly` shallowly!)*

**3. Code example**

```ts
interface User {
  id: string;
  email: string;
  name: string;
  passwordHash: string;
  bio?: string;
}

// Derive every DTO from a single `User` model:
type CreateUserDto = Omit<User, "id" | "passwordHash"> & { password: string };
type UpdateUserDto = Partial<Pick<User, "name" | "bio">>;
type PublicUser = Omit<User, "passwordHash">;
type Role = "admin" | "member";
type RoleLimits = Record<Role, number>;

const limits: RoleLimits = { admin: 1000, member: 100 };

// Extracting function signatures with ReturnType & Parameters:
async function findUser(id: string, includeDeleted = false): Promise<PublicUser | null> {
  return { id, email: "ada@example.com", name: "Ada" };
}

type FindUserArgs = Parameters<typeof findUser>; // [id: string, includeDeleted?: boolean]
type FindUserResult = Awaited<ReturnType<typeof findUser>>; // PublicUser | null

const sampleArgs: FindUserArgs = ["u_1"];
const update: UpdateUserDto = { name: "Ada Lovelace" };
console.log(limits, sampleArgs, update);
// Type-only check:
const _result: FindUserResult = null;
void _result;
```

**4. Common mistakes / tricky points**

- **Assuming `Partial<T>` is deep:** It only makes *top-level* properties optional! Nested objects inside `T` stay required unless you write a recursive `DeepPartial<T>`.
- **Using `Omit<User, "passwordHash">` for runtime security:** `Omit` only removes `passwordHash` from the *type*! If you return the raw DB row via `res.json(row as PublicUser)`, **`passwordHash` still leaks over HTTP**! Always project fields in SQL (`SELECT id, email, name`) or map explicitly.
- **Passing a typo to `Omit<T, "tyop">`:** Unlike `Pick<T, K>` (which constrains `K extends keyof T`), standard `Omit<T, K extends keyof any>` *silently accepts* misspelled keys!
- **Applying `Omit` or `Pick` directly to a discriminated union:** Flattens the union into only shared properties! Use a distributive helper (`type DistributiveOmit<T, K extends PropertyKey> = T extends unknown ? Omit<T, K> : never`).

**5. Memory hook**

"`Partial`/`Required` toggle `?`; `Pick`/`Omit` slice keys; `Record` builds maps; `ReturnType`/`Parameters` inspect functions—always remember `Omit` won't strip fields at *runtime*!"

**6. Follow-up interview question**

How are `Partial<T>`, `Pick<T, K>`, and `Record<K, V>` actually implemented using mapped types inside TypeScript's `lib.es5.d.ts`?

---

### Question 54: What is type narrowing, and how do built-in guards and custom type predicates (`is`) work?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Suppose a sealed package arrives labeled `string | number | Date | null`. Before calling `.toUpperCase()`, you open the label flap and prove what's inside. **Type narrowing** is TypeScript watching your `if` checks like a hawk (control-flow analysis): once you write `if (typeof x === "string")`, inside that `if` block TypeScript automatically shrinks `x`'s type down to `string`—and in the `else` branch it removes `string` automatically! When built-in checks aren't enough for your domain object, you write a **custom type predicate (`x is ApiError`)** to teach TypeScript your own inspection test.

**2. Technical answer**

**Control-flow type narrowing** refines a wide type into a more specific type inside conditional branches using **type guards**:

- **Built-in guards:**
  - `typeof x === "string" | "number" | "boolean" | "bigint" | "symbol" | "undefined" | "function" | "object"`
  - `x instanceof Date` (for classes/prototypes)
  - `"prop" in x` (checks property presence across object unions)
  - Equality / truthiness checks (`x === null`, `x !== undefined`, `if (x)`)
  - Discriminant field checks (`if (res.ok)`)
  - `Array.isArray(x)`
- **Custom type predicate:** `function isFoo(x: unknown): x is Foo { return ...; }` — tells the compiler that when the function returns `true`, `x` has type `Foo`.
- **Assertion function (TS 3.7+):** `function assertFoo(x: unknown): asserts x is Foo { if (...) throw ... }` — narrows everything *after* the call line!
- **Note (TS 5.5+):** TypeScript can now automatically **infer** type predicates for simple `.filter((x) => x !== null)` callbacks!

**3. Code example**

```ts
interface HttpErrorLike {
  statusCode: number;
  message: string;
}

// Custom type predicate:
function isHttpError(err: unknown): err is HttpErrorLike {
  return (
    typeof err === "object" &&
    err !== null &&
    "statusCode" in err && typeof err.statusCode === "number" &&
    "message" in err && typeof err.message === "string"
  );
}

// Assertion function (throws if invalid, narrows below it):
function assertNonEmpty(value: string | undefined, name: string): asserts value is string {
  if (!value) throw new Error(`${name} is required`);
}

function handleFailure(err: unknown) {
  if (isHttpError(err)) {
    return { status: err.statusCode, body: err.message }; // Narrowed to HttpErrorLike!
  }
  if (err instanceof Error) {
    return { status: 500, body: err.message }; // Narrowed to Error!
  }
  return { status: 500, body: "Unexpected error" };
}

const rawEnv: string | undefined = "postgres://localhost/app";
assertNonEmpty(rawEnv, "DATABASE_URL");
console.log(rawEnv.startsWith("postgres://")); // Narrowed to `string`!
console.log(handleFailure({ statusCode: 429, message: "Too many requests" }));
```

**4. Common mistakes / tricky points**

- **Writing a buggy type predicate:** TypeScript *trusts* the body of `x is Foo` without proving it matches! If `isHttpError` accidentally returned `true` for `{ statusCode: "oops" }`, you've effectively hidden an `as` cast inside a guard.
- **Losing narrowing inside closures / callbacks:** Narrowing on a mutable `let x` or object property may not persist inside a nested callback that runs later—assign to a local `const value = obj.prop` first.
- **In older TypeScript (<5.5):** `items.filter((x) => x !== null)` stayed `(T | null)[]` instead of `T[]`! On TS 5.5+, simple predicates infer automatically; on older versions pass `(x): x is T => x !== null`.

**5. Memory hook**

"Narrowing shrinks wide unions with proof: `typeof` for primitives, `instanceof` for classes, `in` for keys, `x is T` for custom checks."

**6. Follow-up interview question**

Why does `typeof x === "object"` fail to exclude `null` during narrowing, and how does `if (x && typeof x === "object")` handle both `null` and `undefined`?

---

### Question 55: What are discriminated unions, and how do you guarantee exhaustive checks with `never`?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine modelling an API response as a sloppy bag of optional fields: `{ loading?: boolean; data?: User; error?: string }`. Now impossible states become legal—like `{ loading: true, data: user, error: "failed" }` all at the same time! A **discriminated union** makes impossible states **unrepresentable**: every variant shares a common literal tag field (like `status: "loading" | "success" | "error"`) carrying *only* the fields valid for that exact state. And pairing `switch` with `never` guarantees that if a teammate adds a 4th state six months from now, the compiler refuses to build until every handler covers it.

**2. Technical answer**

A **discriminated union** (tagged union) consists of:
1. A union of object types.
2. A **discriminant property** present on every member with a unique **literal type** (string, number, boolean, or symbol—e.g., `type`, `kind`, `status`, `ok`).

When you branch on the discriminant (`if` or `switch`), TypeScript narrows the object type automatically to the exact matching variant.

**Exhaustiveness check:** In the `default` branch (or trailing code), assign the narrowed discriminant value to `const _exhaustive: never = value`. If any union member wasn't handled, TypeScript emits a compile-time error showing exactly which variant was missed!

**3. Code example**

```ts
// Impossible states (e.g., success WITH error, or failure WITH chargeId) cannot exist!
type BillingResult =
  | { status: "charged"; chargeId: string; amountCents: number }
  | { status: "declined"; reason: "insufficient_funds" | "expired_card" }
  | { status: "retry_later"; retryAfterSeconds: number };

function assertNever(x: never): never {
  throw new Error(`Unhandled discriminated union member: ${JSON.stringify(x)}`);
}

function toHttpResponse(result: BillingResult): { code: number; body: object } {
  switch (result.status) {
    case "charged":
      return { code: 200, body: { id: result.chargeId, amount: result.amountCents } };
    case "declined":
      return { code: 402, body: { error: result.reason } };
    case "retry_later":
      return { code: 503, body: { retryAfter: result.retryAfterSeconds } };
    default:
      // Adding `{ status: "requires_3ds"; redirectUrl: string }` breaks compilation here!
      return assertNever(result);
  }
}

console.log(toHttpResponse({ status: "charged", chargeId: "ch_1", amountCents: 1999 }));
```

**4. Common mistakes / tricky points**

- **Using a non-literal discriminant (e.g., `status: string`):** TypeScript cannot narrow because `string` overlaps across variants!
- **Forgetting to enforce exhaustiveness:** Without `assertNever(result)` (or strict return-type check without default), adding a new union member silently falls through to `undefined` or a generic `default` fallback.
- **Returning `Result<T, E>` via optional fields instead of `{ ok: true; value: T } | { ok: false; error: E }`:** Optional bags force awkward `!` non-null assertions everywhere downstream.

**5. Memory hook**

"Make **impossible states unrepresentable** with a shared literal tag—and seal the `switch` with **`assertNever`**."

**6. Follow-up interview question**

How do discriminated unions compare to throwing exceptions for expected business outcomes (like `declined` or `not_found`) in a TypeScript backend service?

---

### Question 56: What are index signatures, and how do they compare to `Record<K, V>` and `Map`?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

When you don't know the exact property names ahead of time (like HTTP headers or feature flags loaded from JSON), an **index signature** (`{ [header: string]: string }`) says *"any string label is allowed here, as long as its value is a string."* **`Record<K, V>`** is cleaner shorthand—especially when you *do* know the exact finite set of keys (`Record<"dev" | "prod", string>`). And **`Map<K, V>`** is the safer **runtime** container whenever keys come from untrusted users or change frequently!

**2. Technical answer**

| Feature | Index Signature (`{ [k: string]: V }`) | `Record<K, V>` | `Map<K, V>` |
| :--- | :--- | :--- | :--- |
| **Fixed union keys (`"a" \| "b"`)?** | No (`string`/`number`/`symbol`/template literal only) | **Yes** (enforces every key exists!) | Runtime only |
| **Open dynamic keys (`string`)** | Yes | Yes (`Record<string, V>`) | Yes |
| **Safe with `"__proto__"` / `"constructor"`?** | No (plain object) | No (plain object) | **Yes!** |
| **`noUncheckedIndexedAccess` aware?** | Returns `V \| undefined` when enabled | Returns `V \| undefined` for `string` keys | Always returns `V \| undefined` on `.get()`! |
| **JSON serializable directly?** | Yes | Yes | No (convert via `Object.fromEntries`) |

*(Note: With default `noUncheckedIndexedAccess: false`, TypeScript **dangerously** types `dict["missing"]` as `V` instead of `V | undefined`! Enabling `noUncheckedIndexedAccess: true` fixes this bug across arrays and index signatures.)*

**3. Code example**

```ts
// 1. Index signature with known fixed fields (all fixed fields must match value type!)
interface EnvConfig {
  NODE_ENV: string;
  PORT: string;
  [extra: string]: string | undefined; // Must be compatible with fixed properties!
}

// 2. Record with union keys (compiler enforces exhaustiveness!)
type Environment = "dev" | "staging" | "prod";
const BASE_URLS: Record<Environment, string> = {
  dev: "http://localhost:3000",
  staging: "https://staging.example.com",
  prod: "https://api.example.com",
};

// 3. Map for untrusted dynamic keys (safe .get() always returns V | undefined!)
const rateCounts = new Map<string, number>();
const key = "ip:203.0.113.10";
rateCounts.set(key, (rateCounts.get(key) ?? 0) + 1);

const env: EnvConfig = { NODE_ENV: "prod", PORT: "8080" };
console.log(BASE_URLS.prod, env.PORT, rateCounts.get(key));
```

**4. Common mistakes / tricky points**

- **Trusting `dict[unknownKey]` without `noUncheckedIndexedAccess`:** Without that compiler flag, `const headers: Record<string, string> = {}; headers.authorization.split(" ")` **compiles cleanly and crashes at runtime**!
- **Adding a fixed property whose type conflicts with the index signature:** `{ id: number; [k: string]: string }` fails because `number` isn't assignable to `string`—widen to `string | number` or nest dynamic keys under `meta: Record<string, string>`.
- **Using `Record<UserRole, number>` when some keys are optional:** Use `Partial<Record<UserRole, number>>`!

**5. Memory hook**

"`Record<Union, V>` for *known keys*; index signatures for *open JSON shapes*; `Map<K, V>` for *untrusted/dynamic runtime keys*—and turn on `noUncheckedIndexedAccess`!"

**6. Follow-up interview question**

Why does `{ [key: string]: number }` allow `obj[123] = 456` in TypeScript without error?

---

### Question 57: How do function overloads work in TypeScript, and when should you use them over union parameters?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine a vending machine where pressing **single slot** returns *one snack*, while pressing **bulk slot** returns a *box of snacks*. A plain union type (`string | string[] => User | User[]`) is blurry—even when you pass one ID, the caller still has to guess whether a single `User` or an array came out! **Function overloads** publish a clear menu of exact input→output pairs right above the single actual implementation function.

**2. Technical answer**

Function overloads declare **multiple public call signatures** followed by **one implementation signature** (which is **hidden** from callers—callers can *only* match the overload signatures above it!).

- **When to prefer overloads:** When the **return type depends precisely on the input type/arity** and callers shouldn't have to narrow a union return (e.g., `findUsers(id: string): Promise<User | null>` vs `findUsers(ids: string[]): Promise<User[]>`).
- **When to prefer unions or generics instead:** If the return type is always the same (or cleanly expressed with a generic/conditional type), **don't** write overloads—union parameters are simpler and handle union-typed arguments automatically!
- **Ordering matters:** TypeScript picks the **first** matching overload from top to bottom—put the **most specific** signatures first.

**3. Code example**

```ts
interface User {
  id: string;
  name: string;
}

// Overload signatures (visible to callers):
function parseDuration(input: number): number;             // already ms -> number
function parseDuration(input: `${number}s` | `${number}m`): number;
function parseDuration(input: string): number | null;      // arbitrary string -> may fail

// Implementation signature (hidden from callers; must be compatible with ALL overloads):
function parseDuration(input: number | string): number | null {
  if (typeof input === "number") return input;
  const match = /^(\d+)(s|m)$/.exec(input);
  if (!match) return null;
  const value = Number(match[1]);
  return match[2] === "s" ? value * 1000 : value * 60_000;
}

const a = parseDuration(500);     // type: number (no null check needed!)
const b = parseDuration("30s");   // type: number (no null check needed!)
const c = parseDuration("bad");   // type: number | null
console.log(a, b, c); // 500 30000 null
```

**4. Common mistakes / tricky points**

- **Forgetting that the implementation signature is invisible:** If you only have overloads `(x: string): void` and `(x: number): void`, calling `fn(val)` where `val: string | number` **fails to compile** unless you also accept `string | number` (or use a union instead of overloads!).
- **Putting the broadest overload first:** `(x: unknown)` above `(x: string)` shadows the specific signature forever.
- **Over-using overloads when a single union parameter works:** TypeScript's own guideline: *"Always prefer parameters with union types instead of overloads when possible."*

**5. Memory hook**

"Overloads link *specific inputs → specific outputs*, most specific first—the implementation line is *invisible* to callers."

**6. Follow-up interview question**

How do you solve the `string | number` union-call problem on overloaded functions without duplicating a 3rd overload signature?

---

### Question 58: How do TypeScript classes, access modifiers (`public`, `private`, `protected`, `readonly`), and `#private` fields compare?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Think of two locks on a diary. TypeScript's **`private`** keyword is a **sticky note saying "Please don't read this"**—your editor and compiler scold teammates who peek, *but once the code runs in Node.js, the sticky note falls off* and anyone (or `JSON.stringify`, or `obj["secret"]`) can read it! JavaScript's **`#private`** field is a **real steel padlock** enforced directly by the V8 engine—even in production JavaScript, nobody outside the class can touch or serialize it.

**2. Technical answer**

| Modifier | Visibility | Enforced at Runtime? | Shows in `Object.keys` / `JSON.stringify`? |
| :--- | :--- | :---: | :---: |
| **`public`** (default) | Everywhere | — | Yes |
| **`protected`** | Class + subclasses | No (TS only) | Yes |
| **`private`** | Class only (not subclasses) | **No (TS only!)** | **Yes!** |
| **`#field`** (ES2022) | Class only (not subclasses) | **Yes (engine-enforced!)** | **No** (hidden from reflection & JSON) |
| **`readonly`** | Assignable only in declaration/constructor | No (TS only) | Yes |

- **Parameter properties:** `constructor(private readonly db: Pool) {}` declares and assigns the property in one line—*note:* this emits runtime code, so it is **disallowed under TS 5.8 `erasableSyntaxOnly` / Node.js native type stripping**!
- **Nominal side-effect:** Two unrelated classes containing `private` or `protected` fields are treated as **nominally distinct** (cannot be substituted even if structurally identical!).

**3. Code example**

```ts
class AuthService {
  readonly issuer = "my-api";   // Compile-time readonly
  private legacyKey = "ts-only"; // Erased at runtime — still serialized by JSON.stringify!
  #signingKey: string;           // True runtime-private slot — hidden from JSON & external reads!

  constructor(signingKey: string) {
    this.#signingKey = signingKey;
  }

  sign(payload: string): string {
    return `${this.issuer}:${payload}:${this.#signingKey.length}:${this.legacyKey.length}`;
  }
}

const svc = new AuthService("super-secret-key");
console.log(svc.sign("u_1"));
console.log(JSON.stringify(svc));
// Output: '{"issuer":"my-api","legacyKey":"ts-only"}'
// Notice: `legacyKey` LEAKED into JSON, `#signingKey` did NOT!

// TypeScript blocks `svc.legacyKey`, yet `(svc as any).legacyKey` still returns "ts-only"!
```

**4. Common mistakes / tricky points**

- **Assuming TS `private` protects secrets from logging/serialization:** `console.log(instance)` and `JSON.stringify(instance)` expose `private` fields! Use `#private` for genuine runtime encapsulation.
- **Using constructor parameter properties with Node.js native type stripping:** `constructor(private db: Db)` fails when Node executes `.ts` directly without compilation because it emits `this.db = db`. Write explicit field declarations for strip-types compatibility.
- **Using `protected` across deep inheritance chains when composition is simpler:** Favor injecting small interfaces/services over deep class hierarchies in Node.js backends.

**5. Memory hook**

"TS `private` is a *compile-time warning*; JS `#private` is a *runtime steel lock* (invisible to `JSON.stringify`)."

**6. Follow-up interview question**

Why does `const a: Foo = new Bar()` fail in TypeScript if both `Foo` and `Bar` have identical `private id: string` fields, even though TypeScript is normally structurally typed?

---

### Question 59: What are abstract classes vs interfaces in TypeScript, and when should you use each?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

An **`interface`** is like a **job description**—it lists *what* methods a payment provider must have (`charge()`, `refund()`), with zero actual code inside. A class can sign as many job descriptions as it wants (`implements PaymentProvider, Loggable`). An **`abstract class`** is like a **half-built template factory**: it includes shared working machinery (retry logic, logging, validation) **plus** a few blank slots marked `abstract` that each specific subclass (`StripeProcessor`, `RazorpayProcessor`) must fill in.

**2. Technical answer**

| Feature | `interface` | `abstract class` |
| :--- | :--- | :--- |
| Exists at runtime? | **No** (completely erased) | **Yes** (real JS class—usable with `instanceof`) |
| Can contain implementation/state? | **No** (shapes only) | **Yes** (fields, constructors, shared methods) |
| Multiple inheritance? | **Yes** (`implements A, B`) | **No** (single `extends Base`) |
| Access modifiers (`protected`, `#private`) | No | **Yes** |
| Can be instantiated with `new`? | No | No (`Cannot create an instance of an abstract class`) |

**Backend guideline:** Default to **`interface` + composition** (lightweight, easy to mock in tests, decoupled!). Use an **`abstract class`** only when multiple closely related subclasses genuinely share non-trivial runtime code or lifecycle state (e.g., template-method pattern for webhook processors or background job workers).

**3. Code example**

```ts
// Interface: pure contract (zero runtime code, trivial to mock!)
interface EmailSender {
  send(to: string, subject: string, body: string): Promise<void>;
}

// Abstract class: shares template workflow + enforces subclass hook
abstract class BaseJob<TPayload> {
  abstract readonly name: string;
  protected abstract process(payload: TPayload): Promise<void>;

  // Shared execution wrapper reused by ALL jobs:
  async run(payload: TPayload): Promise<void> {
    const start = Date.now();
    console.log(`[JOB:${this.name}] started`);
    await this.process(payload);
    console.log(`[JOB:${this.name}] finished in ${Date.now() - start}ms`);
  }
}

class WelcomeEmailJob extends BaseJob<{ email: string }> {
  readonly name = "welcome-email";
  constructor(private readonly mailer: EmailSender) {
    super();
  }

  protected async process(payload: { email: string }): Promise<void> {
    await this.mailer.send(payload.email, "Welcome!", "Glad you're here.");
  }
}

const job = new WelcomeEmailJob({
  send: async (to, subj) => console.log(`Sent "${subj}" -> ${to}`),
});
job.run({ email: "ada@example.com" });
```

**4. Common mistakes / tricky points**

- **Creating an `abstract class` with *only* abstract methods:** That gives you zero runtime reuse while blocking multiple `implements` and leaking an unnecessary class into your bundle—use an `interface`!
- **Forgetting TypeScript `abstract` is NOT enforced in pure JS:** Someone importing compiled JS could still call `new BaseJob()` unless guarded manually in the constructor (`if (new.target === BaseJob) throw ...`).

**5. Memory hook**

"`interface` = *pure contract* (zero runtime, multiple OK); `abstract class` = *shared logic + blank slots* (one parent, real JS class)."

**6. Follow-up interview question**

How does using an `abstract class` vs an `interface` affect dependency injection (DI) containers like NestJS or InversifyJS at runtime?

---

### Question 60: What are the most important `tsconfig.json` compiler options for a strict Node.js backend?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

`tsconfig.json` is the **cockpit control panel** for TypeScript. Out of the box, TypeScript plays it very gentle so old JavaScript codebases can migrate slowly—leaving several warning lights switched off. For a new Node.js backend, flipping on the **strict switches** turns the compiler into a rock-solid co-pilot that catches `null` crashes, out-of-bounds array reads, module-resolution mismatches, and unsafe implicit `any`s *before* you deploy.

**2. Technical answer**

**Core strictness options:**
- `"strict": true` — umbrella flag enabling `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `useUnknownInCatchVariables`, etc.
- `"noUncheckedIndexedAccess": true` — indexes into arrays/records yield `T | undefined` instead of blindly assuming `T` exists!
- `"exactOptionalPropertyTypes": true` — separates omitted keys from explicit `undefined` (great for `PATCH` DTOs).
- `"noImplicitOverride": true` — requires explicit `override` keyword when overriding base class methods.

**Module & runtime target (Node.js 20/22 LTS):**
- `"target": "ES2022"` (or `"ES2023"` for Node 20/22) — emits modern syntax V8 supports natively.
- `"module": "NodeNext"` & `"moduleResolution": "NodeNext"` — matches Node.js's actual ESM/CJS resolution rules (requiring `.js` extensions on relative ESM imports!).
- `"isolatedModules": true` — ensures compatibility with single-file transpilers (`esbuild`, `tsx`, `swc`).
- `"verbatimModuleSyntax": true` — forces explicit `import type { ... }` so type-only imports are cleanly erased.
- `"skipLibCheck": true` — skips re-checking third-party `.d.ts` files for much faster builds.
- `"sourceMap": true` — maps production/debug stack traces back to `.ts` line numbers (pair with `node --enable-source-maps`!).
- **TS 5.8+ bonus:** `"erasableSyntaxOnly": true` if running `.ts` natively in Node.js 22/23+.

**3. Code example**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",

    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,

    "esModuleInterop": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,
    "sourceMap": true
  },
  "include": ["src"]
}
```

**4. Common mistakes / tricky points**

- **Setting `"noEmit": false` while assuming `tsc` rewrites `.ts` import extensions:** `tsc` does **not** transform `./foo.js` paths—under `NodeNext`, write `./foo.js` (or use `allowImportingTsExtensions` + `rewriteRelativeImportExtensions` in TS 5.7+ if desired).
- **Forgetting `"sourceMap": true` + `--enable-source-maps`:** Production crash logs point to `dist/app.js:412` instead of `src/orders.ts:189`.
- **Enabling `"strict"` without `"noUncheckedIndexedAccess"`:** One of the top remaining causes of `TypeError: Cannot read properties of undefined` in strict TS codebases (`users[0].email` when `users` is empty!).
- **Forgetting that `esbuild` / `tsx` do NOT type-check!** Always run `tsc --noEmit` in CI!

**5. Memory hook**

"`strict` + `noUncheckedIndexedAccess` for safety, `NodeNext` for Node honesty, `verbatimModuleSyntax` for clean erasure, and **`tsc --noEmit` in CI**."

**6. Follow-up interview question**

Why does a `tsx src/server.ts` or `esbuild` dev setup happily run code that has glaring TypeScript type errors—and how do you structure `package.json` scripts and CI to prevent shipping broken types?

---

### Question 61: What is the difference between compile-time types and runtime validation (e.g., Zod), and why do backends need both?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Compile-time TypeScript types are like **restaurant menu photos** reviewed before printing—they guarantee the kitchen staff agrees on how dishes are structured. **Runtime validation** (like Zod) is the **security check at the loading dock** inspecting every truck of incoming ingredients before anything enters the kitchen. Attackers, buggy mobile apps, and external webhooks never go through your TypeScript compiler—they send raw JSON straight over HTTP at runtime!

**2. Technical answer**

| Aspect | Compile-time Types (TypeScript) | Runtime Validation (Zod / Valibot / Ajv) |
| :--- | :--- | :--- |
| **When it runs** | Build / dev time (`tsc`) | Every time untrusted data enters the app |
| **Protects against** | Internal developer bugs, typos, refactors | Malicious/malformed HTTP payloads, env vars, DB/external API drift |
| **Exists in emitted JS?** | **No (erased completely)** | **Yes (executable code)** |
| **Cost** | Zero runtime CPU | Small validation cost at I/O boundaries |

**Where runtime validation is mandatory:** HTTP `req.body` / `req.params` / `req.query`, `process.env` at startup, third-party API/webhook responses, message-queue events, and JSON columns read from DB/Redis.

**Best practice — Single Source of Truth:** Define the **runtime schema first** (e.g., Zod) and **derive the static TypeScript type** via `z.infer<typeof Schema>` so validation and types can *never* drift apart!

**3. Code example**

```ts
import { z } from "zod";

// 1. Define runtime schema ONCE (validates structure, formats, ranges, AND coerces!)
const CreateOrderSchema = z.object({
  customerId: z.string().uuid(),
  items: z
    .array(
      z.object({
        sku: z.string().min(1),
        qty: z.number().int().positive().max(100),
      })
    )
    .min(1),
  couponCode: z.string().trim().toUpperCase().optional(),
});

// 2. Derive compile-time TS type automatically — zero duplication!
type CreateOrderInput = z.infer<typeof CreateOrderSchema>;

function parseCreateOrder(rawBody: unknown): CreateOrderInput {
  // Throws ZodError (or use `.safeParse()` for graceful 400 responses!)
  return CreateOrderSchema.parse(rawBody);
}

// Usage at boundary (e.g., Express controller):
const result = CreateOrderSchema.safeParse({
  customerId: "not-a-uuid",
  items: [{ sku: "BOOK-1", qty: -5 }],
});

if (!result.success) {
  console.log("400 Bad Request:", result.error.flatten().fieldErrors);
}
```

**4. Common mistakes / tricky points**

- **Typing Express handlers as `(req: Request<{}, {}, CreateOrderDto>, res)` without validating:** Gives developers a **false sense of safety**—an attacker can still send `{ qty: -99999 }` or `{ items: "nope" }`!
- **Validating internal trusted function calls unnecessarily:** Validate strictly at **trust boundaries** (HTTP, env, queues, external APIs); inside your domain layer, let TypeScript types carry that verified guarantee without re-running Zod on every helper call.
- **Using `.parse()` without error mapping:** Unhandled `ZodError` becomes a `500 Internal Server Error` instead of a clean `400 Bad Request`—use `.safeParse()` or map `ZodError` in your error-handling middleware!
- **Not validating unknown/extra fields:** By default Zod strips unknown keys (good for preventing mass-assignment bugs like `{ role: "admin" }`!).

**5. Memory hook**

"TypeScript checks **your code**; Zod checks **the internet**—define the schema once and infer the type with `z.infer`."

**6. Follow-up interview question**

How do `z.object(...).strip()`, `.strict()`, and `.passthrough()` differ in Zod—and which one helps protect against **mass-assignment** vulnerabilities on a `PATCH /users/:id` endpoint?

### TypeScript Advanced (Q62–Q70)

---

### Question 62: How do mapped types work (including key remapping with `as` and modifiers `+`/`-` `readonly`/`?`)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Think of a **mapped type** like a `for` loop for *types*. Just like `Object.entries(obj).map(...)` walks over every key of a JavaScript object at runtime to produce a transformed object, `{ [K in keyof T]: ... }` walks over every property key of a **type** at compile time—adding or removing `readonly` or `?`, wrapping values in `Promise<...>`, or even **renaming/filtering keys** with `as`!

**2. Technical answer**

A **mapped type** iterates over a union of keys `K` to produce a new object type:
```ts
type Mapped<T> = {
  [K in keyof T]: Transform<T[K]>;
};
```
**Key advanced features:**
- **Mapping modifiers:**
  - `+readonly` / `-readonly` — add or strip `readonly`
  - `+?` / `-?` — add or strip optionality (how `Partial<T>` and `Required<T>` are implemented!)
- **Key remapping with `as` (TS 4.1+):** Rename keys using template literal types (`get${Capitalize<string & K>}`), OR **filter out keys** by remapping them to **`never`**!
- **Homomorphic preservation:** Mapped types over `keyof T` automatically preserve `readonly` and `?` modifiers from `T` unless explicitly overridden.

**3. Code example**

```ts
// 1. How built-in Partial, Required, and Mutable work under the hood:
type MyPartial<T> = { [K in keyof T]?: T[K] };
type MyRequired<T> = { [K in keyof T]-?: T[K] };
type Mutable<T> = { -readonly [K in keyof T]: T[K] };

// 2. Key remapping: generate getter methods for any DTO!
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

// 3. Filtering keys by VALUE type (impossible with simple Pick/Omit!):
type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K];
};

interface Config {
  readonly host: string;
  port: number;
  debug?: boolean;
  region: string;
}

type ConfigGetters = Getters<Required<Config>>;
// { getHost: () => string; getPort: () => number; getDebug: () => boolean; getRegion: () => string }

type StringConfigs = PickByValue<Config, string>;
// { readonly host: string; region: string }

type EditableConfig = Mutable<Config>;
const editable: EditableConfig = { host: "localhost", port: 3000, region: "us-east-1" };
editable.host = "0.0.0.0"; // Allowed because `-readonly` removed the modifier!
console.log(editable.host);
// Type-only sanity checks:
const _s: StringConfigs = { host: "a", region: "b" };
type _Assert = ConfigGetters["getPort"];
void _s;
```

**4. Common mistakes / tricky points**

- **Forgetting `string & K` in template literal key remapping:** `keyof T` includes `string | number | symbol`, and `symbol` can't be placed inside a template literal! Intersecting `string & K` narrows away symbols/numbers cleanly.
- **Losing homomorphic behavior when using `K in Keys` instead of `K in keyof T`:** Mapped types written over a separate generic `K` don't automatically copy `?`/`readonly` from `T`.
- **Creating unreadably complex mapped types for simple DTOs:** Use built-ins (`Pick`, `Omit`, `Partial`) first; reserve custom mapped types for genuinely reusable library/framework helpers.

**5. Memory hook**

"`{ [K in keyof T as NewKey]: NewVal }` is `.map()` for types—`+`/`-` toggle `readonly` and `?`, and remapping a key to **`never`** filters it out."

**6. Follow-up interview question**

How would you write a `Nullable<T>` mapped type that allows `null` on every property—and a `DeepReadonly<T>` type that handles nested objects without breaking `Date`, `Function`, or `Promise`?

---

### Question 63: How do conditional types, distributivity, and the `infer` keyword work?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

If mapped types are `for` loops for types, **conditional types** (`T extends U ? X : Y`) are **`if / else` statements for types**. The **`infer`** keyword is like **regex capture groups inside that `if`**: *"If `T` looks like a `Promise<something>`, capture that `something` as `R` and hand it back!"* And **distributivity** means when you pass a union (`A | B`) to a naked type parameter `T`, TypeScript automatically runs the `if/else` **separately on `A` and `B`** and joins the results back into a union—just like `.map()`!

**2. Technical answer**

Syntax: `T extends U ? TrueBranch : FalseBranch`

- **Distributive conditional types:** When `T` is a **naked** (unwrapped) type parameter and receives a union `A | B`, TS distributes it: `(A extends U ? X : Y) | (B extends U ? X : Y)`.
  - That's how `Exclude<T, U>` works: `T extends U ? never : T` drops matching union members!
  - **How to disable distributivity:** Wrap both sides in a tuple: **`[T] extends [U] ? X : Y`**!
  - Classic surprise: passing `never` to a naked distributive conditional evaluates to **`never`** (the empty union distributes 0 times!).
- **The `infer` keyword:** Introduces a type variable inside the `extends` clause to extract nested types (return types, element types, awaited values, function parameters, template literal parts).

**3. Code example**

```ts
// 1. Extracting inner types with `infer` (how ReturnType & Awaited work!)
type MyReturnType<T> = T extends (...args: never[]) => infer R ? R : never;
type UnwrapArray<T> = T extends readonly (infer Item)[] ? Item : T;
type UnwrapPromise<T> = T extends Promise<infer Inner> ? UnwrapPromise<Inner> : T;

// 2. Distributivity in action:
type MyExclude<T, U> = T extends U ? never : T;
type NonErrorStatus = MyExclude<"idle" | "ok" | "error", "error">; // "idle" | "ok"

// 3. Disabling distributivity with tuples `[T] extends [U]`:
type IsUnionMemberStringDist<T> = T extends string ? "yes" : "no";
type IsWholeTypeStringNoDist<T> = [T] extends [string] ? "yes" : "no";

type A = IsUnionMemberStringDist<string | number>; // "yes" | "no"  (distributed!)
type B = IsWholeTypeStringNoDist<string | number>; // "no"            (checked as a whole!)

// 4. Backend example: extract route response payload from an async controller
async function getUser() {
  return { id: "u_1", email: "ada@example.com" };
}
type UserPayload = UnwrapPromise<MyReturnType<typeof getUser>>; // { id: string; email: string }
type FirstTag = UnwrapArray<string[]>; // string

// Compile-time checks:
const _check: [UserPayload, FirstTag, NonErrorStatus, A, B] = [
  { id: "1", email: "a@b.com" },
  "node",
  "ok",
  "yes",
  "no",
];
void _check;
```

**4. Common mistakes / tricky points**

- **Forgetting `IsNever<T>` needs tuple wrapping:** `type IsNever<T> = T extends never ? true : false;` returns **`never`** (NOT `true`!) when passed `never` because the empty union distributes zero times! Write `[T] extends [never] ? true : false`.
- **Using `(...args: any[])` instead of `(...args: never[])` in utility constraints:** `any[]` weakens safety inside conditional types; modern TS stdlib often uses `any` carefully when variance demands it, so understand contravariance (Q66).
- **Recursive conditional depth limits:** Deep recursion can hit `Type instantiation is excessively deep and possibly infinite`—keep type-level logic shallow and practical.

**5. Memory hook**

"`T extends U ? X : Y` is **ternary for types**; `infer R` **captures** what matched; wrap `[T] extends [U]` to stop **distributing** over unions."

**6. Follow-up interview question**

Why does `type Check<T> = T extends never ? true : false; type R = Check<never>;` evaluate to `never` instead of `true`?

---

### Question 64: What are template literal types, and how can they model routes, events, or config keys safely?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Template literal types bring JavaScript's backtick strings (`` `user:${id}` ``) into the **type system**. Instead of typing event names or Express route params as loose `string`, you can build **exact pattern rules**—like requiring HTTP headers to start with `"x-"`, event names to be `"order.created" | "order.cancelled"`, or even **extracting `:id` parameter names directly out of a route string** like `"/users/:userId/orders/:orderId"`!

**2. Technical answer**

**Template literal types (TS 4.1+)** combine literal strings and unions inside backticks, generating the **Cartesian product** when unions are interpolated.

Built-in **intrinsic string manipulation types**: `Uppercase<S>`, `Lowercase<S>`, `Capitalize<S>`, `Uncapitalize<S>`.

When combined with **conditional types + `infer`**, template literal types can **parse** string formats at compile time (e.g., extracting Express/Fastify `:param` names from route paths, validating dotted config paths, typing Redis key prefixes).

**3. Code example**

```ts
// 1. Cartesian product for strongly typed domain events:
type Entity = "order" | "invoice";
type Action = "created" | "updated" | "deleted";
type DomainEvent = `${Entity}.${Action}`;
// "order.created" | "order.updated" | "order.deleted" | "invoice.created" | ...

// 2. Pattern-constrained strings (Redis key prefixes / custom headers):
type CacheKey = `cache:${string}:${string}`;
const userKey: CacheKey = "cache:user:u_42";
// const badKey: CacheKey = "user:u_42"; // Compile error!

// 3. Parsing route parameters directly from URL pattern strings!
type ExtractParams<Path extends string> =
  Path extends `${string}:${infer Param}/${infer Rest}`
    ? { [K in Param | keyof ExtractParams<`/${Rest}`>]: string }
    : Path extends `${string}:${infer Param}`
      ? { [K in Param]: string }
      : {};

function registerGet<P extends string>(
  path: P,
  handler: (params: ExtractParams<P>) => void
) {
  console.log("Registered GET", path);
  void handler;
}

registerGet("/users/:userId/orders/:orderId", (params) => {
  // `params` is automatically inferred as { userId: string; orderId: string }!
  console.log(params.userId, params.orderId);
});
console.log(userKey);
```

**4. Common mistakes / tricky points**

- **Union explosion:** Interpolating 4 unions of 20 strings each creates $20^4 = 160,000$ union members—crashing `tsc` with *"Expression produces a union type that is too complex to represent"*!
- **Confusing compile-time pattern types with runtime regex:** `CacheKey = \`cache:${string}\`` still won't stop malformed strings from arriving over HTTP at runtime—pair with Zod `.startsWith()` / `.regex()`.
- **Greedy inference edge cases:** Remember string `infer` matches minimally up to the first separator (`/`).

**5. Memory hook**

"Template literal types are **backticks for types**—they build structured event names, key prefixes, and even parse `:params` out of routes."

**6. Follow-up interview question**

How would you type a typed `env` getter or i18n `t(key)` helper using recursive template literal types so `"db.host"` and `"db.pool.max"` autocomplete safely?

---

### Question 65: How does structural typing ("duck typing") work in TypeScript, and how do you simulate nominal typing with branded types?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

In **nominal** languages (Java, C#), two classes `UserId` and `OrderId` can never be swapped just because they both wrap a string—their **names** keep them separate. TypeScript is **structural** (*"if it walks like a duck and quacks like a duck, it's a duck"*): if `UserId` is just `type UserId = string` and `OrderId = string`, TypeScript happily lets you pass an `orderId` into `deleteUser(userId)`—a terrifying production bug! **Branded (opaque) types** staple an invisible compile-time tag onto the string so `UserId` and `OrderId` can never be mixed up, with **zero runtime cost**.

**2. Technical answer**

- **Structural typing:** Type compatibility depends purely on the **shape (members)** of a type, not its declaration name.
  - **Excess property check:** Only triggers on **fresh object literals** assigned directly to a typed variable/parameter—assigning through an intermediate variable (`const x = { id: 1, extra: 2 }; fn(x)`) passes!
- **Branded (nominal/opaque) types:** Intersect a primitive with a phantom property (typically using a `unique symbol` so callers can't accidentally forge `{ __brand: "UserId" }`).
  - Zero runtime allocation—the brand exists **only at compile time**.
  - Pair with a **smart constructor / type guard / Zod `.brand()`** at trust boundaries so values are validated *once* when entering the system.

**3. Code example**

```ts
declare const brand: unique symbol;
type Brand<T, Name extends string> = T & { readonly [brand]: Name };

type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;
type Cents = Brand<number, "Cents">;

// Smart constructors (validate once at the boundary!)
const asUserId = (raw: string): UserId => {
  if (!raw.startsWith("usr_")) throw new Error("Invalid UserId");
  return raw as UserId;
};
const asOrderId = (raw: string): OrderId => {
  if (!raw.startsWith("ord_")) throw new Error("Invalid OrderId");
  return raw as OrderId;
};

function cancelOrder(userId: UserId, orderId: OrderId, refund: Cents) {
  console.log(`User ${userId} cancelled ${orderId} for ${refund}c`);
}

const uid = asUserId("usr_10");
const oid = asOrderId("ord_99");
cancelOrder(uid, oid, 1500 as Cents);

// cancelOrder(oid, uid, 1500 as Cents); // COMPILE ERROR! Swapped UserId & OrderId caught!
// cancelOrder("usr_10", oid, 1500 as Cents); // COMPILE ERROR! Raw unvalidated string rejected!
```

*(Bonus: Zod supports this natively with `z.string().uuid().brand<"UserId">()`!)*

**4. Common mistakes / tricky points**

- **Using plain `type UserId = string` expecting safety:** It's just an alias—zero protection against swapping `userId` and `orderId`!
- **Using a string literal property `{ __brand: "UserId" }` vs `unique symbol`:** A `unique symbol` brand prevents accidental collisions with real object properties and hides `__brand` from IDE autocomplete on the string value.
- **Forgetting excess property checks only apply to *fresh* literals:** Don't rely on structural typing to "strip" extra properties from runtime objects (e.g., leaking `passwordHash` when returning a DB row typed as `PublicUser`!).

**5. Memory hook**

"TypeScript checks **shape, not name**—add a zero-cost **branded type** (`unique symbol`) so `UserId` and `OrderId` can never swap places."

**6. Follow-up interview question**

If you pass a `User` object that *also* contains `passwordHash` into `res.json(user)` where the helper accepts `PublicUser`, why does TypeScript allow it without any compile error—and how can you prevent that leak?

---

### Question 66: What are variance (covariance, contravariance, bivariance) and `strictFunctionTypes` in TypeScript?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Suppose `Dog` is a subtype of `Animal` (every dog is an animal, not every animal is a dog).
- **Covariance (outputs / return types):** A promise to return a `Dog` (`() => Dog`) safely satisfies someone asking for an `Animal` (`() => Animal`)—same direction!
- **Contravariance (inputs / function parameters):** A vet who can treat **any `Animal`** (`(a: Animal) => void`) can safely replace a vet who only treats **`Dog`s** (`(d: Dog) => void`)—*opposite* direction! Replacing an `Animal` vet with a `Dog`-only vet would crash the moment a `Cat` walks in!
- **Bivariance (legacy unsafe mode):** Allowing *both* directions—that's why TypeScript introduced `strictFunctionTypes` to catch unsafe callback substitutions!

**2. Technical answer**

| Variance | Direction (`Sub` <: `Super`) | Where it applies in TS |
| :--- | :--- | :--- |
| **Covariant** | `F<Sub>` <: `F<Super>` (same direction) | Function **return types**, `Promise<T>`, `readonly T[]` |
| **Contravariant** | `F<Super>` <: `F<Sub>` (reversed!) | Function **parameter types** (under `strictFunctionTypes: true`) |
| **Invariant** | Neither direction | **Mutable** containers in sound systems (TS leaves `T[]` unsoundly covariant for ergonomics!) |
| **Bivariant** | Both directions (unsound!) | **Method syntax** (`handle(e: E): void`) in interfaces/classes—even with `strictFunctionTypes: true`! |

**Huge TypeScript nuance:** Property syntax (`onEvent: (e: E) => void`) **IS** checked strictly (contravariantly) under `strictFunctionTypes: true`. Method syntax (`onEvent(e: E): void`) remains intentionally **bivariant** (so `Array<Dog>` stays assignable to `Array<Animal>` for `.push()` etc.).

**3. Code example**

```ts
interface AppEvent { type: string; }
interface OrderEvent extends AppEvent { orderId: string; }

// Property syntax -> CONTRAVARIANT under strictFunctionTypes:
type HandlerProp = (event: OrderEvent) => void;

const handleAnyEvent = (e: AppEvent) => console.log(e.type);
const handleOrderOnly = (e: OrderEvent) => console.log(e.orderId.toUpperCase());

const okHandler: HandlerProp = handleAnyEvent; // OK! Accepts wider supertype `AppEvent`
// const bad: (e: AppEvent) => void = handleOrderOnly; // ERROR under strictFunctionTypes!
// (Passing a plain AppEvent without `orderId` would crash on `.toUpperCase()`!)

// Method syntax is BIVARIANT even under strictFunctionTypes (watch out!):
interface EventListenerBivariant {
  handle(event: AppEvent): void;
}
const bivariantDanger: EventListenerBivariant = {
  handle(e: OrderEvent) { console.log(e.orderId.toUpperCase()); }, // Compiles silently!
};

// Safe call works when an OrderEvent is passed:
okHandler({ type: "order.created", orderId: "ord_1" });
// Calling bivariantDanger.handle({ type: "ping" }) would CRASH at runtime!
void bivariantDanger;
```

**4. Common mistakes / tricky points**

- **Forgetting TypeScript's mutable array soundness hole:** `const dogs: Dog[] = []; const animals: Animal[] = dogs; animals.push(new Cat());` **compiles cleanly** in TS and breaks `dogs` at runtime! Use `readonly T[]` when you don't need mutation.
- **Using method syntax on strict callback interfaces:** Prefer property arrow syntax (`onError: (err: AppError) => void`) when you want strict contravariant checking!
- **Explicit variance annotations (TS 4.7+):** In complex generic libraries, `in T` (contravariant), `out T` (covariant), and `in out T` (invariant) document intent and dramatically speed up `tsc`.

**5. Memory hook**

"**Outputs** are **co**variant (same way); **inputs** are **contra**variant (flip it)—and **property syntax** stays strict while **method syntax** is bivariant."

**6. Follow-up interview question**

Why did TypeScript intentionally keep *method syntax* bivariant even when `strictFunctionTypes` is turned on (hint: think about `Array.prototype.push` and `MouseEvent` handlers)?

---

### Question 67: How do you properly configure and type an Express.js application (Request, Response, Middleware, error handler, `locals`/declaration merging)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Express was originally written in plain JavaScript, so its `Request` object doesn't know what `req.user` your auth middleware attached, or what shape `req.body` and `res.json()` should have. Typing Express cleanly works like adding **custom sleeves to a passport**: you use **declaration merging** (`declare global { namespace Express { ... } }`) to teach TypeScript about middleware-attached properties like `req.user` and `req.requestId`, and you explicitly type `Request`/`Response` generics (paired with runtime validation!) so routes stay safe end-to-end.

**2. Technical answer**

Core `@types/express` typing patterns:
1. **`Request<Params, ResBody, ReqBody, ReqQuery, Locals>`** — 5 generic parameters for route handlers (avoid typing `ReqBody` without validating it first with Zod!).
2. **Global declaration merging:** Extend `Express.Request` (for `req.user`, `req.requestId`) or `Express.Locals` (for request-scoped state) inside a `src/types/express.d.ts` file included in `tsconfig.json`.
   - Always make middleware-attached fields like `user?: AuthUser` **optional** on the global `Request`, since unauthenticated routes won't have it!
3. **Middleware typing:** `RequestHandler` (3 args: `req, res, next`).
4. **Error-handling middleware typing:** **`ErrorRequestHandler`** (**4 args**: `err: unknown, req, res, next`) — Express identifies error middleware strictly by `fn.length === 4`!
5. **Typed `res.locals`:** Cleaner alternative to mutating `req` directly when passing typed data between middlewares.

**3. Code example**

```ts
// --- src/types/express.d.ts ---
export interface AuthUser {
  id: string;
  role: "admin" | "member";
}

declare global {
  namespace Express {
    interface Request {
      requestId?: string;
      user?: AuthUser; // Optional because public routes don't run auth middleware!
    }
  }
}

// --- src/app.ts ---
import express, {
  type Request,
  type Response,
  type NextFunction,
  type RequestHandler,
  type ErrorRequestHandler,
} from "express";

const app = express();
app.use(express.json());

// Standard middleware
const attachRequestId: RequestHandler = (req, res, next) => {
  req.requestId = crypto.randomUUID();
  res.setHeader("x-request-id", req.requestId);
  next();
};
app.use(attachRequestId);

// Route handler with typed params & response body:
app.get(
  "/users/:id",
  (req: Request<{ id: string }, { id: string; role: string } | { error: string }>, res) => {
    if (!req.user) {
      res.status(401).json({ error: "Unauthorized" });
      return;
    }
    res.json({ id: req.params.id, role: req.user.role });
  }
);

// Error-handling middleware: MUST keep all 4 params (even unused `next`)!
const errorHandler: ErrorRequestHandler = (err: unknown, req: Request, res: Response, _next: NextFunction) => {
  const message = err instanceof Error ? err.message : "Internal Server Error";
  res.status(500).json({ error: message, requestId: req.requestId });
};
app.use(errorHandler);
```

**4. Common mistakes / tricky points**

- **Marking `req.user: AuthUser` as *required* globally:** Lies to TypeScript inside public routes (login, health check), causing `TypeError` when accessed before auth runs! Keep it optional, or narrow with a dedicated helper/type guard.
- **Omitting unused `_next` from the error handler:** `(err, req, res) => {}` has `fn.length === 3`, so Express treats it as **normal middleware** and **never invokes it for errors**!
- **Putting `express.d.ts` outside `tsconfig.json`'s `include` or forgetting `export {}`:** Note that without at least one top-level `import`/`export`, `declare global` errors out; include `src/types` in `tsconfig.json`.
- **Returning `res.json(...)` inside `@types/express` v5 handlers:** Under newer `@types/express`, route handlers expect `void | Promise<void>`, so prefer `res.status(401).json(...); return;` rather than `return res.status(401).json(...)`!

**5. Memory hook**

"Augment `Express.Request` with **optional** fields via `declare global`, keep **`_next`** in error handlers (4 params!), and never return `res.json()`."

**6. Follow-up interview question**

How does `AsyncLocalStorage` (Node.js `node:async_hooks`) compare to attaching `req.requestId` via Express declaration merging when you need `requestId` inside deep service/repository functions?

---

### Question 68: How do you design end-to-end typed API contracts (request validation, DTOs, typed responses, error envelopes)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Imagine building a bridge from both sides without sharing blueprints—the backend team sends `{ user_name: "Ada" }` while the frontend expects `{ userName: "Ada" }`, and it fails only when real users cross the bridge. An **end-to-end typed API contract** uses **one shared blueprint** (OpenAPI, Zod schemas, tRPC, or shared contract package) so **request validation**, **server handler types**, **response envelopes**, and **client SDK types** stay locked in sync automatically!

**2. Technical answer**

A production backend contract cleanly separates **four distinct shapes** (never expose raw database ORM entities directly!):
1. **Persistence / DB model:** Internal schema (`passwordHash`, `deletedAt`, snake_case columns).
2. **Input DTOs (validated with Zod/Valibot/JSON Schema):** Strictly separated for `params`, `query`, `body`—explicitly forbidding server-owned fields like `role`, `id`, `createdAt`.
3. **Output DTOs (explicitly mapped):** Only fields allowed to cross the wire (prevents accidental PII/secret leaks!).
4. **Standardized Response / Error Envelope:** Consistent shape (e.g., RFC 9457 `Problem Details` or `{ data, meta }` / `{ error: { code, message, details, requestId } }`).

**Popular end-to-end strategies:**
- **Contract-first OpenAPI (REST):** Generate TS client/server types from `openapi.yaml` (or generate OpenAPI from Zod via `zod-to-openapi` / Hono OpenAPI / Fastify TypeBox).
- **Schema-first RPC (monorepo TS):** **tRPC** or **Hono RPC** shares server router types straight to frontend consumers with zero codegen step!

**3. Code example**

```ts
import { z } from "zod";

// Shared API contract module (can be published or shared in a monorepo):
export const CreatePostContract = {
  body: z.object({
    title: z.string().min(3).max(120),
    content: z.string().min(1),
  }),
  response: z.object({
    id: z.string().uuid(),
    title: z.string(),
    createdAt: z.string().datetime(),
  }),
};

// Standardized error envelope:
export interface ApiErrorEnvelope {
  error: {
    code: "VALIDATION_ERROR" | "UNAUTHORIZED" | "NOT_FOUND" | "INTERNAL_ERROR";
    message: string;
    requestId: string;
    details?: Record<string, string[]>;
  };
}

// Explicit DB -> Output DTO mapper (never spread raw DB rows!):
interface PostRow {
  id: string;
  title: string;
  content: string;
  internalModerationFlag: boolean;
  createdAt: Date;
}

type PostResponseDto = z.infer<typeof CreatePostContract.response>;

function toPostDto(row: PostRow): PostResponseDto {
  return {
    id: row.id,
    title: row.title,
    createdAt: row.createdAt.toISOString(),
  };
}

console.log(
  toPostDto({
    id: "123e4567-e89b-12d3-a456-426614174000",
    title: "Typed APIs",
    content: "Body",
    internalModerationFlag: false,
    createdAt: new Date("2026-01-01T00:00:00Z"),
  })
);
```

**4. Common mistakes / tricky points**

- **Returning raw Prisma/TypeORM/Mongoose models straight in `res.json(user)`:** Silently leaks newly added internal columns (e.g., `mfaSecret`, `stripeCustomerId`) and tightly couples your public API to database migrations!
- **Sharing a single `User` type for DB, Create, Update, and Response:** Breaks immediately as soon as fields are optional on update, hidden on output, or auto-generated on create.
- **Letting `Date` silently serialize vs typing it as `Date` in client DTOs:** Over JSON, `Date` becomes an **ISO `string`**! Type wire-format DTO timestamps as `string`, not `Date`.

**5. Memory hook**

"Never leak raw DB rows—separate **DB model → Input schema → Output DTO → Error envelope**, and keep JSON dates typed as `string`."

**6. Follow-up interview question**

How would you choose between **OpenAPI + generated types** vs **tRPC** for a startup with a TypeScript web app *and* a planned native iOS/Android mobile app?

---

### Question 69: What is the `satisfies` operator (TS 4.9+), and how does it differ from type annotations and `as`?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Imagine filling out a color palette object: `{ primary: "#0055ff", warning: [255, 165, 0] }`.
- With a **type annotation** (`const palette: Record<string, string | number[]> = ...`), TypeScript checks the palette—*but then forgets* that `palette.primary` is a `string` and `palette.warning` is a `number[]`, so `palette.primary.toUpperCase()` errors out!
- With **`as`**, TypeScript stops checking typos and lets invalid values sneak through.
- With **`satisfies`** (`const palette = { ... } satisfies Record<string, string | number[]>`), TypeScript gives you the **best of both worlds**: it **validates** every key and value against the contract *and* **keeps the exact narrow inferred type** of every property!

**2. Technical answer**

| Approach | Validates shape & typos? | Preserves narrow literal / property types? | Safe for runtime? |
| :--- | :---: | :---: | :---: |
| `: Type` annotation | Yes | **No** (widens variable to `Type`) | Yes |
| `as Type` assertion | Weak / **unsafe** | No (overrides to `Type`) | No |
| **`satisfies Type`** (TS 4.9+) | **Yes!** | **Yes!** (keeps exact inferred type) | Yes |

Combining **`as const satisfies Type`** is now the gold-standard pattern in TypeScript for configuration maps, route tables, permission matrices, and error registries!

**3. Code example**

```ts
type RouteConfig = Record<string, { method: "GET" | "POST"; auth: boolean }>;

// 1. Type annotation loses exact keys & literal types:
const routesAnnotated: RouteConfig = {
  health: { method: "GET", auth: false },
};
// routesAnnotated.helth; // Allowed by Record<string, ...>! No typo error on access!

// 2. `satisfies` validates against RouteConfig AND keeps exact keys & literals!
const routes = {
  health: { method: "GET", auth: false },
  createOrder: { method: "POST", auth: true },
  // broken: { method: "GTE", auth: true }, // COMPILE ERROR caught right here!
} as const satisfies RouteConfig;

// Exact key autocomplete + exact literal type `"GET"`:
const healthMethod: "GET" = routes.health.method;
// routes.helth; // COMPILE ERROR: Property 'helth' does not exist!
console.log(healthMethod, routes.createOrder.auth);
```

**4. Common mistakes / tricky points**

- **Expecting `satisfies` to widen missing optional keys or mutate the value:** `satisfies` never changes the emitted JS or widens the inferred type—it only *verifies* assignability.
- **Using `satisfies` when you *want* a wider mutable variable:** E.g., `let status = "idle" satisfies Status;` still infers `"idle"` (so later assigning `status = "loading"` fails!). Use `: Status` when reassignment across the union is needed.
- **Using `satisfies` on pre-TS-4.9 codebases:** Upgrade to TS 4.9+ (all modern setups use TS 5.x).

**5. Memory hook**

"`satisfies` says **'check it matches this contract, without forgetting its exact narrow type'**—pair with `as const` for rock-solid configs."

**6. Follow-up interview question**

In `const config = { timeout: 5000 } satisfies Partial<Options>;`, what type does `config.timeout` have—`number` or `number | undefined`—and why would `const config: Partial<Options> = ...` behave differently?

---

### Question 70: How do TypeScript compilation, module resolution (`NodeNext`, `Bundler`), `declaration` files (`.d.ts`), and Node.js native type stripping (Node 22+) work?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

There are now **three different ways** your `.ts` code reaches Node.js:
1. **Classic `tsc` build:** Translates `.ts` → `.js` (plus `.d.ts` header cards so consumers get autocomplete) and checks every type along the way.
2. **Bundler / fast transpiler (`esbuild`, `tsx`, `tsup`, `swc`):** Quickly strips types per file to run/bundle super fast—*without* checking types (you still run `tsc --noEmit` in CI!).
3. **Node.js native type stripping (Node 22.6+ flag / Node 23.6+ default):** Node itself erases type annotations straight in memory (replacing them with whitespace so line numbers stay identical!)—requiring **erasable-only** TS syntax (no `enum` or parameter properties!).

**2. Technical answer**

- **Compilation pipeline (`tsc`):** Parse → Bind → Check (type-checker) → Emit (`.js`, `.d.ts`, `.js.map`). Remember: **`tsc` emits JS even on type errors unless `"noEmitOnError": true` is set!**
- **Module resolution modes:**
  - **`NodeNext`:** Mirrors Node.js's exact ESM & CJS algorithm (respects `package.json` `"type"`, `"exports"`, and requires `.js`/`.mjs`/`.cjs` extensions on relative ESM imports!). Always use this for Node.js runtime apps & published Node libraries.
  - **`Bundler`:** For apps bundled by Vite/esbuild/Webpack (allows extensionless imports and `exports` conditions, paired with `noEmit: true`).
  - **`Node` (legacy `node10`):** Deprecated for modern ESM/package `exports`—avoid in new projects.
- **Declaration files (`.d.ts`):** Pure type signatures generated with `"declaration": true` (no runtime JS). Used for:
  1. Publishing typed npm packages (`"types"` / `"exports"` field in `package.json`).
  2. Writing ambient types for untyped JS packages or global augmentations.
- **Node.js native TypeScript execution (version-dependent!):**
  - Node **22.6+:** `node --experimental-strip-types app.ts` (unflagged by default starting in Node **23.6+** / Node 22.18+).
  - **Does NOT type-check**, only strips **erasable** syntax (types, interfaces, type imports). Rejects `enum`, `namespace` with values, and constructor parameter properties unless `--experimental-transform-types` is passed.
  - Pair with **TS 5.8's `"erasableSyntaxOnly": true`** so your editor warns immediately if someone writes non-strippable syntax!

**3. Code example**

```ts
// Example: strip-types-compatible TypeScript module (works in Node 22/23+ AND tsc!)
import type { IncomingMessage } from "node:http"; // `import type` cleanly erased!

export interface HealthStatus {
  ok: true;
  uptimeSeconds: number;
}

// Plain object `as const` instead of `enum` (erasable!):
export const ServiceState = {
  Up: "up",
  Draining: "draining",
} as const;
export type ServiceState = (typeof ServiceState)[keyof typeof ServiceState];

export function getHealth(req?: IncomingMessage): HealthStatus {
  void req;
  return { ok: true, uptimeSeconds: Math.floor(process.uptime()) };
}

console.log(getHealth());
```

**4. Common mistakes / tricky points**

- **Assuming Node.js native type stripping checks types:** It does *not*—it purely replaces type tokens with spaces. Always run `tsc --noEmit` in CI!
- **Using `"moduleResolution": "Bundler"` for an unbundled Node.js app:** Code passes `tsc`, then crashes in Node with `ERR_MODULE_NOT_FOUND` on extensionless relative imports!
- **Forgetting `"noEmitOnError": true`:** CI might silently build and deploy broken `dist/` JS even if `tsc` reported type errors (unless your CI script halts on non-zero exit code).
- **Shipping `.ts` without `.d.ts` in npm libraries (or putting `"types"` after `"default"` in `package.json` `"exports"`):** Consumers lose autocomplete! Always put `"types"` **first** inside each `exports` condition object.

**5. Memory hook**

"`NodeNext` for Node honesty, `Bundler` for bundlers, `.d.ts` for contracts, and **Node type stripping** erases types with zero type-checking—keep `tsc --noEmit` in CI!"

**6. Follow-up interview question**

Why does TypeScript's `"exports"` order in `package.json` require `"types"` to appear *before* `"import"` and `"default"`, and what happens if you put `"default"` first?

---

## Part 3: Node.js (Questions 71–100)

Node.js takes JavaScript out of the browser and turns it into an event-driven, non-blocking server runtime powered by **V8** and **libuv**. Backend interviews test whether you truly understand what happens underneath `express()`—from libuv and backpressure to authentication, connection pooling, concurrency primitives, security, observability, and zero-downtime graceful shutdown.

### Node.js Beginner (Q71–Q79)

---

### Question 71: What is Node.js's high-level architecture (JS layer, Node API/bindings, V8, libuv, C++ addons)?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Think of Node.js like a modern hotel:
- **Your JS code + Node Core Modules (`fs`, `http`, `crypto`)** are the **front desk** taking guest requests in JavaScript.
- **Node.js C++ Bindings** are the **translator phone line** connecting the English-speaking front desk to the specialized back-of-house teams.
- **V8** is the **brain** that reads and executes your JavaScript instructions at high speed.
- **libuv** is the **operations manager** that runs the Event Loop, coordinates with the OS kernel for network sockets, and dispatches heavy blocking jobs (disk I/O, DNS, crypto) to a background worker pool.
- **C/C++ addons (via Node-API / N-API)** and dependencies (`llhttp`, `OpenSSL`, `zlib`, `c-ares`, `undici`, `simdjson`) are specialist contractors handling low-level protocols, TLS encryption, compression, and HTTP parsing.

**2. Technical answer**

Node.js is a **cross-platform JavaScript runtime environment** built on an **event-driven, non-blocking I/O** architecture. Its layers from top to bottom:

1. **Application Code & Node.js Standard Library (`node:fs`, `node:http`, `node:stream`, `node:crypto`):** Written in JavaScript.
2. **C++ Bindings / Node-API (N-API):** Bridge JavaScript calls to native C/C++ implementations (Node-API provides ABI stability across Node versions for native addons).
3. **V8 Engine (C++):** Compiles and executes JS, manages the call stack, heap, and garbage collection.
4. **libuv (C):** Provides the **Event Loop**, async OS networking hooks (`epoll`/`kqueue`/`IOCP`), and the **thread pool** (default size: **4**).
5. **Supporting Native Libraries:** `OpenSSL` (TLS/crypto), `llhttp` (HTTP parsing), `zlib` (gzip/brotli), `c-ares` (async DNS queries), `undici` (fast built-in `fetch` HTTP/1.1 client), `ICU` (internationalization).

**Key takeaway:** Node.js excels at **high-concurrency, I/O-bound workloads** (REST/GraphQL APIs, WebSockets, streaming, API gateways, BFFs), and is *not* ideal for heavy CPU-bound work on the main thread (video transcoding, ML inference) unless offloaded to `worker_threads` or external services.

**3. Code example**

```js
// Inspecting the underlying runtime versions directly from Node.js!
import os from "node:os";

console.log({
  node: process.version,
  v8: process.versions.v8,
  libuv: process.versions.uv,
  openssl: process.versions.openssl,
  llhttp: process.versions.llhttp,
  undici: process.versions.undici,
  platform: `${os.platform()} (${os.arch()})`,
  cpuCores: os.availableParallelism(), // Node 19.4+ (container-aware!)
});
```

Running this prints the exact versions of V8, libuv, OpenSSL, and `undici` embedded inside your Node binary—plus `os.availableParallelism()`, which respects cgroup CPU quotas in modern Node 20/22 containers better than `os.cpus().length`!

**4. Common mistakes / tricky points**

- **Saying "Node.js is completely single-threaded":** Only your **JavaScript main execution thread** (event loop) is single-threaded! libuv's thread pool (4 threads by default) and V8's GC/JIT helper threads run in parallel underneath.
- **Confusing Node.js with a framework or language:** JavaScript is the language; Node.js is the runtime; Express/Fastify/NestJS are frameworks built on top of it.
- **Using `os.cpus().length` blindly inside Docker/Kubernetes:** May return the host machine's 64 cores instead of your container's 2-core limit; prefer `os.availableParallelism()`.

**5. Memory hook**

"**JS stdlib** talks through **bindings** to **V8** (runs JS), **libuv** (event loop + I/O + thread pool), and **OpenSSL/llhttp/undici**."

**6. Follow-up interview question**

Why does a Node.js server easily handle 10,000 concurrent idle HTTP connections with tiny memory compared to a classic thread-per-request server?

---

### Question 72: What role does the V8 engine play in Node.js (parsing, Ignition, TurboFan, heap)?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Your JavaScript file starts as raw English text. **V8** reads it, checks grammar, and hands it to a fast sketch artist (**Ignition interpreter**) who turns it into quick **bytecode** so your app starts up immediately without waiting to compile everything. As your server runs, a stopwatch watches which functions are called thousands of times (**hot code**). Those hot functions get sent to a master engineer (**TurboFan optimizing compiler**) who turns them into blazing-fast native machine code using guesses like *"this `add(a, b)` always gets numbers."* If suddenly a string shows up instead, V8 safely steps back to bytecode (**deoptimization**).

**2. Technical answer**

**V8** (Google's open-source C++ JS engine, shared by Chrome and Node.js) handles **JavaScript execution and memory management**—it knows *nothing* about files, HTTP, timers, or the DOM (those belong to the host runtime: libuv in Node, Web APIs in browsers!).

**V8's JIT compilation pipeline:**
1. **Parser → AST (Abstract Syntax Tree):** Tokenizes and parses JS syntax (uses lazy parsing for functions not immediately executed).
2. **Ignition (Interpreter):** Compiles AST to compact **bytecode** for fast startup and low memory, while collecting **type feedback** (via Inline Caches / hidden classes).
3. **Sparkplug / Maglev (mid-tier compilers in modern V8):** Quickly generate unoptimized/partially optimized machine code for warm functions.
4. **TurboFan (Optimizing JIT Compiler):** Compiles **hot** functions into highly optimized native machine code using speculative type assumptions.
5. **Deoptimization (Bailout):** If runtime types violate TurboFan's assumptions (e.g., passing a string where only Smis/numbers were seen), V8 safely falls back to Ignition bytecode.
6. **Heap & Generational GC (Orinoco):** Allocates objects and runs concurrent/incremental mark-sweep-compact and Scavenge GC (Q31).

**3. Code example**

```js
// Warm up `add` with consistent numeric types -> TurboFan optimizes to integer machine ops!
function add(a, b) {
  return a + b;
}

let sum = 0;
for (let i = 0; i < 100_000; i++) {
  sum = add(sum, i); // Monomorphic: always (number, number)
}

// Passing a string suddenly invalidates TurboFan's numeric assumption -> DEOPT!
const broken = add("order_", 42);
console.log(sum, broken); // 4999950000 "order_42"
```

**4. Common mistakes / tricky points**

- **Saying V8 implements `setTimeout`, `fs`, or the Node.js Event Loop:** False! V8 only executes ECMAScript and manages the JS heap/stack; Node.js & libuv provide timers, I/O, and the event loop!
- **Saying JavaScript is "purely interpreted":** Modern V8 is a **JIT (Just-In-Time) compiled** engine combining an interpreter (Ignition) with optimizing compilers (Maglev/TurboFan).
- **Benchmarking cold functions:** First-run timings measure parsing + Ignition startup, not steady-state TurboFan performance—always include warmup iterations in microbenchmarks!

**5. Memory hook**

"**V8 runs JS, not I/O**: Parser → **Ignition** (fast bytecode) → **TurboFan** (hot native code) + **Deopt** if types flip."

**6. Follow-up interview question**

In Node.js, what flag lets you print TurboFan optimizations or garbage collection pauses (e.g., `--trace-gc`)—and why should you be careful using diagnostic trace flags on high-traffic production nodes?

---

### Question 73: What is libuv, and what does it handle vs what the OS kernel handles asynchronously?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Imagine Node.js's manager (**libuv**) dispatching two kinds of errands. For **network errands** (HTTP sockets, TCP, UDP), modern operating systems already have an awesome automated buzzer system (`epoll` on Linux, `kqueue` on macOS, `IOCP` on Windows)—so libuv simply hands the OS a list of sockets and asks *"ping me when any socket has data!"* (zero extra threads needed!). For **errands that don't have reliable cross-platform async OS APIs** (disk file reads/writes, `dns.lookup()`, `crypto.pbkdf2()`, `zlib` compression), libuv dispatches them to its small crew of **4 background workers** (the **libuv thread pool**).

**2. Technical answer**

**libuv** is a multi-platform C library originally written for Node.js that provides:
- The **Event Loop** implementation across Linux, macOS, and Windows.
- **OS-native non-blocking I/O (NO thread pool!):** TCP/UDP sockets, HTTP servers/clients, pipes, TTY, signal handling—powered by **`epoll`** (Linux), **`kqueue`** (macOS/BSD), **`IOCP`** (Windows).
- **libuv Thread Pool (default `UV_THREADPOOL_SIZE = 4`, max 1024):** Used for operations that lack portable non-blocking OS APIs:
  1. **File system (`fs`)** async operations (except some watcher cases).
  2. **DNS:** **`dns.lookup()`** (uses OS `getaddrinfo()`—*blocking!*, runs on thread pool!). *(Contrast: `dns.resolve4()` uses `c-ares` directly over network sockets without the thread pool!)*
  3. **CPU-heavy `crypto` async methods:** `crypto.pbkdf2`, `crypto.scrypt`, `crypto.randomBytes` (async), `crypto.generateKeyPair` (async).
  4. **`zlib`:** Async compression/decompression (`gzip`, `deflate`, `brotli`).

**3. Code example**

```js
import crypto from "node:crypto";

// Proof of the default 4-thread libuv thread pool!
// Firing 6 concurrent pbkdf2 hashes: the first 4 finish together in ~1 batch,
// and the remaining 2 wait for a free thread (~2x the time!).
const start = Date.now();
for (let i = 1; i <= 6; i++) {
  crypto.pbkdf2("password", "salt", 150_000, 32, "sha512", () => {
    console.log(`hash #${i} finished at ${Date.now() - start}ms`);
  });
}
// Typical output pattern:
// hash #1..#4 finish around ~T ms
// hash #5..#6 finish around ~2T ms!
```

*Important real-world outage pattern:* Because `fs`, `dns.lookup()`, `crypto.scrypt()`, and `zlib` all **share the same 4 threads**, running 4 slow `scrypt` password hashes simultaneously can temporarily stall every `fs.readFile` and every outgoing `http.request` hostname lookup (`dns.lookup`)! (See Q100 on tuning `UV_THREADPOOL_SIZE`!)

**4. Common mistakes / tricky points**

- **Saying "HTTP requests run inside the libuv thread pool":** **FALSE!** Network sockets use OS kernel event notification (`epoll`/`kqueue`/`IOCP`) directly—that's why Node can hold 10,000+ sockets with only 4 threads in the pool! (Though *DNS lookup* for an outbound hostname *does* hit the thread pool unless using IP or `dns.resolve`!)
- **Setting `UV_THREADPOOL_SIZE` dynamically mid-process after pool initialization:** It **must** be set in the environment *before* Node starts (or before any thread-pool work runs)!
- **Setting `UV_THREADPOOL_SIZE=100` blindly:** Excessive threads cause OS context-switching overhead and contend for the same CPU cores.

**5. Memory hook**

"**Network sockets** go straight to the **OS kernel** (`epoll`/`kqueue`/`IOCP`); **FS, `dns.lookup`, `crypto`, and `zlib`** share libuv's **4-thread pool**."

**6. Follow-up interview question**

Why does `dns.lookup("api.example.com")` consume a libuv thread-pool thread while `dns.resolve4("api.example.com")` does not—and how do they differ regarding `/etc/hosts`?

---

### Question 74: What is the difference between blocking vs non-blocking operations and synchronous vs asynchronous code?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

- **Synchronous vs Asynchronous** describes **how your code waits for results**: synchronous waits on the exact line before moving to the next line; asynchronous kicks off the work and receives the result later (via callback, Promise, or `await` continuation).
- **Blocking vs Non-blocking** describes **whether the event loop thread is frozen**: blocking work (`fs.readFileSync`, `JSON.parse` on 100 MB, `crypto.pbkdf2Sync`) stops the *entire server* from handling any other user's HTTP request until it finishes! Non-blocking work lets the server serve thousands of other users while waiting.

**2. Technical answer**

| Concept | Question it answers | Node.js example |
| :--- | :--- | :--- |
| **Blocking (Sync I/O / heavy CPU)** | Does it freeze the main JS thread / event loop? | `fs.readFileSync()`, `crypto.scryptSync()`, tight `while` loop, huge `JSON.parse()` |
| **Non-blocking (Async I/O)** | Does it free the event loop to handle other requests while waiting? | `await fs.promises.readFile()`, `fetch()`, `pg.query()` |
| **Sync-looking *non-blocking*** | Reads top-to-bottom while still yielding! | `async`/`await` — pauses *only that function*, never the event loop! |

**When sync *IS* acceptable in Node.js:** Only **once during server startup** before accepting traffic (e.g., reading a small TLS cert or config file with `fs.readFileSync`), never inside a request handler!

**3. Code example**

```js
import fs from "node:fs";
import fsp from "node:fs/promises";

// BAD inside a request handler: freezes the ENTIRE Node.js server!
function badHandler() {
  const data = fs.readFileSync("./package.json", "utf8"); // Blocks event loop!
  return JSON.parse(data).name;
}

// GOOD inside a request handler: async + non-blocking (reads cleanly too!)
async function goodHandler() {
  const data = await fsp.readFile("./package.json", "utf8"); // Yields event loop!
  return JSON.parse(data).name;
}

// Notice how other work runs immediately while `goodHandler()` awaits disk I/O:
const p = goodHandler();
console.log("Main thread is FREE to serve other users right now!");
p.then((name) => console.log("Loaded package:", name));
```

**4. Common mistakes / tricky points**

- **Calling `async`/`await` "blocking":** `await` pauses *one* async function's execution—the event loop stays 100% free to serve other incoming requests!
- **Forgetting pure JS CPU work can block inside an `async` function:** Marking a function `async` does **not** move it to another thread! `async function hash() { return crypto.pbkdf2Sync(...); }` still freezes the entire server!
- **Using `fs.existsSync()` + `fs.readFile()`:** Both wasteful (blocks event loop) and creates a **TOCTOU race condition**—just call `readFile` and handle `err.code === "ENOENT"`.

**5. Memory hook**

"`*Sync` stops **every user's** train; `await` pauses **only one ticket** while the rest of the station keeps moving."

**6. Follow-up interview question**

If you wrap a 2-second synchronous `for` loop inside `new Promise((resolve) => { ... })`, does it become non-blocking? Why or why not?

---

### Question 75: How do callbacks (error-first), Promises, and `async`/`await` compare in Node.js?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

All three solve the same problem—handling work that finishes later—like three generations of ordering delivery:
1. **Error-first callbacks** (`(err, data) => ...`): Old-school phone-back chain—nested steps quickly turn into the sideways *"pyramid of doom"* ("callback hell"), and forgetting `if (err) return` causes double-responses!
2. **Promises** (`.then().catch()`): A clean flat receipt you can pass around, compose with `Promise.all`, and guard with one `.catch()` at the end.
3. **`async`/`await`**: Built directly on Promises—reads cleanly top-to-bottom using normal `try/catch` blocks.

**2. Technical answer**

**Node.js error-first callback convention:**
- First parameter is **always `err`** (`null`/`undefined` on success, `Error` instance on failure).
- Second parameter is the result (`data`).
- **Rule:** Check `if (err) return cb(err);` immediately—never call a callback twice!

**Bridging legacy callback APIs to Promises:**
- Prefer built-in Promise APIs (`node:fs/promises`, `node:timers/promises`, `node:dns/promises`).
- For older callback APIs following `(err, value)`, convert cleanly using **`util.promisify(fn)`**!
- *(Opposite direction: `util.callbackify(asyncFn)` wraps a Promise function into an error-first callback.)*

**3. Code example**

```js
import fs from "node:fs";
import fsp from "node:fs/promises";
import { promisify } from "node:util";

// 1. Legacy error-first callback
fs.readFile("./package.json", "utf8", (err, content) => {
  if (err) {
    console.error("Callback read failed:", err.code);
    return;
  }
  console.log("Callback bytes:", content.length);
});

// 2. Converting a callback API using util.promisify
const readFileAsync = promisify(fs.readFile);

// 3. Modern async/await with built-in fs/promises
async function loadPackageName() {
  try {
    const raw = await fsp.readFile("./package.json", "utf8");
    const raw2 = await readFileAsync("./package.json", "utf8");
    return `${JSON.parse(raw).name} (${raw2.length} bytes)`;
  } catch (err) {
    throw new Error("Could not read package.json", { cause: err });
  }
}

loadPackageName().then(console.log);
```

**4. Common mistakes / tricky points**

- **Forgetting `return` after calling `callback(err)`:** Execution falls through and invokes `callback(null, data)` a *second* time—causing notorious `ERR_HTTP_HEADERS_SENT` bugs!
- **Wrapping `util.promisify` around a method that uses `this`:** `promisify(obj.method)` loses `this`! Bind it first: `promisify(obj.method.bind(obj))`.
- **Wrapping a Promise-returning API inside `new Promise(...)` ("Promise constructor anti-pattern"):** Redundant and often swallows errors—just return the Promise directly!

**5. Memory hook**

"Error-first = `(err, data)` + early `return`; `util.promisify` upgrades old callbacks; prefer `node:*/promises` + `async`/`await`."

**6. Follow-up interview question**

Why does `EventEmitter` remain widely used in Node.js (e.g., streams, HTTP servers, sockets) instead of being completely replaced by Promises?

---

### Question 76: How does the `fs` module work (sync vs callback vs `fs/promises`, file descriptors, path safety)?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Using `node:fs` is like checking books out of a warehouse. **`fs.readFile`** grabs the entire book and carries it into your RAM at once—great for a 5 KB config file, terrible for a 2 GB video! **File descriptors** are temporary claim tickets the OS gives you when a file is open—forget to close them and the OS eventually refuses to open any more files (`EMFILE: too many open files`). **Streams** (`fs.createReadStream`) bring pages in tiny chunks so RAM stays flat. And **path traversal checks** make sure a user asking for `../../etc/passwd` can't sneak out of your uploads folder!

**2. Technical answer**

**Three API styles in `node:fs`:**
- **`fs/promises` (preferred default):** `await fsp.readFile(...)`, `await fsp.writeFile(...)`, `await fsp.open(...)` (returns a `FileHandle`—always `.close()` in `finally` or use `await using`!).
- **Callback API (`fs.readFile(path, cb)`):** Legacy non-blocking style.
- **Sync API (`fs.readFileSync`):** Blocks the event loop—use **only** in startup/CLI scripts.

**Important backend details:**
- **Relative paths** resolve against **`process.cwd()`** (where you launched `node`), **not** the file's directory! Always construct paths relative to the module using `path.join(import.meta.dirname, ...)` (Node 20.11+/22) or `__dirname` (CJS).
- **Large files:** Never use `readFile` on unbounded uploads/exports—use `fs.createReadStream` / `fs.createWriteStream` + `stream.pipeline`.
- **Path traversal protection:** Always sanitize user-supplied filenames with `path.basename()`, resolve with `path.resolve(baseDir, userPath)`, and verify `resolved.startsWith(baseDir + path.sep)`! (And watch out for symlinks using `fs.realpath`.)
- **Atomic writes:** Write to a temp file in the same directory, then `fs.rename()` so readers never see half-written JSON.

**3. Code example**

```js
import fsp from "node:fs/promises";
import path from "node:path";

// Safe file resolver preventing `../../etc/passwd` path traversal attacks:
function resolveSafePath(baseDir, userInput) {
  const safeBase = path.resolve(baseDir);
  const target = path.resolve(safeBase, userInput);
  if (!target.startsWith(safeBase + path.sep)) {
    throw new Error("Path traversal attempt blocked");
  }
  return target;
}

// Handling missing files WITHOUT TOCTOU `existsSync` race condition:
async function readJsonOrDefault(filePath, fallback) {
  try {
    const text = await fsp.readFile(filePath, "utf8");
    return JSON.parse(text);
  } catch (err) {
    if (err.code === "ENOENT") return fallback; // File doesn't exist yet
    throw err; // Re-throw permission/JSON/disk errors!
  }
}

console.log(resolveSafePath("/var/uploads", "invoices/2026.pdf"));
// resolveSafePath("/var/uploads", "../../etc/passwd"); // Throws!
readJsonOrDefault("./missing-config.json", { port: 3000 }).then(console.log);
```

**4. Common mistakes / tricky points**

- **Calling `target.startsWith(safeBase)` without trailing `path.sep`:** If `safeBase` is `/var/app`, then `/var/app-secret/key` **passes** `startsWith("/var/app")`! Always append `+ path.sep`.
- **Leaking file descriptors (`EMFILE`):** Opening files with `fsp.open()` without closing them in `finally` exhausts OS FD limits under load.
- **Loading huge files with `readFile`:** A 1 GB CSV loaded into memory by 4 concurrent requests immediately OOM-kills a 2 GB container!
- **Assuming `process.cwd()` equals the script folder:** Running `node src/app.js` from `/` breaks relative `./data.json` reads.

**5. Memory hook**

"Use **`fs/promises`** (or **streams** for big files), skip `existsSync`, resolve from module dir, and check `startsWith(baseDir + path.sep)`."

**6. Follow-up interview question**

Why does checking `fs.access(file)` followed by `fs.open(file)` create a **TOCTOU** (Time-of-Check to Time-of-Use) race condition, and how do you avoid it?

---

### Question 77: How does the built-in `http` module work, and what is the relationship between `http.IncomingMessage`, `http.ServerResponse`, and frameworks like Express?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Node's built-in `node:http` module is the **bare engine and chassis** of a car. Every time a client connects and sends an HTTP request, Node hands your callback two objects:
- **`req` (`http.IncomingMessage`)**: a **Readable Stream** carrying the request headers, method, URL, and incoming body chunks.
- **`res` (`http.ServerResponse`)**: a **Writable Stream** you write the status code, headers, and response body chunks into.

Frameworks like **Express** don't replace `node:http`—they literally sit right on top of it, wrapping the same `req` and `res` objects with routing, middleware pipelines, body parsing, and helper methods like `res.json()` and `res.status()`.

**2. Technical answer**

- `http.createServer((req, res) => ...)` creates an `http.Server` (which extends `net.Server` and `EventEmitter`) listening on a TCP port.
- **`req` (`http.IncomingMessage`):** Extends `stream.Readable`. Contains `req.method`, `req.url`, `req.headers` (always **lowercased** by Node!), and streams the body chunks asynchronously (does *not* buffer `req.body` automatically!).
- **`res` (`http.ServerResponse`):** Extends `stream.Writable`. You call `res.writeHead(status, headers)` / `res.setHeader(...)`, optionally `res.write(chunk)`, and **must finish with `res.end()`** (or the client hangs until timeout!).
- **Relationship to Express:** An Express `app` is literally a function `(req, res) => ...` passed straight to `http.createServer(app)`! Express attaches helper methods (`res.json`, `res.send`, `req.params`, `req.query`) via prototype inheritance on `req` and `res`.
- **Important timeouts in Node 18+/20+:** `server.keepAliveTimeout`, `server.headersTimeout`, `server.requestTimeout` help defend against **Slowloris** attacks and reverse-proxy `502` races (e.g., behind AWS ALB, set `server.keepAliveTimeout` **higher** than ALB's idle timeout—e.g., 65s vs 60s!).

**3. Code example**

```js
import http from "node:http";

const server = http.createServer(async (req, res) => {
  const url = new URL(req.url ?? "/", `http://${req.headers.host ?? "localhost"}`);

  if (req.method === "GET" && url.pathname === "/health") {
    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify({ ok: true }));
    return;
  }

  // Reading a JSON body manually using async iteration over Readable stream:
  if (req.method === "POST" && url.pathname === "/echo") {
    const chunks = [];
    for await (const chunk of req) chunks.push(chunk);
    const body = Buffer.concat(chunks).toString("utf8");

    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify({ received: body }));
    return;
  }

  res.writeHead(404, { "content-type": "application/json" });
  res.end(JSON.stringify({ error: "Not Found" }));
});

// Safe keep-alive tuning when running behind a 60s load balancer (e.g., AWS ALB):
server.keepAliveTimeout = 65_000;
server.headersTimeout = 66_000; // Must be > keepAliveTimeout!

// server.listen(3000);
console.log("HTTP server configured:", server instanceof http.Server);
```

**4. Common mistakes / tricky points**

- **Calling `res.end()` twice or setting headers after `res.write()`/`res.end()`:** Throws **`ERR_HTTP_HEADERS_SENT`**! Always `return` after sending a response.
- **Unbounded body buffering without size limits:** Collecting chunks into an array without checking total bytes lets an attacker send a 2 GB POST body and OOM your server! (That's why `express.json({ limit: "1mb" })` exists.)
- **Keep-alive timeout race with AWS ALB / Nginx (`502 Bad Gateway`):** If Node's default `keepAliveTimeout` (5s) is *shorter* than the load balancer's idle timeout (60s), the LB tries to reuse a socket right as Node closes it! Set Node's `keepAliveTimeout` *higher* than the LB's, and `headersTimeout` slightly higher than `keepAliveTimeout`.

**5. Memory hook**

"`req` is a **Readable Stream**, `res` is a **Writable Stream**, Express is a `(req, res)` handler wrapped around `http.createServer`—always `return` after `res.end()`."

**6. Follow-up interview question**

Why does `req.headers["Authorization"]` return `undefined` in Node.js even when the client sent `Authorization: Bearer ...`?

---

### Question 78: How should environment variables and application configuration be managed and validated in Node.js?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

Imagine launching a rocket without checking if the fuel tank gauge even has a number on it—only noticing mid-flight that `DATABASE_URL` is `undefined`! Good configuration management separates **code** from **config** (12-Factor App), loads secrets from the environment (never committed to Git!), and runs a **startup checklist** (Zod validation) so the server refuses to boot immediately with a crystal-clear error if anything required is missing or malformed.

**2. Technical answer**

**Core principles:**
1. **Everything in `process.env` is a `string | undefined`!** (`PORT="3000"`, `DEBUG="false"`—remember `Boolean("false")` is **`true`**!)
2. **Never commit `.env` or secrets to Git:** Commit `.env.example` with dummy placeholder keys only. In production, inject secrets via orchestrator/cloud secrets managers (AWS Secrets Manager, GCP Secret Manager, Vault, Kubernetes Secrets).
3. **Fail fast at startup:** Validate and coerce `process.env` once in a dedicated `config.ts` module using Zod/envalid/Valibot. Export a typed, frozen config object—don't scatter raw `process.env.XYZ` calls across business logic!
4. **Native `.env` loading (Node 20.6+ / 22 LTS):** `node --env-file=.env app.js` (or `process.loadEnvFile()` in Node 20.12+/22) reduces reliance on `dotenv` for local development.

**3. Code example**

```ts
import { z } from "zod";

const EnvSchema = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]).default("development"),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32, "JWT_SECRET must be at least 32 characters"),
  LOG_LEVEL: z.enum(["debug", "info", "warn", "error"]).default("info"),
  ENABLE_SWAGGER: z
    .enum(["true", "false"])
    .default("false")
    .transform((v) => v === "true"), // Safe boolean parsing!
});

export function loadConfig(rawEnv: NodeJS.ProcessEnv = process.env) {
  const parsed = EnvSchema.safeParse(rawEnv);
  if (!parsed.success) {
    console.error("Invalid environment configuration:", parsed.error.flatten().fieldErrors);
    process.exit(1); // Fail fast before listening on any port!
  }
  return Object.freeze(parsed.data);
}

// Example:
// export const config = loadConfig();
```

**4. Common mistakes / tricky points**

- **Using `z.coerce.boolean()` on env vars:** `Boolean("false")` evaluates to **`true`**! Parse booleans strictly with `.enum(["true", "false"]).transform(v => v === "true")`.
- **Logging `process.env` on startup or in error dumps:** Leaks database passwords, API keys, and JWT secrets straight into CloudWatch/Datadog!
- **Relying on silent fallbacks for secrets:** `const secret = process.env.JWT_SECRET ?? "dev-secret";` in production lets attackers forge admin JWTs if the env var is accidentally omitted!
- **Reading `process.env` directly inside unit-tested services:** Inject the `config` object instead so tests stay isolated and deterministic.

**5. Memory hook**

"`process.env` is always **strings**—**validate once at boot**, **parse booleans strictly**, **never fallback secrets**, and **never commit `.env`**."

**6. Follow-up interview question**

In a Kubernetes or Docker deployment, what is the difference between **build-time** variables (`ARG`) and **runtime** environment variables (`ENV`/Secrets)—and why shouldn't backend secrets be baked into Docker images?

---

### Question 79: What is the `process` global, and how do `process.env`, `argv`, exit codes, `stdin`/`stdout`, and OS signals work?

**Difficulty:** Beginner

**1. Simple explanation / story analogy**

`process` is your Node.js app's **direct walkie-talkie to the operating system**. Through it, your app reads launch flags (`process.argv`), grabs environment settings (`process.env`), reads/writes terminal streams (`stdin`, `stdout`, `stderr`), reports whether it succeeded or crashed when exiting (`0` = all good, non-zero = error!), and listens for OS stop requests like `SIGINT` (`Ctrl+C`) or `SIGTERM` (Docker/Kubernetes asking it politely to shut down).

**2. Technical answer**

`process` is a global instance of **`EventEmitter`** representing the currently running OS process:
- **`process.argv`:** Array of CLI args (`argv[0]` = node binary, `argv[1]` = script path, `argv[2..]` = user args; modern Node 18.3+ has built-in `util.parseArgs`!).
- **`process.env`:** Object of environment variables.
- **Standard streams:** `process.stdin` (Readable), `process.stdout` (Writable—app logs/data), `process.stderr` (Writable—errors/diagnostics).
- **Exit codes (`process.exitCode = 1` vs `process.exit(1)`):**
  - `0` = success; non-zero (`1` general error, `130` SIGINT, `137` SIGKILL/OOM, `143` SIGTERM).
  - **Prefer setting `process.exitCode = 1`** over calling `process.exit(1)` immediately, so buffered `stdout`/`stderr` logs and async cleanups finish flushing cleanly!
- **Key OS signals:**
  - `SIGINT` (2) — terminal interrupt (`Ctrl+C`). Catchable.
  - `SIGTERM` (15) — polite termination sent by Docker/K8s/systemd before shutdown. Catchable!
  - `SIGKILL` (9) — forced immediate kill by the OS/OOM killer. **Cannot be caught or ignored!**
- **Last-resort safety hooks:** `process.on("uncaughtException")` and `process.on("unhandledRejection")` — log the error, trigger graceful shutdown, and **let the process exit** (do *not* keep running in a corrupted state!).

**3. Code example**

```js
// Inspecting CLI args & setting clean exit codes without truncating buffered logs
const args = process.argv.slice(2);
console.log("PID:", process.pid, "Args:", args);

process.on("SIGTERM", () => {
  console.log("SIGTERM received — starting graceful shutdown...");
  // Close HTTP server, drain DB pool, then let Node exit cleanly:
  process.exitCode = 0;
});

process.on("uncaughtException", (err) => {
  console.error("FATAL uncaughtException:", err);
  process.exitCode = 1;
  // In production: stop accepting new connections, flush logs, exit with timeout!
});
```

**4. Common mistakes / tricky points**

- **Calling `process.exit(1)` right after `logger.error(...)`:** May truncate buffered log lines before they finish writing to `stdout` or a log shipper! Set `process.exitCode = 1` (or flush logger first).
- **Catching `uncaughtException` and trying to keep the server alive:** Leaves Node in an undefined/corrupted state (leaked sockets, half-updated globals, locks held). Log, shut down gracefully, and let your process manager/Kubernetes restart a clean container!
- **Trying to catch `SIGKILL`:** Impossible—the Linux kernel terminates the process immediately without notifying Node.

**5. Memory hook**

"`process` links Node to the OS: `0` = OK, non-zero = error; set **`exitCode`** instead of abrupt `exit()`; **`SIGTERM`** is catchable, **`SIGKILL`** is not."

**6. Follow-up interview question**

Why does Docker send `SIGTERM` to PID 1 inside a container—and what goes wrong if your `Dockerfile` uses `CMD npm start` (shell form) instead of `CMD ["node", "dist/server.js"]` (exec form)?

### Node.js Intermediate (Q80–Q91)

---

### Question 80: How does the Node.js Event Loop differ from the browser Event Loop (phases, `process.nextTick`, microtasks, `setImmediate` vs `setTimeout`)?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

While a browser runs a simple loop focused on rendering frames at 60 FPS, Node.js (powered by **libuv**) runs a **6-station subway line** cycling endlessly: **Timers** → **Pending I/O** → **Idle/Prepare** → **Poll (network/disk I/O)** → **Check (`setImmediate`)** → **Close callbacks**. And between *every single callback* (in Node 11+), Node immediately checks two VIP priority desks: first **`process.nextTick`**, then **Promise microtasks** (`Promise.then` / `queueMicrotask`).

**2. Technical answer**

**The 6 libuv Event Loop phases (in exact order):**
1. **Timers:** Executes `setTimeout()` and `setInterval()` callbacks whose delay threshold has elapsed.
2. **Pending Callbacks:** Executes deferred system-level I/O callbacks (e.g., certain TCP error callbacks).
3. **Idle, Prepare:** Internal libuv housekeeping only.
4. **Poll:** Retrieves new I/O events (sockets, `fs`) and runs their callbacks; **blocks here waiting** when queues are empty and no timers/`setImmediate` are scheduled.
5. **Check:** Executes **`setImmediate()`** callbacks.
6. **Close Callbacks:** Executes cleanup callbacks like `socket.on("close", ...)`.

**VIP Microtask Queues (Node.js 11+ — drained between *every* phase AND *every* callback!):**
1. **`process.nextTick` queue** (highest priority—runs **before** Promises!).
2. **Promise Microtask queue** (`Promise.then/catch/finally`, `queueMicrotask`).

**Classic interview question — `setTimeout(fn, 0)` vs `setImmediate(fn)`:**
- **At top-level (main module):** **Nondeterministic!** Depends on how fast the process enters the Timers phase (`setTimeout(..., 0)` is internally clamped to `1ms` in Node.js!).
- **Inside an I/O callback (e.g., `fs.readFile`):** **`setImmediate` ALWAYS fires FIRST**, because the loop is currently in the **Poll** phase and moves directly to **Check** (`setImmediate`) *before* wrapping back to **Timers**!

**3. Code example**

```js
import fs from "node:fs";

// 1. Inside an I/O callback: execution order is 100% deterministic!
fs.readFile("./package.json", () => {
  setTimeout(() => console.log("5. setTimeout 0"), 0);
  setImmediate(() => console.log("4. setImmediate"));
  Promise.resolve().then(() => console.log("3. Promise microtask"));
  process.nextTick(() => console.log("2. process.nextTick"));
  console.log("1. sync inside I/O callback");
});

// Guaranteed output:
// 1. sync inside I/O callback
// 2. process.nextTick
// 3. Promise microtask
// 4. setImmediate   <-- ALWAYS before setTimeout inside I/O!
// 5. setTimeout 0
```

**4. Common mistakes / tricky points**

- **Claiming `setTimeout(fn, 0)` always beats `setImmediate(fn)` at top level:** Wrong—at the top level, their order varies across runs based on CPU/OS timer jitter!
- **Saying microtasks only drain *between phases*:** That was true in **Node 10 and earlier**! Since **Node 11+**, `nextTick` and Promise microtasks drain after **each individual callback** inside Timers/Check to match browser behavior.
- **Starving the event loop with recursive `process.nextTick`:** Calling `process.nextTick(loop)` recursively prevents libuv from *ever* reaching the Poll phase (freezing all network/disk I/O!). Modern Node recommends **`queueMicrotask()`** (portable) or **`setImmediate()`** (to yield to I/O) over `process.nextTick()`.

**5. Memory hook**

"**T**imers → **P**ending → **I**dle → **P**oll → **C**heck (`setImmediate`) → **C**lose — and **`nextTick` beats Promises** between every callback."

**6. Follow-up interview question**

Why did Node.js documentation update its guidance to recommend `queueMicrotask()` or `setImmediate()` instead of `process.nextTick()` for new code—and what is one valid remaining use case for `nextTick` (think: emitting an event inside a constructor)?

---

### Question 81: How does `EventEmitter` work in Node.js, including listener execution order, error events, and memory leak warnings?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

`EventEmitter` is like a **radio station**. Producers broadcast named events (`emitter.emit("order.created", order)`), and any number of subscribers tune in (`emitter.on("order.created", sendEmail)`). One super-important detail surprises almost everyone: emitting an event is **NOT async**—it calls every subscribed listener right now, one after another, on the exact same call stack! And the `"error"` channel is special: if you broadcast `"error"` and nobody is listening, Node assumes a disaster occurred and **crashes the process**.

**2. Technical answer**

`EventEmitter` (from `node:events`) implements the **Observer / Pub-Sub pattern** inside a Node.js process—and underpins `http.Server`, `stream.Readable/Writable`, `ChildProcess`, `Socket`, and `process`.

**Critical behaviors:**
- **Synchronous execution:** `emit()` invokes listeners **synchronously** in **registration order** (FIFO). (`prependListener` inserts at the front.)
- **Special `"error"` event:** Calling `emit("error", err)` when **zero** `"error"` listeners are registered **throws `err` synchronously**, crashing the process if uncaught!
- **One-time listeners:** `emitter.once("close", fn)` automatically removes itself before invoking `fn` (use `events.once(emitter, "ready")` to `await` an event with `AbortSignal` support!).
- **Memory leak warning:** Registering **>10 listeners** (default) for the same event prints `MaxListenersExceededWarning`. It's a **diagnostic warning** (not a hard limit)—find the leak before ever raising `setMaxListeners()`.

**3. Code example**

```js
import { EventEmitter, once } from "node:events";

class OrderBus extends EventEmitter {}
const bus = new OrderBus();

// Always attach an error listener on long-lived emitters!
bus.on("error", (err) => {
  console.error("Handled emitter error:", err.message);
});

bus.on("order.paid", (order) => console.log("1. send email for", order.id));
bus.once("order.paid", (order) => console.log("2. first-order bonus for", order.id));

console.log("before emit");
bus.emit("order.paid", { id: "ord_1" }); // Runs listeners SYNCHRONOUSLY!
console.log("after emit");
bus.emit("order.paid", { id: "ord_2" }); // `once` listener already removed!

// Output:
// before emit
// 1. send email for ord_1
// 2. first-order bonus for ord_1
// after emit
// 1. send email for ord_2

// Promisified waiting with `events.once`:
setTimeout(() => bus.emit("ready", "connected"), 10);
const [status] = await once(bus, "ready");
console.log("Ready event:", status); // "connected"
```

**4. Common mistakes / tricky points**

- **Assuming `emit()` is asynchronous:** Long/heavy listeners block the caller and delay every line after `emit()`.
- **Passing an `async` listener without `captureRejections`:** Rejected promises inside `emitter.on("x", async () => { throw ... })` become unhandled rejections! Pass `new EventEmitter({ captureRejections: true })` (Node 13.4+) to automatically route rejections to `"error"`.
- **Attaching `emitter.on(...)` inside a per-request handler without removing it:** Classic production memory leak (triggers `MaxListenersExceededWarning` after 11 requests!).
- **Silencing `MaxListenersExceededWarning` blindly with `emitter.setMaxListeners(0)`:** Hides real leaks instead of fixing them!

**5. Memory hook**

"`EventEmitter.emit()` is **synchronous & FIFO**; unhandled **`\"error\"` crashes Node**; **`>10` listeners** means *look for a leak*."

**6. Follow-up interview question**

If you want to call `this.emit("ready")` inside a class constructor *before* the caller has had a chance to attach `instance.on("ready", ...)`, how do you solve that race condition?

---

### Question 82: What are Buffers, and how do Streams work in Node.js to process data efficiently?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Imagine downloading a 5 GB movie. Without streams, you'd wait until all 5 GB sit in your RAM before watching frame #1—likely crashing your server! A **Stream** is a **movie player / bucket brigade**: it reads small fixed-size chunks (say, 64 KB at a time), processes each chunk, and immediately forgets it so RAM stays tiny even for a 100 GB file. A **`Buffer`** is the **individual bucket** carrying raw binary bytes (`0–255`)—images, TLS packets, file chunks, TCP payloads—outside the regular V8 JS string heap!

**2. Technical answer**

**`Buffer` (binary data):**
- Fixed-length sequence of **raw bytes** (subclass of **`Uint8Array`**).
- Allocated **outside the V8 JS heap** (shows up under `process.memoryUsage().external` / `arrayBuffers`).
- **Always use `Buffer.from()` or `Buffer.alloc()`**—**never** deprecated `new Buffer()` or uninitialized `Buffer.allocUnsafe()` (which can leak stale RAM containing passwords/secrets from previous requests unless overwritten immediately!).
- Watch out for **multi-byte UTF-8 characters** when converting chunks to strings directly (`chunk.toString("utf8")` can split a 4-byte emoji across chunk boundaries! Use `StringDecoder` or `stream.setEncoding("utf8")`).

**`Stream` (chunked processing):**
- Processes data **incrementally** with **constant, low memory** and **lower time-to-first-byte** (TTFB) instead of buffering everything upfront.
- Powered by internal buffering controlled by **`highWaterMark`** (default: **64 KB** for `fs.createReadStream`, **16 KB** for general byte streams, **16 objects** in `objectMode`).
- Consume cleanly via **`stream.pipeline()`** or **`for await (const chunk of readable)`**!

**3. Code example**

```js
import { Readable } from "node:stream";

// 1. Safe Buffer allocation & binary encoding
const buf = Buffer.from("Hello 🚀", "utf8");
console.log("Bytes:", buf.length, "Chars:", "Hello 🚀".length); // Bytes: 10, Chars: 8 (emoji = 4 bytes!)
console.log("Base64:", buf.toString("base64"));

// 2. Zero-copy slice vs copy:
const sub = buf.subarray(0, 5); // Shares underlying memory! (Mutating `sub` mutates `buf`!)
console.log("Subarray:", sub.toString("utf8")); // "Hello"

// 3. Streaming chunks with `for await...of` (constant RAM regardless of total size!)
async function countBytes(iterable) {
  const stream = Readable.from(iterable);
  let totalBytes = 0;
  for await (const chunk of stream) {
    totalBytes += Buffer.byteLength(chunk);
  }
  return totalBytes;
}

countBytes(["chunk1-", "chunk2-", "chunk3"]).then((n) =>
  console.log("Total streamed bytes:", n) // 20
);
```

**4. Common mistakes / tricky points**

- **Using `Buffer.allocUnsafe(size)` for user responses:** Can expose leftover raw memory bytes from other users' requests (Heartbleed-style leak!) if not completely overwritten! Always use `Buffer.alloc(size)` (zero-filled).
- **Splitting multi-byte UTF-8 characters with naive `chunk.toString()`:** Breaks emojis/CJK text at 64 KB boundaries into replacement characters ``—use `stream.setEncoding("utf8")` or `node:string_decoder`.
- **Confusing `str.length` with `Buffer.byteLength(str)`:** `"🚀".length` is `2` (UTF-16 code units), while `Buffer.byteLength("🚀", "utf8")` is `4`! Using `str.length` for HTTP `Content-Length` breaks responses containing Unicode!
- **Forgetting `Buffer.concat` inside loops is $O(n^2)$:** Push chunks to an array and call `Buffer.concat(chunks)` *once* at the end (if buffering small payloads).

**5. Memory hook**

"`Buffer` holds **raw bytes** off-heap (use `from`/`alloc`, never `allocUnsafe` for untrusted output); `Stream` moves **buckets** so RAM stays flat."

**6. Follow-up interview question**

Why does `Buffer.from(arr)` allocate a copy whereas `buf.subarray(0, 10)` shares the underlying memory—and how could retaining a tiny 10-byte `subarray` of a 50 MB Buffer accidentally cause a memory leak?

---

### Question 83: What are Readable, Writable, Duplex, and Transform streams, and how do backpressure and `stream.pipeline` work?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Picture a **water pipe system**:
- **Readable** = the faucet pouring water out (`fs.createReadStream`, HTTP `req`).
- **Writable** = the drain accepting water (`fs.createWriteStream`, HTTP `res`).
- **Duplex** = a two-way intercom tube where reading and writing are independent (`net.Socket`, WebSocket).
- **Transform** = an inline water filter that takes water in, modifies it (gzip compress, CSV→JSON, encrypt), and sends it out (`zlib.createGzip()`).

Now what happens if the **faucet (fast NVMe SSD)** pours at 1,000 MB/s while the **drain (slow 3G mobile client)** only accepts 1 MB/s? Without **backpressure**, your server tries to hold the overflow in RAM until it **crashes with OOM**! Backpressure is the drain shouting *"HOLD ON—my bucket is full!"* (`writable.write()` returns `false`), telling the faucet to pause until the drain clears and fires `"drain"`. **`stream.pipeline()`** wires up all pipes, backpressure, **and** error/resource cleanup automatically!

**2. Technical answer**

| Stream Type | Reads? | Writes? | Examples |
| :--- | :---: | :---: | :--- |
| **Readable** | Yes | No | `fs.createReadStream`, HTTP `req`, `process.stdin` |
| **Writable** | No | Yes | `fs.createWriteStream`, HTTP `res`, `process.stdout` |
| **Duplex** | Yes | Yes (independent) | `net.Socket`, TLS socket |
| **Transform** | Yes | Yes (output derived from input) | `zlib.createGzip()`, `crypto.createCipheriv()`, custom parsers |

**Backpressure protocol:**
- `writable.write(chunk)` returns **`false`** when the internal buffer reaches `highWaterMark`.
- Proper producers **pause** reading (`readable.pause()`) and wait for `writable.once("drain", () => readable.resume())`.

**Why `stream.pipeline()` (from `node:stream/promises`) beats `.pipe()`:**
- **`.pipe()` does NOT forward errors or destroy upstream streams** if one stream fails—causing **leaked file descriptors and silent crashes!**
- **`pipeline(src, transform, dest)`** propagates backpressure automatically, **forwards errors from any stage**, **destroys all streams on error or premature close**, and returns a clean `Promise`!

**3. Code example**

```js
import fs from "node:fs";
import zlib from "node:zlib";
import { Transform } from "node:stream";
import { pipeline } from "node:stream/promises";

// Custom Transform stream: uppercases streamed UTF-8 chunks
const toUpper = new Transform({
  transform(chunk, _encoding, callback) {
    callback(null, chunk.toString("utf8").toUpperCase());
  },
});

// Production-safe pipeline: handles backpressure, errors, AND cleanup automatically!
async function compressUpperFile(inputPath, outputPath) {
  await pipeline(
    fs.createReadStream(inputPath),
    toUpper,
    zlib.createGzip(),
    fs.createWriteStream(outputPath)
  );
  console.log("Compressed successfully with flat memory usage!");
}

// Note: also supports AbortSignal as last arg:
// await pipeline(src, dest, { signal: AbortSignal.timeout(10_000) });
void compressUpperFile;
```

**4. Common mistakes / tricky points**

- **Using `.pipe()` in production:** If the client disconnects mid-download or gzip emits an error, `.pipe()` leaves the `fs.createReadStream` FD open forever—slowly leaking descriptors until `EMFILE`! Always use `pipeline()`.
- **Ignoring the boolean return value of `res.write(chunk)`:** Tight `for` loops calling `res.write()` without waiting for `"drain"` buffer gigabytes in RAM and OOM-kill the process!
- **Forgetting `objectMode: true`:** Streams only accept `Buffer`/`string`/`Uint8Array` by default; pushing plain JS objects throws `TypeError [ERR_INVALID_ARG_TYPE]` unless `objectMode: true` is set.

**5. Memory hook**

"**R**ead (source), **W**rite (sink), **D**uplex (two-way), **T**ransform (filter)—always connect with **`pipeline()`**, never raw `.pipe()`!"

**6. Follow-up interview question**

How do **Node.js Streams** compare to the Web Standard **`ReadableStream` / `WritableStream`** (returned by `fetch()` in Node 18+), and how do you convert between them (`Readable.fromWeb` / `Readable.toWeb`)?

---

### Question 84: How is Express.js architected, and what is the full lifecycle of an HTTP request through Express?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Picture an incoming HTTP request entering an airport terminal:
1. It passes through security gates in exact order (**application middleware**: request ID → logging → CORS → rate limiter → body parser).
2. It follows signs to the right terminal (**router matching**: `/api/v1/orders`).
3. At the gate, it goes through final checks (**route middleware**: auth → role guard → Zod validator).
4. The **controller** handles the request (calling services/DB) and either hands back a boarding pass (`res.json()`) **or** pulls the red alarm (`next(err)` / thrown error) which skips straight to the **4-argument error-handling desk** at the end!

**2. Technical answer**

Internally, Express builds a **middleware stack** of `Layer` objects (matching HTTP method + path pattern) attached to `app` and sub-`express.Router()` instances.

**Full HTTP request lifecycle:**
1. TCP connection accepted by `http.Server` → emits `request` event with `(req, res)`.
2. Node calls `app(req, res)`. Express augments `req`/`res` prototypes (adding `req.path`, `req.query`, `res.status()`, `res.json()`, etc.).
3. Express iterates through the **registered stack top-to-bottom** (strictly in `app.use()` / `app.METHOD()` **registration order!**).
4. Each matching normal middleware `(req, res, next)` either:
   - Ends the response (`res.json()`, `res.send()`, `res.end()`), **OR**
   - Calls `next()` to advance to the next matching layer, **OR**
   - Calls `next(err)` (or throws) to jump into **error-handling mode** (skipping all remaining normal 3-arg middleware until the next **4-arg** `(err, req, res, next)` handler!).
5. If no route sends a response, the request hits your final **404 catch-all middleware** (otherwise Express's default plain-text 404).
6. Finally, `res` finishes flushing bytes over the socket and emits `"finish"` (useful for structured access logging with final status code & latency!).

**3. Code example**

```js
import express from "express";

const app = express();

// 1. Global middleware (order matters!)
app.use((req, res, next) => {
  const start = performance.now();
  res.on("finish", () => {
    const ms = (performance.now() - start).toFixed(1);
    console.log(`${req.method} ${req.originalUrl} -> ${res.statusCode} (${ms}ms)`);
  });
  next();
});

app.use(express.json({ limit: "1mb" }));

// 2. Modular Router
const ordersRouter = express.Router();
ordersRouter.get("/:id", (req, res) => {
  res.json({ id: req.params.id, status: "paid" });
});
app.use("/api/orders", ordersRouter);

// 3. 404 handler (AFTER all routes, BEFORE error handler!)
app.use((_req, res) => {
  res.status(404).json({ error: "Route not found" });
});

// 4. Centralized Error handler (4 args — always LAST!)
app.use((err, _req, res, _next) => {
  res.status(err.statusCode ?? 500).json({ error: err.message ?? "Internal Server Error" });
});
```

**4. Common mistakes / tricky points**

- **Registering `express.json()` or auth middleware *after* routes:** Those routes never receive `req.body` or `req.user`!
- **Putting the 404 handler *before* routers or the error handler *before* routes:** Breaks routing or misses thrown errors!
- **Hanging requests:** Forgetting to call `next()` *and* forgetting to send a response causes the client to spin until timeout!
- **Logging latency before `next()`:** Measuring before `res.on("finish")` only times synchronous setup—not async DB queries!

**5. Memory hook**

"Express runs top-to-bottom: **global middleware → routers → route handlers → 404 catch-all → 4-arg error handler**—log on `res.on(\"finish\")`."

**6. Follow-up interview question**

How does `next("route")` differ from `next()` and `next(err)` inside an Express route handler, and when is it useful?

---

### Question 85: How does Express middleware work, including ordering, `next()`, and the difference between app-level, router-level, and route-level middleware?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Think of middleware as **toll booths and checkpoints along a highway**:
- **Application-level middleware** (`app.use(...)`) sits at the **city entrance**—every car passes through (logging, Helmet security headers, JSON parsing, request ID).
- **Router-level middleware** (`apiRouter.use(...)`) sits at a **district entrance**—only cars heading to `/api/admin/*` pass through (admin auth check).
- **Route-level middleware** (`router.post("/orders", validate(schema), handler)`) sits right at a **single parking garage door**—only that specific endpoint needs body validation or upload handling!

**2. Technical answer**

Every standard middleware has the signature `(req, res, next)` and executes sequentially in registration order.

- **Application-level:** `app.use(fn)` or `app.use("/api", fn)` — runs across the entire app or matching path prefix.
- **Router-level:** `const r = express.Router(); r.use(fn);` — scoped strictly to routes mounted on that router (great for modularity: public router vs authenticated router vs admin router!).
- **Route-level:** Passed as an array or argument list on a specific route: `app.post("/users", rateLimit, validateBody(UserSchema), createUser)`.
- **Third-party / Built-in:** `express.json()`, `express.urlencoded()`, `helmet()`, `cors()`, `compression()`.

**Important `next()` nuance:** Calling `next()` does **NOT** stop execution of the current function (just like any normal JS function call!)—so always `return next()` if lines follow, or guard carefully to avoid running post-response mutations!

**3. Code example**

```js
import express from "express";

const app = express();

// App-level
app.use(express.json());

// Reusable route-level middleware factory (closure!)
const requireRole = (role) => (req, res, next) => {
  if (req.user?.role !== role) {
    res.status(403).json({ error: "Forbidden" });
    return; // Stop here — do NOT call next()!
  }
  return next();
};

// Router-level: mount auth ONCE for all /api/admin routes!
const adminRouter = express.Router();
adminRouter.use((req, res, next) => {
  if (!req.headers.authorization) {
    res.status(401).json({ error: "Missing token" });
    return;
  }
  req.user = { id: "u_1", role: "admin" }; // (Simulated JWT verification)
  return next();
});

// Route-level guard layered on top:
adminRouter.delete("/users/:id", requireRole("admin"), (req, res) => {
  res.json({ deleted: req.params.id });
});

app.use("/api/admin", adminRouter);
```

**4. Common mistakes / tricky points**

- **Calling `next()` after `res.json()`:** Next middleware runs on an already-sent response → `ERR_HTTP_HEADERS_SENT`!
- **Calling `express.json()` globally *before* a Stripe/GitHub webhook route:** Webhook signature verification needs the **raw unparsed `Buffer`**, not parsed JSON! Mount `express.raw({ type: "application/json" })` on the webhook route *before* `express.json()`.
- **Doing heavy `app.use(cors())` wildcard config in production:** Always configure explicit allowed origins instead of reflecting arbitrary origins with `credentials: true`!

**5. Memory hook**

"**App-level** = every request; **Router-level** = one domain group; **Route-level** = one endpoint—and always `return` after `res.json()` or `next()`!"

**6. Follow-up interview question**

Why must a Stripe webhook endpoint be mounted *before* `app.use(express.json())` using `express.raw({ type: "application/json" })`?

---

### Question 86: How does error-handling middleware work in Express (including Express 4 vs Express 5 async error handling)?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Express tells a normal middleware apart from an error handler by **counting the parameters on the function**: 3 parameters `(req, res, next)` = normal checkpoint; **4 parameters `(err, req, res, next)`** = emergency desk! Whenever something goes wrong, Express fast-forwards straight past every normal checkpoint until it lands at the emergency desk. **The huge version catch:** Express 4 only caught *synchronous* throws—if an `async` route rejected a Promise, Express 4 ignored it (leaving the request hanging or crashing Node!). **Express 5** finally catches rejected `async` routes automatically!

**2. Technical answer**

- **Signature requirement:** Error-handling middleware **MUST declare exactly 4 parameters** `(err, req, res, next)` because Express inspects `fn.length === 4`! Drop unused `next` and Express treats it as normal middleware.
- **Express 4 vs Express 5 (major version difference!):**
  - **Express 4:** Synchronous `throw` triggers error middleware, **but rejected Promises / `throw` inside `async` handlers do NOT!** You must wrap async handlers with `try { ... } catch (err) { next(err); }` (or an `asyncHandler` helper / `express-async-errors`).
  - **Express 5 (stable release):** **Automatically forwards rejected Promises** from `async` route handlers and middleware to `next(err)`!
- **Headers-already-sent guard:** Always check `if (res.headersSent) return next(err);` (e.g., if an error happens halfway through streaming a response!).
- **Security rule:** Never leak stack traces, SQL errors, or internal file paths in production API responses—log full details server-side with `requestId`, return a clean error envelope to the client!

**3. Code example**

```js
import express from "express";

// Needed in Express 4 (built-in automatically in Express 5!):
const asyncHandler = (fn) => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next);

const app = express();

app.get(
  "/orders/:id",
  asyncHandler(async (req, res) => {
    const err = Object.assign(new Error("Order not found"), { statusCode: 404, code: "NOT_FOUND" });
    throw err; // Forwarded cleanly to error handler even in Express 4!
  })
);

// Centralized 4-arg error handler (ALWAYS keep `_next`!)
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err); // Delegate to Express default if stream started

  const status = Number.isInteger(err.statusCode) ? err.statusCode : 500;
  const isServerError = status >= 500;

  // Log full detail server-side:
  console.error({ requestId: req.requestId, status, err });

  // Return sanitized client response (no stack trace in production!):
  res.status(status).json({
    error: {
      code: isServerError ? "INTERNAL_ERROR" : (err.code ?? "REQUEST_ERROR"),
      message: isServerError ? "An unexpected error occurred" : err.message,
      requestId: req.requestId,
    },
  });
});
```

**4. Common mistakes / tricky points**

- **Removing unused `next` param** (`(err, req, res) => ...`): Silently disables error handling!
- **Returning raw `err.message` on `500` errors:** Leaks SQL table names, internal IP addresses, or stack traces to attackers!
- **Calling `next(err)` without noticing Express 4 async trap:** Unwrapped `async` handlers in Express 4 hang clients or crash the process on rejection.

**5. Memory hook**

"**4 args** `(err, req, res, next)` or it won't fire; **Express 4** needs `asyncHandler`/`try-catch`, **Express 5** catches async rejections automatically; hide stacks on `500`s."

**6. Follow-up interview question**

What happens if an error is thrown *inside* your 4-argument error-handling middleware itself, or after `res.write()` has already sent the first chunk of a streamed response?

---

### Question 87: What is the difference between authentication and authorization (RBAC vs ABAC), and how do sessions compare to JWTs?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

At an airport:
- **Authentication (AuthN)** is showing your passport at check-in: *"Who are you?"*
- **Authorization (AuthZ)** is scanning your boarding pass at the lounge door: *"Are you allowed inside?"*
  - **RBAC (Role-Based Access Control):** *"Only `BusinessClass` or `Admin` roles may enter."*
  - **ABAC (Attribute-Based Access Control):** *"Only the **owner** of this document—inside their **own org**—during **business hours** may edit it."*

And **Sessions vs JWTs** are like a **coat-check ticket vs a stamped wristband**:
- A **session ID** is a random ticket number stored in Redis/DB—you can revoke a single user's coat ticket instantly!
- A **JWT** is a cryptographically signed wristband carrying `{ sub, role, exp }`—any server can verify it without checking Redis, **but revoking it before expiry is harder!**

**2. Technical answer**

- **401 vs 403:**
  - **`401 Unauthorized`** = *Unauthenticated* (missing/invalid/expired credentials—who are you?).
  - **`403 Forbidden`** = *Authenticated, but not allowed* (insufficient permissions/role/ownership).

| Aspect | Server-side Sessions (Cookie + Redis/DB) | Stateless JWT Access Token |
| :--- | :--- | :--- |
| **State storage** | Server (Redis/DB) holds session data | Signed claims live inside token |
| **Lookup per request** | 1 fast Redis/DB read | Zero DB calls (CPU signature verify) |
| **Instant revocation / logout** | **Trivial** (`DEL session:id`) | Harder (needs short TTL + blocklist or token versioning) |
| **Best suited for** | Traditional web apps, strict revocation needs | Microservices, mobile/API clients, federated auth (OIDC) |
| **Common risk** | CSRF (if cookie without `SameSite`/CSRF token) | XSS (if stored in `localStorage`), leaked secret, stale role claims |

**Always check object-level authorization (prevent BOLA/IDOR!):** Checking `role === "user"` isn't enough—verify `resource.ownerId === req.user.id` (or `resource.tenantId === req.user.tenantId`)!

**3. Code example**

```js
// Combining AuthN outcome with RBAC + ABAC ownership check (prevents IDOR!):
function canEditInvoice(user, invoice) {
  if (!user) return { ok: false, status: 401, reason: "Authentication required" };

  // RBAC: admins can edit within their own tenant
  if (user.role === "admin" && user.tenantId === invoice.tenantId) {
    return { ok: true };
  }

  // ABAC: regular members can only edit their OWN draft invoices
  if (invoice.ownerId === user.id && invoice.status === "draft") {
    return { ok: true };
  }

  return { ok: false, status: 403, reason: "Forbidden" };
}

console.log(
  canEditInvoice(
    { id: "u1", role: "member", tenantId: "t1" },
    { id: "inv1", ownerId: "u2", tenantId: "t1", status: "draft" }
  )
);
// { ok: false, status: 403, reason: "Forbidden" }
```

**4. Common mistakes / tricky points**

- **Trusting `req.body.userId` or only checking "is logged in" (IDOR / BOLA):** #1 API vulnerability in OWASP API Top 10! Always derive actor identity from verified token/session and check resource ownership in the query (`WHERE id = $1 AND tenant_id = $2`).
- **Storing sensitive data inside JWT payloads:** JWTs are **Base64URL-encoded (readable by anyone!)**, *not* encrypted! (That's JWE.)
- **Confusing `401` and `403`:** Missing/bad token = `401`; valid token lacking permission = `403`.

**5. Memory hook**

"**AuthN** = *who* (`401`); **AuthZ** = *what* (`403`); **Sessions** revoke easily; **JWTs** verify statelessly—and always check **ownership** (anti-IDOR)!"

**6. Follow-up interview question**

If a user's `role` is downgraded from `"admin"` to `"member"` while they hold a valid 1-hour JWT, what happens—and how do production systems close that window?

---

### Question 88: How do JWT access tokens and refresh tokens work together securely (rotation, revocation, storage)?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

A single long-lived JWT is like handing someone a master keycard that stays valid for 30 days even if it gets stolen! Instead, split it into **two cards**:
- **Access Token (short-lived: 5–15 min):** Fast day-pass checked on every API call without hitting the database. If stolen, the damage window is tiny.
- **Refresh Token (long-lived: 7–30 days):** Opaque random secret stored **hashed** in your database (and inside an `HttpOnly`, `Secure`, `SameSite` cookie on web). Every time the client trades it for a new access token, you **rotate** it (revoke the old refresh token and issue a brand-new one!). If an already-used refresh token shows up again (**reuse detection**), someone stole it—immediately revoke the entire token family and force re-login!

**2. Technical answer**

**Hardened JWT verification checklist:**
- **Explicit algorithm allow-list:** Always pass `algorithms: ["RS256"]` or `["EdDSA"]` (or `["HS256"]` for symmetric single-service)—prevents **`alg: "none"`** and **RS256→HS256 key-confusion attacks**!
- **Validate standard claims:** `exp` (expiration), `iss` (issuer), `aud` (audience), `sub` (subject).
- **Prefer asymmetric keys (`RS256`/`EdDSA`) in microservices:** Auth service signs with **private key**; other services verify with **public key** (via JWKS endpoint, rotatable with `kid` header).
- **Refresh token security:**
  - Generate cryptographically random opaque tokens (`crypto.randomBytes(32).toString("base64url")`), store **SHA-256 hash** in DB (like a password!).
  - **Rotation + reuse detection:** Track a `familyId`; reusing a revoked token invalidates the whole family!
- **Safe browser storage:** Store refresh token in **`HttpOnly; Secure; SameSite=Lax/Strict; Path=/auth/refresh`** cookie (inaccessible to JS/XSS!). Keep access token in **memory** (avoid `localStorage` if XSS risk matters).

**3. Code example**

```js
import crypto from "node:crypto";

// Opaque refresh token generation & hashing (store ONLY `tokenHash` in DB!)
function createRefreshToken() {
  const rawToken = crypto.randomBytes(32).toString("base64url");
  const tokenHash = crypto.createHash("sha256").update(rawToken).digest("hex");
  return { rawToken, tokenHash };
}

// Strict JWT verification concept (e.g., using `jose` — modern standard library):
// import { jwtVerify } from "jose";
// const { payload } = await jwtVerify(token, publicKey, {
//   algorithms: ["RS256"], // Explicit allow-list!
//   issuer: "https://auth.example.com",
//   audience: "https://api.example.com",
// });

const { rawToken, tokenHash } = createRefreshToken();
console.log({
  cookieValueLength: rawToken.length, // 43 chars (256 bits entropy)
  storedInDbHash: tokenHash.slice(0, 16) + "...",
});
```

**4. Common mistakes / tricky points**

- **Calling `jwt.decode()` instead of `jwt.verify()`:** `decode()` skips signature checking completely—anyone can forge `{ role: "admin" }`!
- **Not pinning `algorithms`:** Leaves apps vulnerable to key-confusion / `none` algorithm exploits.
- **Storing raw refresh tokens in DB:** If the DB is dumped, attackers immediately hijack every active session! Store SHA-256 hashes.
- **Storing JWTs in `localStorage` blindly:** Any single XSS script can read `localStorage.getItem("token")` and exfiltrate it.

**5. Memory hook**

"**Short access JWT** (5–15 min, pinned `alg`/`iss`/`aud`) + **hashed rotating refresh token** (`HttpOnly` cookie, reuse kills the family)."

**6. Follow-up interview question**

What is the race condition when a frontend fires **two concurrent API requests** right as the access token expires, both triggering `/auth/refresh` with the *same* rotating refresh token—and how do you prevent accidentally logging the user out?

---

### Question 89: How should passwords be hashed and verified in Node.js (`argon2`, `bcrypt`, `crypto.scrypt`, timing-safe comparison)?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Hashing a password with SHA-256 is like putting a padlock made of cardboard on your house—modern GPUs can test **billions** of SHA-256 guesses per second! Proper password hashing uses an intentionally **slow, memory-hard** recipe (**Argon2id**, **scrypt**, or **bcrypt**) with a **unique random salt** per user—so identical passwords produce completely different hashes (defeating rainbow tables!), and brute-forcing even one user costs serious time and RAM. And when comparing derived bytes, use **constant-time comparison** so attackers can't measure microsecond timing differences to guess secret tokens byte-by-byte!

**2. Technical answer**

- **Never use:** Plaintext, reversible encryption, or fast hashes (`MD5`, `SHA-1`, `SHA-256`, `SHA-512`)!
- **Recommended algorithms (OWASP order):**
  1. **`Argon2id`** (via `argon2` package) — modern gold standard (memory-hard + GPU/ASIC resistant).
  2. **`scrypt`** (**built into Node.js `node:crypto`!** Zero native deps, memory-hard!).
  3. **`bcrypt`** (cost factor ≥10–12; watch out for its **72-byte input truncation**!).
- **Automatic per-user salt:** Prevents precomputed rainbow-table attacks and hides duplicate passwords across users.
- **Constant-time comparison:** Always use **`crypto.timingSafeEqual(bufA, bufB)`** when comparing hashes/HMACs/API tokens (check equal byte lengths first, or `timingSafeEqual` throws!).
- **Thread-pool caution:** Use **async** hashing (never `*Sync`!) so you don't freeze the event loop—and watch `UV_THREADPOOL_SIZE` under login bursts.

**3. Code example**

```js
import crypto from "node:crypto";
import { promisify } from "node:util";

const scryptAsync = promisify(crypto.scrypt);

// Built-in zero-dependency password hashing with Node.js `crypto.scrypt`
async function hashPassword(password) {
  const salt = crypto.randomBytes(16).toString("hex");
  const derivedKey = await scryptAsync(password, salt, 64);
  return `${salt}:${derivedKey.toString("hex")}`;
}

async function verifyPassword(password, stored) {
  const [salt, keyHex] = stored.split(":");
  if (!salt || !keyHex) return false;

  const keyBuf = Buffer.from(keyHex, "hex");
  const derivedBuf = await scryptAsync(password, salt, keyBuf.length);

  // Guard length before timingSafeEqual (prevents RangeError!)
  if (keyBuf.length !== derivedBuf.length) return false;
  return crypto.timingSafeEqual(keyBuf, derivedBuf);
}

const stored = await hashPassword("correct-horse-battery-staple");
console.log("Valid:", await verifyPassword("correct-horse-battery-staple", stored)); // true
console.log("Wrong:", await verifyPassword("wrong-password", stored));               // false
```

**4. Common mistakes / tricky points**

- **Using `sha256(password)` or `sha256(password + salt)`:** Still billions of guesses/sec on GPUs! Fast hashes are for integrity/refresh-token digests (high-entropy random tokens), **never** human passwords.
- **Comparing hashes with `===`:** Short-circuits on the first mismatching byte (theoretical timing side-channel). Use `crypto.timingSafeEqual`.
- **Forgetting bcrypt's 72-byte limit:** Passwords longer than 72 bytes are silently truncated in bcrypt!
- **Calling `scryptSync` / `bcrypt.hashSync` in login endpoints:** Freezes the entire server for ~100–300 ms per login!

**5. Memory hook**

"**Argon2id** > **scrypt** (built-in!) > **bcrypt** (72-byte cap)—**unique salt**, **async**, and **`timingSafeEqual`** (never `SHA-256`!)."

**6. Follow-up interview question**

If you store passwords with `scrypt` or `bcrypt` today and need to increase the cost factor (or migrate to `Argon2id`) next year, how do you upgrade existing users smoothly without forcing a mass password reset?

---

### Question 90: What are the core principles of production REST API design (resources, HTTP methods, idempotency, status codes, pagination, versioning, error formats)?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

A clean REST API feels like a well-organized library catalog: **nouns** name the shelves (`/orders`, `/users/42/invoices`), **HTTP verbs** describe the action (`GET`, `POST`, `PATCH`, `DELETE`), **status codes** tell you the exact outcome (`201 Created`, `404 Not Found`, `409 Conflict`, `429 Too Many Requests`), and **idempotency** means pressing the elevator button twice won't summon a duplicate elevator or **charge a customer's card twice**!

**2. Technical answer**

| Method | Purpose | Safe? (no side effects) | Idempotent? (repeat = same state) | Typical Success Code |
| :--- | :--- | :---: | :---: | :--- |
| `GET` | Read resource(s) | Yes | Yes | `200 OK` |
| `POST` | Create resource / action | No | **No** (use `Idempotency-Key`!) | `201 Created` (+ `Location`) / `202 Accepted` |
| `PUT` | Full replacement / upsert | No | Yes | `200 OK` / `204 No Content` |
| `PATCH` | Partial update | No | Usually (depends on op) | `200 OK` |
| `DELETE` | Remove resource | No | Yes | `204 No Content` |

**Production essentials:**
- **Resource-oriented plural nouns:** `/v1/orders/{orderId}/items` (not `/getOrderById` or `/createUser`).
- **Status codes matter:** `400` malformed/validation error, `401` unauthenticated, `403` forbidden, `404` missing, `409` duplicate/state conflict, `422` semantic validation error, `429` rate-limited (+ `Retry-After`), `500`/`503` server errors.
- **Pagination:**
  - **Offset (`?page=2&limit=20`):** Easy, allows jumping pages, **but degrades at high offsets (`OFFSET 100000`) and skips/duplicates rows under concurrent inserts!**
  - **Cursor / Keyset (`?cursor=abc&limit=20`):** Constant $O(1)$ index seek, stable under live writes—**preferred for large feeds & production APIs!**
- **Versioning:** URI prefix (`/v1/...`) is the most explicit and widely adopted (keep backwards compatibility via additive changes whenever possible!).
- **Idempotency keys:** Accept `Idempotency-Key` header on payment/create `POST`s, store outcome in DB/Redis, return cached response on safe retries.
- **Consistent error format:** RFC 9457 (`Problem Details`) or consistent `{ error: { code, message, details, requestId } }`.

**3. Code example**

```js
// Cursor-based pagination query helper (keyset: O(1) seek using composite index!)
function buildCursorQuery({ cursor, limit = 20 }) {
  const safeLimit = Math.min(Math.max(Number(limit) || 20, 1), 100); // Hard cap!

  // Fetch `limit + 1` rows to know whether `hasMore` is true without a slow COUNT(*)!
  return {
    sql: cursor
      ? `SELECT id, total_cents, created_at FROM orders
         WHERE created_at < $1 ORDER BY created_at DESC, id DESC LIMIT $2`
      : `SELECT id, total_cents, created_at FROM orders
         ORDER BY created_at DESC, id DESC LIMIT $1`,
    params: cursor ? [cursor, safeLimit + 1] : [safeLimit + 1],
    safeLimit,
  };
}

console.log(buildCursorQuery({ cursor: "2026-01-01T00:00:00Z", limit: 500 }));
// Notice `safeLimit` is capped at 100 (protects DB from `?limit=999999`!)
```

**4. Common mistakes / tricky points**

- **Returning `200 OK` with `{ success: false, error: "..." }`:** Breaks HTTP caching, observability alerts, SDK retry logic, and standard tooling!
- **Uncapped `?limit=` parameter:** Letting clients request `?limit=1000000` is a trivial denial-of-service vector! Always cap `limit`.
- **Ignoring concurrent `POST` retries:** Mobile apps on flaky Wi-Fi retry `POST /payments`—without an `Idempotency-Key` backed by a unique constraint, you double-charge!
- **Confusing `PUT` (full replace) with `PATCH` (partial update).**

**5. Memory hook**

"**Plural nouns**, **right HTTP verbs & status codes**, **cursor pagination** (+ hard `limit` cap), **`Idempotency-Key`** on risky `POST`s, and **consistent error envelopes**."

**6. Follow-up interview question**

Why does fetching `LIMIT safeLimit + 1` work cleanly for cursor pagination—and what tie-breaker column should you include in `WHERE`/`ORDER BY` when two rows share the exact same `created_at` timestamp?

---

### Question 91: How do database connections and connection pooling work in Node.js backends?

**Difficulty:** Intermediate

**1. Simple explanation / story analogy**

Opening a brand-new database connection (TCP handshake + TLS + Postgres authentication + spawning a backend process) takes ~20–100 ms—like building a new delivery truck every time someone orders a pizza! A **connection pool** keeps a small **reusable fleet of parked, warmed-up connections** ready to go. When a request needs a query, it **borrows** a connection for ~2 ms, runs the query, and **returns it straight to the pool**. When all connections are busy, extra requests wait briefly in a queue (with a timeout!) instead of crashing the database.

**2. Technical answer**

- **Why pools matter:** Databases (especially PostgreSQL, where each connection spawns an OS process consuming ~5–10 MB RAM!) have strict `max_connections` limits. Creating a connection per HTTP request wastes latency and crashes the DB under spikes.
- **Key pool configuration knobs (`pg.Pool` example):**
  - `max`: Max concurrent connections **per Node.js instance** (rule of thumb: keep total `instances × max` safely below DB `max_connections`—remember rolling deploys temporarily run extra pods!).
  - `connectionTimeoutMillis`: Fail fast (e.g., `2000–5000 ms`) when the pool is saturated instead of hanging forever.
  - `idleTimeoutMillis`: Close unused connections after idle time (e.g., `30_000 ms`).
  - `statement_timeout` (DB-side): Abort runaway queries so one bad query doesn't hold a connection indefinitely!
- **Transactions require a single checked-out client!** Never run `BEGIN` / `INSERT` / `COMMIT` via `pool.query(...)` (each call might hit a **different connection**!)—always check out with `const client = await pool.connect()` and **`client.release()` inside `finally`**!
- **Serverless / high-replica scaling:** Use an external connection pooler like **PgBouncer** (transaction pooling mode) or RDS Proxy when hundreds of lambdas/pods connect to one Postgres database!

**3. Code example**

```js
import pg from "pg";

export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 15,                         // Per Node instance — budget across ALL replicas!
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 3_000,  // Fail fast under saturation
  statement_timeout: 10_000,       // Kill runaway queries after 10s
});

pool.on("error", (err) => {
  // Catches unexpected errors on IDLE clients so Node doesn't crash!
  console.error("Unexpected idle DB client error:", err);
});

// Safe transaction pattern: checkout ONE client, ALWAYS release in `finally`!
export async function transferFunds(fromId, toId, amountCents) {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query(
      "UPDATE accounts SET balance_cents = balance_cents - $1 WHERE id = $2",
      [amountCents, fromId]
    );
    await client.query(
      "UPDATE accounts SET balance_cents = balance_cents + $1 WHERE id = $2",
      [amountCents, toId]
    );
    await client.query("COMMIT");
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release(); // CRITICAL! Forgetting this leaks the connection permanently!
  }
}
```

**4. Common mistakes / tricky points**

- **Calling `pool.query("BEGIN")`:** Runs `BEGIN` on connection A and `INSERT` on connection B—completely breaks transactions!
- **Forgetting `client.release()` in `finally` (or only releasing on success):** Any thrown error permanently leaks a connection until the pool hits `max` and the whole API hangs!
- **Running `max: 100` across 20 pods on a DB with `max_connections = 200`:** Instant `too many clients already` outage! Do the math: `max_pods × pool_max < db_max_connections - admin_buffer`.
- **Missing `pool.on("error")`:** An idle TCP drop from Postgres emits `"error"` on the pool—without a listener, Node crashes!

**5. Memory hook**

"Reuse warmed-up connections via a **bounded pool**; checkout **one client per transaction** and **always `release()` in `finally`**; size `pods × max` below DB limits!"

**6. Follow-up interview question**

Why does `pg.Pool` behave fine with `pool.query(...)` for single queries, yet fail silently on transactions—and what extra pitfall happens when you switch Postgres behind **PgBouncer in transaction mode** (think: prepared statements and `SET` variables)?

### Node.js Advanced (Q92–Q100)

---

### Question 92: How do `child_process` (`spawn`, `exec`, `execFile`, `fork`), `worker_threads`, and `cluster` differ, and when should you use each?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

When one Node.js thread isn't enough, you have three scaling tools—think of them like growing a restaurant:
- **`worker_threads`** adds **extra chefs inside the SAME kitchen**: lightweight, they can share cutting boards directly (`SharedArrayBuffer`), perfect for **CPU-heavy JS work** (image resizing, crypto, heavy parsing) without blocking the event loop!
- **`child_process`** calls an **outside vendor** (like `ffmpeg`, `python`, `pdftoppm`, or another script) in a totally separate OS process.
- **`cluster`** opens **identical copies of the whole restaurant on the same building address** (sharing port `3000` via a primary process) to use all CPU cores for incoming HTTP traffic—though in modern Kubernetes/Docker, teams usually prefer **one process per container + horizontal scaling** instead!

**2. Technical answer**

| Mechanism | Separate OS process? | Shared memory? | IPC channel? | Best use case |
| :--- | :---: | :---: | :---: | :--- |
| **`child_process.spawn`** | Yes | No | Pipes (streams!) | Running external binaries with **large/streaming output** (`ffmpeg`, `git`, `tar`) |
| **`child_process.exec`** | Yes (spawns shell!) | No | Buffered stdout/stderr | Short shell commands (**NEVER pass user input — command injection!**) |
| **`child_process.execFile`** | Yes (no shell by default) | No | Buffered stdout/stderr | Safer execution of a specific binary with arg array |
| **`child_process.fork`** | Yes (Node-only) | No | Built-in JS IPC (`send`) | Isolated Node.js subprocesses (separate memory/crash isolation) |
| **`worker_threads`** | **No** (threads in 1 process) | **Yes** (`SharedArrayBuffer` / `Atomics`) | `MessagePort` | **CPU-bound JS work** (compression, PDF, parsing, hashing) |
| **`cluster`** | Yes (primary + N workers) | No | IPC + **shared TCP port** | Utilizing multi-core VM/bare-metal hosts for HTTP servers (PM2 style) |

**3. Code example**

```js
// 1. Safe external binary call (execFile — NO shell, immune to `; rm -rf` injection!)
import { execFile } from "node:child_process";
import { promisify } from "node:util";
const execFileAsync = promisify(execFile);

async function getNodeVersionSafely() {
  const { stdout } = await execFileAsync(process.execPath, ["-v"], { timeout: 5000 });
  return stdout.trim();
}

// 2. Worker thread concept (offload CPU-heavy work off the main event loop!)
import { Worker, isMainThread, parentPort, workerData } from "node:worker_threads";

function runCpuTask(limit) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(new URL(import.meta.url), { workerData: limit });
    worker.once("message", resolve);
    worker.once("error", reject);
    worker.once("exit", (code) => {
      if (code !== 0) reject(new Error(`Worker exited with code ${code}`));
    });
  });
}

if (isMainThread) {
  getNodeVersionSafely().then((v) => console.log("execFile Node:", v));
  // runCpuTask(10_000_000).then((res) => console.log("Worker result:", res));
} else {
  let sum = 0;
  for (let i = 0; i < workerData; i++) sum += i;
  parentPort?.postMessage(sum);
}
```

**4. Common mistakes / tricky points**

- **Using `child_process.exec(\`convert ${userFile}\`)`:** Critical **OS Command Injection** vulnerability! Always use `execFile` or `spawn` with an argument array (and `shell: false`).
- **Using `exec` for large output:** Buffers everything in memory and crashes once output exceeds `maxBuffer` (default 1 MB)—use `spawn` with streams!
- **Creating a new `Worker` on every single HTTP request:** Spawning a worker takes tens of milliseconds and allocates a fresh V8 isolate (~MBs)! Use a **fixed worker pool** (e.g., `piscina`).
- **Using `cluster` *inside* Kubernetes pods blindly:** Makes memory/CPU budgeting, log correlation, and graceful shutdown messier when Kubernetes already scales single-process pods horizontally!

**5. Memory hook**

"**`spawn`/`execFile`** for external binaries (never `exec` user input!); **`worker_threads`** (pooled) for CPU-bound JS; **`cluster`** for multi-core HTTP on one VM (K8s prefers 1 proc/container)."

**6. Follow-up interview question**

Why does `cluster` allow multiple Node.js processes to listen on port `3000` simultaneously without throwing `EADDRINUSE`?

---

### Question 93: How do you detect, diagnose, and fix memory leaks in a production Node.js service (heap snapshots, RSS vs heapUsed, retainers)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Diagnosing a memory leak is like detective work on a leaking water tank. First, you watch the water gauge (**`process.memoryUsage()` metrics over time**): normal apps look like a **sawtooth wave** (water fills with requests, GC flushes it right back down to the same floor). A leak looks like a **sawtooth climbing a staircase**—the floor after every GC keeps rising! Then you take **three photographs** (heap snapshots: baseline → after load → after more load) and use the **"Objects allocated between Snapshot 1 and 2" (Comparison view)** to catch the exact object type accumulating and inspect its **Retainers chain** to see *which line of code* is refusing to let it go.

**2. Technical answer**

**Step 1 — Know which memory bucket is growing (`process.memoryUsage()`):**
- **`heapUsed` climbing:** JS object leak (unbounded `Map`/array, closures, listeners, timers).
- **`external` / `arrayBuffers` climbing while `heapUsed` stays flat:** Off-heap leak (`Buffer`s, `subarray` slices retaining huge buffers, unclosed native addon handles, zlib/crypto handles).
- **`rss` climbing while `heapUsed` and `external` stay flat:** Native C++ memory leak, fragmented allocator pages, or thread stacks (`UV_THREADPOOL_SIZE` / native addons).

**Step 2 — Capture evidence safely:**
- **Dev/staging:** Start with `node --inspect` (or send `SIGUSR2` / use `node:inspector` / `v8.writeHeapSnapshot()`).
- **Important production warning:** Taking a heap snapshot **pauses the V8 event loop** and can spike memory by **2×** (risking OOM-kill!). Drain the pod from the load balancer first or reproduce on a canary/staging replica!

**Step 3 — Analyze in Chrome DevTools Memory tab:**
- Use the **Three-Snapshot technique** (S1 baseline → load → S2 → load → S3) to ignore one-time warmup caches.
- Inspect **Comparison** view sorted by **# Delta / Size Delta**, then trace the **Retainers** tree from the leaking object straight up to the **GC Root**!
- *(Also note: V8 caps default heap size around ~2–4 GB depending on RAM/Node version; set `--max-old-space-size` deliberately below your container memory limit so Node fails cleanly before the Linux OOM-killer hits with `SIGKILL` / exit `137`!)*

**3. Code example**

```js
import v8 from "node:v8";

// Lightweight periodic memory telemetry (safe for production metrics/logs!)
function logMemoryStats() {
  const m = process.memoryUsage();
  const heapStats = v8.getHeapStatistics();
  const toMB = (bytes) => Number((bytes / 1024 / 1024).toFixed(1));

  console.log({
    rssMB: toMB(m.rss),
    heapUsedMB: toMB(m.heapUsed),
    heapTotalMB: toMB(m.heapTotal),
    heapLimitMB: toMB(heapStats.heap_size_limit),
    externalMB: toMB(m.external),
    arrayBuffersMB: toMB(m.arrayBuffers),
  });
}

// On-demand snapshot ONLY when triggered safely on an isolated/canary instance:
// const file = v8.writeHeapSnapshot("/tmp/heap-" + Date.now() + ".heapsnapshot");
logMemoryStats();
```

**4. Common mistakes / tricky points**

- **Taking a single heap snapshot and guessing:** You'll waste hours staring at normal startup caches! Always compare **3 snapshots** across traffic cycles.
- **Forgetting to set `--max-old-space-size` inside small containers:** A container with a 512 MB limit might let V8 grow past 512 MB before triggering aggressive GC, causing abrupt `SIGKILL` (exit code `137`)! Rule of thumb: set `--max-old-space-size` to **~70–75%** of container RAM (leaving headroom for `external`/Buffers/native code/stack).
- **Exposing `--inspect=0.0.0.0:9229` on a public network:** **Critical RCE vulnerability!** Anyone connecting to the inspector port gets full remote code execution! Bind strictly to `127.0.0.1` via SSH/kubectl port-forward.

**5. Memory hook**

"**Sawtooth flat = healthy**, **climbing floor = leak**—watch `heapUsed` vs `external` vs `rss`, then take **3 heap snapshots** and trace **Retainers**."

**6. Follow-up interview question**

Why does setting `--max-old-space-size=1024` inside a 1024 MB Docker container *still* risk getting OOM-killed (exit code `137`)?

---

### Question 94: How do you design structured logging, metrics, health checks, and observability (tracing, correlation IDs) in Node.js?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Running a backend in production without observability is like flying a plane with no dashboard dials—you only find out something broke when passengers complain! Observability rests on **three pillars**:
1. **Structured Logs (JSON):** Searchable black-box flight records (`{ level, msg, requestId, userId, latencyMs }`) instead of messy `console.log("err happened for bob")`.
2. **Metrics (RED/Golden Signals):** Fast dashboard gauges & histograms (**R**ate, **E**rrors, **D**uration, CPU, memory, event-loop lag, DB pool saturation).
3. **Distributed Tracing (OpenTelemetry):** A single **correlation/trace ID** passed across every microservice and DB query so you can see the exact millisecond breakdown of one slow request!

Plus **two health checks**: **Liveness** (*"is my process alive/not deadlocked?"*) and **Readiness** (*"am I ready to receive traffic—DB connected, not shutting down?"*).

**2. Technical answer**

- **Structured JSON logging (use `pino` or `winston`, not `console.log`):**
  - Asynchronous, ultra-low overhead JSON lines written to **`stdout`** (let Docker/FluentBit/CloudWatch collect and ship logs—don't write rotating log files inside ephemeral containers!).
  - **Redact sensitive fields** (`authorization`, `cookie`, `password`, `creditCard`, `req.headers.cookie`, tokens!).
  - Attach a **`requestId` / OpenTelemetry `traceId`** automatically to every log line (via `AsyncLocalStorage`, Q100!).
- **Metrics (Prometheus / OpenTelemetry):**
  - Track **Rate** (req/s), **Errors** (4xx/5xx ratio), **Duration** (**p50/p95/p99 histograms**, *not* averages!), plus runtime metrics (`event_loop_lag`, `heapUsed`, `db_pool_waiting`).
- **Health checks (critical Kubernetes distinction!):**
  - **`/health/live` (Liveness):** Lightweight! Checks only that the process/event loop responds. **Do NOT check Postgres/Redis here**—otherwise a temporary DB blip causes Kubernetes to kill & restart *every healthy API pod* (restart storm!).
  - **`/health/ready` (Readiness):** Checks whether this pod can serve traffic (`!isShuttingDown` AND critical dependencies reachable with a short timeout). Failing readiness simply removes the pod from the load balancer temporarily without restarting it!

**3. Code example**

```js
import express from "express";

const app = express();
let isShuttingDown = false;

// Liveness: ONLY proves process & event loop are alive (never checks DB!)
app.get("/health/live", (_req, res) => {
  res.status(200).json({ status: "ok" });
});

// Readiness: checks shutdown flag + critical dependencies with short timeout!
app.get("/health/ready", async (_req, res) => {
  if (isShuttingDown) {
    res.status(503).json({ status: "draining" });
    return;
  }
  try {
    // Example: await db.query("SELECT 1") with 1s timeout
    res.status(200).json({ status: "ready" });
  } catch (err) {
    res.status(503).json({ status: "not_ready" });
  }
});

// Structured JSON access log helper (in prod, use `pino` with `redact`!)
function logEvent(level, fields) {
  process.stdout.write(JSON.stringify({ ts: new Date().toISOString(), level, ...fields }) + "\n");
}
logEvent("info", { msg: "Health endpoints registered", service: "orders-api" });
```

**4. Common mistakes / tricky points**

- **Checking the database inside the *liveness* probe:** Turns a 5-second DB failover into a catastrophic full-cluster pod restart loop!
- **Using average latency instead of p95/p99:** If 99 requests take 10 ms and 1 takes 10,000 ms, the average looks okay (~110 ms) while 1% of users are timing out!
- **Logging PII, passwords, `Authorization` headers, or full `req.body`:** Security & compliance violation (GDPR/PCI/SOC2)—always configure logger redaction rules!
- **High-cardinality metric labels:** Never put `userId` or raw URL paths (`/users/12345`) as Prometheus labels—causes memory explosion in your metrics backend! Use route templates (`/users/:id`).

**5. Memory hook**

"**Logs** (JSON + redacted + `traceId`), **Metrics** (p99 RED + lag), **Traces** (OTel)—**Live** checks *process*, **Ready** checks *DB & draining*."

**6. Follow-up interview question**

Why is putting `userId` or `/orders/987654` as a Prometheus metric label dangerous, and how should you track per-user latency debugging instead?

---

### Question 95: How does rate limiting work in Node.js APIs (fixed window, sliding window, token bucket, Redis-backed distributed limits)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Rate limiting is the **bouncer controlling traffic** so one runaway script or DDoS attacker can't crash your API or bankrupt your SMS/AI bill.
- **Fixed window:** *"Max 100 requests per clock minute (12:00–12:01)."* Simple, **but** an attacker can fire 100 requests at `12:00:59` and 100 more at `12:01:01` (**2× boundary burst!**).
- **Sliding window log / counter:** Smooths out that boundary spike by counting the *rolling* last 60 seconds.
- **Token bucket:** A bucket refills steadily (e.g., 10 tokens/sec up to capacity 50). Normal users can burst up to 50 instantly, then settle at 10/sec smoothly!
- **Distributed store (Redis):** When you run **10 Node.js replicas** behind a load balancer, an in-memory `Map` gives each user **10×** the limit! Store counters atomically in **Redis** (using a Lua script or atomic pipeline) so all pods share one limit!

**2. Technical answer**

| Algorithm | Burst handling | Memory | Best for |
| :--- | :--- | :--- | :--- |
| **Fixed Window** | Weak (2× burst at boundary) | $O(1)$ per key | Simple basic limits |
| **Sliding Window Counter** | Good (weighted overlap estimate) | $O(1)$ per key | High-scale REST APIs (great accuracy/cost balance!) |
| **Token Bucket** | Allows controlled bursts, smooth refill | $O(1)$ per key | APIs with occasional legitimate bursts (webhooks, dashboards) |
| **Leaky Bucket** | Strictly flat output rate (queues/drops) | Queue size | Smoothing outbound calls to fragile third-party APIs |

**Production details:**
- Return **`429 Too Many Requests`** with **`Retry-After`** (seconds) and standard `RateLimit-*` headers.
- **Layer limits by dimension:** IP (unauthenticated endpoints), User ID / API Key (authenticated routes), **and strict tight limits** on expensive/sensitive endpoints (`/login`, `/forgot-password`, `/otp`, AI/export endpoints!).
- **Express behind a proxy:** Set `app.set("trust proxy", N)` carefully so `req.ip` reflects the real client IP instead of the load balancer's IP (which would rate-limit *everyone* together!).
- **Atomicity in Redis:** Plain `GET` → increment in JS → `SET` creates race conditions under concurrency! Use an atomic **Lua script** (or `INCR` + `EXPIRE` carefully inside Lua!).

**3. Code example**

```js
// Atomic Redis Fixed-Window rate limiter via Lua script (no race condition!):
const FIXED_WINDOW_LUA = `
  local current = redis.call("INCR", KEYS[1])
  if current == 1 then
    redis.call("EXPIRE", KEYS[1], ARGV[1])
  end
  local ttl = redis.call("TTL", KEYS[1])
  return { current, ttl }
`;

async function checkRateLimit(redis, key, { maxRequests = 100, windowSec = 60 } = {}) {
  const [count, ttl] = await redis.eval(FIXED_WINDOW_LUA, 1, `rl:${key}`, String(windowSec));
  return {
    allowed: count <= maxRequests,
    remaining: Math.max(0, maxRequests - count),
    retryAfterSec: ttl > 0 ? ttl : windowSec,
  };
}

// Fail-open vs Fail-closed decision if Redis goes down:
// - Public read API: often fail-open (log alert, keep serving users)
// - /login, /otp, SMS/billing endpoints: fail-closed (or fall back to local memory limit!)
void checkRateLimit;
```

**4. Common mistakes / tricky points**

- **Using `express-rate-limit`'s default in-memory store across multiple pods:** Every pod maintains its own counter, multiplying the effective limit by replica count!
- **Calling `INCR` then `EXPIRE` as two separate Redis commands:** If Node crashes between them, the key has **no TTL** and permanently blocks the user forever! Use a Lua script.
- **Wrong `trust proxy` setting:** `trust proxy: false` blocks the load balancer (all users share 1 IP!); `trust proxy: true` blindly lets attackers spoof `X-Forwarded-For` to bypass limits! Set the exact hop count (e.g., `1` behind one ALB/Nginx).

**5. Memory hook**

"**Fixed** allows boundary bursts, **Sliding/Token Bucket** smooths them—in multi-pod Node, store atomically in **Redis (Lua)**, return **`429` + `Retry-After`**, and tune **`trust proxy`**."

**6. Follow-up interview question**

If Redis suffers a 10-second outage, should your rate limiter **fail open** (allow traffic) or **fail closed** (block traffic)—and why might `/products` and `/auth/send-otp` make *opposite* choices?

---

### Question 96: What caching strategies should a Node.js backend engineer know (cache-aside, write-through, TTL, invalidation, stampede protection, Redis vs in-memory)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

A cache is like keeping your most-read sticky notes on your desk instead of walking down to the basement archive (database) every time.
- **Cache-aside (lazy loading):** Check desk → miss? Read archive, put copy on desk with a **TTL expiration timer**!
- **Write-through:** Whenever you update the archive, update the desk copy in the same step so it stays fresh.
- **Cache stampede (thundering herd):** Imagine a viral homepage cache expires right as 5,000 users click it at the exact same millisecond—all 5,000 miss the cache and slam the database simultaneously! Fix it with **request coalescing (singleflight / distributed lock)**, **jittered TTLs**, or **stale-while-revalidate**!

**2. Technical answer**

| Pattern | Read path | Write path | Trade-offs |
| :--- | :--- | :--- | :--- |
| **Cache-Aside** (most common) | Read cache → miss → DB → write cache | Update DB → **invalidate (delete)** cache key | Resilient to cache failures; brief stale window possible |
| **Write-Through** | Read cache | Write cache + DB together | Always fresh reads; slightly slower writes, caches unused data |
| **Write-Behind** | Read cache | Write cache immediately, flush DB async | Very fast writes; **risk of data loss** on crash! |

**In-process (LRU) vs Distributed (Redis):**
- **In-process (`lru-cache`):** Microsecond latency, zero network hop, **but** duplicated per pod and hard to invalidate across pods. Best for small, immutable/rarely-changing config/metadata.
- **Redis:** Shared across all Node.js replicas, atomic ops, TTLs, pub/sub invalidation—~1 ms network hop. Best for sessions, rate limits, shared hot queries.

**Hard problems to mention in interviews:**
- **Cache stampede:** Solved via **singleflight** (coalesce concurrent misses in the same process onto one Promise), Redis lock, or **probabilistic early expiration / stale-while-revalidate**.
- **TTL jitter:** Add random ±10–20% to TTLs (`ttl + Math.random() * jitter`) so 10,000 keys warmed together don't all expire at the exact same second!
- **Cache penetration:** Attackers query nonexistent IDs (`id=999999999`) to bypass cache and hammer DB—fix by **negative caching** (`"__NULL__"` with short TTL, e.g., 30s).
- **Never cache without a TTL!**

**3. Code example**

```js
// In-process singleflight (coalesces concurrent cache misses onto ONE DB query!)
const inFlight = new Map();

async function getOrFetch(cache, key, fetcher, ttlSec = 60) {
  const cached = await cache.get(key);
  if (cached !== null) return JSON.parse(cached);

  // If another request in this process is already fetching `key`, share its Promise!
  if (inFlight.has(key)) return inFlight.get(key);

  const promise = (async () => {
    try {
      const fresh = await fetcher();
      // Add TTL jitter (±15%) to prevent synchronized expiration waves!
      const jitteredTtl = Math.round(ttlSec * (0.85 + Math.random() * 0.3));
      await cache.set(key, JSON.stringify(fresh), { EX: jitteredTtl });
      return fresh;
    } finally {
      inFlight.delete(key); // Always clean up — even on error!
    }
  })();

  inFlight.set(key, promise);
  return promise;
}

void getOrFetch;
```

**4. Common mistakes / tricky points**

- **Deleting cache *before* updating the DB:** Another concurrent reader sees a miss, reads the *old* DB value, and writes stale data straight back into the cache! Update DB first, *then* delete cache key.
- **Caching user-specific data under a non-scoped key:** Caching `/profile` under `"profile"` instead of `"profile:${userId}"` leaks User A's private data to User B!
- **Letting `inFlight` leak on rejected promises:** Always delete `key` inside `finally`.
- **Caching unserialized huge objects in Redis:** Bloats Redis RAM and blocks Redis's single thread during large `GET`/`DEL`—keep values small and bounded!

**5. Memory hook**

"**Cache-aside + delete after DB write**, add **TTL jitter**, coalesce misses (**singleflight**), and **negative-cache** nonexistent IDs."

**6. Follow-up interview question**

Why does updating a DB row and immediately calling `redis.del(key)` *still* have a narrow race condition under heavy concurrent reads/writes—and how do short TTLs or versioned keys mitigate it?

---

### Question 97: What are the top security best practices for Node.js backends (injection, XSS, CSRF, SSRF, headers, CORS, prototype pollution, ReDoS, secrets)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Securing a backend is **defense in depth**—like protecting a bank with multiple independent layers (outer fence, security badge, locked vault, camera alarm). If one layer fails, the next layer still stops the attacker. In Node.js specifically, the biggest real-world disasters come from **trusting user input**: SQL/NoSQL injection, missing ownership checks (IDOR), fetching arbitrary user-supplied URLs (SSRF), unsafe object merges (**prototype pollution**), backtracking regexes (**ReDoS**), sloppy CORS, and leaked secrets!

**2. Technical answer**

| Threat | Root Cause | Concrete Node.js Defense |
| :--- | :--- | :--- |
| **SQL / NoSQL Injection** | String-concatenating input into queries | **Parameterized queries** (`$1, $2` in `pg`, bound params), strict schema validation (reject `{ $ne: null }` objects!) |
| **Command Injection** | `exec(\`cmd ${input}\`)` | Avoid shell; use `execFile`/`spawn` with arg arrays & `shell: false` |
| **IDOR / BOLA** | Checking auth without ownership | Scope queries by actor/tenant (`WHERE id = $1 AND tenant_id = $2`) |
| **SSRF** | Server `fetch(userUrl)` hitting `169.254.169.254` / internal IPs | Domain allow-list, resolve DNS & block private/loopback/link-local CIDRs, disable unexpected redirects |
| **Prototype Pollution** | Deep-merging untrusted JSON with `__proto__`/`constructor`/`prototype` | Validate with Zod (strip unknown keys), ignore dangerous keys, use `Map` / `Object.create(null)` |
| **ReDoS** | Catastrophic regex backtracking on input | Avoid nested quantifiers (`(a+)+`), cap input length, use RE2 (`re2` pkg) for untrusted patterns |
| **XSS / Security Headers** | Reflecting unescaped HTML / missing headers | Use **`helmet`**, strict `Content-Security-Policy`, escape output, `HttpOnly` cookies |
| **CSRF** | Cookie sent automatically cross-site | `SameSite=Lax`/`Strict` cookies, anti-CSRF tokens, verify `Origin` header |
| **Broken CORS** | `origin: true` + `credentials: true` | Explicit allow-list of trusted origins! |
| **Supply chain / secrets** | Vulnerable deps, committed keys | `npm audit`, lockfiles (`npm ci`), secret scanning, least-privilege IAM, `node --permission` (Node 20+/22) where suitable |

**3. Code example**

```js
// 1. Parameterized SQL (NEVER interpolate user input into SQL strings!)
async function findUserByEmail(pool, email) {
  const { rows } = await pool.query(
    "SELECT id, email, role FROM users WHERE email = $1", // Safe bound param!
    [email]
  );
  return rows[0] ?? null;
}

// 2. Hardened Express middleware baseline:
// import helmet from "helmet";
// import cors from "cors";
// app.disable("x-powered-by");
// app.use(helmet());
// app.use(cors({ origin: ["https://app.example.com"], credentials: true }));
// app.use(express.json({ limit: "1mb" })); // Prevents huge-body DoS!

// 3. Guarding against prototype pollution during key assignment:
const FORBIDDEN_KEYS = new Set(["__proto__", "constructor", "prototype"]);
function safeMerge(target, source) {
  for (const [k, v] of Object.entries(source)) {
    if (FORBIDDEN_KEYS.has(k)) continue;
    target[k] = v;
  }
  return target;
}

console.log(safeMerge({}, JSON.parse('{"name":"ada","__proto__":{"isAdmin":true}}')));
// Output: { name: "ada" } — polluted key blocked! (Object.prototype.isAdmin remains undefined)
void findUserByEmail;
```

**4. Common mistakes / tricky points**

- **Calling `app.use(cors())` in production and thinking CORS replaces auth:** CORS is a **browser-only** restriction—`curl` and attackers ignore CORS completely!
- **Checking SSRF with `url.startsWith("https://")` only:** Attackers bypass with internal HTTPS hosts, DNS rebinding, IPv6 loopback (`[::1]`), decimal IPs (`http://2130706433`), or `302` redirects pointing to `http://169.254.169.254`!
- **Forgetting body-size limits (`express.json()`):** Default is `100kb` (good!), yet teams sometimes bump it globally to `50mb` instead of only on a dedicated streaming upload endpoint!
- **Using `eval()`, `new Function()`, or dynamic `require(req.query.mod)`:** Instant Remote Code Execution (RCE).

**5. Memory hook**

"**Parameterize** SQL, **validate** schemas, **scope** ownership (anti-IDOR), **allow-list** CORS/SSRF, **block `__proto__`**, **cap** body sizes & regexes, and ship **`helmet`**."

**6. Follow-up interview question**

In an Express/Node.js app that uses MongoDB/Mongoose, how does an attacker exploit `POST /login` with `{ "email": "admin@example.com", "password": { "$ne": "" } }`—and how do you prevent it?

---

### Question 98: How do you implement graceful shutdown in Node.js (SIGTERM/SIGINT, draining requests, closing pools, force-exit timeout)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

When you deploy a new version of your app, Kubernetes sends **`SIGTERM`** (polite notice: *"you have 30 seconds before I pull the plug!"*). An **ungraceful** server immediately dies mid-sentence—cutting off checkout requests, returning `502` errors to users, and leaving database transactions half-done! A **graceful** server locks the front door (stops accepting *new* connections and flips `/health/ready` to `503`), lets customers already inside finish paying (**in-flight draining**), closes the DB pool and Redis connections cleanly, flushes logs, and exits with code `0`—with a **backup force-exit timer** (e.g., 15–25s, always shorter than K8s's 30s grace period!) in case one stuck request refuses to finish.

**2. Technical answer**

**Exact graceful shutdown sequence:**
1. Catch **`SIGTERM`** and **`SIGINT`** (guard with an `isShuttingDown` boolean so duplicate signals are ignored!).
2. Immediately set **`isShuttingDown = true`** so **`/health/ready` returns `503`** (load balancer stops sending new traffic).
3. Start a **hard fallback timer** (e.g., `20s`, shorter than `terminationGracePeriodSeconds: 30`) calling `.unref()` so it forces `process.exit(1)` if draining hangs—without keeping Node alive when shutdown completes early!
4. Call **`server.close()`** — stops accepting new connections and waits for existing in-flight HTTP requests to complete. *(In Node 18.2+, call **`server.closeIdleConnections()`** to immediately drop idle keep-alive sockets that would otherwise stall `server.close()`!)*
5. Stop background intervals, queue workers, and consumers (wait for active jobs to finish or nack/requeue cleanly).
6. Close external clients cleanly: **`await pool.end()`**, **`await redis.quit()`**, flush OpenTelemetry/logger buffers.
7. Exit cleanly (`process.exitCode = 0`, letting the event loop exit naturally!).

**3. Code example**

```js
// Production-grade graceful shutdown coordinator (Node.js 18.2+ / 20 / 22 LTS)
function setupGracefulShutdown({ server, pool, redis, timeoutMs = 20_000 }) {
  let shuttingDown = false;

  async function shutdown(signal) {
    if (shuttingDown) return; // Idempotent guard against duplicate signals!
    shuttingDown = true;
    console.log(JSON.stringify({ level: "info", msg: `Received ${signal}, shutting down...` }));

    // Hard deadline (unref'd so it won't delay a clean early exit)
    const forceTimer = setTimeout(() => {
      console.error(JSON.stringify({ level: "error", msg: "Graceful shutdown timed out; forcing exit" }));
      process.exit(1);
    }, timeoutMs);
    forceTimer.unref();

    try {
      // 1. Stop accepting new connections + drop idle keep-alive sockets immediately
      await new Promise((resolve, reject) => {
        server.close((err) => (err ? reject(err) : resolve()));
        server.closeIdleConnections?.(); // Node 18.2+!
      });

      // 2. Drain DB pool & Redis gracefully
      await Promise.allSettled([pool?.end(), redis?.quit()]);

      console.log(JSON.stringify({ level: "info", msg: "Graceful shutdown complete" }));
      process.exitCode = 0;
    } catch (err) {
      console.error(JSON.stringify({ level: "error", msg: "Error during shutdown", err: err.message }));
      process.exitCode = 1;
    }
  }

  process.once("SIGTERM", () => shutdown("SIGTERM"));
  process.once("SIGINT", () => shutdown("SIGINT"));

  return { isShuttingDown: () => shuttingDown };
}

void setupGracefulShutdown;
```

**4. Common mistakes / tricky points**

- **Calling `server.close()` without closing idle HTTP keep-alive sockets:** Clients/ALBs hold keep-alive connections open for 60s+—so `server.close()` **hangs until Kubernetes sends `SIGKILL`!** Always call `server.closeIdleConnections()` (Node 18.2+) and consider `server.closeAllConnections()` near the deadline.
- **Closing the DB pool *before* `server.close()` finishes:** In-flight requests still running inside `server.close()` suddenly throw *"Cannot use a pool after calling end"*! Always drain HTTP **first**, then close DB/Redis!
- **Running `CMD npm start` in Dockerfile:** `npm` (or `/bin/sh`) doesn't always forward `SIGTERM` cleanly to Node! Use **exec form**: `CMD ["node", "dist/server.js"]` (or `tini`/`--init`).
- **Forgetting `forceTimer.unref()`:** Keeps the event loop waiting for 20 full seconds even after everything closed in 100 ms!

**5. Memory hook**

"`SIGTERM` → flip **`/ready` to `503`** → **`server.close()` + `closeIdleConnections()`** → close **DB/Redis** → exit `0` (with an **`unref()`'d deadline timer**)."

**6. Follow-up interview question**

Why is **`server.closeIdleConnections()`** (added in Node 18.2) usually much safer to call right on `SIGTERM` than **`server.closeAllConnections()`**?

---

### Question 99: What are the key production deployment considerations for Node.js services (containers, `NODE_ENV`, non-root user, memory limits, zero-downtime deploys, horizontal scaling)?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Code that runs great on your laptop (`npm run dev`) is like a race car in a garage. Shipping it to production means prepping the **whole pit box**: lightweight clean container (**multi-stage Docker build**, **non-root user**, **production deps only**), **`NODE_ENV=production`** turned on, explicit memory/CPU limits (with `--max-old-space-size` set safely below RAM cap), **stateless design** so you can run 10 copies behind a load balancer without breaking sessions or file uploads, and **rolling zero-downtime deploys** backed by readiness probes and graceful shutdown!

**2. Technical answer**

**Production checklist:**
1. **Multi-stage Docker build:**
   - Stage 1 (builder): Install all deps, run `tsc` build.
   - Stage 2 (runtime): Clean slim base image (`node:22-alpine` or `node:22-slim`), `npm ci --omit=dev`, copy only `dist/` + `package*.json`.
   - **Never run as `root`:** Use **`USER node`**!
   - **Exec form `CMD ["node", "--enable-source-maps", "dist/server.js"]`** so `SIGTERM` reaches Node directly!
2. **`NODE_ENV=production`:** Enables Express view caching, suppresses stack traces in default error pages, skips dev behaviors across libraries.
3. **Stateless horizontal scaling:** Never store sessions, rate limits, uploads, or cron state on local disk/RAM! Push state to **PostgreSQL**, **Redis**, **S3/object storage**, and shared job queues (**BullMQ/SQS**).
4. **Resource sizing:** Set container CPU/memory limits; configure `NODE_OPTIONS="--max-old-space-size=<~70% of container MB>"` to avoid abrupt `SIGKILL` (`137`)!
5. **Zero-downtime deployments:** Rolling updates/blue-green with `/health/ready`, **`preStop` delay** (e.g., 5s in K8s to handle kube-proxy/ALB propagation lag!), and **expand-and-contract database migrations** (never drop/rename a column in the same deploy as code that still reads it!).
6. **Timeouts everywhere:** Incoming HTTP server timeouts (`keepAliveTimeout`, `headersTimeout`, `requestTimeout`), DB `statement_timeout`, outbound `fetch` `AbortSignal.timeout()`.

**3. Code example**

```dockerfile
# --- Stage 1: Build TypeScript ---
FROM node:22-slim AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

# --- Stage 2: Minimal hardened runtime ---
FROM node:22-slim AS runner
WORKDIR /app
ENV NODE_ENV=production
# Size heap safely below container limit (e.g. for a 512MB container):
ENV NODE_OPTIONS="--max-old-space-size=360 --enable-source-maps"

COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=builder /app/dist ./dist

USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

**4. Common mistakes / tricky points**

- **Running `node` as `root` in containers:** If an attacker achieves RCE, they start with root privileges inside the container.
- **Using `npm install` instead of `npm ci` in Docker:** Non-reproducible installs and slower builds!
- **Running destructive DB migrations synchronously at container startup:** Multiple replicas starting simultaneously race to run migrations—run migrations as a separate deploy step/job using **expand-and-contract** backwards-compatible steps!
- **Forgetting K8s `preStop` sleep during rolling updates:** Endpoints update asynchronously while `SIGTERM` fires immediately, causing brief `502` connection-refused blips!

**5. Memory hook**

"**Multi-stage + `npm ci --omit=dev` + `USER node` + exec `CMD` + `NODE_ENV=production` + `--max-old-space-size` (~70%) + stateless pods + expand-and-contract migrations.**"

**6. Follow-up interview question**

What is the **expand-and-contract** database migration pattern, and how does it let you rename a column like `full_name` → `display_name` with **zero downtime** during a rolling deploy?

---

### Question 100: How do `AsyncLocalStorage`, the libuv thread pool (`UV_THREADPOOL_SIZE`), and event loop lag monitoring help build resilient high-throughput Node.js services?

**Difficulty:** Advanced

**1. Simple explanation / story analogy**

Three senior-level "production superpowers" separate junior APIs from rock-solid high-scale services:
1. **`AsyncLocalStorage`** is an **invisible lanyard** handed to every incoming HTTP request. Anywhere deep inside your code—controllers, services, DB wrappers, loggers—you can glance at the lanyard to grab `requestId`, `userId`, or `tenantId` **without passing `req` as a parameter through 12 functions!**
2. **`UV_THREADPOOL_SIZE`** controls how many helpers sit in libuv's back room handling `fs`, `dns.lookup()`, `crypto`, and `zlib`—tune it carefully when heavy hashing or file I/O starts starving DNS lookups!
3. **Event loop lag monitoring** (`monitorEventLoopDelay`) is a **heartbeat monitor** that rings an alarm the moment synchronous code blocks your event loop for >50–100 ms—so you spot latency spikes *before* users time out!

**2. Technical answer**

- **`AsyncLocalStorage` (`node:async_hooks`):**
  - Provides **async-context propagation** across Promises, `async`/`await`, `setTimeout`, callbacks, and streams (conceptual equivalent of thread-local storage in Java/Go, adapted for Node's single-threaded async model!).
  - Ideal for: **`requestId`/`traceId` correlation**, structured logging, multi-tenant scoping, active DB transaction propagation, per-request timing/query budgets.
  - **Version note:** Modern Node 20/22 LTS has fast, stable `AsyncLocalStorage` backed by V8's `AsyncContextFrame` improvements (significantly faster in Node 22/24!).
- **Tuning `UV_THREADPOOL_SIZE`:**
  - Default is **`4`** (max `1024`). Must be set **before Node starts** (or before first thread-pool call).
  - Symptoms of starvation: sudden spikes in unrelated `fs.readFile` or outbound HTTP `fetch` latency (`dns.lookup`) during bursts of `crypto.scrypt` or `zlib` gzip!
  - Rule of thumb: Increase modestly based on benchmarks (e.g., matching available CPU cores or `8–16` for mixed I/O + crypto), never blindly to `256` (wastes RAM and increases context switching!).
- **Event loop lag (`perf_hooks.monitorEventLoopDelay`):**
  - Measures how much longer a scheduled callback waited beyond its target interval (p50/p95/p99/max in nanoseconds).
  - Directly detects blocking `JSON.parse`, ReDoS, sync `fs`, or long GC pauses! Expose `event_loop_lag_p99_ms` in Prometheus/OpenTelemetry and alert/shed load (`503`) if severely degraded.

**3. Code example**

```js
import { AsyncLocalStorage } from "node:async_hooks";
import { monitorEventLoopDelay } from "node:perf_hooks";

// 1. Request-scoped context without prop-drilling `req` everywhere!
const requestContext = new AsyncLocalStorage();

function logger(msg) {
  const store = requestContext.getStore();
  console.log(JSON.stringify({ msg, requestId: store?.requestId ?? "none" }));
}

async function deepServiceCall() {
  await Promise.resolve(); // Survives async/await boundaries seamlessly!
  logger("Querying database");
}

// Simulate two concurrent requests staying perfectly isolated!
Promise.all([
  requestContext.run({ requestId: "req_A" }, () => deepServiceCall()),
  requestContext.run({ requestId: "req_B" }, () => deepServiceCall()),
]);
// Output (order may vary, IDs NEVER mix!):
// {"msg":"Querying database","requestId":"req_A"}
// {"msg":"Querying database","requestId":"req_B"}

// 2. Built-in Event Loop lag monitor (zero external dependencies!)
const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

setTimeout(() => {
  console.log({
    p50LagMs: (histogram.percentile(50) / 1e6).toFixed(2),
    p99LagMs: (histogram.percentile(99) / 1e6).toFixed(2),
    maxLagMs: (histogram.max / 1e6).toFixed(2),
  });
  histogram.disable();
}, 100);
```

**4. Common mistakes / tricky points**

- **Calling `requestContext.enterWith()` carelessly instead of `requestContext.run(store, fn)`:** `enterWith()` mutates the ambient context of the current turn and can leak context across unrelated async operations—always prefer **`run(store, callback)`**!
- **Forgetting `histogram.reset()` on periodic metric scrapes:** Without resetting (or tracking deltas), `histogram.max` stays stuck at a one-time startup spike forever!
- **Setting `process.env.UV_THREADPOOL_SIZE = "16"` at runtime *after* importing modules that already touched libuv:** Ignored! Always pass it when launching Node (`UV_THREADPOOL_SIZE=16 node dist/server.js`).
- **Storing giant mutable request bodies inside `AsyncLocalStorage`:** Keeps them retained for every child async timer/promise spawned during the request! Store only tiny immutable metadata (`requestId`, `userId`, `tenantId`).

**5. Memory hook**

"**`AsyncLocalStorage`** carries `requestId` invisibly (`run()`, not `enterWith()`); **`UV_THREADPOOL_SIZE`** unblocks `fs`/`dns`/`crypto`/`zlib`; **`monitorEventLoopDelay`** catches stalls before users do."

**6. Follow-up interview question**

In what scenario can a user-space connection queue or callback pool (like an older DB driver callback queue) accidentally lose `AsyncLocalStorage` context—and how does `AsyncResource` restore it?

---

## Quick-Revision Cheat Sheet

Review this section the night before your interview. If any single line feels fuzzy, jump back to the linked question!

### JavaScript Rapid Recall (Q1–Q40)

| Topic | One-Line Interview Rule | Ref |
| :--- | :--- | :---: |
| **`var` / `let` / `const`** | `var` = function-scoped + initialized `undefined`; `let`/`const` = block-scoped + TDZ; `const` locks the *binding*, not object contents. | Q1, Q6 |
| **8 Data Types & `typeof`** | 7 primitives + `object`. Quirks: `typeof null === "object"`, `typeof [] === "object"` (`Array.isArray`), `typeof NaN === "number"`. | Q2 |
| **Coercion & Falsy** | Exactly 8 falsy values: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Prefer `===`; `+` favors strings, `- * /` favor numbers. | Q3 |
| **`null` vs `undefined`** | `undefined` = missing/uninitialized (triggers default params, omitted by JSON); `null` = intentionally empty (preserved in JSON). | Q7 |
| **Primitive vs Reference** | Primitives copy by value; objects pass-by-sharing (copy reference). Use `structuredClone()` for deep clones (not JSON trick). | Q4, Q17 |
| **Scope & Closures** | Lexical (static) scope based on where code is *written*. Closures retain **live bindings** (watch shared V8 Context memory & `for`/`var` loops!). | Q5, Q13, Q33 |
| **`this` Precedence** | `new` > explicit (`call`/`apply`/`bind`) > implicit (`obj.fn()`) > default (`undefined` in strict mode). Arrow functions inherit `this` lexically. | Q9, Q15, Q16 |
| **Event Loop & Queues** | Empty call stack → drain **all microtasks** (Promises, `queueMicrotask`) → 1 macrotask (`setTimeout`, I/O) → repeat. | Q20, Q21 |
| **Promise Combinators** | `all` (fail-fast), `allSettled` (all outcomes), `race` (first settled), `any` (first fulfilled). | Q18, Q19 |
| **Debounce vs Throttle** | Debounce = wait for N ms of silence; Throttle = run at most once per N ms. | Q24 |
| **`Map` / `Set` / `Weak*`** | `Map` for safe dynamic dicts (`.size` $O(1)$); `Set` for $O(1)$ `.has()`; `WeakMap`/`WeakSet` hold object keys weakly (non-iterable, GC-friendly). | Q25, Q30 |
| **Prototypes & Classes** | `Fn.prototype` = blueprint; `Object.getPrototypeOf(obj)` = link upward. Call `super()` before `this`; `#private` enforces runtime privacy. | Q26, Q29 |
| **V8 GC & Performance** | Generational tracing GC (New Space Scavenge, Old Space Mark-Sweep-Compact). Fix Big-O & blocking first; avoid `delete` on hot shapes. | Q31, Q32, Q37 |
| **Numbers & `BigInt`** | `0.1 + 0.2 !== 0.3`; safe integers end at `2^53 - 1`. Use integer cents/Decimal for money; strings/`BigInt` for 64-bit IDs. | Q38 |
| **Modules & Cancellation** | CJS = runtime/copied; ESM = static/live/strict. Cancel async work with `AbortController` + `AbortSignal.any([client, AbortSignal.timeout(ms)])`. | Q12, Q39, Q40 |

### TypeScript Rapid Recall (Q41–Q70)

| Topic | One-Line Interview Rule | Ref |
| :--- | :--- | :---: |
| **`interface` vs `type`** | `interface` merges declarations & fits object/class contracts; `type` models unions, tuples, intersections, and mapped/conditional types. | Q43 |
| **`\|` vs `&`** | Union `A \| B` = shared keys until narrowed; Intersection `A & B` = combined keys from both. | Q44 |
| **`unknown` / `any` / `never`** | `any` disables safety; `unknown` forces narrowing first; `never` = unreachable / impossible (exhaustive `switch`!). | Q48, Q55 |
| **Literal / `as const` / `satisfies`** | `as const` freezes narrow literal tuples; `satisfies` validates shape *without* widening inferred types! | Q45, Q69 |
| **`enum` vs Unions** | Enums emit runtime code (numeric enums add reverse mappings). Modern TS & Node strip-types prefer `as const` objects + union types. | Q46, Q70 |
| **Generics & Constraints** | `<T>` links input ↔ output types; `<K extends keyof T>` makes dynamic keys typo-proof. | Q50, Q51, Q52 |
| **Utility Types** | `Partial`, `Required`, `Pick`, `Omit`, `Record`, `ReturnType`, `Parameters`, `Awaited`. Remember: `Omit` does *not* strip runtime fields! | Q53 |
| **Compile vs Runtime** | TS vanishes at runtime. Validate every trust boundary (`req.body`, `process.env`, webhooks) with Zod & infer types with `z.infer`. | Q49, Q61, Q68 |
| **Mapped & Conditional** | `{ [K in keyof T as NewK]: ... }` transforms/filters keys (`never` drops); `T extends U ? X : Y` distributes—wrap `[T] extends [U]` to stop it. | Q62, Q63 |
| **Branded Types & Variance** | TS is structural; use `unique symbol` brands to separate `UserId` vs `OrderId`. Outputs are covariant; inputs contravariant (`strictFunctionTypes`). | Q65, Q66 |
| **`tsconfig` Must-Haves** | `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `NodeNext`, `isolatedModules`, `verbatimModuleSyntax`, `sourceMap`. Run `tsc --noEmit` in CI! | Q60, Q70 |

### Node.js Rapid Recall (Q71–Q100)

| Topic | One-Line Interview Rule | Ref |
| :--- | :--- | :---: |
| **Architecture & libuv** | V8 runs JS; OS kernel handles async network sockets (`epoll`/`kqueue`/`IOCP`); libuv thread pool (**default 4**) runs `fs`, `dns.lookup`, `crypto`, `zlib`. | Q71–Q73 |
| **Node Event Loop** | Timers → Pending → Idle → Poll → Check (`setImmediate`) → Close. `process.nextTick` > Promise microtasks between every callback (Node 11+). Inside I/O, `setImmediate` beats `setTimeout(0)`. | Q80 |
| **`EventEmitter`** | `emit()` is **synchronous & FIFO**; unhandled `"error"` crashes Node; >10 listeners warns of leaks. | Q81 |
| **Buffers & Streams** | `Buffer` = off-heap bytes (never `allocUnsafe` for untrusted output). Streams keep RAM flat; **always use `stream.pipeline()`** (not `.pipe()`) for backpressure & cleanup! | Q82, Q83 |
| **Express & Errors** | Middleware runs strictly top-to-bottom. Error handler **must have 4 args** `(err, req, res, next)`. Express 4 needs `asyncHandler`; Express 5 catches async rejections automatically. | Q84–Q86 |
| **AuthN / AuthZ / JWT** | `401` = who are you?; `403` = not allowed. Always check object ownership (anti-IDOR). Pin JWT `alg`/`iss`/`aud`, short access TTL + hashed rotating refresh tokens in `HttpOnly` cookies. | Q87, Q88 |
| **Passwords** | `Argon2id` > `scrypt` (built-in!) > `bcrypt` (72-byte cap). Unique salt, async, compare with `crypto.timingSafeEqual`. Never SHA-256! | Q89 |
| **REST & DB Pools** | Cursor pagination (+ cap `limit`), `Idempotency-Key` on risky `POST`s. Checkout **one DB client per transaction** and `release()` in `finally`. Size `pods × max < db_max_connections`. | Q90, Q91 |
| **Scaling Concurrency** | `execFile`/`spawn` (never `exec` user input!); pooled `worker_threads` for CPU-bound JS; `cluster` for single-VM multi-core; K8s prefers 1 process/container. | Q92 |
| **Resilience & Prod** | Redis Lua atomic rate limits; cache-aside + TTL jitter + singleflight; Live vs Ready probes; `SIGTERM` → `503` → `server.close()` + `closeIdleConnections()` → drain DB → exit `0`. | Q93–Q99 |
| **Prod Superpowers** | `AsyncLocalStorage.run()` for `requestId`; tune `UV_THREADPOOL_SIZE` before boot; monitor `monitorEventLoopDelay` p99 lag. | Q100 |

---

## Glossary of Important Terminology

- **ABI (Application Binary Interface):** Binary-level compatibility contract between compiled native code and Node.js (stabilized by **Node-API / N-API**).
- **Abstract Operation:** Internal ECMAScript specification algorithm (e.g., `ToPrimitive`, `ToNumber`, `SameValueZero`) defining exact JS runtime behavior.
- **ABAC / RBAC:** Attribute-Based Access Control (rules using ownership, tenant, time, resource status) vs Role-Based Access Control (permissions tied to roles like `admin`).
- **Backpressure:** Flow-control mechanism where a slow `Writable` stream signals a fast `Readable` producer (`write()` returns `false`) to pause until `"drain"`, preventing OOM.
- **BOLA / IDOR:** Broken Object Level Authorization / Insecure Direct Object Reference—accessing another user's resource by guessing its ID when ownership isn't checked server-side.
- **Branded Type (Opaque Type):** A compile-time-only TypeScript pattern intersecting a primitive with a phantom `unique symbol` tag to simulate nominal safety.
- **Cache Penetration:** Repeated misses caused by queries for nonexistent keys bypassing the cache to hit the database (fixed with short-TTL negative caching).
- **Cache Stampede (Thundering Herd):** Surge of concurrent database queries triggered when a hot cache key expires under high traffic (fixed with singleflight / locks / jitter).
- **Closure:** A function paired with its lexical environment, retaining live references to outer variables after the outer function returns.
- **Contravariance / Covariance:** Variance directions describing how subtype relationships carry into compound types—outputs (return types) are covariant; inputs (parameters under `strictFunctionTypes`) are contravariant.
- **CORS:** Cross-Origin Resource Sharing—browser-enforced HTTP header policy controlling which origins may read responses from an API. (Does *not* replace server-side auth!)
- **CSRF:** Cross-Site Request Forgery—tricking a logged-in browser into sending unintended cookie-authenticated state-changing requests.
- **Currying:** Transforming an $n$-argument function `f(a, b, c)` into chained unary functions `f(a)(b)(c)`.
- **Declaration Merging:** TypeScript compiler feature merging multiple `interface` (or `namespace`) declarations of the same name within a scope.
- **Deoptimization (Deopt):** V8 bailing out from TurboFan-optimized machine code back to Ignition bytecode when speculative runtime type assumptions are violated.
- **Discriminated Union:** Union of object types sharing a common literal tag property (e.g., `status`), enabling precise narrowing and `never`-checked exhaustiveness.
- **DTO (Data Transfer Object):** Explicit input or output contract separating wire payloads from internal database persistence models.
- **Event Loop Lag:** Delay between when an async timer/callback was scheduled to run and when the event loop actually executed it (primary metric for main-thread blocking).
- **Execution Context:** Abstract runtime frame holding a function/global scope's Lexical Environment, Variable Environment, and `this` binding.
- **Expand-and-Contract Migration:** Zero-downtime database schema evolution (add new column → dual-write/backfill → switch reads → drop old column across separate deploys).
- **File Descriptor (FD):** OS handle representing an open file, socket, or pipe. Leaking FDs causes `EMFILE: too many open files`.
- **GC Root:** Object guaranteed alive during garbage collection (globals, active stack frames, active timers, native handles). Reachability from roots decides what survives.
- **Hidden Class (Shape / Map):** V8's internal layout descriptor allowing fast fixed-offset property access and inline caching when objects share property names and insertion order.
- **Hoisting:** Allocation of declarations in the Lexical Environment during an execution context's creation phase before line-by-line execution begins.
- **Idempotency:** Property where repeating the same request produces the same resulting server state (native for `GET`/`PUT`/`DELETE`; achieved for `POST` via `Idempotency-Key`).
- **Ignition / TurboFan:** V8's bytecode interpreter (fast startup + type feedback) and optimizing JIT compiler (fast hot-path native machine code).
- **Inline Cache (IC):** V8 optimization caching property lookup offsets at a call site based on observed hidden classes (monomorphic → polymorphic → megamorphic).
- **JWKS:** JSON Web Key Set—standard endpoint serving public cryptographic keys (identified by `kid`) so services can verify and rotate asymmetric JWTs seamlessly.
- **Lexical Environment:** Spec structure pairing an Environment Record (local bindings) with an `[[OuterEnv]]` pointer to the enclosing lexical scope.
- **libuv:** Cross-platform C library powering Node.js's Event Loop, OS async networking (`epoll`/`kqueue`/`IOCP`), and worker thread pool (default 4 threads).
- **Live Binding:** ES Module import reference that reflects updates made by the exporting module in real time (read-only from the importer).
- **Microtask / Macrotask:** Task priority queues in JS runtimes. Microtasks (Promises, `queueMicrotask`) drain completely after each turn/macrotask (and in Node 11+, `process.nextTick` drains even earlier!).
- **Nominal vs Structural Typing:** Nominal systems check type *names* (Java/C#); structural systems check type *shapes* (TypeScript).
- **Operational Error vs Programmer Error:** Expected runtime failures (invalid input, DB timeout, 404) vs bugs (null dereference, syntax/logic error).
- **Partial Application:** Pre-filling one or more arguments of a function to produce a new function accepting the remaining arguments together.
- **Prototype Chain:** Linked sequence of `[[Prototype]]` references walked upward during object property reads until found or reaching `null`.
- **ReDoS:** Regular Expression Denial of Service—catastrophic backtracking locking the event loop on crafted input strings.
- **RSS (Resident Set Size):** Total physical RAM allocated to a process by the OS (includes JS heap, off-heap Buffers, native libraries, code, and stack).
- **SameValueZero:** Equality algorithm used by `Map`/`Set`/`Array.includes`—like `===`, except `NaN` equals `NaN` (and `+0` equals `-0`).
- **Singleflight (Request Coalescing):** Sharing one in-flight async fetch Promise among multiple concurrent callers requesting the same missing cache key.
- **SSRF:** Server-Side Request Forgery—tricking a server into issuing HTTP requests to internal services or cloud metadata endpoints (`169.254.169.254`).
- **TDZ (Temporal Dead Zone):** Window between entering a block scope and evaluating a `let`/`const`/`class` declaration, during which access throws `ReferenceError`.
- **TOCTOU:** Time-of-Check to Time-of-Use race condition (e.g., calling `fs.existsSync()` before `fs.readFile()`, leaving a gap where the file can change).
- **Type Erasure:** Removal of all TypeScript-only annotations during compilation/stripping so zero type overhead exists at runtime.
- **Type Predicate:** Custom guard return annotation (`val is Target`) informing TypeScript's control-flow analysis when a runtime check succeeds.
- **Type Widening:** Compiler behavior generalizing mutable inferred values (e.g., `let s = "ok"` → `string` instead of literal `"ok"`).

---

*End of Volume 1 — Ready for **Volume 2: Advanced Cross-Question Practice** (100+ debugging, output-prediction, architecture, security, and production scenario challenges).*
