# Survey Basket — frontend demo

> **Note on e-mail:** this demo runs on a free hosting plan that cannot send e-mail, so the sign-up confirmation link never arrives. Use the demo login below instead of registering.

**Live:** https://ziadhanii.github.io/survey-basket-web-demo/

**Demo login:** `demo@ziadhanii.dev` / `Demo@12345` — a plain member account, so it can browse and vote on the open polls but cannot create or edit anything.



This is a **static demo build** of the Survey Basket frontend, published so the interface can be
looked at without a server. It is not a production deployment.

- Every screen runs on **sample data generated in the browser** (`src/app/demo/demo-api.ts` in the
  app repository). Nothing here talks to a database or to the real API.
- Sign in with either demo account, password `P@ssword123`:
  - `admin@survey-basket.com` — full admin (polls, questions, users, roles, results)
  - `member@survey-basket.com` — member (open polls and voting)
- Data resets when you reload the page; nothing you do here is stored anywhere.

The source lives in a private repository. Built with Angular 22, hand-written SCSS, no UI framework
and no charting library.
