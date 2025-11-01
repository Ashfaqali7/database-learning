## 🔗 Entity Relationships in Depth

Today we dive **deep** into TypeORM relationships. Understanding these decorators is crucial for building efficient, scalable applications. We'll explore eager vs lazy loading, bidirectional relationships, and advanced mapping techniques.

---

## 🧮 Relationship Types Recap

### One-to-One (1:1)
- **Use Case:** User has one Profile
- **Direction:** Bidirectional by default

```ts
@Entity()
export class User {
  @OneToOne(() => Profile, profile => profile.user)
  profile: Profile;
}

@Entity()
export class Profile {
  @OneToOne(() => User, user => user.profile)
  @JoinColumn()
  user: User;
}
```

### One-to-Many / Many-to-One (1:N / N:1)
- **Use Case:** User has many Posts
- **Direction:** Always bidirectional

```ts
@Entity()
export class User {
  @OneToMany(() => Post, post => post.user)
  posts: Post[];
}

@Entity()
export class Post {
  @ManyToOne(() => User, user => user.posts)
  user: User;
}
```

### Many-to-Many (M:N)
- **Use Case:** Students enroll in Courses
- **Requires:** Junction table

```ts
@Entity()
export class Student {
  @ManyToMany(() => Course)
  @JoinTable()
  courses: Course[];
}

@Entity()
export class Course {
  @ManyToMany(() => Student)
  students: Student[];
}
```

---

## ⚡ Eager vs Lazy Loading

### Eager Loading
**Loads relationships immediately** with the main entity.

```ts
@Entity()
export class User {
  @OneToMany(() => Post, post => post.user, { eager: true })
  posts: Post[];
}

// Always loads posts when querying users
const users = await userRepo.find(); // Includes posts
```

**Pros:** ✅ Single query, no N+1 problem
**Cons:** ❌ Always loads related data, potentially slow

### Lazy Loading
**Loads relationships only when accessed.**

```ts
@Entity()
export class User {
  @OneToMany(() => Post, post => post.user)
  posts: Promise<Post[]>;
}

// Load posts only when needed
const user = await userRepo.findOneBy({ id: 1 });
const posts = await user.posts; // Separate query
```

**Pros:** ✅ Load only when needed, faster initial queries
**Cons:** ❌ Can cause N+1 queries if not careful

---

## 🔄 Bidirectional vs Unidirectional Relationships

### Bidirectional
**Both entities reference each other.**

```ts
// User -> Posts (bidirectional)
@OneToMany(() => Post, post => post.user)
posts: Post[];

// Post -> User (bidirectional)
@ManyToOne(() => User, user => user.posts)
user: User;
```

**Benefits:** Navigate in both directions, TypeORM manages consistency.

### Unidirectional
**Only one entity references the other.**

```ts
// User -> Posts (unidirectional)
@OneToMany(() => Post, post => post.userId)
posts: Post[];

// Post has no reference back to User
@Entity()
export class Post {
  @Column()
  userId: number; // Just the foreign key
}
```

**Benefits:** Simpler, fewer decorators.

---

## 🧱 Advanced Relationship Mapping

### Custom Join Columns

```ts
@ManyToOne(() => User, user => user.posts)
@JoinColumn({ name: 'author_id' }) // Custom column name
author: User;
```

### Multiple Relationships to Same Entity

```ts
@Entity()
export class Order {
  @ManyToOne(() => User)
  @JoinColumn({ name: 'customer_id' })
  customer: User;

  @ManyToOne(() => User)
  @JoinColumn({ name: 'sales_rep_id' })
  salesRep: User;
}
```

### Self-Referencing Relationships

```ts
@Entity()
export class Employee {
  @ManyToOne(() => Employee, employee => employee.subordinates)
  manager: Employee;

  @OneToMany(() => Employee, employee => employee.manager)
  subordinates: Employee[];
}
```

---

## 🔍 Querying with Relations

### Loading Relations Explicitly

```ts
// Load specific relations
const user = await userRepo.findOne({
  where: { id: 1 },
  relations: ['posts', 'posts.comments']
});
```

### Using QueryBuilder for Complex Joins

```ts
const usersWithStats = await userRepo
  .createQueryBuilder('user')
  .leftJoin('user.posts', 'post')
  .leftJoin('user.comments', 'comment')
  .select([
    'user.id',
    'user.name',
    'COUNT(DISTINCT post.id) as postCount',
    'COUNT(DISTINCT comment.id) as commentCount'
  ])
  .groupBy('user.id')
  .getRawMany();
```

### Conditional Relations

```ts
// Load only active posts
const user = await userRepo.findOne({
  where: { id: 1 },
  relations: {
    posts: {
      where: { status: 'published' }
    }
  }
});
```

---

## ⚠️ Common Mistakes & Solutions

### ❌ Mistake 1: N+1 Query Problem

```ts
// Bad: N+1 queries
const users = await userRepo.find(); // 1 query
for (const user of users) {
  console.log(user.posts.length); // N queries!
}

// Good: Eager load
const users = await userRepo.find({ relations: ['posts'] }); // 1 query
```

### ❌ Mistake 2: Missing @JoinColumn in 1:1

```ts
// Wrong: No @JoinColumn
@OneToOne(() => Profile)
profile: Profile;

// Right: Specify join column
@OneToOne(() => Profile)
@JoinColumn()
profile: Profile;
```

### ❌ Mistake 3: Incorrect Cascade Options

```ts
// Wrong: Cascade everything
@OneToMany(() => Post, post => post.user, { cascade: true })

// Right: Selective cascade
@OneToMany(() => Post, post => post.user, { cascade: ['insert', 'update'] })
```

---

## 🔄 Cascade Operations

### Available Cascade Options

```ts
@OneToMany(() => Post, post => post.user, {
  cascade: ['insert', 'update', 'remove', 'soft-remove', 'recover']
})
posts: Post[];
```

### Real Example

```ts
const user = await userRepo.save({
  name: 'Ali',
  posts: [
    { title: 'Post 1', content: 'Content 1' },
    { title: 'Post 2', content: 'Content 2' }
  ]
});
// Saves user AND posts in one operation
```

---

## 🧪 Testing Relationships

### Setup Test Entities

```ts
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @OneToMany(() => Post, post => post.user, { cascade: true })
  posts: Post[];

  @OneToOne(() => Profile, profile => profile.user, { cascade: true })
  profile: Profile;
}

@Entity()
export class Post {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  title: string;

  @ManyToOne(() => User, user => user.posts)
  user: User;
}

@Entity()
export class Profile {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  bio: string;

  @OneToOne(() => User, user => user.profile)
  @JoinColumn()
  user: User;
}
```

### Test Cascade Save

```ts
const user = await userRepo.save({
  name: 'Ali',
  profile: { bio: 'Developer' },
  posts: [
    { title: 'First Post', content: 'Hello World' }
  ]
});
```

### Test Queries

```ts
// Load with relations
const userWithRelations = await userRepo.findOne({
  where: { id: 1 },
  relations: ['posts', 'profile']
});

// Query with joins
const result = await userRepo
  .createQueryBuilder('user')
  .leftJoinAndSelect('user.posts', 'post')
  .leftJoinAndSelect('user.profile', 'profile')
  .where('user.id = :id', { id: 1 })
  .getOne();
```

---

## 🚀 Performance Optimization

### Selective Loading

```ts
// Load only what you need
const users = await userRepo.find({
  select: ['id', 'name'], // Don't load other columns
  relations: ['posts'],
  where: { status: 'active' }
});
```

### Relation Loading Strategy

```ts
// Use query builder for complex loading
const users = await userRepo
  .createQueryBuilder('user')
  .leftJoinAndSelect('user.posts', 'post', 'post.status = :status', { status: 'published' })
  .getMany();
```

### Indexing Foreign Keys

```sql
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_profiles_user_id ON profiles(user_id);
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Eager Loading | Load relations immediately | `{ eager: true }` |
| Lazy Loading | Load relations on access | `Promise<Relation[]>` |
| Cascade | Auto-save related entities | `{ cascade: true }` |
| @JoinColumn | Specify FK column | `@JoinColumn({ name: 'custom_id' })` |
| Bidirectional | Both entities reference each other | User ↔ Posts |
| Unidirectional | One-way reference | User → Posts |

---

## 🔄 Circular Dependencies

**Problem:** Entity A references B, B references A.

**Solution:** Use forwardRef()

```ts
import { forwardRef } from '@nestjs/common';

@Entity()
export class User {
  @OneToMany(() => forwardRef(() => Post), post => post.user)
  posts: Post[];
}

@Entity()
export class Post {
  @ManyToOne(() => forwardRef(() => User), user => user.posts)
  user: User;
}
```

---

## 🧾 Summary

| Relationship | Decorator | Join Column | Cascade Support |
|--------------|-----------|-------------|-----------------|
| 1:1 | `@OneToOne` | `@JoinColumn` | Yes |
| 1:N | `@OneToMany` | Auto | Yes |
| N:1 | `@ManyToOne` | Auto | No |
| M:N | `@ManyToMany` | `@JoinTable` | Yes |

---

## 🧩 Quick Interview Question

> **Q:** What's the difference between eager and lazy loading?
> **A:** Eager loads relations immediately (single query), lazy loads only when accessed (multiple queries but on-demand).
