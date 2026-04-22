# Content testing protocol generator: tech spec

## Overview

A single-file HTML tool that generates a lightweight testing protocol from four user inputs. Two versions share the same interface and output format. Version 1 runs entirely in the browser using conditional logic and pre-written templates. Version 2 adds a Claude API call to produce a more contextual protocol. Both are self-contained HTML files with no external dependencies beyond the browser (V1) or a network call (V2).

## File structure

Each version is a single HTML file. CSS and JavaScript are embedded. No build step, no package manager, no framework.

- `index-v1.html`: static version. Works offline. No API call.
- `index-v2.html`: API-enhanced version. Requires network access and a user-supplied Claude API key.

Supporting files in the repo but not loaded at runtime:
- `CLAUDE.md`: project brief for Claude Code agents working on this repo.
- `system-prompt.txt`: the system prompt used by Version 2. Copied into `index-v2.html` as a JavaScript string at build or edit time.
- `tech-spec.md`: this file.

## Two versions, same surface

Both versions expose the same four input fields, the same submit button, and the same output area. A user switching between versions should notice no UI difference apart from the API key field in Version 2.

| Aspect | Version 1 | Version 2 |
|---|---|---|
| Logic | Conditional templates in JavaScript | Claude API call |
| Dependencies | None | Anthropic Claude API, user-provided key |
| Speed | Instant (about 100ms) | Roughly 3 to 8 seconds |
| Output quality | Good enough for a workshop or baseline use | More contextual, tailored to the product and audience |
| Offline | Yes | No |

Output structure is identical across versions. A content designer reading a V1 protocol and a V2 protocol should see the same seven sections in the same order.

## Input fields and validation

All four fields are required. The submit button is disabled until all four pass validation.

**Field 1: What are you testing**
- Type: textarea
- Placeholder: "Paste the copy or describe the content decision."
- Min: 10 characters. Max: 2000 characters.
- Error: "Describe what you are testing (10 or more characters)."

**Field 2: Product context**
- Type: textarea
- Placeholder: "Brief product description plus the primary user type."
- Min: 10 characters. Max: 500 characters.
- Error: "Add product context (10 or more characters)."

**Field 3: Biggest uncertainty**
- Type: select (dropdown)
- Options: "Select one", "Comprehension", "Preference", "Trust", "Task completion"
- Validation: must not be the default placeholder option.
- Error: "Pick the uncertainty that best fits."

**Field 4: Constraints**
- Type: textarea
- Placeholder: "Time available, budget, participant access."
- Min: 5 characters. Max: 300 characters.
- Error: "Add your constraints (5 or more characters)."

Validation runs on blur and on submit. Inline error messages appear below the field. Global error summary is not needed.

## Output sections, in order

Output renders inline on the page, below the form, as structured plain text. A copy-to-clipboard button and a print-friendly layout are the only output affordances.

1. Research question
2. Method and rationale
3. Stimulus format
4. Test questions
5. Success criteria
6. Participant screener
7. What to do with results

Headers are in sentence case. No em dashes anywhere in the output.

## Version 1: conditional logic for method selection

Version 1 does not ask the user to pick a method. It infers the method from the "biggest uncertainty" field and the shape of the content being tested.

Default mapping:

| Uncertainty | Default method |
|---|---|
| Comprehension | Comprehension check |
| Preference | Preference test (only if the "what are you testing" field appears to contain two variants; otherwise fall back to comprehension check with a note) |
| Trust | Five-second test |
| Task completion | Think-aloud protocol |

Cloze test is selected when the content is short (under about 200 characters), the uncertainty is comprehension, and the text contains at least one term that looks like jargon or a product-specific phrase. This is a heuristic; it is allowed to be wrong, and the rationale field should explain the choice so the user can override mentally.

Each method has a template object containing:
- A stimulus format paragraph with placeholders for content and audience.
- An array of three to five test question templates.
- A success criteria template with a default threshold the user can adjust.
- A screener block with three to five questions.
- A results interpretation block.

The generator:
1. Reads the four input values.
2. Selects the method using the rules above.
3. Looks up the template.
4. Substitutes `[CONTENT]`, `[AUDIENCE]`, `[PRODUCT]`, and `[CONSTRAINTS]` placeholders with user input.
5. Renders the seven-section output.

## Version 2: API call pattern

Version 2 adds a fifth input: a Claude API key. Everything else works the same way up to submission.

Request flow:
1. Validate all four protocol fields plus the API key field (non-empty).
2. Build a user message that concatenates the four inputs under labeled headers.
3. POST to the Claude API messages endpoint with:
   - Model: the latest stable Claude Sonnet at the time of build.
   - System prompt: the contents of `system-prompt.txt` as a string constant in the HTML.
   - Max tokens: 1500.
   - Timeout: 10 seconds on the client side.
4. On success, render the response text as plain text in the output area.
5. On error, show a short human-readable message ("Could not generate the protocol. Check your API key and try again.") and log the full error to the console.

The API key is held only in a JavaScript variable for the life of the page. It is not written to localStorage, sessionStorage, cookies, or any server. It is included only in the Authorization-style header required by the Anthropic API. Closing or refreshing the page discards it.

## API key safety

An API key is a password for a service. It authenticates your requests and, if leaked, lets anyone run requests on your account and your bill.

Hardcoding the key in an HTML file is a problem because anyone who views the page source (which is everyone who loads the page) can read and reuse the key. This is true even if the file is served from a private-looking URL.

Safer places for a key:
- Local development: a field the user pastes into at runtime, held in memory only and never persisted. This is what Version 2 does.
- Production deployment: an environment variable on a server-side component that proxies the request. The browser never sees the key. This tool does not ship a server component; adding one is out of scope for the first version.

A short note with this guidance should appear next to the API key field in Version 2.

## Out of scope for the first version

1. Server-side API proxy. Version 2 calls the Claude API directly from the browser with a user-supplied key. A proxy that hides the key server-side is a real need for any production use but not part of this build.
2. Statistical analysis of results. The tool generates the protocol; it does not ingest responses, compute significance, or visualize data. The user runs the test and interprets it manually.
3. Participant recruiting or panel integration. The tool produces a screener but does not connect to recruiting services, send invites, or schedule sessions.
