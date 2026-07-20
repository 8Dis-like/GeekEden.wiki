# GeekEden 技术博客 - C++ 游戏原型综合开发：贪吃蛇核心逻辑与 A* 算法自动寻路

**发布日期:** 2026-07-20
**作者:** [@8Dis-like](https://github.com/8Dis-like)

---

在经历了前四天关于 OOP 与 ECS 架构对比、智能指针内存管理、STL 底层机制以及并发编程的硬核洗礼后，Day 5 我们将把所有知识进行整合，完成一个经典游戏原型——**贪吃蛇 (Snake Game)** 的综合开发。

不仅如此，为了贴合我们**高性能游戏开发与 AI 系统**的定位，我们还将为其植入 **A* (A-Star) 寻路算法**，让这条贪吃蛇化身为“AI 蛇”，在矩阵空间中自动寻找通往食物的最短安全路径。

## 一、 核心架构设计与数据结构选择

在动手前，我们需要为游戏核心数据结构进行选型：
1. **蛇身管理 (`std::deque`)**：
   贪吃蛇的运动本质是“头部插入一个新节点，尾部删除一个老节点”。`std::vector` 在头部插入的时间复杂度是 $O(N)$，显然不合格。而 `std::deque<Point>`（双端队列）支持 $O(1)$ 的头插和尾删，是完美的底层容器。
2. **碰撞检测**：
   - **边界碰撞**：简单的坐标越界判断。
   - **自身碰撞**：遍历蛇身判定。注意由于尾部在下一帧会缩进，因此目标如果是当前尾巴，通常可以视为安全。
   - **食物碰撞**：坐标匹配，命中则积分增加，且**跳过该帧的尾删操作**（实现蛇身生长）。
3. **AI 寻路 (`std::priority_queue`)**：
   A* 算法的核心是维护一个 Open Set，优先探索 $f(n) = g(n) + h(n)$ 最小的节点。我们利用 `std::priority_queue` 配合小顶堆，使用**曼哈顿距离**作为启发式函数 (Heuristic)。

## 二、 核心代码实现

下面是完整的 C++ 游戏原型代码。它不需要任何第三方库即可在控制台直接编译运行，并呈现 AI 自动寻路的动画：

```cpp
#include <iostream>
#include <deque>
#include <vector>
#include <queue>
#include <unordered_map>
#include <unordered_set>
#include <cmath>
#include <thread>
#include <chrono>

// 1. 定义坐标结构
struct Point {
    int x, y;
    bool operator==(const Point& o) const { return x == o.x && y == o.y; }
    bool operator!=(const Point& o) const { return !(*this == o); }
};

// 为 Point 提供 Hash 函数，以便用于 unordered 容器
struct PointHash {
    size_t operator()(const Point& p) const {
        return std::hash<int>()(p.x) ^ (std::hash<int>()(p.y) << 1);
    }
};

// 2. 定义方向枚举
enum class Direction { Up, Down, Left, Right };

// ==========================================
// 贪吃蛇游戏核心逻辑类
// ==========================================
class SnakeGame {
private:
    int width_, height_;
    std::deque<Point> snake_; // 使用 deque 管理蛇身，O(1) 头插尾删
    Point food_;
    Direction dir_;
    bool game_over_;
    int score_;

public:
    SnakeGame(int w, int h) : width_(w), height_(h), dir_(Direction::Right), game_over_(false), score_(0) {
        snake_.push_back({w / 2, h / 2});     // 蛇头
        snake_.push_back({w / 2 - 1, h / 2}); // 蛇身
        spawnFood();
    }

    bool isGameOver() const { return game_over_; }
    int getScore() const { return score_; }

    void spawnFood() {
        while (true) {
            food_ = { std::rand() % width_, std::rand() % height_ };
            // 确保食物不生成在蛇身上
            bool on_snake = false;
            for (const auto& p : snake_) {
                if (p == food_) { on_snake = true; break; }
            }
            if (!on_snake) break;
        }
    }

    // 设置方向，防止直接反向移动自杀
    void setDirection(Direction new_dir) {
        if (dir_ == Direction::Up && new_dir == Direction::Down) return;
        if (dir_ == Direction::Down && new_dir == Direction::Up) return;
        if (dir_ == Direction::Left && new_dir == Direction::Right) return;
        if (dir_ == Direction::Right && new_dir == Direction::Left) return;
        dir_ = new_dir;
    }

    // 游戏核心更新逻辑
    void update() {
        if (game_over_) return;

        Point head = snake_.front();
        Point next_head = head;

        switch (dir_) {
            case Direction::Up:    next_head.y -= 1; break;
            case Direction::Down:  next_head.y += 1; break;
            case Direction::Left:  next_head.x -= 1; break;
            case Direction::Right: next_head.x += 1; break;
        }

        // 1. 边界碰撞检测
        if (next_head.x < 0 || next_head.x >= width_ || next_head.y < 0 || next_head.y >= height_) {
            game_over_ = true;
            return;
        }

        // 2. 自身碰撞检测 (除了尾巴，因为尾巴马上会缩进)
        for (size_t i = 0; i < snake_.size() - 1; ++i) {
            if (next_head == snake_[i]) {
                game_over_ = true;
                return;
            }
        }

        // 头插：蛇往前走一步
        snake_.push_front(next_head);

        // 3. 食物碰撞检测
        if (next_head == food_) {
            score_ += 10;
            spawnFood();
            // 不进行尾删，蛇身自然变长
        } else {
            // 尾删：保持长度不变
            snake_.pop_back(); 
        }
    }

    // ==========================================
    // A* 寻路算法 AI
    // ==========================================
    struct AStarNode {
        Point pt;
        int f; // f = g + h
        bool operator>(const AStarNode& o) const { return f > o.f; } // 小顶堆
    };

    int heuristic(const Point& a, const Point& b) {
        return std::abs(a.x - b.x) + std::abs(a.y - b.y); // 曼哈顿距离
    }

    void aiFindPathToFood() {
        std::priority_queue<AStarNode, std::vector<AStarNode>, std::greater<AStarNode>> open_set;
        std::unordered_map<Point, Point, PointHash> came_from;
        std::unordered_map<Point, int, PointHash> g_score;

        Point start = snake_.front();
        open_set.push({start, heuristic(start, food_)});
        g_score[start] = 0;

        std::unordered_set<Point, PointHash> snake_body;
        for (const auto& p : snake_) snake_body.insert(p);

        bool found = false;

        while (!open_set.empty()) {
            Point curr = open_set.top().pt;
            open_set.pop();

            if (curr == food_) { found = true; break; }

            Point neighbors[4] = {{curr.x, curr.y-1}, {curr.x, curr.y+1}, {curr.x-1, curr.y}, {curr.x+1, curr.y}};
            
            for (const auto& next : neighbors) {
                // 越界检测
                if (next.x < 0 || next.x >= width_ || next.y < 0 || next.y >= height_) continue;
                // 身体碰撞检测 (允许目标是尾巴，因为尾巴会移动)
                if (snake_body.count(next) && next != snake_.back()) continue; 

                int tentative_g = g_score[curr] + 1;
                if (g_score.find(next) == g_score.end() || tentative_g < g_score[next]) {
                    came_from[next] = curr;
                    g_score[next] = tentative_g;
                    open_set.push({next, tentative_g + heuristic(next, food_)});
                }
            }
        }

        // 回溯路径，找到走出的第一步
        if (found) {
            Point curr = food_;
            while (came_from.find(curr) != came_from.end()) {
                Point prev = came_from[curr];
                if (prev == start) {
                    if (curr.x > start.x) setDirection(Direction::Right);
                    else if (curr.x < start.x) setDirection(Direction::Left);
                    else if (curr.y > start.y) setDirection(Direction::Down);
                    else if (curr.y < start.y) setDirection(Direction::Up);
                    break;
                }
                curr = prev;
            }
        }
    }

    // 简单的控制台渲染
    void render() {
        std::cout << "\033[2J\033[1;1H"; // 清屏
        for (int y = 0; y < height_; ++y) {
            for (int x = 0; x < width_; ++x) {
                Point p{x, y};
                if (p == food_) std::cout << "★ ";
                else if (p == snake_.front()) std::cout << "O ";
                else {
                    bool is_body = false;
                    for (size_t i = 1; i < snake_.size(); ++i) {
                        if (p == snake_[i]) { is_body = true; break; }
                    }
                    if (is_body) std::cout << "o ";
                    else std::cout << ". ";
                }
            }
            std::cout << "\n";
        }
        std::cout << "Score: " << score_ << "\n";
    }
};

int main() {
    std::srand(1024); // 固定随机种子以便复现
    SnakeGame game(20, 10);
    
    // 模拟游戏循环，执行 20 帧以演示 AI 效果
    for (int i = 0; i < 20 && !game.isGameOver(); ++i) {
        game.aiFindPathToFood(); // AI 决策
        game.update();           // 逻辑更新
        game.render();           // 画面渲染
        std::this_thread::sleep_for(std::chrono::milliseconds(200));
    }
    
    std::cout << "Auto-play Simulation Finished. Final Score: " << game.getScore() << std::endl;
    return 0;
}
```

## 三、 前端可视化展示方案推荐

目前的代码虽然能在控制台跑出 ASCII 动画，但在展示到作品集或技术博客时显得不够现代。为了呈现最佳的效果，我强烈推荐以下**三种渐进式的前端展示方案**：

### 1. 极致的网页端展示：WebAssembly (Wasm) + HTML5 Canvas（首选）
既然 GeekEden 部署在 GitHub (Wiki/Pages) 上，让读者**直接在浏览器里看到 AI 贪吃蛇运行**是极其震撼的。
- **做法**：将这段 C++ 代码通过 **Emscripten** 编译器编译为 `.wasm` 格式。将 `render()` 函数中的 `cout` 输出，替换为调用 HTML5 Canvas API（画矩形）。
- **优势**：读者无需下载任何环境，打开网页即可看到平滑 60 帧的 AI 贪吃蛇演算动画，完美契合高性能 C++ 核心逻辑。

### 2. 现代 2D 游戏引擎：Raylib
如果你想将它做成一个桌面级应用程序：
- **做法**：引入 **Raylib**。它是一个用纯 C 编写的超轻量级图形库。将 C++ 核心逻辑 `SnakeGame` 完全分离，外部主循环调用 `BeginDrawing()` 和 `DrawRectangle()` 来渲染界面。
- **优势**：代码改动极小，能瞬间把你的命令行应用变成一个带窗口、带色彩渲染、带帧率控制的现代化可执行程序 (exe)。

### 3. 前后端分离架构方案：WebSocket + React/Vue (适合 MMO 演示)
如果我们的目的是演示 MMO 的底层架构：
- **做法**：C++ 服务端保持原有的更新频率（如 TickRate=20），在后台运行这套 `SnakeGame` 逻辑。引入诸如 `uWebSockets` 的 C++ 库，将蛇的坐标通过 JSON 广播给前端。前端用 React + CSS Grid 绘制网格，接收数据并刷新。
- **优势**：完美模拟了“服务端进行 AI 运算及校验，客户端纯粹负责渲染表现”的大型 MMO 游戏经典通信模型。


---

# GeekEden Tech Blog - C++ Game Prototype Development: Core Snake Logic & A* Auto-Routing

**Published:** 2026-07-20
**Author:** [@8Dis-like](https://github.com/8Dis-like)

---

After four days of intense deep dives into OOP vs. ECS architectures, smart pointer memory management, STL under-the-hood mechanisms, and concurrent programming, Day 5 focuses on integrating everything we've learned to develop a comprehensive game prototype: **The classic Snake Game**.

Moreover, to align with our focus on **High-Performance Game Development and AI Systems**, we'll inject an **A* (A-Star) Pathfinding Algorithm** into the game. This transforms our snake into an "AI Snake" that autonomously calculates the shortest safe path to its food in a grid-based space.

## 1. Core Architecture Design & Data Structure Selection

Before diving into code, we must carefully select the core data structures:
1. **Snake Body Management (`std::deque`)**:
   The essence of snake movement is "inserting a new node at the head and deleting an old node at the tail." Using `std::vector` here would result in an unacceptable $O(N)$ time complexity for head insertion. A `std::deque<Point>` (Double-Ended Queue) natively supports $O(1)$ operations at both ends, making it the perfect underlying container.
2. **Collision Detection**:
   - **Boundary Collision**: Simple coordinate out-of-bounds checks.
   - **Self Collision**: Traversing the snake's body to check for overlaps. Note that since the tail will move forward in the next frame, targeting the current tail's position is usually considered safe.
   - **Food Collision**: Coordinate matching. If matched, the score increases, and the **tail deletion is skipped for that frame** (which naturally causes the snake to grow).
3. **AI Pathfinding (`std::priority_queue`)**:
   The core of the A* algorithm is maintaining an Open Set and prioritizing nodes with the smallest $f(n) = g(n) + h(n)$. We use a `std::priority_queue` as a min-heap, employing **Manhattan Distance** as our Heuristic function.

## 2. Core Code Implementation

Below is the complete C++ game prototype code. It doesn't require any third-party libraries and can compile and run directly in your console, visually simulating the AI pathfinding animation:

```cpp
#include <iostream>
#include <deque>
#include <vector>
#include <queue>
#include <unordered_map>
#include <unordered_set>
#include <cmath>
#include <thread>
#include <chrono>

// 1. Define Coordinate Structure
struct Point {
    int x, y;
    bool operator==(const Point& o) const { return x == o.x && y == o.y; }
    bool operator!=(const Point& o) const { return !(*this == o); }
};

// Provide a Hash function for Point to be used in unordered containers
struct PointHash {
    size_t operator()(const Point& p) const {
        return std::hash<int>()(p.x) ^ (std::hash<int>()(p.y) << 1);
    }
};

// 2. Define Direction Enum
enum class Direction { Up, Down, Left, Right };

// ==========================================
// Core Snake Game Logic
// ==========================================
class SnakeGame {
private:
    int width_, height_;
    std::deque<Point> snake_; // Manages snake body, O(1) head/tail operations
    Point food_;
    Direction dir_;
    bool game_over_;
    int score_;

public:
    SnakeGame(int w, int h) : width_(w), height_(h), dir_(Direction::Right), game_over_(false), score_(0) {
        snake_.push_back({w / 2, h / 2});     // Head
        snake_.push_back({w / 2 - 1, h / 2}); // Body
        spawnFood();
    }

    bool isGameOver() const { return game_over_; }
    int getScore() const { return score_; }

    void spawnFood() {
        while (true) {
            food_ = { std::rand() % width_, std::rand() % height_ };
            // Ensure food doesn't spawn on the snake's body
            bool on_snake = false;
            for (const auto& p : snake_) {
                if (p == food_) { on_snake = true; break; }
            }
            if (!on_snake) break;
        }
    }

    // Set direction, preventing instant suicide by reversing
    void setDirection(Direction new_dir) {
        if (dir_ == Direction::Up && new_dir == Direction::Down) return;
        if (dir_ == Direction::Down && new_dir == Direction::Up) return;
        if (dir_ == Direction::Left && new_dir == Direction::Right) return;
        if (dir_ == Direction::Right && new_dir == Direction::Left) return;
        dir_ = new_dir;
    }

    // Core Game Update Loop
    void update() {
        if (game_over_) return;

        Point head = snake_.front();
        Point next_head = head;

        switch (dir_) {
            case Direction::Up:    next_head.y -= 1; break;
            case Direction::Down:  next_head.y += 1; break;
            case Direction::Left:  next_head.x -= 1; break;
            case Direction::Right: next_head.x += 1; break;
        }

        // 1. Boundary Collision Detection
        if (next_head.x < 0 || next_head.x >= width_ || next_head.y < 0 || next_head.y >= height_) {
            game_over_ = true;
            return;
        }

        // 2. Self Collision Detection (excluding the tail, as it will move)
        for (size_t i = 0; i < snake_.size() - 1; ++i) {
            if (next_head == snake_[i]) {
                game_over_ = true;
                return;
            }
        }

        // Head Insertion: Move one step forward
        snake_.push_front(next_head);

        // 3. Food Collision Detection
        if (next_head == food_) {
            score_ += 10;
            spawnFood();
            // Skip tail deletion, allowing the snake to grow
        } else {
            // Delete tail: Maintain current length
            snake_.pop_back(); 
        }
    }

    // ==========================================
    // A* Pathfinding AI
    // ==========================================
    struct AStarNode {
        Point pt;
        int f; // f = g + h
        bool operator>(const AStarNode& o) const { return f > o.f; } // Min-heap
    };

    int heuristic(const Point& a, const Point& b) {
        return std::abs(a.x - b.x) + std::abs(a.y - b.y); // Manhattan Distance
    }

    void aiFindPathToFood() {
        std::priority_queue<AStarNode, std::vector<AStarNode>, std::greater<AStarNode>> open_set;
        std::unordered_map<Point, Point, PointHash> came_from;
        std::unordered_map<Point, int, PointHash> g_score;

        Point start = snake_.front();
        open_set.push({start, heuristic(start, food_)});
        g_score[start] = 0;

        std::unordered_set<Point, PointHash> snake_body;
        for (const auto& p : snake_) snake_body.insert(p);

        bool found = false;

        while (!open_set.empty()) {
            Point curr = open_set.top().pt;
            open_set.pop();

            if (curr == food_) { found = true; break; }

            Point neighbors[4] = {{curr.x, curr.y-1}, {curr.x, curr.y+1}, {curr.x-1, curr.y}, {curr.x+1, curr.y}};
            
            for (const auto& next : neighbors) {
                // Out-of-bounds detection
                if (next.x < 0 || next.x >= width_ || next.y < 0 || next.y >= height_) continue;
                // Body collision detection (allows moving to the tail)
                if (snake_body.count(next) && next != snake_.back()) continue; 

                int tentative_g = g_score[curr] + 1;
                if (g_score.find(next) == g_score.end() || tentative_g < g_score[next]) {
                    came_from[next] = curr;
                    g_score[next] = tentative_g;
                    open_set.push({next, tentative_g + heuristic(next, food_)});
                }
            }
        }

        // Reconstruct path to find the VERY FIRST step to take
        if (found) {
            Point curr = food_;
            while (came_from.find(curr) != came_from.end()) {
                Point prev = came_from[curr];
                if (prev == start) {
                    if (curr.x > start.x) setDirection(Direction::Right);
                    else if (curr.x < start.x) setDirection(Direction::Left);
                    else if (curr.y > start.y) setDirection(Direction::Down);
                    else if (curr.y < start.y) setDirection(Direction::Up);
                    break;
                }
                curr = prev;
            }
        }
    }

    // Simple Console Rendering
    void render() {
        std::cout << "\033[2J\033[1;1H"; // Clear screen
        for (int y = 0; y < height_; ++y) {
            for (int x = 0; x < width_; ++x) {
                Point p{x, y};
                if (p == food_) std::cout << "★ ";
                else if (p == snake_.front()) std::cout << "O ";
                else {
                    bool is_body = false;
                    for (size_t i = 1; i < snake_.size(); ++i) {
                        if (p == snake_[i]) { is_body = true; break; }
                    }
                    if (is_body) std::cout << "o ";
                    else std::cout << ". ";
                }
            }
            std::cout << "\n";
        }
        std::cout << "Score: " << score_ << "\n";
    }
};

int main() {
    std::srand(1024); // Fixed seed for reproducible presentation
    SnakeGame game(20, 10);
    
    // Simulate game loop for 20 frames to demonstrate AI capability
    for (int i = 0; i < 20 && !game.isGameOver(); ++i) {
        game.aiFindPathToFood(); // AI makes a decision
        game.update();           // Update logic
        game.render();           // Render frame
        std::this_thread::sleep_for(std::chrono::milliseconds(200));
    }
    
    std::cout << "Auto-play Simulation Finished. Final Score: " << game.getScore() << std::endl;
    return 0;
}
```

## 3. Frontend Visualization Recommendations

While the current code successfully prints an ASCII animation in the console, it lacks a modern touch when showcased in a portfolio or a technical blog. To present this perfectly, I highly recommend the following **three progressive frontend visualization solutions**:

### 1. Ultimate Web Presentation: WebAssembly (Wasm) + HTML5 Canvas (Highly Recommended)
Since GeekEden is deployed on GitHub (Wiki/Pages), allowing readers to **see the AI snake run directly in their browser** is incredibly impactful.
- **Approach**: Compile this C++ code into a `.wasm` format using the **Emscripten** compiler. Replace the `cout` outputs in the `render()` function with calls to the HTML5 Canvas API (drawing rectangles).
- **Advantage**: Readers don't need to download or setup environments. They just open the web page and experience a smooth 60 FPS AI snake animation, perfectly demonstrating your high-performance C++ core logic natively on the web.

### 2. Modern 2D Game Engine: Raylib
If you intend to package it as a native desktop application:
- **Approach**: Introduce **Raylib**, an extremely lightweight graphics library written in pure C. Completely decouple the C++ core logic (`SnakeGame`) and have an external main loop call `BeginDrawing()` and `DrawRectangle()` to render the interface.
- **Advantage**: Requires very minimal code changes but instantly transforms your command-line app into a modern executable (exe) with a window, color rendering, and frame rate controls.

### 3. Decoupled Client-Server Architecture: WebSocket + React/Vue (For MMO Demo)
If the overarching goal is to demonstrate an MMO's underlying architecture:
- **Approach**: The C++ server maintains its tick rate (e.g., TickRate=20), running the `SnakeGame` logic in the background. Use a C++ library like `uWebSockets` to broadcast the snake's coordinates via JSON. The frontend, built with React + CSS Grid, simply receives this data and re-renders the grid.
- **Advantage**: This perfectly simulates the classic communication model of large-scale MMO games: "The server handles AI calculations and validation, while the client is purely responsible for visual rendering."
