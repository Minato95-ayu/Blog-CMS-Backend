# Aayu Language 🚀

**Aayu** is a brand new, highly readable, intent-driven programming language designed to bridge the gap between human thought and executable code.

## 🧠 How it Works

Aayu follows a clean, modern compilation pipeline:
**Human Intent** → **Aayu Code** → **AST (Abstract Syntax Tree)** → **Execution**

The language features a custom lexer, parser, and interpreter, enabling features like structured records, variable declarations, loops, error handling, and tasks (functions) in a natural syntax.

---

## 📂 Projects

### Project-10: Blog CMS Backend (Pure Aayu)
This repository contains a fully functional **Blog CMS Backend** built entirely in **Pure Aayu** to demonstrate the language's backend architecture, routing, and modular capabilities.

**Features Implemented:**
- `User` and `Post` entity records.
- Modularized code architecture (`api`, `routes`, `auth`, `database`).
- CRUD operations for Blog Posts.
- Simulated API-style routing and Authentication (Login/Register).
- Multi-file inclusion using Aayu's `use` keyword.

#### Example: `post.aayu`
```aayu
record Post.
    title
    content
    author
end.
```

#### Example: `main.aayu`
```aayu
use user.
use post.
use auth.
use database.
use routes.
use api.

show "=== Blog CMS ===".

run start_server.
run post_register.
run post_login.
run post_blog.
run get_blog.
run put_blog.
run delete_blog.
```

---

## 🚀 Running the Project

Ensure you have Python installed to run the Aayu interpreter.

```bash
python run.py project_10_blog_cms/main.aayu
```

**Expected Output:**
```text
=== Blog CMS ===
API Started
POST /register
User Registered
POST /login
Login Success
POST /post
Post Created
GET /post
My First Blog
Hello World
Ayush
PUT /post
Post Updated
DELETE /post
Post Deleted
```

---

## 🛠️ Future Roadmap

Aayu is rapidly evolving! We have successfully completed **Phase 1 (P1-P10)** proving core concepts like Tasks, Records, Loops, File IO, Error Handling, and API Architecture. 

The next steps for the language include:
1. **Building more complex Real-World Projects:**
   - Mini E-Commerce Backend
   - Adumate-style Student Service Backend
2. **Aayu Specification v1.0:** Freezing the syntax and features.
3. **VS Code Extension:** Adding official syntax highlighting and IntelliSense for `.aayu` files.
4. **GitHub Linguist PR:** Registering Aayu as an official GitHub language!