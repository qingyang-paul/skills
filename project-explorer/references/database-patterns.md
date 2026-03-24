# Database & Schema Extraction Patterns

Reference for Phase 6 (Data Definitions). Load this file when a database or ORM is detected during Phase 1 or Phase 3.

---

## Detection: Is There a Database?

Check for these signals before reading further:

```bash
# ORM configuration files
find <project-root> -name "alembic.ini" -o -name "flyway.conf" -o -name "liquibase.*" 2>/dev/null
# Schema/migration directories
ls <project-root>/migrations/ <project-root>/db/migrate/ <project-root>/prisma/ 2>/dev/null
# Connection string hints
grep -rn "DATABASE_URL\|DB_HOST\|MONGO_URI\|REDIS_URL" <project-root> --include="*.env*" --include="*.example" | head -10
grep -rn "DATABASE_URL\|DB_HOST\|MONGO_URI" <project-root> --include="*.py" --include="*.ts" --include="*.go" | head -10
```

---

## SQLAlchemy (Python)

**Model files:** look for `models.py`, `models/`, or files importing from `sqlalchemy`

```bash
grep -rn "from sqlalchemy\|import sqlalchemy" <project-root> --include="*.py" | head -10
grep -rn "class.*Base\|declarative_base\|DeclarativeBase" <project-root> --include="*.py"
```

**Reading a model:**
```python
# Example pattern to extract:
class User(Base):
    __tablename__ = "users"           # ← actual table name
    id = Column(Integer, primary_key=True)
    email = Column(String(255), unique=True, nullable=False)
    created_at = Column(DateTime, default=func.now())
    # relationships:
    posts = relationship("Post", back_populates="author")
```

**What to extract:**
- `__tablename__` → actual DB table name
- `Column(...)` definitions → field names, types, constraints
- `relationship(...)` → foreign key / association information
- `ForeignKey("other_table.id")` → relationship edges

**Alembic migrations** (if present):
```bash
ls <project-root>/alembic/versions/ | tail -5   # most recent migrations
# Read the latest migration to see current schema additions
```

---

## Django ORM (Python)

**Model files:** `models.py` in each Django app

```bash
find <project-root> -name "models.py" | grep -v migration | head -10
grep -rn "class.*models.Model" <project-root> --include="*.py"
```

**Reading a model:**
```python
class Article(models.Model):
    title = models.CharField(max_length=200)
    body = models.TextField()
    author = models.ForeignKey(User, on_delete=models.CASCADE)
    published_at = models.DateTimeField(null=True)

    class Meta:
        db_table = "articles"      # ← explicit table name (otherwise auto-derived)
        ordering = ["-published_at"]
```

**Django migrations** — read `0001_initial.py` for the baseline schema; migrations after that add/alter:
```bash
find <project-root> -path "*/migrations/0001_initial.py" | head -5
```

---

## Prisma (TypeScript / JavaScript)

**Schema file:** always at `prisma/schema.prisma` (or configured path)

```bash
cat <project-root>/prisma/schema.prisma
```

**Reading Prisma schema:**
```prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  posts     Post[]
  createdAt DateTime @default(now())

  @@map("users")    // ← actual table name if different
}

model Post {
  id       Int    @id @default(autoincrement())
  title    String
  author   User   @relation(fields: [authorId], references: [id])
  authorId Int
}
```

**What to extract:**
- Model names → table names (camelCase → snake_case by default, or `@@map`)
- Fields → column names, types, constraints (`@unique`, `@default`, `?` = nullable)
- Relations → foreign keys and their direction
- `datasource db { provider = "postgresql" }` → DB engine

---

## GORM (Go)

**Model files:** look for structs with GORM tags

```bash
grep -rn "gorm.Model\|gorm:\"" <project-root> --include="*.go" | head -20
```

**Reading a GORM model:**
```go
type User struct {
    gorm.Model               // embeds ID, CreatedAt, UpdatedAt, DeletedAt
    Name  string `gorm:"not null"`
    Email string `gorm:"uniqueIndex;not null"`
    Posts []Post `gorm:"foreignKey:UserID"`
}

type Post struct {
    ID     uint   `gorm:"primaryKey"`
    Title  string
    UserID uint
    User   User
}
```

**What to extract:**
- Struct name → table name (plural snake_case by convention, or `TableName()` method)
- Field names → column names (snake_case by convention, or `gorm:"column:<name>"`)
- Tags → constraints, indexes, foreign keys
- `gorm.Model` embedding → standard `id`, `created_at`, `updated_at`, `deleted_at` columns

---

## ActiveRecord (Ruby on Rails)

**Model files:** `app/models/*.rb`

```bash
ls <project-root>/app/models/
grep -rn "belongs_to\|has_many\|has_one\|has_and_belongs" <project-root>/app/models --include="*.rb"
```

**Migrations** are the authoritative schema source — models often have no field declarations:
```bash
ls <project-root>/db/migrate/ | head -10
cat <project-root>/db/schema.rb    # ← generated snapshot of current schema, easiest to read
```

**`db/schema.rb` format:**
```ruby
create_table "users", force: :cascade do |t|
  t.string   "email",      null: false
  t.string   "name"
  t.datetime "created_at", null: false
  t.datetime "updated_at", null: false
  t.index    ["email"],    name: "index_users_on_email", unique: true
end
```

**Associations in models:**
```ruby
class User < ApplicationRecord
  has_many :posts, dependent: :destroy
  belongs_to :organization
end
```

---

## Entity Framework (C#)

**DbContext file:** look for class inheriting `DbContext`

```bash
grep -rn ": DbContext\|DbSet<" <project-root> --include="*.cs"
```

**Reading the DbContext:**
```csharp
public class AppDbContext : DbContext {
    public DbSet<User> Users { get; set; }
    public DbSet<Post> Posts { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder) {
        modelBuilder.Entity<User>().HasIndex(u => u.Email).IsUnique();
        modelBuilder.Entity<Post>().HasOne(p => p.Author).WithMany(u => u.Posts);
    }
}
```

**Entity classes:**
```csharp
[Table("users")]
public class User {
    [Key]
    public int Id { get; set; }
    [Required, MaxLength(255)]
    public string Email { get; set; }
    public ICollection<Post> Posts { get; set; }
}
```

**Migrations:**
```bash
find <project-root> -path "*/Migrations/*Initial*.cs" | head -3
```

---

## Hibernate / JPA (Java)

**Entity files:** classes annotated with `@Entity`

```bash
grep -rn "@Entity\|@Table\|@Column" <project-root>/src --include="*.java" | head -30
```

**Reading a JPA entity:**
```java
@Entity
@Table(name = "users")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "email", unique = true, nullable = false)
    private String email;

    @OneToMany(mappedBy = "author", cascade = CascadeType.ALL)
    private List<Post> posts;
}
```

**What to extract:**
- `@Table(name = "...")` → actual table name (defaults to class name)
- `@Column(name = "...")` → actual column name (defaults to field name)
- `@OneToMany`, `@ManyToOne`, `@ManyToMany` → relationships
- `@JoinColumn(name = "...")` → foreign key column name

---

## Raw SQL / Flyway / Liquibase

**SQL migration files:**
```bash
find <project-root> -name "*.sql" | head -20
find <project-root> -name "V1__*.sql" -o -name "V2__*.sql" 2>/dev/null | head -10  # Flyway
```

**Extracting tables from raw SQL:**
```bash
grep -rn "CREATE TABLE" <project-root> --include="*.sql" -A 20 | head -100
```

**Liquibase** (XML/YAML format):
```bash
find <project-root> -name "*.xml" | xargs grep -l "createTable" 2>/dev/null | head -5
```

---

## MongoDB / Mongoose (JavaScript/TypeScript)

**Schema files:** look for `mongoose.Schema` or `new Schema(`

```bash
grep -rn "new Schema\|mongoose.Schema" <project-root> --include="*.ts" --include="*.js" | head -20
```

**Reading a Mongoose schema:**
```typescript
const UserSchema = new Schema({
    email: { type: String, required: true, unique: true },
    name: String,
    createdAt: { type: Date, default: Date.now },
    posts: [{ type: Schema.Types.ObjectId, ref: 'Post' }]
});

export const User = model('User', UserSchema);
```

**What to extract:**
- `model('Name', Schema)` → collection name (plural lowercase by convention: `User` → `users`)
- Schema fields → document structure and types
- `ref: 'ModelName'` → references to other collections (not enforced by DB, but application-level FK)

---

## GraphQL Schema

**Schema files:** look for `schema.graphql`, `schema.gql`, or `typeDefs`

```bash
find <project-root> -name "*.graphql" -o -name "*.gql" | head -10
grep -rn "typeDefs\|buildSchema\|gql\`" <project-root> --include="*.ts" --include="*.js" | head -10
```

**Reading GraphQL schema:**
```graphql
type User {
    id: ID!
    email: String!
    name: String
    posts: [Post!]!
}

type Query {
    user(id: ID!): User
    users: [User!]!
}

type Mutation {
    createUser(email: String!, name: String): User!
}
```

**What to extract:**
- `type` definitions → domain entities
- `Query` type → read operations (like GET endpoints)
- `Mutation` type → write operations (like POST/PUT/DELETE)
- `!` = non-nullable, `[Type]` = array
- This is the API contract, not necessarily the database schema

---

## Redis

Redis has no schema — extract the key naming convention from code:

```bash
grep -rn "redis\.\|REDIS\|redisClient\." <project-root>/src --include="*.ts" --include="*.py" --include="*.go" | grep -i "set\|get\|hset\|zadd" | head -20
```

Look for string patterns like `"user:<id>"`, `"session:<token>"`, `"cache:<key>"` — document these as the de facto schema.

---

## Summary Table

| ORM / Tool | Language | Schema file(s) | Key grep |
|------------|----------|----------------|----------|
| SQLAlchemy | Python | `models.py`, `models/` | `declarative_base`, `Column(` |
| Django ORM | Python | `db/schema.rb`, `models.py` | `models.Model`, `db/schema.rb` |
| Prisma | TS/JS | `prisma/schema.prisma` | always here |
| GORM | Go | any `.go` with struct | `gorm:"` |
| ActiveRecord | Ruby | `db/schema.rb` | `create_table` |
| Entity Framework | C# | `*DbContext.cs` | `DbSet<`, `: DbContext` |
| Hibernate/JPA | Java | `*Entity.java` | `@Entity`, `@Table` |
| Mongoose | JS/TS | `*schema.ts` | `new Schema(` |
| Raw SQL | any | `*.sql`, `migrations/` | `CREATE TABLE` |
| GraphQL | any | `*.graphql`, `*.gql` | `type Query`, `type Mutation` |
