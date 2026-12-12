# CTEC2712 lecture plan (draft)

*Drafted overnight on 11–12 December 2026 by the CTEC2712 bot for Graeme to review. Not published: this file lives outside `content/`.*

One lecture per unit, in the current unit order (by `weight`). Each lecture introduces the ideas the unit's exercises then use. It keeps to the *why* and the *how it works*, and leaves the step-by-step code to the exercises.

## How the slides are built

- Each lecture is a `type: lecture` page at `content/<unit>/lecture/index.md`. Its `slides:` list points at slide pages in `content/slides/<unit>/`, the same format as *Core technologies* and *Introducing JavaScript*. The theme adds the title, contents and questions slides.
- The slides use the existing slide classes (`gap`, `burger`, `tight-quotes`, `contain`, `img-52vh`) and `params.layout.cols`. Blockquotes become the red panels and code blocks the dark panels, as in the JavaScript deck.
- **Speaker notes:** the theme has no notes feature, so each slide ends with an HTML comment (`<!-- Speaker notes: … -->`). It sits in the page source and never shows on screen.
- **Diagrams** are hand-written SVGs in `assets/images/diagrams/` (where `http.svg` already lives). They use real text, a light card background and one palette, and are drawn at 960px wide. The lecture layout doesn't load Mermaid, so the diagrams are images.
- Each lecture's last slide lists that week's exercises.

## Units 1 and 2: existing lectures (unchanged)

### 1. Welcome: *Core technologies* (existing, 22 slides)
Prepares for: **Visual studio code**, **Browser developer tools**, **Hello world**. This deck already covers the history of the web, URLs, HTTP, HTML documents, accessibility, validators and the developer tools. No changes are proposed.

### 2. JavaScript: *Introducing JavaScript* (existing, 18 slides)
Prepares for: **Deno setup**, **Working with the books data**, **A book search**. The deck covers types, conditionals, loops, functions, arrays and array methods, objects, maps, web APIs and Deno. The exercises also use **template literals**, **destructuring**, **modules (import/export)** and **command-line input (`Deno.args`, `prompt`)**, which the deck doesn't cover yet. I have drafted four short extra slides for these in a separate PR, so you can take them or leave them.

## 3. HTTP servers: *HTTP and web servers*

*Requests, responses and the programmes that answer them.* Lecture page: `content/http-servers/lecture/index.md` (12 slides).

**Prepares students for:** **A simple web server**, **Handling static files**, **Handling missing pages**.

**Learning goals.** By the end of the lecture, students should be able to:

- Describe the HTTP request/response cycle and the parts of a request and a response
- Explain what a web server is, and what a request handler does
- Explain why one page leads the browser to make several requests
- Explain status codes, and why every request must get a response, even a 404
- Explain why a server keeps its code private and serves only a public folder

**Outline:**

1. **Clients and servers**: A server is a programme that waits for requests; the browser is a client that sends them.
2. **The request/response cycle**: HTTP is a conversation of one request and one response. *(diagram: http-cycle)*
3. **What's in a request?**: A method, a path, headers and sometimes a body.
4. **What's in a response?**: A status, headers and a body; content-type tells the browser what the body is.
5. **Status codes**: 2xx worked, 3xx look elsewhere, 4xx the client's problem, 5xx the server's.
6. **A request handler**: Our server is a function that receives a Request and returns a Response.
7. **One page, many requests**: The HTML links to icons and stylesheets, so the browser asks for those too. *(diagram: page-requests)*
8. **Which file was asked for?**: Read the path from the request URL with the URL API.
9. **Static files**: Files that never change are served from a public folder; our code stays private.
10. **Every request gets an answer**: Unknown paths get a 404; a handler that returns nothing causes a 500.
11. **Watching HTTP happen**: Use the network panel and server logs to see every request and response.
12. **This week's exercises**: A simple web server; Handling static files; Handling missing pages.

**Diagrams:** `http-cycle.svg` (browser and server exchanging one request (method, path, headers) and one response (status, headers, body)); `page-requests.svg` (sequence: one page leads to requests for the stylesheet and the linked icon, each answered 200).

## 4. Views, layout and controllers: *Views, layout and controllers*

*Separating what a page looks like from how a request is handled.* Lecture page: `content/views-and-controllers/lecture/index.md` (11 slides).

**Prepares students for:** **A shared layout and views**, **A render function and controllers**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain technical debt, features and refactoring, and why we refactor in small, checked steps
- Explain how a shared layout removes repetition from HTML pages
- Describe the roles of views and controllers in the model-view-controller pattern
- Explain how a render helper and an options object keep response building in one place
- Explain why passing one context object to every controller makes code easier to grow

**Outline:**

1. **One function does everything**: Our handler builds every page itself; it works, but it's getting hard to change.
2. **Features, debt and refactoring**: Shortcuts we take now are debt; a refactor pays it off without changing behaviour.
3. **Repeated HTML**: Every page repeats the doctype, head, header and footer.
4. **A layout and views**: Views return a page's content; one layout function wraps it in the shared document. *(diagram: layout-view)*
5. **Model, view, controller**: MVC gives each part of a request one job. *(diagram: mvc)*
6. **Controllers**: A controller handles one kind of request and decides what response to send.
7. **A render helper**: One function builds every HTML response; an options object keeps each call short.
8. **Functions are values**: We pass the view function to render, so render decides when to call it.
9. **A context object**: Give every controller one ctx object; adding to it later changes no signatures.
10. **A place for everything**: controllers/, views/ and tools/ folders make the code easy to find.
11. **This week's exercises**: A shared layout and views; A render function and controllers.

**Diagrams:** `layout-view.svg` (three views feeding one layout function that wraps them in the shared document); `mvc.svg` (request → controller → model (data) and view (HTML) → response).

## 5. SQLite and models: *Data and models*

*Persistent data, a database and the M in MVC.* Lecture page: `content/sqlite-and-models/lecture/index.md` (10 slides).

**Prepares students for:** **A books page**, **A books database**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain the role of the model in model-view-controller
- Explain why applications store data in a database rather than reading a whole file
- Describe tables, rows, columns and a simple schema
- Explain prepared statements and parameters, and why they matter
- Explain how separating the model lets us change where data lives without changing controllers or views

**Outline:**

1. **Pages from data**: Real applications build pages from data, not hand-written HTML.
2. **The model**: The model is the only part of the app that knows where the data lives. *(diagram: mvc)*
3. **From data to HTML**: map turns each book into HTML; join puts them together; CSS grid lays them out.
4. **Why a database?**: Reading a whole file and throwing most away doesn't scale; a database fetches only what we ask for.
5. **Tables, rows and columns**: A table has a fixed set of columns; each row is one book.
6. **A database you can rebuild**: Tasks create and seed the database, so we can start fresh at any time.
7. **Prepared statements**: SQL with named parameters: the values travel separately from the query.
8. **Change the model, nothing else**: Moving from JSON to SQLite changed the model only; controllers and views didn't notice.
9. **Order and missing data**: ORDER BY gives a predictable order; defaults cover data that isn't there.
10. **This week's exercises**: A books page; A books database.

**Diagrams:** `mvc.svg` (request → controller → model (data) and view (HTML) → response).

## 6. A router class: *Routing and middleware*

*A router, one context and code that runs around every request.* Lecture page: `content/router-class/lecture/index.md` (12 slides).

**Prepares students for:** **Routes and a router**, **One context**, **Middleware**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain routing, and why a list of routes scales better than a chain of if statements
- Describe classes, objects, properties and methods as used in a simple router
- Explain how throwing and catching errors lets one part of a programme report a problem to another
- Explain how one context object carries a request's data through controllers, views and the layout
- Explain middleware and the chain of calls that wraps every request

**Outline:**

1. **A growing if chain**: Every page adds an if; the chain is debt.
2. **Routing**: A router keeps routes as data and picks the first one that matches. *(diagram: router-dispatch)*
3. **A class**: A class bundles data (properties) with the functions that use it (methods).
4. **Matching paths**: URLPattern matches paths, including wildcards and named parts.
5. **Not found is an error**: throw reports a problem; try…catch handles it somewhere else; instanceof tells errors apart.
6. **One context everywhere**: Controllers, render, views and the layout all receive the same ctx; page data goes on ctx.data.
7. **Using the context: the current page**: The layout reads ctx.url to mark the current link with aria-current.
8. **Middleware**: Middleware is code that runs around every route's handler. *(diagram: middleware-chain)*
9. **next(ctx)**: Each middleware calls next to hand on, and gets the response back.
10. **Waiting for a result**: async functions return promises; await waits for them, so errors can still be caught.
11. **Errors in one place**: withErrors turns known errors into pages, and wraps unexpected ones without losing the cause.
12. **This week's exercises**: Routes and a router; One context; Middleware.

**Diagrams:** `router-dispatch.svg` (a request path tried against the registered routes; no match throws NotFoundError); `middleware-chain.svg` (nested layers: withLogs around withErrors around dispatch and the controller).

## 7. User input and security: *User input and security*

*Query strings, search and escaping everything.* Lecture page: `content/user-input-and-security/lecture/index.md` (12 slides).

**Prepares students for:** **Page through the books**, **Search for books**, **Escape everything**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain query strings and how forms that use GET build them
- Explain why every value from a user is untrusted, and is always a string
- Explain pagination with a stable order, a limit and an offset
- Explain SQL injection and how parameters prevent it
- Explain cross-site scripting and how escaping by default prevents it

**Outline:**

1. **Users can type things now**: From this unit on, users send us text; anything a user sends is untrusted.
2. **The query string**: The part after ? carries named values; url.searchParams reads them, always as strings. *(diagram: url-anatomy)*
3. **Strings into numbers**: Convert, then check: a page must be a whole number in range, or it's a 404.
4. **Pagination**: A stable order, LIMIT and OFFSET fetch one page; count(*) tells us how many pages.
5. **A form builds a query string**: A GET form turns its fields into a query string; the name attribute becomes the key.
6. **SQL injection**: Gluing user input into SQL lets users rewrite the query; parameters keep data as data.
7. **Keeping the search**: Rebuild URLs with URLSearchParams so links keep the search; a partial shares the form.
8. **Cross-site scripting**: If user input is written into HTML as it is, it becomes HTML, including scripts. *(diagram: xss-escaping)*
9. **Escaping**: Replace the characters HTML treats as special with entities, in text and in attributes.
10. **Escape by default**: An html tagged template escapes every value, and marks its own output as safe so templates nest.
11. **Three habits**: Treat input as untrusted, keep data out of code (parameters), escape output.
12. **This week's exercises**: Page through the books; Search for books; Escape everything.

**Diagrams:** `url-anatomy.svg` (origin, path and query string, with url.pathname and url.searchParams); `xss-escaping.svg` (the same search with and without escaping: script runs vs shown as text).

## 8. Resources and links: *Resources and links*

*Every thing gets an address, and links join them up.* Lecture page: `content/resources-and-links/lecture/index.md` (11 slides).

**Prepares students for:** **Book pages**, **Shelves**, **Books on shelves**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain what a resource is and why every resource should have its own address
- Explain route parameters and how one route can match a family of addresses
- Explain why a missing resource is answered with a 404
- Describe one-to-many and many-to-many relationships, and how a join table stores them
- Explain when repeated view code deserves a function or a partial of its own

**Outline:**

1. **Resources**: Every book and shelf becomes a resource with its own URL.
2. **Links join resources**: List pages link to item pages; items link to related items. *(diagram: resource-links)*
3. **Route parameters**: A named part of a pattern matches any value; the router puts it on ctx.params.
4. **Missing resources**: If the database has no row for the id, throw a NotFoundError: the answer is 404.
5. **Building a page in steps**: Stub, then data, then markup, then styles; check the browser at each step.
6. **A second table**: Shelves get their own table and seed data; the same page-building steps apply.
7. **When to extract**: A function for something drawn many times; a partial only when a second view needs it.
8. **Relationships**: One-to-many uses a foreign key; many-to-many needs a join table.
9. **A join table**: shelfBooks holds one row per book on a shelf; foreign keys and a two-column key keep it honest. *(diagram: many-to-many)*
10. **Joining tables**: JOIN fetches a shelf's books in one query; a subquery counts them.
11. **This week's exercises**: Book pages; Shelves; Books on shelves.

**Diagrams:** `resource-links.svg` (/, /books, /books/42, /shelves, /shelves/3 joined by links); `many-to-many.svg` (shelves, shelfBooks and books tables with foreign keys and a two-column key).

## 9. POST, redirect and flash: *POST, redirect and flash*

*Forms that change data, and messages that survive a redirect.* Lecture page: `content/post-redirect-flash/lecture/index.md` (11 slides).

**Prepares students for:** **A form that posts, then redirect**, **Cookies and flash**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain the difference between GET and POST, including safety and idempotence
- Explain why a form that changes data should be answered with a redirect (Post/Redirect/Get)
- Explain why routes match on method as well as path
- Explain that HTTP is stateless, and how cookies carry information between requests
- Explain how a flash message is carried across a redirect and shown accessibly

**Outline:**

1. **Changing data**: Until now every request only read data; this week a form creates a shelf.
2. **GET and POST**: GET is safe and idempotent; POST asks the server to change something.
3. **A form that posts**: method=post sends the fields in the body; request.formData() reads them.
4. **The refresh problem**: If a POST is answered with a page, refreshing it sends the POST again.
5. **Post / Redirect / Get**: Answer a successful POST with 303 See Other and a Location; the browser GETs the result. *(diagram: post-redirect-get)*
6. **Routes need a method**: The same path can mean two things; routes match method and path, one controller per job.
7. **HTTP forgets**: Each request is independent; the server keeps nothing between them by default.
8. **Cookies**: Set-Cookie on a response; the browser sends it back on every later request.
9. **A flash message**: A cookie carries a one-time message across the redirect, then is deleted. *(diagram: flash-cookie)*
10. **Messages everyone gets**: role=status announces the message; respect prefers-reduced-motion.
11. **This week's exercises**: A form that posts, then redirect; Cookies and flash.

**Diagrams:** `post-redirect-get.svg` (sequence: POST → 303 + Location → GET → 200); `flash-cookie.svg` (sequence: a flash cookie set on the redirect, sent back once, then deleted).

## 10. Resource middleware: *Resource middleware*

*Buttons that change things, and middleware that loads what a route is about.* Lecture page: `content/resource-middleware/lecture/index.md` (9 slides).

**Prepares students for:** **Adding and removing books**, **Route middleware, then delete a shelf**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain how a form with only a button can send a POST, with the ids it needs in its address
- Explain building a feature in steps: a button that gets the not found page, a stub, then the real thing
- Explain route middleware, and why a controller can rely on what it loaded
- Explain how the order of handlers in a route matters
- Explain what deleting a row does to the rows that point at it

**Outline:**

1. **Buttons that change things**: A form with just a button posts to an address that names the shelf and book.
2. **A feature in three steps**: First the button (404), then a stub that flashes and redirects, then the real controller.
3. **The same few lines**: Every controller loads the shelf and book and throws 404 if missing: repetition worth removing.
4. **A chain of handlers**: A route can list middleware before its controller; each loads something onto ctx.data. *(diagram: route-chain)*
5. **Loading middleware**: withShelf loads the shelf or throws; the controller just uses ctx.data.shelf.
6. **Order in the chain**: Handlers run left to right; each can only use what earlier ones loaded.
7. **Deleting**: DELETE … RETURNING gives back the deleted row; ON DELETE CASCADE cleans up the links.
8. **Partials and optional arguments**: postButton draws every button form; bookCard gains an optional footer with a default, so map needs an arrow function to keep the index out of it.
9. **This week's exercises**: Adding and removing books; Route middleware, then delete a shelf.

**Diagrams:** `route-chain.svg` (withShelf → withBook → controller, with NotFoundError branches).

## 11. Validating input: *Validating input*

*Deciding what to accept, and saying why.* Lecture page: `content/validating-input/lecture/index.md` (11 slides).

**Prepares students for:** **Rejecting bad input**, **A validation schema**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain why the server must validate every input, even when the browser checks it too
- Explain why rejected input gets a 400 and the form again, rather than a redirect
- Describe validators and validator factories as small, reusable functions
- Explain how a schema describes a whole form, so that every problem is reported at once
- Explain how to show errors accessibly and keep the user's input (except passwords)

**Outline:**

1. **What will we accept?**: Right now any title is accepted, even an empty one; the server must decide.
2. **The browser can't protect us**: required and minlength help users, but anyone can send any request; the server must check.
3. **400 Bad Request**: Rejected input gets the form again with a 400, the message and the typed value; no redirect.
4. **Validators**: A validator checks one thing and throws a ValidationError; a list of them checks a field. *(diagram: validators)*
5. **Factories**: minLength(3) is a function that returns a validator; one factory makes many rules.
6. **Errors everyone can find**: Put the message beside its field and link them, so screen readers announce it.
7. **A schema for a whole form**: A schema lists each field's validators; validateSchema checks every field and reports every problem.
8. **Errors that carry data**: An error class with a constructor can carry every message and the values that were sent.
9. **Patterns in text**: Regular expressions check rules like 'contains a digit'; keep them small and named.
10. **Never send the password back**: Keep the username in the form, never the password.
11. **This week's exercises**: Rejecting bad input; A validation schema.

**Diagrams:** `validators.svg` (a title through required, minLength(3), maxLength(25); a ValidationError leads to a 400).

## 12. Validation schemas: *Validation schemas*

*Every form on a schema, checked by one middleware.* Lecture page: `content/validation-schemas/lecture/index.md` (9 slides).

**Prepares students for:** **Validation schemas**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain how a middleware factory can validate any form before its controller runs
- Explain how fallback controllers handle rejected forms
- Explain why controllers that only receive validated data are simpler and safer
- Explain how reusing schemas and form partials keeps forms consistent
- Explain why the order of handlers in a route matters for validation

**Outline:**

1. **Validation in every controller**: Each controller reads the form, validates, catches and re-renders: the same lines again.
2. **Validation middleware**: withValidation(schema, fallback) checks the form; good data goes on ctx.validated. *(diagram: validation-flow)*
3. **Routes that read like rules**: Each route lists its validation; controllers only see good data.
4. **Fallback controllers**: A rejected form goes to the controller that drew it, with errors, values and a 400.
5. **Rules as data**: Schemas are declarative: they say what is valid, not how to check it.
6. **One schema, two forms**: New shelf and rename shelf share shelfSchema and a form partial.
7. **A sign in form**: Sign in gets its own small schema; the real checking comes with authentication.
8. **Order matters**: Load the thing first, then validate: otherwise a rejected form reaches a controller with nothing loaded.
9. **This week's exercise**: Validation schemas.

**Diagrams:** `validation-flow.svg` (withValidation: pass → ctx.validated → controller; fail → errors, values, 400 → fallback).

## 13. Authentication: *Authentication*

*Accounts, hashed passwords and sessions.* Lecture page: `content/authentication/lecture/index.md` (12 slides).

**Prepares students for:** **Signing up**, **Signing in and out**.

**Learning goals.** By the end of the lecture, students should be able to:

- Distinguish authentication from authorisation
- Explain why passwords are stored as slow, salted hashes and never as plain text
- Explain why sign in gives the same response for an unknown user and a wrong password
- Explain why a cookie that holds a user id is unsafe, and how a server-side session fixes it
- Explain the purpose of the HttpOnly, SameSite and Max-Age cookie attributes

**Outline:**

1. **Who are you?**: Authentication proves who you are; authorisation decides what you may do.
2. **Never store a password**: Databases leak; a stored password leaks every account that reuses it.
3. **Hashing**: A hash is one-way; a random salt makes equal passwords hash differently; slow by design. *(diagram: password-hashing)*
4. **Hashing takes a moment**: Hashing is deliberately slow and async; await it, even in the seed task.
5. **Already taken**: Validation reports a taken username; the UNIQUE constraint is the last line of defence.
6. **Don't give clues**: Unknown user and wrong password get the same 401 and the same message.
7. **Remembering who signed in**: HTTP forgets, so a cookie must carry something on every request.
8. **Sessions**: A user id cookie can be edited; a random session id, looked up on the server, can't be guessed. *(diagram: sessions)*
9. **Cookie settings**: HttpOnly, SameSite=Lax, Max-Age and Path each close a door.
10. **Who is this? Every request**: withSession reads the cookie, loads the session and user, and sets ctx.user.
11. **Signing out**: Sign out is a POST that deletes the session row and the cookie.
12. **This week's exercises**: Signing up; Signing in and out.

**Diagrams:** `password-hashing.svg` (sign up: password + salt → PBKDF2 → salt:hash; sign in: hash again and compare); `sessions.svg` (unsafe userId cookie vs random session id → sessions table → user → ctx.user).

## 14. Owners and guards: *Owners and guards*

*Deciding who is allowed to do what.* Lecture page: `content/owners-and-guards/lecture/index.md` (11 slides).

**Prepares students for:** **Guards**, **Owners**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain guards as middleware that decide whether the rest of a route runs
- Explain why guards about the user alone go first in a route
- Explain how ownership is stored, and how lists are filtered in SQL
- Explain why hiding a button is not access control, and how forged requests are stopped
- Describe a reusable pattern for permissions: load, ask, use the answer in the route and the view, filter lists

**Outline:**

1. **Who may do what?**: Now we know who you are, we can decide what you may do: authorisation.
2. **Guards**: A guard is middleware that either calls next or hands over to a fallback. *(diagram: guard)*
3. **Guard factories**: requireUser(fallback) makes a guard; mustBeSignedIn and mustBeSignedOut are made from factories.
4. **Guards go first**: A guard about you alone needs nothing loaded, so it goes first.
5. **Every shelf has an owner**: An ownerId column links each shelf to a user; the database enforces it.
6. **Only your shelves**: Filter lists in SQL so they never fetch rows the user can't use.
7. **Hiding a button is not enough**: Anyone can forge a form; every route that changes something must check permission.
8. **A guard about you and a thing**: mayUseShelf checks ownership of the loaded shelf, after withShelf; failing is a 404.
9. **Why not found?**: Refusing with 404 doesn't admit what belongs to whom.
10. **A pattern for permissions**: Load, ask one question, use the answer in the route and the view, filter lists in SQL. *(diagram: permissions-pattern-owners)*
11. **This week's exercises**: Guards; Owners.

**Diagrams:** `guard.svg` (requireUser decision: yes → next(ctx); no → fallback redirect to /signin); `permissions-pattern-owners.svg` (the four-part pattern as met in owners: load, ask, use in route and view, filter in SQL).

## 15. Profiles and avatars: *Profiles and avatars*

*Users as resources, and files over HTTP.* Lecture page: `content/profiles-and-avatars/lecture/index.md` (10 slides).

**Prepares students for:** **Profile pages**, **Avatars**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain users as resources, and the difference between the signed-in user and the user a page is about
- Explain how joins bring related data into one query
- Explain how files are stored, served and cached over HTTP
- Explain how a browser uploads a file with multipart/form-data
- Explain why an uploaded file must be checked before it is kept

**Outline:**

1. **Users are resources too**: Each user gets a profile page at /users/:userId.
2. **Two users in one request**: ctx.user is who's asking; ctx.data.targetUser is who the page is about.
3. **Everything in one query**: Join shelves to users so each row comes with what we need to show it.
4. **map passes more than you think**: map calls its function with (item, index, array); pass exactly the arguments you mean.
5. **Files over HTTP**: A file is bytes plus a content type; any route can serve one.
6. **Pictures in, pictures out**: Upload with multipart/form-data, check, store; serve from a route with a versioned address. *(diagram: file-upload)*
7. **Caching**: Browsers keep copies; changing the address when the picture changes avoids stale images.
8. **Never trust an upload**: Check the file's type and size with a schema before keeping it.
9. **Only you**: Changing an avatar is guarded like changing a shelf: load the user, ask, then act.
10. **This week's exercises**: Profile pages; Avatars.

**Diagrams:** `file-upload.svg` (upload (multipart form → check → files table) and display (img → avatar route → bytes with content-type, ?v= version)).

## 16. Privacy: *Privacy*

*Public or private, by the user's choice.* Lecture page: `content/privacy/lecture/index.md` (10 slides).

**Prepares students for:** **Private profiles**, **Private shelves**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain privacy by default, and why new settings should start with the safe choice
- Explain why something a user may not see is answered as not found
- Explain how naming permission questions as small predicates keeps routes and views consistent
- Explain how guards can be made from predicates with a factory
- Explain how filtering in SQL keeps private rows out of every list

**Outline:**

1. **Who can see this?**: Users choose whether their profile and shelves are public or private.
2. **Private by default**: A new setting has a default, and the default is the safe choice.
3. **Private means not found**: A private profile, shelf or avatar is a 404 for everyone but its owner.
4. **Name the questions**: Each permission question becomes a small, named predicate in tools/permissions.js.
5. **Small questions make bigger ones**: Combine predicates into new ones; keep helpers private to the module.
6. **Guards from questions**: requirePermission(predicate, key) makes a may guard from any predicate.
7. **Lists that never leak**: Lists fetch only public rows, filtered in SQL.
8. **Sharing, and taking it back**: Make public / make private are POST actions, guarded like any change.
9. **The permissions pattern**: Load, ask a can predicate, use it in the route and view, filter in SQL, keep data honest. *(diagram: permissions-pattern-privacy)*
10. **This week's exercises**: Private profiles; Private shelves.

**Diagrams:** `permissions-pattern-privacy.svg` (the permissions pattern as met in privacy: load, ask a can predicate, route guard (404) and view, filter in SQL, keep data honest; no admins or 403 yet).

## 17. Admins: *Admins*

*Roles, 403 Forbidden and keeping the data honest.* Lecture page: `content/admins/lecture/index.md` (11 slides).

**Prepares students for:** **Admins**, **Promote and demote**.

**Learning goals.** By the end of the lecture, students should be able to:

- Explain how a rule about data is kept by the code that changes the data
- Explain when to answer 403 Forbidden rather than 404 Not Found
- Explain roles, and guards about a user's status
- Explain how predicates can be extended with another way to say yes
- Review the whole permissions pattern and the architecture of the finished application

**Outline:**

1. **Keeping the data honest**: A public shelf must have a public owner; enforce it wherever the data change.
2. **Say why, and what to do**: When the answer is no, the view says why and how to fix it.
3. **403 Forbidden**: When you can see the thing and only your status is the problem, answer 403. *(diagram: not-found-or-forbidden)*
4. **A new kind of error**: ForbiddenError is answered in one place, like NotFoundError.
5. **Roles**: An isAdmin flag gives some users more power; requireAdmin is a guard about status.
6. **Another way to say yes**: Admins can see every profile: one more clause in canViewUser.
7. **Status first, then the thing**: Promote/demote routes check you're an admin, then load the user, then ask about both.
8. **Two controllers, one job**: Promote and demote share one helper; only the value differs.
9. **The pattern, complete**: Every permission in the app follows the same five parts. *(diagram: access-decision)*
10. **Looking back**: From one function to a full application: HTTP, MVC, routing, middleware, validation, sessions and permissions.
11. **This week's exercises**: Admins; Promote and demote.

**Diagrams:** `not-found-or-forbidden.svg` (when to answer 404 Not Found and when 403 Forbidden, with examples); `access-decision.svg` (the complete permissions pattern: load, ask a can predicate, route guard (404/403) and view, filter in SQL, keep data honest).

## Other units on the site

`deno-server` (weight 150), `routing-and-mvc` (160), `web-browsers` (201) and `HATEOAS` (401) look like earlier materials that sit after the bookshelves units. Three of them already have lectures (*Routing and the MVC pattern*, *Browser rendering engines* and *Hypermedia controls*). I haven't planned new lectures for them. Their existing slides were left untouched, and none of them are reused, so the new decks don't depend on them.

## Diagram list

- `http-cycle.svg`: browser and server exchanging one request (method, path, headers) and one response (status, headers, body)
- `page-requests.svg`: sequence: one page leads to requests for the stylesheet and the linked icon, each answered 200
- `layout-view.svg`: three views feeding one layout function that wraps them in the shared document
- `mvc.svg`: request → controller → model (data) and view (HTML) → response
- `router-dispatch.svg`: a request path tried against the registered routes; no match throws NotFoundError
- `middleware-chain.svg`: nested layers: withLogs around withErrors around dispatch and the controller
- `url-anatomy.svg`: origin, path and query string, with url.pathname and url.searchParams
- `xss-escaping.svg`: the same search with and without escaping: script runs vs shown as text
- `resource-links.svg`: /, /books, /books/42, /shelves, /shelves/3 joined by links
- `many-to-many.svg`: shelves, shelfBooks and books tables with foreign keys and a two-column key
- `post-redirect-get.svg`: sequence: POST → 303 + Location → GET → 200
- `flash-cookie.svg`: sequence: a flash cookie set on the redirect, sent back once, then deleted
- `route-chain.svg`: withShelf → withBook → controller, with NotFoundError branches
- `validators.svg`: a title through required, minLength(3), maxLength(25); a ValidationError leads to a 400
- `validation-flow.svg`: withValidation: pass → ctx.validated → controller; fail → errors, values, 400 → fallback
- `password-hashing.svg`: sign up: password + salt → PBKDF2 → salt:hash; sign in: hash again and compare
- `sessions.svg`: unsafe userId cookie vs random session id → sessions table → user → ctx.user
- `guard.svg`: requireUser decision: yes → next(ctx); no → fallback redirect to /signin
- `permissions-pattern-owners.svg`: the four-part pattern as met in owners: load, ask, use in route and view, filter in SQL
- `permissions-pattern-privacy.svg`: the permissions pattern as met in privacy, without admins or 403
- `access-decision.svg`: the complete permissions pattern: load, ask a can predicate, route guard (404/403) and view, filter in SQL, keep data honest
- `file-upload.svg`: upload (multipart form → check → files table) and display (img → avatar route → bytes with content-type, ?v= version)
- `not-found-or-forbidden.svg`: when to answer 404 Not Found and when 403 Forbidden, with examples

## Decisions you may want to revisit

1. **Where lectures live.** Each one is a new `lecture` folder inside its unit. The unit `_index.md` pages and the exercise pages are untouched.
2. **Ordering.** Lectures in units whose exercises start at weight 2 or more use `weight: 1`, like the existing lectures. Units whose first exercise is already weight 1 use `weight: -1`, so the lecture still comes first without renumbering any exercises.
3. **Speaker notes as HTML comments.** These are invisible in the browser but visible in the page source. If you'd rather not ship them, they're easy to strip, or the theme could gain a notes feature later.
4. **Shared slide library, not lecture-local slides.** The site still pins the older theme commit (`be53646`). On that commit, only slides in `content/slides/` are found. Module's `2026-27` branch can also find slides kept in the lecture's own folder. If you bump the theme and merge #35 (headless slides), these decks keep working unchanged.
5. **Code on slides is illustrative.** Where a slide shows code, it matches the exercise at that point as closely as I could check, and the notes say when something is shortened. It's worth a glance when you rehearse.
6. **Legacy units** are not planned (see above).
