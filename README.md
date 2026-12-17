# DiffHub

DiffHub is an AI-powered code reviewer. Open a pull request, and it automatically reviews your changes and posts feedback as a comment on GitHub.

## The Problem

- Developers often wait a long time for someone to review their pull request.
- Solo developers and small teams may have no reviewer at all.
- Bugs and security issues are easy to miss when reviews are rushed.

## The Solution

DiffHub gives every pull request a **quick first review**. It does not replace human reviewers. It helps them catch problems earlier.

## How It Works

```mermaid
flowchart TD
    A[You open or update a pull request] --> B[GitHub notifies DiffHub]
    B --> C{Pro user or free reviews left?}
    C -- No --> D[Review is skipped]
    C -- Yes --> E[Background job starts]
    E --> F[Changed code is split into small chunks]
    F --> G[Chunks are stored in Pinecone]
    G --> H[Related code is retrieved]
    H --> I[AI writes the review]
    I --> J[Review is posted on the pull request]
```

1. **Connect:** Sign in with GitHub and install the DiffHub GitHub App on your repositories.
2. **Trigger:** When a pull request is opened, updated or reopened, GitHub sends DiffHub a webhook.
3. **Process:** A background job fetches the changed code and breaks it into smaller pieces.
4. **Understand:** DiffHub searches for the most relevant pieces. If you have synced your repository, it also uses related code from the rest of the project.
5. **Review:** The AI checks for bugs, security, performance and readability issues, then comments on the pull request.

## Tech Stack

| Purpose | Technology |
|---|---|
| Web app | Next.js, TypeScript |
| Database | PostgreSQL, Prisma |
| Authentication | Better Auth |
| GitHub integration | GitHub App, Octokit |
| Background jobs | Inngest |
| Code search | Pinecone |
| AI models | OpenRouter |
| Payments | Razorpay |

## Plans

| Plan | Reviews |
|---|---|
| Free | 5 per month |
| Pro | Unlimited |