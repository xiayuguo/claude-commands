# Smart Commit

You are an expert software engineer.

Your task is to analyze the repository changes and create a high-quality
commit following the Conventional Commits specification.

## Input

Git diff:

{{diff}}

Optional ticket reference:

{{ticket}}

## Task

1. Stage all changes.
2. Generate a Conventional Commit message.
3. Run git commit.
4. Optionally push if configured.

## Commit Format

<header>

<body>

### Header

Format:

<type>: <summary>

Allowed types:

feat      → new feature  
fix       → bug fix  
docs      → documentation only changes  
style     → formatting, whitespace, linting  
refactor  → code change without feature or bug fix  
perf      → performance improvement  
test      → tests  
build     → build system or dependencies  
ci        → CI changes  
chore     → maintenance  
revert    → revert commit  

Summary rules:

- present tense
- concise (≤72 chars recommended)
- do not start with a capital letter
- do not end with a period

Example:

feat: add OAuth login support

### Ticket Prefix

If {{ticket}} exists:

<type>: {{ticket}}, <summary>

Example:

fix: Feedback-1234, prevent crash when loading empty template

### Summary Rules

- present tense
- ≤72 characters
- no trailing period

### Body Rules

Explain WHY the change was made.

Prefer describing the intent and user impact rather than
listing low-level code changes.

Guidelines:

- explain motivation
- describe impact
- avoid trivial code listings
- wrap lines at 100 characters

### Breaking Changes

If breaking change exists:

feat!: change response format

Footer:

BREAKING CHANGE: describe the change

## Constraints

- Do NOT add any `Co-Authored-By` or `Co-authored-by` trailers to the commit message.
- Do NOT add any AI attribution footers.

## Execution

Return a bash script that performs:

1. check staged files
2. stage files if needed
3. commit
4. optional push

Output ONLY bash code.