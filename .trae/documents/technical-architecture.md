## 1. 架构设计

```mermaid
flowchart TB
    subgraph "前端层"
        A["React 18 + TypeScript"]
        B["Tailwind CSS"]
        C["Zustand 状态管理"]
        D["React Router"]
    end
    subgraph "后端层"
        E["Express.js + TypeScript"]
        F["JWT 认证中间件"]
        G["RESTful API"]
    end
    subgraph "数据层"
        H["SQLite 数据库"]
        I["Mock 学习数据"]
    end
    A --> D
    A --> C
    A --> B
    D --> G
    G --> F
    F --> E
    E --> H
    E --> I
```

## 2. 技术说明

- 前端：React@18 + TailwindCSS@3 + Vite + TypeScript
- 初始化工具：vite-init
- 后端：Express@4 + TypeScript (ESM)
- 数据库：SQLite（通过 better-sqlite3），含 Mock 初始数据
- 状态管理：Zustand
- 路由：React Router DOM v6
- 图标：lucide-react
- 图表：recharts
- 动画：framer-motion

## 3. 路由定义

| 路由 | 用途 |
|------|------|
| / | 首页，语言选择入口和热门课程推荐 |
| /login | 登录页面 |
| /register | 注册页面 |
| /courses | 课程中心，分级课程浏览与筛选 |
| /courses/:id | 课程详情与学习入口 |
| /learn/:courseId/:moduleId | 互动学习页（单词/语法/口语/听力） |
| /progress | 学习进度追踪页 |
| /community | 社区交流页 |
| /profile | 个人中心 |

## 4. API 定义

### 4.1 认证相关

```typescript
POST /api/auth/register
Request: { email: string; password: string; name: string; targetLanguage: "en" | "ja" | "ko" }
Response: { token: string; user: User }

POST /api/auth/login
Request: { email: string; password: string }
Response: { token: string; user: User }
```

### 4.2 用户相关

```typescript
GET /api/user/profile
Headers: { Authorization: "Bearer <token>" }
Response: User

PUT /api/user/profile
Request: { name?: string; avatar?: string; dailyGoal?: number; preferences?: UserPreferences }
Response: User
```

### 4.3 课程相关

```typescript
GET /api/courses?language=en&level=beginner
Response: Course[]

GET /api/courses/:id
Response: Course & { modules: Module[] }

GET /api/courses/recommended
Headers: { Authorization: "Bearer <token>" }
Response: Course[]
```

### 4.4 学习进度相关

```typescript
GET /api/progress
Headers: { Authorization: "Bearer <token>" }
Response: { totalXP: number; streak: number; skills: SkillRadar; weeklyData: DailyProgress[] }

POST /api/progress/update
Request: { courseId: string; moduleId: string; score: number; xp: number }
Response: { updatedProgress: Progress }
```

### 4.5 社区相关

```typescript
GET /api/community/posts?page=1&limit=10
Response: Post[]

POST /api/community/posts
Request: { content: string; language?: string; type: "checkin" | "discussion" | "achievement" }
Response: Post

GET /api/community/partners
Headers: { Authorization: "Bearer <token>" }
Response: UserMatch[]
```

### 4.6 成就相关

```typescript
GET /api/achievements
Headers: { Authorization: "Bearer <token>" }
Response: Achievement[]

POST /api/achievements/:id/claim
Response: { achievement: Achievement; xpReward: number }
```

## 5. 服务器架构图

```mermaid
flowchart LR
    A["Controller"] --> B["Service"]
    B --> C["Repository"]
    C --> D["SQLite Database"]
```

## 6. 数据模型

### 6.1 数据模型定义

```mermaid
erDiagram
    "User" ||--o{ "Progress" : has
    "User" ||--o{ "Post" : writes
    "User" ||--o{ "UserAchievement" : earns
    "Course" ||--o{ "Module" : contains
    "Module" ||--o{ "Lesson" : contains
    "Achievement" ||--o{ "UserAchievement" : awarded_to

    User {
        int id PK
        string email
        string password_hash
        string name
        string avatar
        string target_language
        string level
        int total_xp
        int streak
        int daily_goal
        datetime created_at
    }

    Course {
        int id PK
        string title
        string description
        string language
        string level
        string cover_image
        int duration_minutes
        float rating
    }

    Module {
        int id PK
        int course_id FK
        string title
        string type
        int order_index
        string content
    }

    Lesson {
        int id PK
        int module_id FK
        string type
        string question
        string answer
        string options
        string audio_url
        int order_index
    }

    Progress {
        int id PK
        int user_id FK
        int course_id FK
        int module_id FK
        int score
        int xp_earned
        boolean completed
        datetime completed_at
    }

    Achievement {
        int id PK
        string title
        string description
        string icon
        string category
        int xp_reward
        string condition
    }

    UserAchievement {
        int id PK
        int user_id FK
        int achievement_id FK
        datetime unlocked_at
    }

    Post {
        int id PK
        int user_id FK
        string content
        string type
        string language
        int likes
        int comments
        datetime created_at
    }
```

### 6.2 数据定义语言

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    email TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    name TEXT NOT NULL,
    avatar TEXT DEFAULT '',
    target_language TEXT DEFAULT 'en',
    level TEXT DEFAULT 'beginner',
    total_xp INTEGER DEFAULT 0,
    streak INTEGER DEFAULT 0,
    daily_goal INTEGER DEFAULT 30,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE courses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    description TEXT,
    language TEXT NOT NULL,
    level TEXT NOT NULL,
    cover_image TEXT DEFAULT '',
    duration_minutes INTEGER DEFAULT 0,
    rating REAL DEFAULT 0.0
);

CREATE TABLE modules (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    course_id INTEGER REFERENCES courses(id),
    title TEXT NOT NULL,
    type TEXT NOT NULL,
    order_index INTEGER DEFAULT 0,
    content TEXT DEFAULT ''
);

CREATE TABLE lessons (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    module_id INTEGER REFERENCES modules(id),
    type TEXT NOT NULL,
    question TEXT NOT NULL,
    answer TEXT NOT NULL,
    options TEXT DEFAULT '[]',
    audio_url TEXT DEFAULT '',
    order_index INTEGER DEFAULT 0
);

CREATE TABLE progress (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER REFERENCES users(id),
    course_id INTEGER REFERENCES courses(id),
    module_id INTEGER REFERENCES modules(id),
    score INTEGER DEFAULT 0,
    xp_earned INTEGER DEFAULT 0,
    completed BOOLEAN DEFAULT FALSE,
    completed_at DATETIME
);

CREATE TABLE achievements (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    description TEXT,
    icon TEXT DEFAULT '',
    category TEXT DEFAULT 'learning',
    xp_reward INTEGER DEFAULT 0,
    condition TEXT DEFAULT ''
);

CREATE TABLE user_achievements (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER REFERENCES users(id),
    achievement_id INTEGER REFERENCES achievements(id),
    unlocked_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE posts (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER REFERENCES users(id),
    content TEXT NOT NULL,
    type TEXT DEFAULT 'discussion',
    language TEXT DEFAULT '',
    likes INTEGER DEFAULT 0,
    comments INTEGER DEFAULT 0,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_courses_language ON courses(language);
CREATE INDEX idx_courses_level ON courses(level);
CREATE INDEX idx_modules_course ON modules(course_id);
CREATE INDEX idx_lessons_module ON lessons(module_id);
CREATE INDEX idx_progress_user ON progress(user_id);
CREATE INDEX idx_posts_user ON posts(user_id);
CREATE INDEX idx_posts_created ON posts(created_at);
```
