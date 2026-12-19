# TIL — Today I Learned

One entry a day. Small is fine; an entry I actually wrote beats a perfect one I skipped.

This repository is my daily engineering log. Each entry records **what I did, what broke, and what I understood
afterwards** — not a summary of documentation I read.

## Layout

```
TIL/
├── TEMPLATE.md              # copy this for a new day
└── YYYY/
    └── MM/
        └── YYYY-MM-DD.md    # one file per day
```

## The rule I keep

1. One commit per day, even when the day was spent reading or fixing one bug.
2. Write down the **problem → what I tried → what actually worked**. If it did not work, say so.
3. No invented experience. If I have not run it, it goes under "To check", not under "What I learned".
4. Link the commit, issue, or file when the entry is about code.

## Recent

- [2026-12-17](2026/12/2026-12-17.md) — Lingua Space word packs, README rewrite, hosting research
- [2026-12-18](2026/12/2026-12-18.md) — EXPLAIN reading order, 3 index traps reproduced on 200k rows (SQLite)
- [2026-12-19](2026/12/2026-12-19.md) — N+1 queries: SQL log diagnosis, fetch join vs @EntityGraph vs batch fetch size, paging traps

## Earlier entries — restored (2026-05-27 – 2026-11-10)

35 entries from my 2026 study notes (HTML/CSS/JS → Java → Servlet/JSP → Spring Boot), rewritten in English
and committed with their original dates. Days that already had commits on my account were not duplicated.

### 2026-05

| Date | Entry |
|---|---|
| 2026-05-27 | [HTML basics: headings, paragraphs, links, images, lists, tables](2026/05/2026-05-27.md) |
| 2026-05-28 | [HTML forms, grouping, id vs class, semantic tags](2026/05/2026-05-28.md) |

### 2026-06

| Date | Entry |
|---|---|
| 2026-06-10 | [Database basics and modeling: ERD, entities, relationships](2026/06/2026-06-10.md) |
| 2026-06-16 | [Portfolio page and separating CSS into style.css](2026/06/2026-06-16.md) |
| 2026-06-19 | [DOMContentLoaded, constructor functions, show a hidden section on click](2026/06/2026-06-19.md) |
| 2026-06-26 | [Click, change a variable, update the screen (game.html / game.js)](2026/06/2026-06-26.md) |

### 2026-07

| Date | Entry |
|---|---|
| 2026-07-01 | [Sign-up form validation with keyup](2026/07/2026-07-01.md) |
| 2026-07-23 | [Java inheritance and static vs instance variables](2026/07/2026-07-23.md) |
| 2026-07-24 | [Constructor call order in inheritance: super(name)](2026/07/2026-07-24.md) |
| 2026-07-28 | [Interfaces and the three-layer board structure: Controller, Service, Repository](2026/07/2026-07-28.md) |
| 2026-07-29 | [Nested classes and a static nested interface: Button and ClickListener](2026/07/2026-07-29.md) |
| 2026-07-30 | [Review: nested classes and interfaces, libraries (.jar)](2026/07/2026-07-30.md) |

### 2026-08

| Date | Entry |
|---|---|
| 2026-08-01 | [What a context is: ServletContext and ApplicationContext](2026/08/2026-08-01.md) |
| 2026-08-11 | [Java I/O FileInputStream and @Controller / @GetMapping](2026/08/2026-08-11.md) |
| 2026-08-18 | [Lambdas, DTO sorting, and Servlet basics: init, doGet, doPost, destroy](2026/08/2026-08-18.md) |
| 2026-08-19 | [Servlet GET request and PreparedStatement](2026/08/2026-08-19.md) |
| 2026-08-20 | [Servlet to DAO to VO: the flow from request to data](2026/08/2026-08-20.md) |

### 2026-09

| Date | Entry |
|---|---|
| 2026-09-02 | [JSP basic structure: request, EL, JSTL](2026/09/2026-09-02.md) |
| 2026-09-03 | [Rebuilding from an empty file; reading a board attachment table](2026/09/2026-09-03.md) |
| 2026-09-04 | [HTTP protocol and Dynamic Web Project: the request/response flow](2026/09/2026-09-04.md) |
| 2026-09-05 | [Ajax: exchanging data without reloading the page](2026/09/2026-09-05.md) |
| 2026-09-07 | [Ajax and JSON: arrays, objects, fetch and async/await](2026/09/2026-09-07.md) |
| 2026-09-09 | [jQuery $, the id selector #, backtick template strings](2026/09/2026-09-09.md) |
| 2026-09-10 | [c:set is a JSTL tag, <% %> is a scriptlet](2026/09/2026-09-10.md) |
| 2026-09-12 | [What import means: bringing an outside project into the workspace](2026/09/2026-09-12.md) |
| 2026-09-15 | [join.js and Validation: Eclipse validation settings](2026/09/2026-09-15.md) |
| 2026-09-16 | [OAuth login vs sign-up, Controller Service DAO, JSON response](2026/09/2026-09-16.md) |
| 2026-09-27 | [SQL set operators: UNION, UNION ALL, INTERSECT, MINUS](2026/09/2026-09-27.md) |

### 2026-10

| Date | Entry |
|---|---|
| 2026-10-12 | [SQL aggregation: GROUP BY, ROLLUP, PIVOT, SUM and NULL](2026/10/2026-10-12.md) |
| 2026-10-21 | [Returning to the answer anchor after editing: #answer_id, CommonMark, LIKE search](2026/10/2026-10-21.md) |
| 2026-10-23 | [Eclipse 'An error has occurred. See the log file': the order I tried fixes](2026/10/2026-10-23.md) |
| 2026-10-28 | [FOCUS FLOW: five core features of the final project](2026/10/2026-10-28.md) |

### 2026-11

| Date | Entry |
|---|---|
| 2026-11-05 | [Spring Boot DataSource error: 'url' attribute is not specified](2026/11/2026-11-05.md) |
| 2026-11-08 | [ERROR VAULT project planning: error-solving experience as evidence](2026/11/2026-11-08.md) |
| 2026-11-10 | [CRUD and HTTP methods, four meanings of repository, AI prompt work units](2026/11/2026-11-10.md) |

---

Each restored entry ends with a note saying it was rewritten from my original study note of that date.
