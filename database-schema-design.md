# Database Schema Design & Foreign Keys --- Complete Notes

> Practical notes for backend developers using PostgreSQL and Prisma
> ORM.
>
> Goal: Learn how to think about a database schema before writing Prisma
> models, understand relationships and foreign keys, and build schemas
> that preserve data integrity and support real application queries.

------------------------------------------------------------------------

## Table of Contents

1.  [What Is Database Schema Design?](#1-what-is-database-schema-design)
2.  [Start With Requirements, Not Prisma
    Code](#2-start-with-requirements-not-prisma-code)
3.  [Identify Entities and
    Attributes](#3-identify-entities-and-attributes)
4.  [Understand the Three
    Relationships](#4-understand-the-three-relationships)
5.  [How to Write a Foreign Key](#5-how-to-write-a-foreign-key)
6.  [Foreign Keys in Prisma](#6-foreign-keys-in-prisma)
7.  [Optional vs Required
    Relationships](#7-optional-vs-required-relationships)
8.  [Many-to-Many and Junction
    Tables](#8-many-to-many-and-junction-tables)
9.  [When Should a Field Become a Separate
    Table?](#9-when-should-a-field-become-a-separate-table)
10. [Important Schema Constraints](#10-important-schema-constraints)
11. [Indexes and Query Patterns](#11-indexes-and-query-patterns)
12. [Delete Behaviour](#12-delete-behaviour)
13. [Enums, Defaults, and Timestamps](#13-enums-defaults-and-timestamps)
14. [Worked Example: WhatsApp-Like Chat
    Application](#14-worked-example-whatsapp-like-chat-application)
15. [A Repeatable Schema Design
    Workflow](#15-a-repeatable-schema-design-workflow)
16. [Schema Design Checklist](#16-schema-design-checklist)
17. [Practice Exercises](#17-practice-exercises)
18. [Common Mistakes](#18-common-mistakes)
19. [Useful Prisma Commands](#19-useful-prisma-commands)
20. [Quick Revision Sheet](#20-quick-revision-sheet)

------------------------------------------------------------------------

## 1. What Is Database Schema Design?

A database schema defines:

-   What data the application stores.
-   Which tables/models exist.
-   Which columns each table contains.
-   How tables relate to one another.
-   Which data is required or optional.
-   Which values must be unique.
-   Which queries need indexes.
-   What happens when related records are deleted.

A good schema should:

1.  Represent the business requirements correctly.
2.  Protect data integrity.
3.  Prevent invalid or duplicate data.
4.  Support the application's important query patterns.
5.  Be understandable and maintainable.
6.  Be able to evolve as requirements change.

**Important:** Do not judge a schema by how few tables it has. Judge it
by whether it represents the application's rules correctly.

------------------------------------------------------------------------

## 2. Start With Requirements, Not Prisma Code

Do not open `schema.prisma` and immediately start creating models.

First understand what the application must do.

Example: a chat application needs:

-   User registration and login.
-   One-to-one conversations.
-   Group conversations.
-   Group participants and roles.
-   Text and media messages.
-   Message delivery status.
-   Read receipts.

Convert each feature into the information the system must store.

Ask:

-   What information must persist?
-   Which things have their own identity?
-   Which things can have multiple records?
-   Which records belong to other records?
-   Which business rules must the database enforce?

This step prevents random tables and missing relationships.

------------------------------------------------------------------------

## 3. Identify Entities and Attributes

### 3.1 Entity

An entity is a thing about which the application stores information. In
a relational database, an entity commonly becomes a table.

For a blog application, possible entities are:

-   User
-   Post
-   Comment
-   Category
-   Like

For an e-commerce application:

-   User
-   Product
-   Category
-   Cart
-   Order
-   Payment
-   Address
-   Review

Do not blindly turn every noun into a table. Some nouns are simply
attributes of another entity.

### 3.2 Attributes

Attributes are the pieces of information stored about an entity.

Example:

``` text
User
- id
- name
- email
- passwordHash
- createdAt
- updatedAt
```

Example:

``` text
Post
- id
- title
- content
- authorId
- createdAt
```

A useful first exercise is to write each entity and list the information
it needs before thinking about Prisma syntax.

------------------------------------------------------------------------

## 4. Understand the Three Relationships

There are three fundamental relationship types: one-to-one, one-to-many,
and many-to-many.

### 4.1 One-to-One (1:1)

One record in Table A is associated with at most one record in Table B,
and vice versa.

Example: a user has one profile.

``` text
User 1 -------- 1 UserProfile
```

Prisma:

``` prisma
model User {
  id      String      @id @default(uuid())
  name    String
  profile UserProfile?
}

model UserProfile {
  id     String @id @default(uuid())
  userId String @unique

  user User @relation(
    fields: [userId],
    references: [id]
  )
}
```

Why is `userId` unique?

Because without `@unique`, multiple `UserProfile` rows could reference
the same user. That would allow a one-to-many relationship instead of
enforcing one-to-one.

**Rule:** In a one-to-one relation, the foreign key must be unique.

### 4.2 One-to-Many (1:N)

One record in Table A can be associated with many records in Table B.

Example: one user can create many posts.

``` text
User 1 -------- N Post
```

Prisma:

``` prisma
model User {
  id    String @id @default(uuid())
  name  String

  posts Post[]
}

model Post {
  id     String @id @default(uuid())
  title  String
  userId String

  user User @relation(
    fields: [userId],
    references: [id]
  )
}
```

Important observations:

-   `Post.userId` is the foreign-key scalar field.
-   `Post.user` is the Prisma relation field.
-   `User.posts` is the opposite relation field.
-   `posts Post[]` is not a database foreign-key column.
-   The foreign key is normally stored on the **many side**.

More examples:

  One side       Many side    Foreign key belongs in
  -------------- ------------ ------------------------
  User           Posts        Post
  User           Orders       Order
  Conversation   Messages     Message
  Company        Jobs         Job
  Order          OrderItems   OrderItem

### 4.3 Many-to-Many (M:N)

Many records in Table A can relate to many records in Table B.

Example:

-   One student can enroll in many courses.
-   One course can have many students.

``` text
Student 1 --- N StudentCourse N --- 1 Course
```

A junction (join) table represents the relationship.

Example data:

**Student**

  id   name
  ---- --------
  1    Gaurav
  2    Rahul

**Course**

  id    name
  ----- ---------
  101   Backend
  102   AI

**StudentCourse**

  studentId   courseId
  ----------- ----------
  1           101
  1           102
  2           101

Prisma:

``` prisma
model Student {
  id      String          @id @default(uuid())
  name    String
  courses StudentCourse[]
}

model Course {
  id       String          @id @default(uuid())
  name     String
  students StudentCourse[]
}

model StudentCourse {
  id        String @id @default(uuid())
  studentId String
  courseId  String

  student Student @relation(
    fields: [studentId],
    references: [id]
  )

  course Course @relation(
    fields: [courseId],
    references: [id]
  )

  @@unique([studentId, courseId])
}
```

Use an explicit junction model when the relationship has its own
information, such as:

-   Role
-   Joined date
-   Enrollment date
-   Membership status
-   Permissions
-   Progress

For example, `ConversationMember` is a junction model because membership
has attributes such as `role`, `joinedAt`, and `leftAt`.

------------------------------------------------------------------------

## 5. How to Write a Foreign Key

A **foreign key (FK)** is a column, or group of columns, in one table
that references a candidate key (normally a primary key or unique key)
in another table.

It connects records and helps enforce referential integrity.

### 5.1 Parent and child tables

Suppose a user creates posts.

**Parent table: User**

  id (PK)   name
  --------- --------
  1         Gaurav
  2         Rahul

**Child table: Post**

  id (PK)   title              userId (FK)
  --------- ------------------ -------------
  101       Learning Backend   1
  102       Learning AI        1
  103       Learning React     2

`Post.userId` references `User.id`.

``` text
User (parent)              Post (child)
-------------              ------------
id (PK)       1 -------- N id
name                       title
                           userId (FK)
```

### 5.2 Foreign key in SQL

Create the parent table first:

``` sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Then create the child table:

``` sql
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    user_id INTEGER NOT NULL,

    CONSTRAINT fk_posts_user
      FOREIGN KEY (user_id)
      REFERENCES users(id)
);
```

Understand this statement:

``` sql
FOREIGN KEY (user_id)
REFERENCES users(id)
```

-   `user_id`: column in the current (child) table.
-   `users`: parent table.
-   `id`: referenced column in the parent table.
-   `CONSTRAINT fk_posts_user`: a readable name for the constraint.

The referenced column must be a primary key or a unique key.

### 5.3 Foreign key in Prisma

``` prisma
model User {
  id    Int    @id @default(autoincrement())
  name  String

  posts Post[]
}

model Post {
  id     Int    @id @default(autoincrement())
  title  String
  userId Int

  user User @relation(
    fields: [userId],
    references: [id]
  )
}
```

The two important parts are:

**1. Scalar field --- the actual foreign-key column**

``` prisma
userId Int
```

**2. Relation field --- tells Prisma how the models are connected**

``` prisma
user User @relation(
  fields: [userId],
  references: [id]
)
```

Read it as:

-   `user`: relation field name.
-   `User`: referenced Prisma model.
-   `fields: [userId]`: foreign-key field in this model.
-   `references: [id]`: field being referenced in the parent model.

The opposite relation is:

``` prisma
posts Post[]
```

It lets Prisma navigate from a user to that user's posts. It does not
create another foreign-key column.

### 5.4 How to decide where the foreign key goes

For a one-to-many relationship, put the foreign key on the many side.

Ask: "Which record belongs to which parent?"

-   A post belongs to a user → `Post.userId`.
-   An order belongs to a user → `Order.userId`.
-   A message belongs to a conversation → `Message.conversationId`.
-   A job belongs to a company → `Job.companyId`.

For many-to-many, create a junction model with a foreign key to each
related model.

### 5.5 Important foreign-key rules

-   The foreign key and referenced column must have compatible data
    types.
-   The referenced column must be primary key or unique.
-   A required foreign key cannot be null.
-   A nullable foreign key can be null.
-   A foreign key prevents references to a parent record that does not
    exist.
-   A foreign key does not automatically make the column unique.
-   A foreign key does not automatically create the business rule that a
    relationship is one-to-one; add a unique constraint for that.
-   Consider indexes on foreign-key columns used frequently in joins and
    filters. PostgreSQL does not automatically create an index on the
    referencing column just because it is a foreign key.

------------------------------------------------------------------------

## 6. Foreign Keys in Prisma

### 6.1 Required relationship

Every post must belong to a user:

``` prisma
model User {
  id    String @id @default(uuid())
  posts Post[]
}

model Post {
  id     String @id @default(uuid())
  userId String

  user User @relation(
    fields: [userId],
    references: [id]
  )
}
```

`userId String` and `user User` are required.

### 6.2 Optional relationship

A post may exist without an associated user:

``` prisma
model User {
  id    String @id @default(uuid())
  posts Post[]
}

model Post {
  id     String  @id @default(uuid())
  userId String?

  user User? @relation(
    fields: [userId],
    references: [id]
  )
}
```

The `?` makes the foreign key nullable and the relation optional.

  Prisma declaration   Meaning
  -------------------- ---------------------------------------------------
  `userId String`      Required scalar foreign key
  `userId String?`     Nullable scalar foreign key
  `user User`          Required relation
  `user User?`         Optional relation
  `posts Post[]`       A list of related records; not a scalar FK column

The scalar field and relation field should have compatible optionality.

### 6.3 Matching UUID types

If the parent ID is PostgreSQL UUID, use a compatible UUID field for the
foreign key:

``` prisma
model User {
  id    String @id @default(uuid()) @db.Uuid
  posts Post[]
}

model Post {
  id     String @id @default(uuid()) @db.Uuid
  userId String @db.Uuid

  user User @relation(
    fields: [userId],
    references: [id]
  )
}
```

Do not accidentally use an integer foreign key to reference a UUID
primary key.

### 6.4 Composite foreign keys

Sometimes a relationship references a composite primary or unique key.
Prisma supports multiple fields in `fields` and `references`, provided
the referenced combination is unique.

Conceptually:

``` prisma
model Parent {
  tenantId String
  code     String
  children Child[]

  @@unique([tenantId, code])
}

model Child {
  id       String @id @default(uuid())
  tenantId String
  parentCode String

  parent Parent @relation(
    fields: [tenantId, parentCode],
    references: [tenantId, code]
  )
}
```

Use this only when the data model genuinely needs a composite key
relationship.

------------------------------------------------------------------------

## 7. Optional vs Required Relationships

Nullability should follow the business rule.

Example:

  ------------------------------------------------------------------------
  Field                            Usually required? Reason
  --------------------- ---------------------------- ---------------------
  User email                                     Yes Needed to
                                                     identify/contact
                                                     account

  Password hash                              Depends Required for
                                                     password-based
                                                     authentication; not
                                                     necessarily for
                                                     OAuth-only accounts

  Profile picture                                 No User may not upload
                                                     one

  Last seen                                       No May not have been
                                                     recorded

  Group description                               No Group can exist
                                                     without description

  Message sender                                 Yes A normal user message
                                                     needs an author

  Message media URL                          Depends Text messages do not
                                                     need media; media
                                                     messages do
  ------------------------------------------------------------------------

Do not make every field optional to avoid validation errors. Decide from
the business requirements.

------------------------------------------------------------------------

## 8. Many-to-Many and Junction Tables

A junction table stores the association between two entities.

Example: a user can join many conversations, and a conversation can have
many users.

``` prisma
model User {
  id            String              @id @default(uuid()) @db.Uuid
  memberships   ConversationMember[]
}

model Conversation {
  id       String              @id @default(uuid()) @db.Uuid
  members  ConversationMember[]
}

model ConversationMember {
  id             String @id @default(uuid()) @db.Uuid
  userId         String @db.Uuid
  conversationId String @db.Uuid

  user User @relation(
    fields: [userId],
    references: [id]
  )

  conversation Conversation @relation(
    fields: [conversationId],
    references: [id]
  )

  joinedAt DateTime @default(now())
  role     String

  @@unique([conversationId, userId])
}
```

Why use `@@unique([conversationId, userId])`?

It prevents the same user from being added to the same conversation more
than once.

This is a business rule enforced by the database.

------------------------------------------------------------------------

## 9. When Should a Field Become a Separate Table?

There is no single rule that says every address, phone number, or
setting must be a separate table. Use requirements.

### Case A: One address only

If the application only needs one simple address and does not need to
query or manage addresses independently, address fields may live on
`User`.

``` prisma
model User {
  id      String @id @default(uuid())
  name    String
  address String?
}
```

### Case B: Multiple addresses

If a user can save multiple addresses, create an `Address` model:

``` prisma
model User {
  id        String    @id @default(uuid())
  name      String
  addresses Address[]
}

model Address {
  id      String @id @default(uuid())
  city    String
  state   String
  userId  String

  user User @relation(
    fields: [userId],
    references: [id]
  )
}
```

Consider a separate model when the information:

-   Can have multiple records.
-   Has its own identity or lifecycle.
-   Has relationships of its own.
-   Needs independent permissions or business rules.
-   Is queried, updated, or retained independently.

Avoid creating tables without a real requirement.

------------------------------------------------------------------------

## 10. Important Schema Constraints

Constraints are rules enforced by the database.

### 10.1 Primary key

Every row needs a way to be uniquely identified.

``` prisma
id String @id @default(uuid()) @db.Uuid
```

-   `@id`: primary key.
-   `@default(uuid())`: generates a UUID.
-   `@db.Uuid`: uses PostgreSQL's UUID column type.

UUIDs are useful for distributed ID generation and less predictable
identifiers, but they are not a replacement for authorization checks.

### 10.2 Unique constraint

One column:

``` prisma
email String @unique
```

Prevents duplicate email values.

Multiple columns:

``` prisma
@@unique([conversationId, userId])
```

Prevents duplicate combinations.

  Prisma syntax        Meaning
  -------------------- ------------------------------
  `@unique`            Unique value in one field
  `@@unique([a, b])`   Unique combination of fields

### 10.3 Nullability

``` prisma
name String
profilePictureUrl String?
```

-   `String`: required.
-   `String?`: nullable.

### 10.4 Defaults

``` prisma
createdAt DateTime @default(now())
```

A default supplies a value when the insert does not provide one.

### 10.5 Enums

Use an enum when the set of valid values is controlled and relatively
stable.

``` prisma
enum OrderStatus {
  PENDING
  CONFIRMED
  SHIPPED
  DELIVERED
  CANCELLED
}

model Order {
  id     String      @id @default(uuid())
  status OrderStatus @default(PENDING)
}
```

Enums help prevent arbitrary status strings. If statuses need frequent
dynamic configuration, a lookup table may be more suitable.

------------------------------------------------------------------------

## 11. Indexes and Query Patterns

An index helps the database find rows more efficiently. Indexes take
storage and add work to inserts, updates, and deletes, so do not add
them randomly.

Suppose the application often runs:

``` sql
SELECT *
FROM "Message"
WHERE "conversationId" = '...'
ORDER BY "createdAt" DESC
LIMIT 50;
```

A potentially useful Prisma index is:

``` prisma
@@index([conversationId, createdAt])
```

The order of fields in a composite index matters. Design it around the
filters and sort patterns the application actually uses.

Ask:

-   Which columns appear frequently in `WHERE` clauses?
-   Which columns are used for joins?
-   Which columns are used for sorting?
-   Does the query filter by one field and then sort by another?
-   Does an existing unique constraint already provide a useful index?

For a chat application, fetching the latest messages in one conversation
is a common query, so `(conversationId, createdAt)` is a reasonable
index to evaluate.

------------------------------------------------------------------------

## 12. Delete Behaviour

When a parent record is deleted, decide what should happen to dependent
records.

Prisma relation example:

``` prisma
user User @relation(
  fields: [userId],
  references: [id],
  onDelete: Cascade
)
```

Common actions:

  -----------------------------------------------------------------------
  Action                              Behaviour
  ----------------------------------- -----------------------------------
  `Cascade`                           Delete dependent rows when the
                                      referenced parent is deleted

  `SetNull`                           Set the nullable foreign key to
                                      `NULL`

  `Restrict`                          Prevent deletion while dependent
                                      rows exist

  `NoAction`                          Leave enforcement to database
                                      constraint behaviour; details
                                      depend on database and timing
  -----------------------------------------------------------------------

Examples:

-   Deleting a temporary parent record may justify cascading to its
    dependent records.
-   A nullable author reference may use `SetNull` if the content must
    remain.
-   Financial or audit records often need retention, so cascading
    deletion may be inappropriate.

**Important:** Never use `Cascade` everywhere. Think about legal
retention, audit requirements, ownership, and the business meaning of
deletion.

------------------------------------------------------------------------

## 13. Enums, Defaults, and Timestamps

### Enums

Use for controlled states:

``` prisma
enum MessageType {
  TEXT
  IMAGE
  VIDEO
  FILE
}
```

### Defaults

``` prisma
type MessageType @default(TEXT)
```

### Timestamps

``` prisma
createdAt DateTime @default(now())
updatedAt DateTime @updatedAt
```

-   `@default(now())` sets the creation time when a record is inserted.
-   `@updatedAt` is maintained by Prisma Client when it updates the
    record.

If records can be modified outside Prisma, consider whether
database-level timestamp logic is also needed.

------------------------------------------------------------------------

## 14. Worked Example: WhatsApp-Like Chat Application

The goal is to support both direct and group chats with a common
conversation model.

### 14.1 Identify features

-   Users.
-   Direct conversations.
-   Group conversations.
-   Conversation membership.
-   Messages.
-   Per-recipient delivery/read receipts.

### 14.2 Identify models

1.  `User`
2.  `Conversation`
3.  `ConversationMember`
4.  `Message`
5.  `MessageReceipt`

### 14.3 Relationships

``` text
User 1 -------- N ConversationMember N -------- 1 Conversation

User 1 -------- N Message (sent messages)

Conversation 1 -------- N Message

Message 1 -------- N MessageReceipt

User 1 -------- N MessageReceipt
```

`ConversationMember` connects users and conversations (many-to-many).

`MessageReceipt` connects messages to users and stores each recipient's
status.

### 14.4 Example Prisma schema

This is an educational starting point. Validate the exact generator and
datasource configuration against the Prisma version used by your
project.

``` prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum ConversationType {
  DIRECT
  GROUP
}

enum MemberRole {
  ADMIN
  MEMBER
}

enum MessageType {
  TEXT
  IMAGE
  VIDEO
  FILE
}

enum ReceiptStatus {
  SENT
  DELIVERED
  READ
}

model User {
  id                String   @id @default(uuid()) @db.Uuid
  name              String
  email             String   @unique
  passwordHash      String
  profilePictureUrl String?
  lastSeenAt        DateTime?

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  memberships          ConversationMember[]
  sentMessages         Message[]             @relation("MessageSender")
  receipts             MessageReceipt[]
  createdConversations Conversation[]        @relation("ConversationCreator")

  @@index([name])
}

model Conversation {
  id          String           @id @default(uuid()) @db.Uuid
  type        ConversationType
  name        String?
  description String?
  avatarUrl   String?

  // Deterministic key for a direct conversation, if used by application logic.
  directKey String? @unique

  createdById String? @db.Uuid

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  createdBy User? @relation(
    "ConversationCreator",
    fields: [createdById],
    references: [id],
    onDelete: SetNull
  )

  members  ConversationMember[]
  messages Message[]

  @@index([type])
}

model ConversationMember {
  id             String   @id @default(uuid()) @db.Uuid
  userId         String   @db.Uuid
  conversationId String   @db.Uuid

  role     MemberRole @default(MEMBER)
  joinedAt DateTime   @default(now())
  leftAt   DateTime?

  user User @relation(
    fields: [userId],
    references: [id],
    onDelete: Cascade
  )

  conversation Conversation @relation(
    fields: [conversationId],
    references: [id],
    onDelete: Cascade
  )

  @@unique([conversationId, userId])
  @@index([userId])
}

model Message {
  id             String      @id @default(uuid()) @db.Uuid
  conversationId String      @db.Uuid
  senderId       String      @db.Uuid

  content  String?
  type     MessageType @default(TEXT)
  mediaUrl String?

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  conversation Conversation @relation(
    fields: [conversationId],
    references: [id],
    onDelete: Cascade
  )

  sender User @relation(
    "MessageSender",
    fields: [senderId],
    references: [id],
    onDelete: Restrict
  )

  receipts MessageReceipt[]

  @@index([conversationId, createdAt])
  @@index([senderId])
}

model MessageReceipt {
  id        String        @id @default(uuid()) @db.Uuid
  messageId String        @db.Uuid
  userId    String        @db.Uuid

  status      ReceiptStatus @default(SENT)
  deliveredAt DateTime?
  readAt      DateTime?

  message Message @relation(
    fields: [messageId],
    references: [id],
    onDelete: Cascade
  )

  user User @relation(
    fields: [userId],
    references: [id],
    onDelete: Cascade
  )

  @@unique([messageId, userId])
  @@index([userId, status])
}
```

### 14.5 Why each model exists

  -----------------------------------------------------------------------
  Model                               Responsibility
  ----------------------------------- -----------------------------------
  User                                Stores account information

  Conversation                        Represents a direct or group chat

  ConversationMember                  Connects users to conversations and
                                      stores membership details

  Message                             Stores messages and their
                                      sender/conversation references

  MessageReceipt                      Stores delivery/read state for each
                                      recipient
  -----------------------------------------------------------------------

### 14.6 Example workflow

Gaurav sends Rahul a message:

**Step 1 --- Users exist**

Gaurav and Rahul already have records in `User`.

**Step 2 --- Conversation exists**

``` text
Conversation
id: 101
type: DIRECT
```

**Step 3 --- Add members**

``` text
ConversationMember
conversationId | userId
101             | Gaurav
101             | Rahul
```

**Step 4 --- Save message**

``` text
Message
id: 501
conversationId: 101
senderId: Gaurav
content: Hello Rahul
```

**Step 5 --- Track Rahul's receipt**

``` text
MessageReceipt
messageId: 501
userId: Rahul
status: SENT
```

Later, the status can transition to `DELIVERED` and then `READ`.

### 14.7 Why use `directKey`?

A direct conversation key can be generated from the two user IDs in a
deterministic order:

``` javascript
const directKey = [userAId, userBId].sort().join("_");
```

The unique constraint helps prevent duplicate direct conversations for
the same pair, assuming the application consistently generates the key
and handles concurrent creation safely.

A unique key alone does not enforce that a conversation has exactly two
members. That rule needs application-level validation or additional
database design.

### 14.8 Why not store `isOnline` in PostgreSQL?

Online presence changes frequently and is often temporary. A real-time
presence system may use Redis or another fast ephemeral store instead of
repeatedly writing every status change to the main relational database.

This is an architectural choice, not a universal rule.

### 14.9 Important design caveats

This starter schema is not the whole WhatsApp data model:

-   Enforce that a message sender is a member of the conversation. A
    normal foreign key to `User` alone does not guarantee membership in
    that conversation.
-   Decide whether removed members retain access to old messages.
-   Decide how group membership history should work.
-   For very large chats, consider receipt storage and aggregation
    costs.
-   Consider soft deletion or retention policies before cascading
    deletion of messages.
-   Handle concurrent direct-conversation creation safely.

------------------------------------------------------------------------

## 15. A Repeatable Schema Design Workflow

Use this sequence for every new project:

``` text
1. REQUIREMENTS
       |
2. IDENTIFY FEATURES
       |
3. IDENTIFY ENTITIES
       |
4. IDENTIFY ATTRIBUTES
       |
5. IDENTIFY RELATIONSHIPS
       |
6. DEFINE CARDINALITY (1:1 / 1:N / M:N)
       |
7. PLACE FOREIGN KEYS
       |
8. DEFINE NULLABILITY
       |
9. ADD PRIMARY AND UNIQUE CONSTRAINTS
       |
10. PLAN INDEXES FROM QUERY PATTERNS
       |
11. DECIDE DELETE BEHAVIOUR
       |
12. WRITE PRISMA MODELS
       |
13. CREATE AND REVIEW MIGRATIONS
       |
14. TEST THE RELATIONSHIPS AND BUSINESS RULES
```

Before writing code, answer:

  Question                                 Design decision
  ---------------------------------------- --------------------
  What information must be stored?         Entities
  What does each entity contain?           Attributes
  How are entities connected?              Relationships
  How many records can be related?         Cardinality
  What identifies each row?                Primary key
  Which record references another?         Foreign key
  Can duplicate values exist?              Unique constraints
  Which fields can be missing?             Nullability
  Which queries happen frequently?         Indexes
  What happens when a record is deleted?   Delete strategy

------------------------------------------------------------------------

## 16. Schema Design Checklist

Use this checklist before considering a schema ready.

### Requirements and entities

-   [ ] I understand the main features and workflows.
-   [ ] I identified the core entities.
-   [ ] I separated entities from ordinary attributes.
-   [ ] Every model has a clear responsibility.

### Relationships

-   [ ] I identified every 1:1, 1:N, and M:N relationship.
-   [ ] I placed 1:N foreign keys on the many side.
-   [ ] I used junction models for M:N relationships where appropriate.
-   [ ] I added unique constraints to enforce one-to-one relationships.
-   [ ] I checked whether optional relations are genuinely optional.

### Data integrity

-   [ ] Every main model has a primary key.
-   [ ] Foreign-key types match referenced key types.
-   [ ] Required fields are not nullable.
-   [ ] Unique constraints represent real business rules.
-   [ ] Duplicate relationship rows are prevented where necessary.
-   [ ] Delete behaviour is intentional.

### Performance

-   [ ] I know the important queries the application will run.
-   [ ] I considered indexes for frequent filters, joins, and sorting.
-   [ ] I avoided unnecessary indexes.
-   [ ] I considered pagination for large collections.

### Validation and evolution

-   [ ] I tested creating related records.
-   [ ] I tested invalid foreign-key references.
-   [ ] I tested duplicate records.
-   [ ] I reviewed the generated migration SQL.
-   [ ] I considered how future features affect the model.

------------------------------------------------------------------------

## 17. Practice Exercises

Do not only read schemas. Practice designing them from requirements.

For each exercise:

1.  List entities.
2.  List attributes.
3.  Draw relationships.
4.  Mark cardinality.
5.  Decide where foreign keys belong.
6.  Identify unique constraints.
7.  Identify likely indexes.
8.  Only then write Prisma models.

### Exercise 1 --- Blog application

Requirements:

1.  Users can register.
2.  Users can create multiple posts.
3.  A post can have multiple comments.
4.  Users can comment on posts.
5.  A post can belong to multiple categories.
6.  Users can like posts.
7.  A user cannot like the same post twice.

Questions:

-   What are the entities?
-   What are the 1:N relationships?
-   Which relationships are M:N?
-   What should the junction models be?
-   Which fields should be unique?

### Exercise 2 --- E-commerce application

Requirements:

-   Users can save multiple addresses.
-   Users can place multiple orders.
-   An order contains multiple products.
-   A product can appear in many orders.
-   Each order has payment information.

Think about `User`, `Address`, `Order`, `OrderItem`, `Product`, and
`Payment`.

### Exercise 3 --- Job portal

Requirements:

-   Users can create profiles.
-   Companies can publish jobs.
-   Users can apply to many jobs.
-   A job can receive applications from many users.
-   An application has a status and application date.

Think about `User`, `Company`, `Job`, and `Application`.

### Exercise 4 --- Distributed job queue

Requirements:

-   Users can create queues.
-   Queues contain jobs.
-   Jobs can be attempted multiple times.
-   Workers process jobs.
-   Each attempt stores start time, end time, and result.

Think about `Queue`, `Job`, `Worker`, and `JobAttempt`.

------------------------------------------------------------------------

## 18. Common Mistakes

1.  **Starting with Prisma syntax:** Understand requirements and
    relationships first.
2.  **Putting a foreign key on the wrong side:** For 1:N, it normally
    belongs on the many side.
3.  **Forgetting the junction table:** Use one for a relational M:N
    design, especially when the relationship has attributes.
4.  **Confusing relation fields with foreign keys:** In Prisma,
    `user User` is a relation field; `userId String` is the scalar FK
    field.
5.  **Forgetting `@unique` in 1:1:** Without uniqueness, multiple child
    records may reference the same parent.
6.  **Making every field optional:** Nullability should represent real
    business rules.
7.  **Adding indexes everywhere:** Indexes have storage and write costs.
8.  **Using cascade everywhere:** Deletion can destroy data that must be
    retained.
9.  **Ignoring actual queries:** Design indexes and access patterns
    around expected application queries.
10. **Assuming a foreign key enforces every business rule:** A foreign
    key checks that a referenced row exists; it does not enforce all
    domain rules.

------------------------------------------------------------------------

## 19. Useful Prisma Commands

After writing or updating your schema:

``` bash
# Validate the Prisma schema
npx prisma validate

# Create and apply a development migration
npx prisma migrate dev --name init

# Generate Prisma Client (if required by your Prisma setup)
npx prisma generate

# Open the database browser
npx prisma studio
```

For later schema changes, use a meaningful migration name:

``` bash
npx prisma migrate dev --name add_post_categories
```

Use migrations to track schema changes. Avoid treating `db push` as a
replacement for a migration history in a production workflow.

**Version note:** Prisma's generator and datasource configuration can
differ between Prisma versions. Follow the configuration required by the
version installed in your project.

------------------------------------------------------------------------

## 20. Quick Revision Sheet

### Relationship rules

  -----------------------------------------------------------------------
  Relationship            Where does the FK go?   Extra rule
  ----------------------- ----------------------- -----------------------
  1:1                     On either side,         FK must be unique
                          commonly the dependent  
                          side                    

  1:N                     On the many side        FK is normally not
                                                  unique

  M:N                     In a junction table     Usually unique pair of
                                                  FKs
  -----------------------------------------------------------------------

### Prisma syntax

``` prisma
// Primary key
id String @id @default(uuid())

// Required foreign-key scalar
userId String

// Nullable foreign-key scalar
userId String?

// Relation field
user User @relation(fields: [userId], references: [id])

// Opposite one-to-many relation
posts Post[]

// Single-column uniqueness
email String @unique

// Composite uniqueness
@@unique([userId, postId])

// Index
@@index([userId, createdAt])

// Created timestamp
createdAt DateTime @default(now())

// Updated timestamp
updatedAt DateTime @updatedAt
```

### The most important formula

**Requirements → Entities → Attributes → Relationships → Cardinality →
Foreign Keys → Constraints → Indexes → Prisma Schema → Migrations →
Tests**

If you remember and practice this process, you will become much more
confident designing schemas for future backend projects.

------------------------------------------------------------------------

## Final Advice

Do not memorize complete schemas from tutorials. Take a feature
description and design the tables yourself.

When you get stuck, ask these questions in order:

1.  What data am I storing?
2.  What are the entities?
3.  How are they related?
4.  What is the cardinality?
5.  Which table should hold the foreign key?
6.  What rules must the database enforce?

That thinking process is the real database-design skill.
