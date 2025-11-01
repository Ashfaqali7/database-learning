## 🏗️ Mini Project: Data Integrity System

Welcome to your first **mini-project**! You'll build a complete **Social Media Platform** schema that demonstrates everything we've learned about database design, relationships, and constraints.

This project will test your understanding of:
- Entity relationships
- Database constraints
- Normalization
- TypeORM implementation
- Data integrity

---

## 🎯 Project Requirements

Build a **Social Media Platform** with the following features:

### Core Entities
- **Users** (with profiles)
- **Posts** (text, images, videos)
- **Comments** on posts
- **Likes** on posts and comments
- **Follows** between users
- **Hashtags** for posts

### Business Rules
- Users can create posts
- Users can comment on posts
- Users can like posts and comments
- Users can follow other users
- Posts can have multiple hashtags
- Everything must maintain referential integrity

---

## 📊 ER Diagram Design

### Entities & Relationships

```
User (1) ──── (N) Post
  │              │
  │              │
  ├─── Follows ──┼─── (N) Comment
  │              │         │
  └─── (N) Like ─┼─── (N) Hashtag
                 │
                 └─── (N) PostLike
```

### Detailed Schema

```
Users
├── id (PK)
├── username (UNIQUE)
├── email (UNIQUE)
├── password_hash
├── full_name
├── bio
├── profile_picture_url
├── created_at
└── updated_at

Posts
├── id (PK)
├── user_id (FK → Users)
├── content (TEXT)
├── image_url
├── video_url
├── created_at
└── updated_at

Comments
├── id (PK)
├── user_id (FK → Users)
├── post_id (FK → Posts)
├── content (TEXT)
├── created_at
└── updated_at

Likes
├── id (PK)
├── user_id (FK → Users)
├── post_id (FK → Posts, NULLABLE)
├── comment_id (FK → Comments, NULLABLE)
├── created_at
└── UNIQUE(user_id, post_id, comment_id)

Follows
├── follower_id (FK → Users)
├── following_id (FK → Users)
├── created_at
└── PRIMARY KEY(follower_id, following_id)

Hashtags
├── id (PK)
├── name (UNIQUE)
└── created_at

PostHashtags
├── post_id (FK → Posts)
├── hashtag_id (FK → Hashtags)
└── PRIMARY KEY(post_id, hashtag_id)
```

---

## 🧱 TypeORM Implementation

### 1. User Entity

```ts
@Entity('users')
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ unique: true, length: 50 })
  username: string;

  @Column({ unique: true, length: 150 })
  email: string;

  @Column()
  passwordHash: string;

  @Column({ length: 100 })
  fullName: string;

  @Column({ type: 'text', nullable: true })
  bio: string;

  @Column({ nullable: true })
  profilePictureUrl: string;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP', onUpdate: 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  // Relationships
  @OneToMany(() => Post, post => post.user)
  posts: Post[];

  @OneToMany(() => Comment, comment => comment.user)
  comments: Comment[];

  @OneToMany(() => Like, like => like.user)
  likes: Like[];

  @ManyToMany(() => User)
  @JoinTable({
    name: 'follows',
    joinColumn: { name: 'follower_id' },
    inverseJoinColumn: { name: 'following_id' }
  })
  following: User[];

  @ManyToMany(() => User)
  followers: User[];
}
```

### 2. Post Entity

```ts
@Entity('posts')
export class Post {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  userId: number;

  @Column('text')
  content: string;

  @Column({ nullable: true })
  imageUrl: string;

  @Column({ nullable: true })
  videoUrl: string;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP', onUpdate: 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  // Relationships
  @ManyToOne(() => User, user => user.posts)
  @JoinColumn({ name: 'userId' })
  user: User;

  @OneToMany(() => Comment, comment => comment.post)
  comments: Comment[];

  @OneToMany(() => Like, like => like.post)
  likes: Like[];

  @ManyToMany(() => Hashtag)
  @JoinTable({
    name: 'post_hashtags',
    joinColumn: { name: 'post_id' },
    inverseJoinColumn: { name: 'hashtag_id' }
  })
  hashtags: Hashtag[];
}
```

### 3. Comment Entity

```ts
@Entity('comments')
export class Comment {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  userId: number;

  @Column()
  postId: number;

  @Column('text')
  content: string;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  // Relationships
  @ManyToOne(() => User, user => user.comments)
  @JoinColumn({ name: 'userId' })
  user: User;

  @ManyToOne(() => Post, post => post.comments)
  @JoinColumn({ name: 'postId' })
  post: Post;

  @OneToMany(() => Like, like => like.comment)
  likes: Like[];
}
```

### 4. Like Entity

```ts
@Entity('likes')
export class Like {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  userId: number;

  @Column({ nullable: true })
  postId: number;

  @Column({ nullable: true })
  commentId: number;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  // Relationships
  @ManyToOne(() => User, user => user.likes)
  @JoinColumn({ name: 'userId' })
  user: User;

  @ManyToOne(() => Post, post => post.likes)
  @JoinColumn({ name: 'postId' })
  post: Post;

  @ManyToOne(() => Comment, comment => comment.likes)
  @JoinColumn({ name: 'commentId' })
  comment: Comment;

  // Constraints
  @Check(`"post_id" IS NOT NULL OR "comment_id" IS NOT NULL`)
  @Index(['userId', 'postId', 'commentId'], { unique: true })
}
```

### 5. Hashtag Entity

```ts
@Entity('hashtags')
export class Hashtag {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ unique: true, length: 50 })
  name: string;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @ManyToMany(() => Post)
  posts: Post[];
}
```

---

## 🧪 Testing Data Integrity

### 1. Create Test Data

```sql
-- Insert users
INSERT INTO users (username, email, password_hash, full_name) VALUES
('ali_dev', 'ali@gmail.com', 'hashed_password', 'Ali Developer'),
('sara_design', 'sara@gmail.com', 'hashed_password', 'Sara Designer'),
('john_test', 'john@test.com', 'hashed_password', 'John Tester');

-- Insert posts
INSERT INTO posts (user_id, content) VALUES
(1, 'Hello World! #firstpost'),
(1, 'Learning TypeORM is awesome! #coding'),
(2, 'Beautiful design principles #design');

-- Insert comments
INSERT INTO comments (user_id, post_id, content) VALUES
(2, 1, 'Welcome to the platform!'),
(3, 1, 'Great first post!'),
(1, 3, 'Thanks for the design tips!');

-- Insert likes
INSERT INTO likes (user_id, post_id) VALUES
(2, 1), (3, 1), (1, 3);

INSERT INTO likes (user_id, comment_id) VALUES
(1, 1), (3, 2);

-- Insert follows
INSERT INTO follows (follower_id, following_id) VALUES
(2, 1), (3, 1), (1, 2);

-- Insert hashtags
INSERT INTO hashtags (name) VALUES
('firstpost'), ('coding'), ('design');

-- Link posts to hashtags
INSERT INTO post_hashtags (post_id, hashtag_id) VALUES
(1, 1), (2, 2), (3, 3);
```

### 2. Test Constraints

```sql
-- Test UNIQUE constraint (should fail)
INSERT INTO users (username, email, password_hash, full_name)
VALUES ('ali_dev', 'different@email.com', 'hash', 'Ali Clone');

-- Test FOREIGN KEY constraint (should fail)
INSERT INTO posts (user_id, content) VALUES (999, 'Orphan post');

-- Test CHECK constraint (should fail)
INSERT INTO likes (user_id) VALUES (1); -- Neither post_id nor comment_id
```

### 3. Test Queries

```sql
-- Get user's feed (posts from followed users)
SELECT p.*, u.username
FROM posts p
JOIN users u ON p.user_id = u.id
WHERE p.user_id IN (
  SELECT following_id FROM follows WHERE follower_id = 1
)
ORDER BY p.created_at DESC;

-- Get post with comments and likes count
SELECT
  p.*,
  u.username,
  COUNT(DISTINCT c.id) as comment_count,
  COUNT(DISTINCT l.id) as like_count
FROM posts p
JOIN users u ON p.user_id = u.id
LEFT JOIN comments c ON p.id = c.post_id
LEFT JOIN likes l ON p.id = l.post_id
WHERE p.id = 1
GROUP BY p.id, u.username;

-- Get user's followers/following count
SELECT
  u.username,
  COUNT(DISTINCT f1.following_id) as following_count,
  COUNT(DISTINCT f2.follower_id) as followers_count
FROM users u
LEFT JOIN follows f1 ON u.id = f1.follower_id
LEFT JOIN follows f2 ON u.id = f2.following_id
WHERE u.id = 1
GROUP BY u.id, u.username;
```

---

## 🚀 Performance Optimization

### Add Indexes

```sql
-- Foreign key indexes
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_comments_user_id ON comments(user_id);
CREATE INDEX idx_comments_post_id ON comments(post_id);
CREATE INDEX idx_likes_user_id ON likes(user_id);
CREATE INDEX idx_likes_post_id ON likes(post_id);
CREATE INDEX idx_likes_comment_id ON likes(comment_id);

-- Performance indexes
CREATE INDEX idx_posts_created_at ON posts(created_at DESC);
CREATE INDEX idx_comments_created_at ON comments(created_at DESC);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_hashtags_name ON hashtags(name);
```

### Analyze Query Performance

```sql
-- Check if indexes are being used
EXPLAIN ANALYZE
SELECT * FROM posts WHERE user_id = 1 ORDER BY created_at DESC;

-- Check follow relationships
EXPLAIN ANALYZE
SELECT following_id FROM follows WHERE follower_id = 1;
```

---

## 🧱 Nest.js Service Implementation

### User Service

```ts
@Injectable()
export class UserService {
  constructor(
    @InjectRepository(User)
    private userRepo: Repository<User>,
  ) {}

  async createUser(data: CreateUserDto): Promise<User> {
    const user = this.userRepo.create(data);
    return await this.userRepo.save(user);
  }

  async getUserFeed(userId: number): Promise<Post[]> {
    // Get posts from followed users
    return await this.postRepo
      .createQueryBuilder('post')
      .leftJoin('post.user', 'user')
      .leftJoinAndSelect('post.comments', 'comment')
      .leftJoinAndSelect('post.likes', 'like')
      .where('post.userId IN (SELECT following_id FROM follows WHERE follower_id = :userId)', { userId })
      .orderBy('post.createdAt', 'DESC')
      .getMany();
  }

  async followUser(followerId: number, followingId: number): Promise<void> {
    await this.followRepo.save({ followerId, followingId });
  }
}
```

### Post Service

```ts
@Injectable()
export class PostService {
  constructor(
    @InjectRepository(Post)
    private postRepo: Repository<Post>,
  ) {}

  async createPost(userId: number, data: CreatePostDto): Promise<Post> {
    const post = this.postRepo.create({ ...data, userId });
    return await this.postRepo.save(post);
  }

  async likePost(userId: number, postId: number): Promise<void> {
    const existingLike = await this.likeRepo.findOne({
      where: { userId, postId }
    });

    if (!existingLike) {
      await this.likeRepo.save({ userId, postId });
    }
  }
}
```

---

## 🧪 Testing the System

### 1. Create Migration

```bash
npm run typeorm migration:generate src/migrations/CreateSocialMediaSchema
npm run typeorm migration:run
```

### 2. Seed Data

Create a seeder script to populate test data.

### 3. Test API Endpoints

```typescript
// Test user creation
POST /users
{
  "username": "testuser",
  "email": "test@example.com",
  "passwordHash": "hashed_password",
  "fullName": "Test User"
}

// Test post creation
POST /posts
{
  "content": "My first post! #hello",
  "userId": 1
}

// Test following
POST /users/1/follow
{
  "followingId": 2
}
```

---

## 🧠 Key Learning Points

### Data Integrity Achieved
- ✅ **Referential Integrity:** Foreign keys prevent orphan records
- ✅ **Domain Integrity:** CHECK constraints validate data
- ✅ **Entity Integrity:** Primary keys ensure unique identification
- ✅ **Unique Constraints:** Prevent duplicate usernames/emails

### Relationships Implemented
- ✅ **One-to-Many:** User → Posts, Post → Comments
- ✅ **Many-to-Many:** User ↔ User (follows), Post ↔ Hashtag
- ✅ **Polymorphic Likes:** Likes on both posts and comments

### Performance Optimized
- ✅ **Proper Indexing:** Foreign keys and common query columns
- ✅ **Efficient Queries:** Using joins instead of multiple selects
- ✅ **Constraint Validation:** Database-level validation

---

## 🚀 Extensions (Optional)

### Add More Features
- **Stories** (temporary posts)
- **Messages** (direct messaging)
- **Groups** (user communities)
- **Notifications** (activity feeds)

### Advanced Features
- **Soft Deletes** (mark as deleted, don't remove)
- **Audit Logs** (track all changes)
- **Full-text Search** (search posts by content)
- **Geolocation** (location-based posts)

---

## 🧾 Project Summary

| Component | Status | Details |
|-----------|--------|---------|
| **Users** | ✅ Complete | Registration, profiles, following |
| **Posts** | ✅ Complete | CRUD, hashtags, media support |
| **Comments** | ✅ Complete | Threaded discussions |
| **Likes** | ✅ Complete | Polymorphic liking system |
| **Constraints** | ✅ Complete | All integrity rules enforced |
| **Relationships** | ✅ Complete | Proper normalization |
| **Performance** | ✅ Complete | Indexes and optimization |

---

## 🧩 Interview Questions from This Project

> **Q:** How would you design a social media database that handles millions of users?

**Key Points:**
- Proper normalization (avoid god tables)
- Efficient indexing strategy
- Polymorphic relationships for likes
- Denormalization for performance (counters)
- Partitioning for large tables

> **Q:** How do you ensure data integrity in a complex schema?

**Key Points:**
- Foreign key constraints
- Check constraints for business rules
- Unique constraints for natural keys
- Database triggers for complex validation
- Application-level validation as backup
