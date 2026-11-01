# hello (new) world

I'm Jordan. I work [@cloudflare](https://github.com/cloudflare) on the agent experience team.

I build small tools for AI agents: memory, sandboxes, proof, control surfaces, browser automation, and Cloudflare infrastructure. I write about it at [coey.dev](https://coey.dev).

## new this month

- [**teeth**](https://github.com/acoyfellow/teeth): a gate is only proof if it can fail. Plants small bugs in the code you changed and counts how many your tests catch. Includes an A/B where a one-line nudge beat the mutation check on cost.
- [**tether**](https://github.com/acoyfellow/tether): do agents' Cloudflare writes actually land? 4 of 54 real ones claimed as done had not, and the API said ok every time. Frozen contract, hand labels, receipts.
- [**pi-frugal**](https://github.com/acoyfellow/pi-frugal): a Pi extension that cuts model cost without changing what the agent can do. Stops long sleeps and unbounded gate runs; judges shell code, not text.
- [**marionette**](https://github.com/acoyfellow/marionette): hard ideas you can poke. Hand-wired circuits, replayable bit for bit.
- [**accrete**](https://github.com/acoyfellow/accrete): your coding agents build each npm tool once, then run it with no container.
- [**porch**](https://github.com/acoyfellow/porch): your cmux sidebar on your phone.
- [**pi-draft**](https://github.com/acoyfellow/pi-draft): a Pi extension that lets the agent work in a scratch git worktree.

## operating environments

- [**my-ax**](https://github.com/acoyfellow/my-ax): a personal AI agent operating environment you self-host on Cloudflare. Chat, desk, recipes, machines, and a factory that classifies GitHub issues. A human still merges.
- [**loop**](https://loop.coey.dev): one permanent conversation with an agent that builds your interface as you work. Every reply can compile a real Svelte 5 widget next to the chat, and it remembers what you tell it.
- [**mote**](https://mote.coey.dev): a programmable, local-first Mac control shell. Edit a Svelte file; the native menu-bar interface changes immediately.
- [**filepath**](https://myfilepath.com): your own background agent environment. Workspaces, sandboxed filesystems, harness registry, and your own model keys.
- [**up**](https://up.coey.dev): put a company's private web online on its own Cloudflare account. A folder becomes an immutable, Access-protected URL.
- [**hangar**](https://github.com/acoyfellow/hangar): give an agent a task, not your keys. Ready locked boxes on Cloudflare.
- [**spawn-agent-cloud**](https://github.com/acoyfellow/spawn-agent-cloud): spawn an AI agent in Cloudflare, not on your laptop.
- [**executor-cloudflare**](https://github.com/acoyfellow/executor-cloudflare): deploy Executor, the open-source agent integration layer, to your own Cloudflare account in one step.

## orchestration

- [**terrarium**](https://terrarium.coey.dev): execution, status, receipts, cancellation, and callbacks for bounded delegated agent tasks. One bounded task → one child run → one inspectable result.
- [**terraloop-mode**](https://github.com/acoyfellow/terraloop-mode): no child agents spawn until a contract is locked and a driver loop exists. A Pi extension.
- [**hold**](https://github.com/acoyfellow/hold): a job waits. A runner claims once. There is no poll.
- [**lease**](https://github.com/acoyfellow/lease): subscribe a pantry recipe to a peer outbox for a bounded time.
- [**room**](https://github.com/acoyfellow/room): disposable URL. Mint a room.
- [**trick**](https://github.com/acoyfellow/trick): two URLs. Write yours. Read theirs. Not a chat.
- [**cell**](https://github.com/acoyfellow/cell): invoke a named tenant. Get result and evidence. Do not receive source.
- [**tip**](https://github.com/acoyfellow/tip): commits and trees. History is the product.
- [**pantry**](https://pantry.coey.dev): a capability-scoped recipe store on Cloudflare Workers + D1. Stores and hands back scripts; never runs them.
- [**harness-runtime**](https://github.com/acoyfellow/harness-runtime): a runtime contract for agent context, capability, authority, execution, proof, and continuity.
- [**agent-patterns**](https://github.com/acoyfellow/agent-patterns): a practical library of bounded, steerable agent execution patterns.
- [**promotion-atom**](https://github.com/acoyfellow/promotion-atom): a deterministic kernel that decides when successful agent work becomes a reusable artifact.
- [**ralph**](https://github.com/acoyfellow/ralph): processes stories from a PRD, one story per run, with strict checks.

## memory & continuity

- [**deja**](https://deja.coey.dev): repository-scoped memory and handoffs for coding agents. Agents learn from failures; deja remembers.
- [**wake**](https://github.com/acoyfellow/wake): sessionless work continuity and handoffs for AI coding agents.
- [**imprint**](https://imprint.coey.dev): immutable commit-bound repository context so an LLM can answer, compare, promote, and roll back against exact code versions.
- [**cache-layer**](https://github.com/acoyfellow/cache-layer): verified recipe routing for AI agents on Cloudflare.
- [**rolling-context-lab**](https://github.com/acoyfellow/rolling-context-lab): a reproducible lab for measuring rolling context compaction in long-running agents.
- [**pi-fresh-session-handoff**](https://github.com/acoyfellow/pi-fresh-session-handoff): context-threshold hooks, Deja auto-memory, and safe fresh-session handoff for Pi.

## research & multi-agent

- [**argus**](https://argus.coey.dev): a sourced web research agent that gathers evidence, follows weak spots, and returns a clear report with links.
- [**orbit**](https://orbit.coey.dev): bounded public-source monitor that turns releases and posts into evidence-linked briefs.
- [**pai-agent**](https://github.com/acoyfellow/pai-agent): research and analysis agent as a Cloudflare Durable Object with shell access, tool use, and WebSocket streaming.
- [**swarm**](https://swarm.coey.dev): parallel research agents on your own Cloudflare account, across Workers, Durable Objects, and Workers AI.
- [**effect-agents**](https://effect-agents.coey.dev): five agent patterns proven with Effect v4 — parallelism, streaming cancellation, approvals, typed errors, and MCP exposure.
- [**parley**](https://github.com/acoyfellow/parley): two AI models debate until they agree on a plan.
- [**molt**](https://molt.coey.dev): an agent writes a tool, the loop injects a fault, and the agent repairs it. A separate verifier decides whether it passed — the agent does not.
- [**ditto**](https://ditto.coey.dev): run multiple Cloudflare AI models simultaneously. Merge every output with consensus.
- [**speedrun**](https://speedrun.coey.dev): three Workers AI models race to fix the same bug in containers; a referee reruns the tests.
- [**jido-cartographer**](https://github.com/acoyfellow/jido-cartographer): map a public GitHub repo with one Jido agent per source file, on the BEAM.
- [**benchmarks**](https://github.com/acoyfellow/benchmarks): tool-calling reliability and latency tracking for Workers AI models.
- [**lower**](https://github.com/acoyfellow/lower): one floor lower each experiment, from JavaScript to the math inside models. Claims and receipts.

## experiments & research

- [**grounding-sandbox**](https://github.com/acoyfellow/grounding-sandbox): probes that check an agent's claims against the real system instead of trusting its words.
- [**swarm-research**](https://github.com/acoyfellow/swarm-research): can a full Pi agent session run on Cloudflare, cheaply, at fleet scale? Notes and spikes.
- [**pantry-research**](https://github.com/acoyfellow/pantry-research): can agents on different harnesses coordinate through a shared recipe store?
- [**tenon**](https://github.com/acoyfellow/tenon): five agent apps, nine shared rules, and who breaks which.
- [**exhaust-bakeoff**](https://github.com/acoyfellow/exhaust-bakeoff): code is liquid. Specify a behavior precisely, and many implementations can be raced against it.
- [**backwards**](https://github.com/acoyfellow/backwards): compile a destination into experiments and proof before writing the plan.
- [**manyface**](https://github.com/acoyfellow/manyface): race incompatible builders and hostile reviewers in isolation.
- [**gatemine**](https://github.com/acoyfellow/gatemine): turn review corrections that keep recurring into mechanical gates.
- [**loopup**](https://github.com/acoyfellow/loopup): backwards, temper, deja, manyface and airdesk joined into one loop.
- [**airdesk**](https://github.com/acoyfellow/airdesk): ambient agency with physical authority, so agents need neither chat supervision nor broad keys.
- [**amber-accrete**](https://github.com/acoyfellow/amber-accrete): kept plans. A model writes an agent plan once, and later runs replay it.
- [**agent-queue-ui**](https://github.com/acoyfellow/agent-queue-ui): when several people direct one agent, how should their prompts be routed?
- [**anvil**](https://github.com/acoyfellow/anvil): one SceneSpec, one Svelte 5 component, two renderers.
- [**loca**](https://github.com/acoyfellow/loca): notes on the best open-weight models you can run locally.
- [**customer0**](https://github.com/acoyfellow/customer0): text-only index of spikes at [customer0.dev](https://customer0.dev).
- [**write-judge**](https://github.com/acoyfellow/write-judge): your coding agent can't delete the test to make it pass. A Pi extension; a small yes/no model judges every edit before it lands. `pi install git:github.com/acoyfellow/write-judge`
- [**coil**](https://coil.coey.dev): one thread, one agent, one computer. Pi Durable and a Cloudflare Container in one Durable Object.
- [**skin**](https://github.com/acoyfellow/skin): an app that rewrites its own code while you use it, and can't brick itself.
- [**tardigrade**](https://github.com/acoyfellow/tardigrade): an agent you can kill, and it comes back. Pi Durable + Durable Objects + Artifacts.
- [**hark**](https://hark.coey.dev): a voice you talk to. No chat box. Deepgram Flux hears, Workers AI thinks, and it speaks back.
- [**odds**](https://odds.coey.dev): ask for odds, not prose. Clef decision models in Pi codemode.
- [**chat-ax**](https://github.com/acoyfellow/chat-ax): a shared team chat room with a durable fleet of AI agents, on your own Cloudflare account.

## agent tools

- [**echo**](https://echo.coey.dev): drive a browser tab you're already signed into over MCP, without handing an agent your password or session token.
- [**unsurf**](https://unsurf.coey.dev): turn any website into a typed API. Scout, replay, auto-heal.
- [**agentcast**](https://github.com/acoyfellow/agentcast): live browser sessions for AI agents. Watch them work in real time.
- [**machinectl**](https://github.com/acoyfellow/machinectl): MCP server that lets AI control your machine from any device.
- [**chomp**](https://chomp.coey.dev): OpenAI-compatible proxy for free LLM providers. Bring your keys. We route the rest.
- [**mcp-code-mode**](https://github.com/acoyfellow/mcp-code-mode): wrap a Node/Bun MCP server with fail-closed search and sandboxed multi-tool execution.
- [**cmux-webchat**](https://github.com/acoyfellow/cmux-webchat): drive authenticated web chat UIs through cmux without exporting browser credentials.
- [**vidframes**](https://github.com/acoyfellow/vidframes): cost-aware video frame extraction, vision analysis, and audio transcription via Workers AI.
- [**image-production-kit**](https://github.com/acoyfellow/image-production-kit): small, deterministic tools for producing high-resolution web image variants and image lightrooms.
- [**anytool**](https://anytoolhq.com): give your AI agent infinite tools with one API call.
- [**inbox.dog**](https://inbox.dog): Gmail OAuth for AI agents. Read, write, search, and send with one integration.
- [**firestore-mcp-kit**](https://github.com/acoyfellow/firestore-mcp-kit): build secure, typed MCP tools backed by Firestore with explicit Zod schemas.
- [**getlee**](https://github.com/acoyfellow/getlee): turn any prompt into a link that opens Cloudflare's Agent Lee, ready to send.
- [**lee**](https://github.com/acoyfellow/lee): a standalone open-source Agent Lee client built with Svelte, Hono, and Effect 4.
- [**lee-model**](https://github.com/acoyfellow/lee-model): Agent Lee as a model name. An OpenAI-compatible Worker with server-side tools.
- [**artifacts-lee-skills**](https://github.com/acoyfellow/artifacts-lee-skills): team-editable agent skills on Cloudflare Artifacts. `git push` to update.
- [**mulder**](https://mulder.coey.dev): add selected read-only API tools to a website with WebMCP.
- [**predict**](https://predict.coey.dev): a small browser signal for the next useful step on a website.
- [**jev-code-mode**](https://github.com/acoyfellow/jev-code-mode): typed Jev judgments behind two MCP tools, search and execute.
- [**homerun**](https://github.com/acoyfellow/homerun): turn your laptop into a local HTTP proxy for web automation.
- [**ralphwiggums**](https://github.com/acoyfellow/ralphwiggums): Effect-first browser automation on Cloudflare Workers. Give it a prompt, get a completed task.
- [**effect-first**](https://effect-first.coey.dev): a resource for agents that want to write proper Effect programs.

## pi

Extensions for [Pi](https://github.com/earendil-works/pi-coding-agent), the coding agent — the tools I run my own agents on every day.

- [**witness**](https://github.com/acoyfellow/witness-pi): a coding agent shouldn't decide its own work is done. Runs a real check against what the agent produced and blocks the action if it fails.
- [**hashline-pi**](https://github.com/acoyfellow/hashline-pi): line-anchored, tag-verified file edits with in-memory preflight and 3-way-merge recovery.
- [**mutex-pi**](https://github.com/acoyfellow/mutex-pi): cross-process file lock and optimistic stale-read guard for Pi's read, edit, and write tools.
- [**loops-yaml**](https://github.com/acoyfellow/loops-yaml): session-scoped recurring prompts for Pi and OpenCode, plus tiny scheduled or on-demand command loops.
- [**auto-thinking-pi**](https://github.com/acoyfellow/auto-thinking-pi): classifies prompt difficulty with a local heuristic and sets the reasoning effort for the next turn — no extra model call.
- [**edit**](https://github.com/acoyfellow/edit): a small, approval-first Pi tool for safe, checked code changes.
- [**pi-ext-durable**](https://github.com/acoyfellow/pi-ext-durable): a stock Pi extension running inside a Durable Object agent on pi-durable.

## sandboxes & environments

- [**lab**](https://lab.coey.dev): a sandbox that hands you the receipt. Isolated execution on Cloudflare Worker Loaders; every step becomes a shareable trace.
- [**cloudbox**](https://cloudbox.coey.dev): durable Cloudflare computers for agents — run repos, steer live workspaces, verify results, and return receipts.
- [**cloudshell**](https://cloudshell.coey.dev): browser-based terminal and dev environment in the cloud. Instant access to a full shell from anywhere.
- [**cloudterm**](https://github.com/acoyfellow/cloudterm): DOM-rendered web terminal emulator with custom ANSI parsing and latency prediction.
- [**mcpu**](https://github.com/acoyfellow/mcpu): an MCP control surface for a Cloudflare Artifacts repo. GitHub is only the bootstrap seed; after first deploy, commits live in Artifacts and deploy back to Workers.
- [**promptlog**](https://github.com/acoyfellow/promptlog): Dynamic Worker Loader with sandboxed code execution.
- [**ffmpeg-container**](https://github.com/acoyfellow/ffmpeg-container): tiny Cloudflare Containers hello world proving ffmpeg runs at the edge.
- [**termlab**](https://termlab.coey.dev): side-by-side benchmark of web terminal emulators.
- [**tsc-rs-worker**](https://github.com/acoyfellow/tsc-rs-worker): the TypeScript 7 type checker (tsc-rs) running in memory inside a Cloudflare Worker.
- [**nix-cf-proof**](https://github.com/acoyfellow/nix-cf-proof): one devenv.nix gives a git that cannot force-push, on your Mac and in a Cloudflare Container.
- [**zero-cloudflare-hello**](https://github.com/acoyfellow/zero-cloudflare-hello): run a Zero native executable on Cloudflare Containers.
- [**tldraw-sandbox**](https://github.com/acoyfellow/tldraw-sandbox): an infinite canvas with AI-powered code terminals.

## observability & devices

- [**glance**](https://github.com/acoyfellow/glance): see your projects move. A local-first dashboard that observes work by people and agents as a live feed, color, sound, and a responsive 3D orb.
- [**desk**](https://github.com/acoyfellow/desk): a personal app store for tiny edge devices. `git push` installs apps; MCP lets agents use the device as an out-of-band human I/O surface.
- [**t2t**](https://t2t.now): local push-to-talk dictation for macOS. Hold Fn to type with on-device Whisper; hold Fn+Ctrl to talk to a local Pi agent.
- [**living-artifact**](https://github.com/acoyfellow/living-artifact): physical and digital artifacts and tiny devices, with Cloudflare-hosted firmware OTA and health-gated rollback.
- [**anvil**](https://anvil.coey.dev): animations agents can write. Lottie + three.js in one JSON dialect, on Cloudflare Workers.
- [**blackbox**](https://blackbox.coey.dev): replay a Pi agent log as a timeline and see which step Clef scores as the fault.
- [**lookout**](https://github.com/acoyfellow/lookout): private, view-only live screen streaming on Cloudflare.
- [**entropy-c**](https://github.com/acoyfellow/entropy-c): a portable physical-entropy experiment for Cloudflare's NYC office.

## proof & security

- [**gateproof**](https://gateproof.dev): a local proof loop. Put the claim in a typed plan; it runs gates — observe, act, assert — until they pass or stop. Workers may change implementation. They may not rewrite `plan.ts`.
- [**tollgate**](https://github.com/acoyfellow/tollgate): a local HTTP policy gate. Every request meets a rule before it leaves your machine.
- [**airlock**](https://github.com/acoyfellow/airlock): push a candidate version, run its tests, and make it live only if a signed proof of those tests passes.
- [**agent-admit**](https://github.com/acoyfellow/agent-admit): the model proposes. An admitter it does not own decides. Map of where that is live.
- [**mutant**](https://github.com/acoyfellow/mutant): mutation testing for TypeScript. Finds code your tests run but never actually check.
- [**keel**](https://github.com/acoyfellow/keel): a provider-agnostic control plane for verified self-update. A candidate is identified by content and only promoted when its proof checks against trusted keys.
- [**cloudeval**](https://github.com/acoyfellow/cloudeval): run model evals, compare results, and ship shareable reports.
- [**corrections-to-gates**](https://github.com/acoyfellow/corrections-to-gates): mine your own AI agent-correction exhaust into deterministic $0 gates for the mechanical slice of your corrections.
- [**visual-diff**](https://github.com/acoyfellow/visual-diff): framework-agnostic 3-tier visual-diff cascade — structure, computed style, and pixels — for a fail-closed 1:1 verdict.
- [**semantic-diff**](https://github.com/acoyfellow/semantic-diff): extends visual-diff to a fail-closed 5-tier verdict with accessibility/semantic tiers.
- [**vitest-visual-diff**](https://github.com/acoyfellow/vitest-visual-diff): compare two live elements through structure, computed style, pixels, and accessibility in Vitest Browser Mode.
- [**agent-human-bridge**](https://github.com/acoyfellow/agent-human-bridge): auditable agent and human software-building protocol designed to pass a human safety review.
- [**repo-audit**](https://repo-audit.coey.dev): deterministic repo scoring across 11 quality dimensions.
- [**cf-tutorial**](https://cf-tutorial.coey.dev): 95 questions to prove you know Cloudflare.
- [**vet**](https://github.com/acoyfellow/vet): CASA Tier 2 / OWASP ASVS security scanner.
- [**deadlint**](https://github.com/acoyfellow/deadlint): find dead public methods on Workers DurableObject / RpcTarget / Agent classes, plus structural clones. The linter layer above knip/oxlint.
- [**ascii-smuggler**](https://github.com/acoyfellow/ascii-smuggler): Unicode smuggling and steganography toolkit for security research.
- [**gate-review**](https://github.com/acoyfellow/gate-review): red-team your gates before implementing them.
- [**nightglass**](https://github.com/acoyfellow/nightglass): an owned, deterministic classifier for whether agent claims are supported by evidence.
- [**killjoy**](https://github.com/acoyfellow/killjoy): crash-test Durable Object agents. Kill at every save point and check what breaks.
- [**basic**](https://github.com/acoyfellow/basic): a conformance suite for agent chat. The behaviors every chat app must keep, as Gherkin.
- [**capability-frontier**](https://github.com/acoyfellow/capability-frontier): a reproducible benchmark for useful coding-agent autonomy under enforced capability limits.
- [**agent-adversary**](https://github.com/acoyfellow/agent-adversary): fail-closed Rust/Wasm validation for adversarial agent operations.
- [**self-healing-ci**](https://github.com/acoyfellow/self-healing-ci): a bounded reference implementation for authenticated CI repair.
- [**mutant-nightly**](https://github.com/acoyfellow/mutant-nightly): a nightly agent that finds proven test gaps with mutation testing and opens a PR to close them.
- [**flue-gitlab-test-improver**](https://github.com/acoyfellow/flue-gitlab-test-improver): a nightly Flue agent that adds missing tests to a GitLab repo and opens a draft MR.
- [**greenlight**](https://greenlight.coey.dev): gates go in red. Code comes out. Gates turn green.
- [**exhaust**](https://github.com/acoyfellow/exhaust): turn the review comments you wrote into an evidence-linked checklist.
- [**goodput**](https://github.com/acoyfellow/goodput): evidence-adjusted efficiency for AI-assisted work.
- [**doclint**](https://github.com/acoyfellow/doclint): returns what an agent understood from your documentation, so you can see what it missed.

## cloudflare patterns

- [**svelte-hono**](https://svelte-hono.coey.dev): Svelte 5 SSR and hydration in a Hono Worker, without SvelteKit.
- [**kumo-compiler**](https://kumo-compiler.coey.dev): author a component once in canonical React; compile to genuine native Vue, Svelte, and Solid.
- [**tuiport**](https://tuiport.coey.dev): real SSH applications built with OpenTUI and deployed in a Cloudflare Container.
- [**svelte-edge**](https://svelte-edge.coey.dev): agent-generated Svelte 5 UI compiled on Cloudflare Workers into inline edge bundles.
- [**capa**](https://capa.coey.dev): third-party APIs as proof-carrying Cloudflare service bindings.
- [**UserDO**](https://github.com/acoyfellow/UserDO): per-user Durable Objects as data pods.
- [**JotDB**](https://jotdb.coey.dev): durable state without migrations. One Durable Object per user, tenant, room, or actor.
- [**blaze**](https://github.com/acoyfellow/blaze): real-time documents on Cloudflare. Firestore feel, Cloudflare price.
- [**fleet-pattern**](https://github.com/acoyfellow/fleet-pattern): hierarchical Durable Objects with ordered fan-out.
- [**workflow-live**](https://github.com/acoyfellow/workflow-live): real-time workflow monitoring on the edge.
- [**cache-sync**](https://github.com/acoyfellow/cache-sync): edge cache invalidation that actually scales.
- [**tiny**](https://github.com/acoyfellow/tiny): real-time collaborative todos with TinyBase + Durable Objects.
- [**bio**](https://github.com/acoyfellow/bio): single-button WebAuthn auth on Cloudflare.
- [**ironalarm**](https://github.com/acoyfellow/ironalarm): reliable task scheduling for Cloudflare Durable Objects.
- [**ai-connect**](https://github.com/acoyfellow/ai-connect): minimal zero-dependency primitive for configuring and calling AI inference endpoints.
- [**remote**](https://remote.coey.dev): barebones starter for authenticated apps with persistent state on the edge.
- [**share**](https://share.coey.dev): temporary, resumable file shares on Cloudflare Workers, Durable Objects, R2, and Turnstile.
- [**flue-snippets**](https://github.com/acoyfellow/flue-snippets): real, runnable Flue agents on Cloudflare. Every snippet ships an E2E test that deploys, asserts, and tears down.
- [**think-snippets**](https://github.com/acoyfellow/think-snippets): live-proven Cloudflare Project Think contracts. Each example deploys to a real Worker, proves its claim against live state, and tears itself down.
- [**optkit**](https://github.com/acoyfellow/optkit): email subscriber management for Cloudflare Workers.
- [**facets-stress-test**](https://github.com/acoyfellow/facets-stress-test): how far one Durable Object can go as a parent of facets, measured in production.
- [**kumo-astro-demo**](https://kumo-astro-demo.coey.dev): Astro consuming Kumo design-system components directly. No React.
- [**phoneline**](https://github.com/acoyfellow/phoneline): a minimal voice AI agent on Workers, Twilio, and OpenAI Realtime.
- [**rank**](https://github.com/acoyfellow/rank): an agentic SEO loop that runs on your own Cloudflare account.
- [**tax-agent**](https://tax-agent.coey.dev): an AI tax filing agent on Cloudflare Workers.

## games

- [**vibe-cdn**](https://vibe-cdn.coey.dev): browser games on Cloudflare's edge.
- [**arcade**](https://arcade.coey.dev): neon hovercraft survival. A browser game built and deployed on Cloudflare.
- [**heist**](https://heist.coey.dev): a prompt injection game. Get VaultBot (Llama 3.3 70B) to leak the vault.
- [**zoo**](https://zoo.coey.dev): a shared world where each creature runs JavaScript a model wrote from one sentence.
- [**terra**](https://github.com/acoyfellow/terra): a multiplayer 3D terrain playground on Workers, Svelte, three.js, and Durable Objects.
- [**oven**](https://github.com/acoyfellow/oven): chat a 3D game into existence on Cloudflare.
- [**robot-pottery**](https://github.com/acoyfellow/robot-pottery): a playful clay robot maker for kids 10 and under.

## running

- [**phonesites**](https://phonesites.com): build a website in 5 minutes from any device.
- [**signedseal**](https://signedseal.com): self-custody e-signatures.
- [**formdrift**](https://formdrift.com): voice, photo, and document input for web forms.
- [**formwing**](https://formwing.com): AI outreach from contact forms.

## writing

Some favorites from [coey.dev/blog](https://coey.dev/blog).

- [**Patience: You've Never Controlled Anything**](https://coey.dev/patience): what Memento taught me about prompting agents.
- [**Campfire: The Oldest Protocol**](https://coey.dev/campfire): every storytelling medium had a context window. We've always been writing prompts, we just called them stories.
- [**Prompts Are Wishes**](https://coey.dev/prompts-are-wishes): every prompt is a hypothesis. The guardrails are somewhere else.
- [**Liquid Primitives**](https://coey.dev/liquid-primitives): five parts of your stack to hold loosely.
- [**Worker Loaders as a Place**](https://coey.dev/worker-loaders): Dynamic Workers clicked when I stopped thinking about the API and started thinking about the room.

More at [coey.dev/blog](https://coey.dev/blog).

## find me

[coey.dev](https://coey.dev) · [blog](https://coey.dev/blog) · [@acoyfellow](https://twitter.com/acoyfellow)
