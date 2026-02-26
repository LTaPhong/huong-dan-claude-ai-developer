# HƯỚNG DẪN SỬ DỤNG CLAUDE AI HIỆU QUẢ

## Dành cho Developer & Lập trình viên

**Không cần phải là senior. Chỉ cần biết cách hỏi đúng.**

---

# MỤC LỤC

**Phần 1:** Tư duy đúng trước khi dùng AI trong lập trình

**Phần 2:** Thiết lập Claude cho công việc coding

**Phần 3:** Hiểu cách AI hoạt động: Context Window, Token Limits và Memory

**Phần 4:** Cách viết prompt hiệu quả cho Developer - Công thức 4C

**Phần 5:** Kỹ thuật Debug với AI: Dẫn dắt AI từng bước

**Phần 6:** 7 bài toán Coding mà Claude giải tốt nhất

**Phần 7:** Skills & Custom Instructions - Dạy Claude code theo style của bạn

**Phần 8:** Kỹ thuật nâng cao: Code Review, Refactoring, Testing với AI

**Phần 9:** Những sai lầm phổ biến khi dùng AI coding và cách tránh

**Phần 10:** Ví dụ thực tế: Cách Developer dùng Claude hằng ngày

**Phần 11:** Một ngày làm việc minh họa với Claude

**Phụ lục A:** Bộ prompt mẫu cho từng task coding

**Phụ lục B:** Từ điển thuật ngữ AI cho Developer

---

# PHẦN 1: TƯ DUY ĐÚNG TRƯỚC KHI DÙNG AI

Trước khi học cách dùng Claude cho coding, bạn cần hiểu một điều quan trọng: **AI khuếch đại năng lực coding của bạn, không thay thế tư duy lập trình.**

Developer có kiến thức nền tảng vững dùng AI sẽ code nhanh gấp 3-5 lần và ít bug hơn. Developer không hiểu rõ fundamentals dùng AI vẫn ra code, nhưng không biết nó có vấn đề gì - và đây là điều nguy hiểm hơn cả việc không dùng AI.

## 3 nguyên tắc cốt lõi

### 1. AI là pair programming partner, không phải code generator thần kỳ
Đừng nghĩ AI sẽ code hết mọi thứ cho bạn. Hãy nghĩ AI là một senior developer cực kỳ giỏi nhưng mới vào team - cần bạn mô tả rõ requirements, architecture, và constraints thì mới code đúng.

### 2. Code đầu tiên luôn là draft
Không bao giờ copy-paste code đầu tiên của AI rồi deploy luôn. Luôn review, test, refactor. Developer dùng AI giỏi sẽ review và chỉnh sửa ít nhất 2-3 lần trước khi commit.

### 3. Bạn là người chịu trách nhiệm về code
AI có thể generate code có bug. AI có thể suggest giải pháp không tối ưu. Luôn dùng kiến thức và kinh nghiệm của bạn để đánh giá code. Nếu có gì không đúng, hỏi lại ngay.

> **MẸO:** Cách đơn giản nhất để kiểm tra: Nếu bạn đọc code mà không hiểu nó đang làm gì, hoặc không thể giải thích logic cho đồng nghiệp - thì chưa nên dùng code đó.

---

# PHẦN 2: THIẾT LẬP CLAUDE CHO CÔNG VIỆC CODING

## Bắt đầu: Tạo tài khoản và làm quen

### Bước 1: Truy cập và đăng ký
- Vào **claude.ai** trên trình duyệt (máy tính hoặc điện thoại)
- Nhấn **Sign Up** - có thể đăng ký bằng email hoặc tài khoản Google
- Sau khi đăng ký xong, bạn sẽ thấy một ô trò chuyện - đó là nơi bạn paste code hoặc mô tả vấn đề

### Bước 2: Chọn gói sử dụng

| Gói | Giá | Phù hợp với |
|-----|-----|-------------|
| **Miễn phí (Free)** | 0 đồng | Dùng thử, số lượng tin nhắn giới hạn. Hết lượt phải chờ vài giờ |
| **Pro** | $20/tháng (~500,000đ) | Dùng hằng ngày cho coding. Nhiều tin nhắn hơn gấp 5 lần, được dùng phiên bản AI thông minh nhất, đọc file code lớn, tìm kiếm web |
| **Max** | $100-$200/tháng | Cho developer code rất nhiều mỗi ngày. Gấp 5-20 lần gói Pro |
| **Team** | Từ $25/người/tháng | Cho team từ 5 người trở lên. Chia sẻ Projects giữa các thành viên, quản lý tập trung |

> **MẸO:** Gói miễn phí chỉ dùng được phiên bản Sonnet - đủ để trải nghiệm. Nhưng nếu muốn dùng **Opus** (phiên bản thông minh nhất, cho code quality tốt nhất), bạn cần nâng lên gói Pro. Toàn bộ ví dụ trong tài liệu này đều được thực hiện với Opus trên gói Pro.

## Quan trọng: Chọn phiên bản AI (Model)

Claude có nhiều phiên bản AI với mức độ thông minh khác nhau. Khi dùng gói Pro trở lên, bạn sẽ thấy thanh chọn phiên bản ở đầu mỗi cuộc trò chuyện:

| Phiên bản | Đặc điểm | Nên dùng khi |
|-----------|----------|--------------|
| **Opus** (khuyên dùng) | Thông minh nhất. Hiểu code phức tạp, refactor tốt, debug sâu, cho code quality cao nhất | Code review, refactoring, architecture design, giải quyết bug phức tạp |
| **Sonnet** | Nhanh hơn Opus, khá thông minh, đủ cho hầu hết task | Viết function đơn giản, generate boilerplate, viết test cases |
| **Haiku** | Nhanh nhất, ít thông minh nhất | Format code, đổi tên biến, comment code |

> **MẸO:** Mặc định nên dùng Opus. Chỉ chuyển sang Sonnet hoặc Haiku khi cần tốc độ và task đơn giản.

## Thiết lập Custom Instructions (Skills)

Đây là tính năng quan trọng nhất cho developer. Custom Instructions cho phép bạn "dạy" Claude cách code theo style và convention của bạn.

### Cách thiết lập:
1. Vào **Settings** (biểu tượng bánh răng)
2. Chọn **Custom Instructions** hoặc **Skills**
3. Thêm các instructions như:

```
Bạn là một senior developer chuyên về:
- Backend: Node.js, Python, Go
- Frontend: React, TypeScript, Next.js
- Database: PostgreSQL, MongoDB, Redis

Code style:
- Sử dụng TypeScript strict mode
- Prefer functional programming
- Luôn viết JSDoc comments
- Error handling phải explicit
- Không dùng any type
- Prefer async/await over promises
- Test coverage tối thiểu 80%

Khi code:
- Luôn suggest cách optimize performance
- Luôn đề xuất edge cases cần handle
- Luôn suggest cách test
```

> **MẸO:** Càng chi tiết Custom Instructions, Claude càng code đúng style của bạn. Bạn có thể tạo nhiều Skills khác nhau cho các project khác nhau.

---

# PHẦN 3: HIỂU CÁCH AI HOẠT ĐỘNG

## Context Window - Bộ nhớ của AI

**Context Window** là số lượng token (từ/câu) mà AI có thể "nhớ" trong một cuộc trò chuyện.

- **Opus:** ~200,000 tokens (~150,000 từ tiếng Việt hoặc ~50,000 dòng code)
- **Sonnet:** ~200,000 tokens
- **Haiku:** ~200,000 tokens

### Ý nghĩa với Developer:
- Bạn có thể paste toàn bộ một file code dài 10,000 dòng và yêu cầu AI review
- Bạn có thể paste nhiều file cùng lúc và yêu cầu AI hiểu mối quan hệ giữa chúng
- Bạn có thể paste error logs dài và yêu cầu AI phân tích

> **MẸO:** Nếu code quá dài, hãy paste từng phần và yêu cầu AI tóm tắt trước, rồi mới paste phần tiếp theo.

## Memory - Bộ nhớ dài hạn

Claude có thể "nhớ" thông tin qua các cuộc trò chuyện khác nhau nếu bạn bật tính năng Memory.

### Cách hoạt động:
- Khi bạn nói về project, tech stack, coding style - Claude sẽ nhớ
- Lần sau bạn hỏi, Claude sẽ tự động áp dụng những gì đã nhớ
- Bạn có thể xem và chỉnh sửa những gì Claude đã nhớ trong Settings

### Ví dụ:
**Lần 1:** "Tôi đang làm project React với TypeScript, dùng Zustand cho state management"

**Lần 2:** "Tạo component Button cho tôi" → Claude tự động dùng TypeScript và có thể suggest tích hợp Zustand nếu cần

> **MẸO:** Hãy nói rõ về project, tech stack, và conventions ngay từ đầu cuộc trò chuyện để Claude nhớ.

## Giới hạn và lưu ý

### 1. AI không thể truy cập internet trực tiếp (trừ khi bật Web Search)
- Không thể đọc documentation mới nhất
- Không thể kiểm tra package version mới nhất
- **Giải pháp:** Bật Web Search trong Settings, hoặc paste documentation vào

### 2. AI không thể chạy code
- AI chỉ có thể đọc và phân tích code
- Không thể test code thực tế
- **Giải pháp:** Bạn phải tự chạy và test code sau khi AI generate

### 3. AI có thể "hallucinate" (tưởng tượng)
- Có thể suggest API không tồn tại
- Có thể suggest syntax sai
- **Giải pháp:** Luôn verify với documentation chính thức

---

# PHẦN 4: CÁCH VIẾT PROMPT HIỆU QUẢ - CÔNG THỨC 4C

Công thức 4C giúp bạn viết prompt để AI hiểu đúng và code đúng:

## 1. CONTEXT (Ngữ cảnh)

**Mô tả rõ:** Project đang làm gì, tech stack, framework, version

**Ví dụ xấu:**
```
Tạo API login cho tôi
```

**Ví dụ tốt:**
```
Tôi đang làm project e-commerce với:
- Backend: Node.js 20, Express, TypeScript
- Database: PostgreSQL 15
- Auth: JWT với refresh token
- Framework: NestJS

Tạo API login endpoint với:
- Email/password authentication
- Trả về access token và refresh token
- Rate limiting: 5 requests/phút
- Validate input với class-validator
```

## 2. COMMAND (Lệnh cụ thể)

**Mô tả rõ:** Bạn muốn AI làm gì - viết code mới, sửa bug, refactor, review?

**Ví dụ xấu:**
```
Xem code này có vấn đề gì không?
```

**Ví dụ tốt:**
```
Review code này và:
1. Tìm potential bugs
2. Suggest cách optimize performance
3. Check security issues
4. Suggest cách refactor để code dễ maintain hơn
```

## 3. CONSTRAINTS (Ràng buộc)

**Mô tả rõ:** Requirements, limitations, coding standards

**Ví dụ:**
```
Constraints:
- Phải tuân thủ RESTful API conventions
- Không dùng any type
- Phải có error handling
- Phải có unit tests
- Phải có JSDoc comments
- Performance: response time < 200ms
```

## 4. CRITERIA (Tiêu chí thành công)

**Mô tả rõ:** Làm sao biết kết quả đã đúng?

**Ví dụ:**
```
Criteria:
- Code phải pass ESLint
- Test coverage > 80%
- API phải trả về đúng format JSON
- Phải handle được edge cases: empty input, invalid email, wrong password
```

## Ví dụ đầy đủ:

```
CONTEXT:
Tôi đang làm project React e-commerce với:
- React 18, TypeScript, Next.js 14
- State management: Zustand
- UI library: Tailwind CSS + shadcn/ui
- API: RESTful với Axios

COMMAND:
Tạo component ProductCard hiển thị thông tin sản phẩm với:
- Hình ảnh sản phẩm
- Tên sản phẩm
- Giá (format VND)
- Nút "Thêm vào giỏ"
- Badge "Sale" nếu có discount

CONSTRAINTS:
- Component phải là TypeScript functional component
- Sử dụng TypeScript strict mode
- Props phải có type definition
- Phải responsive (mobile-first)
- Phải có loading state khi click "Thêm vào giỏ"
- Phải có error handling
- Code style: Prettier với single quotes

CRITERIA:
- Component phải reusable
- Phải có TypeScript types đầy đủ
- Phải có JSDoc comments
- Phải pass ESLint
- UI phải đẹp và professional
```

---

# PHẦN 5: KỸ THUẬT DEBUG VỚI AI

## Kỹ thuật 1: Mô tả vấn đề từ tổng quan đến chi tiết

**Bước 1:** Mô tả tổng quan
```
Tôi đang gặp lỗi khi deploy ứng dụng React lên Vercel. 
Build thành công ở local nhưng fail trên Vercel.
```

**Bước 2:** Cung cấp thông tin chi tiết
```
Error message từ Vercel:
[Error] Build failed: Module not found: Can't resolve './components/Button'

Tech stack:
- Next.js 14
- TypeScript
- File structure: src/components/Button.tsx
```

**Bước 3:** Paste code liên quan
```
// File: src/components/Button.tsx
export const Button = () => { ... }

// File: src/pages/index.tsx (nơi import Button)
import { Button } from './components/Button'
```

**Bước 4:** Yêu cầu giải pháp cụ thể
```
Hãy:
1. Phân tích nguyên nhân lỗi
2. Đề xuất 3 cách fix
3. Giải thích cách nào tốt nhất và tại sao
4. Viết code fix
```

## Kỹ thuật 2: Isolate vấn đề

Khi gặp bug phức tạp, hãy tách nhỏ vấn đề:

```
Vấn đề lớn: API trả về data nhưng frontend không render

Bước 1: Kiểm tra API response
[Paste response từ Network tab]

Bước 2: Kiểm tra code xử lý data
[Paste code fetch API]

Bước 3: Kiểm tra component render
[Paste component code]
```

## Kỹ thuật 3: Yêu cầu AI giải thích từng bước

```
Code này đang làm gì? Hãy giải thích từng dòng:

[Paste code]

Sau đó, tại sao nó lại fail ở đây:
[Paste error message]
```

---

# PHẦN 6: 7 BÀI TOÁN CODING MÀ CLAUDE GIẢI TỐT NHẤT

## 1. Code Review & Refactoring

**Prompt mẫu:**
```
Review code này và:
1. Tìm bugs tiềm ẩn
2. Suggest cách optimize
3. Check security issues
4. Suggest refactoring để code clean hơn
5. Viết lại code đã được refactor

[Paste code]
```

## 2. Generate Boilerplate Code

**Prompt mẫu:**
```
Tạo boilerplate cho:
- Next.js 14 project với TypeScript
- Cấu trúc folder: src/app, src/components, src/lib, src/types
- Setup: ESLint, Prettier, Tailwind CSS
- Include: Error boundary, Loading states, API routes structure
```

## 3. Write Tests

**Prompt mẫu:**
```
Viết unit tests cho function này:
[Paste function code]

Requirements:
- Test coverage > 90%
- Test cả happy path và edge cases
- Sử dụng Jest và React Testing Library
- Mock external dependencies
```

## 4. Debug Error Messages

**Prompt mẫu:**
```
Tôi gặp lỗi này:
[Paste error message và stack trace]

Code liên quan:
[Paste code]

Hãy:
1. Giải thích lỗi này là gì
2. Nguyên nhân tại sao
3. Cách fix
4. Cách prevent lỗi tương tự trong tương lai
```

## 5. API Integration

**Prompt mẫu:**
```
Tôi cần tích hợp API này:
[Paste API documentation hoặc endpoint]

Requirements:
- TypeScript types cho request/response
- Error handling
- Retry logic với exponential backoff
- Loading states
- Cache response (optional)

Tech stack: React, Axios, TypeScript
```

## 6. Database Queries Optimization

**Prompt mẫu:**
```
Query này chạy chậm:
[Paste SQL query]

Database: PostgreSQL
Table structure:
[Paste schema]

Hãy:
1. Phân tích tại sao chậm
2. Suggest cách optimize (index, query structure)
3. Viết lại query đã optimize
4. Estimate performance improvement
```

## 7. Documentation Generation

**Prompt mẫu:**
```
Tạo documentation cho API này:
[Paste API code]

Include:
- Endpoint description
- Request/Response format
- Example requests
- Error codes
- Authentication requirements
```

---

# PHẦN 7: SKILLS & CUSTOM INSTRUCTIONS

## Tạo Skills cho từng Project

Bạn có thể tạo nhiều Skills khác nhau cho các project khác nhau:

### Skill 1: Frontend Developer

```
Bạn là một senior frontend developer chuyên về:
- React, Next.js, TypeScript
- Tailwind CSS, shadcn/ui
- State management: Zustand
- Testing: Jest, React Testing Library

Code style:
- Functional components với hooks
- TypeScript strict mode
- Prefer composition over inheritance
- Mobile-first responsive design
- Accessibility (a11y) best practices
- Performance optimization (memo, useMemo, useCallback khi cần)

Khi code:
- Luôn suggest cách optimize bundle size
- Luôn suggest cách improve UX
- Luôn check accessibility
- Luôn viết tests
```

### Skill 2: Backend Developer

```
Bạn là một senior backend developer chuyên về:
- Node.js, Express, NestJS
- TypeScript
- PostgreSQL, MongoDB, Redis
- Docker, Kubernetes

Code style:
- RESTful API conventions
- Error handling với custom error classes
- Input validation với class-validator
- Logging với Winston
- Security: JWT, bcrypt, rate limiting
- Database: migrations, transactions

Khi code:
- Luôn suggest cách optimize performance
- Luôn check security vulnerabilities
- Luôn suggest cách scale
- Luôn viết integration tests
```

### Skill 3: Full-stack Developer

```
[Kết hợp cả 2 skills trên]

Thêm:
- Hiểu cách frontend và backend tương tác
- Suggest cách optimize API calls
- Suggest cách cache data
- Suggest cách handle real-time updates
```

## Cách sử dụng Skills

1. Tạo Skill trong Settings
2. Khi bắt đầu cuộc trò chuyện mới, chọn Skill phù hợp
3. Claude sẽ tự động áp dụng style và conventions từ Skill

> **MẸO:** Bạn có thể tạo Skill riêng cho mỗi project lớn, với tech stack và conventions cụ thể của project đó.

## Skills Ecosystem - Cộng đồng Skills mở

Ngoài việc tự tạo Skills, bạn có thể sử dụng các Skills có sẵn từ cộng đồng. Có 2 nền tảng chính:

### 1. Superpowers - Framework phát triển phần mềm với AI

**GitHub:** https://github.com/obra/superpowers

**Mô tả:** Superpowers là một framework và phương pháp phát triển phần mềm hoàn chỉnh cho coding agents, được xây dựng trên một bộ "skills" có thể kết hợp và các hướng dẫn ban đầu đảm bảo agent của bạn sử dụng chúng.

#### Đặc điểm chính:

- **Workflow tự động:** Khi bạn bắt đầu build, agent không chỉ nhảy vào code ngay. Thay vào đó, nó sẽ hỏi bạn đang thực sự muốn làm gì, tạo spec, trình bày design để bạn duyệt, sau đó mới implement.

- **Test-Driven Development:** Áp dụng RED-GREEN-REFACTOR cycle nghiêm ngặt. Viết test trước, xem nó fail, viết code tối thiểu, xem test pass, commit.

- **Subagent-Driven Development:** Agent tự động tạo subagents để làm từng task, review công việc của nhau, và tiếp tục làm việc tự động trong vài giờ.

#### Cài đặt:

**Claude Code (qua Plugin Marketplace):**
```
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

**Cursor (qua Plugin Marketplace):**
```
/plugin-add superpowers
```

**Codex:**
```
Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.codex/INSTALL.md
```

**OpenCode:**
```
Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.opencode/INSTALL.md
```

#### Skills có sẵn trong Superpowers:

**Testing:**
- `test-driven-development` - RED-GREEN-REFACTOR cycle

**Debugging:**
- `systematic-debugging` - 4-phase root cause process
- `verification-before-completion` - Đảm bảo bug đã được fix

**Collaboration:**
- `brainstorming` - Thiết kế và tinh chỉnh ý tưởng
- `writing-plans` - Tạo implementation plans chi tiết
- `executing-plans` - Thực thi theo batch với checkpoints
- `requesting-code-review` - Pre-review checklist
- `using-git-worktrees` - Phát triển song song trên nhiều branches
- `subagent-driven-development` - Fast iteration với two-stage review

**Meta:**
- `writing-skills` - Tạo skills mới theo best practices

#### Workflow cơ bản:

1. **brainstorming** - Kích hoạt trước khi viết code. Tinh chỉnh ý tưởng qua câu hỏi, khám phá alternatives, trình bày design theo từng phần để validation.

2. **using-git-worktrees** - Kích hoạt sau khi design được duyệt. Tạo workspace cô lập trên branch mới, chạy project setup, verify clean test baseline.

3. **writing-plans** - Kích hoạt với design đã duyệt. Chia công việc thành các task nhỏ (2-5 phút mỗi task). Mỗi task có file paths chính xác, code hoàn chỉnh, bước verification.

4. **subagent-driven-development** hoặc **executing-plans** - Kích hoạt với plan. Phân phối subagent mới cho mỗi task với two-stage review (spec compliance, sau đó code quality).

5. **test-driven-development** - Kích hoạt trong quá trình implementation. Áp dụng RED-GREEN-REFACTOR: viết test fail, xem nó fail, viết code tối thiểu, xem test pass, commit.

6. **requesting-code-review** - Kích hoạt giữa các tasks. Review theo plan, báo cáo issues theo mức độ nghiêm trọng. Critical issues chặn tiến trình.

7. **finishing-a-development-branch** - Kích hoạt khi tasks hoàn thành. Verify tests, trình bày options (merge/PR/keep/discard), cleanup worktree.

#### Ví dụ sử dụng:

```
Tôi muốn thêm feature user authentication vào project.

[Superpowers sẽ tự động:]
1. Hỏi bạn về requirements chi tiết
2. Tạo design document
3. Trình bày design để bạn duyệt
4. Tạo implementation plan chi tiết
5. Tự động implement với TDD
6. Review code
7. Hoàn thành branch
```

### 2. Skills.sh - Hệ sinh thái Skills mở

**Website:** https://skills.sh/

**Mô tả:** Skills.sh là hệ sinh thái Skills mở cho AI agents. Skills là các khả năng có thể tái sử dụng cho AI agents. Cài đặt chúng bằng một lệnh để tăng cường agents của bạn với kiến thức thủ tục.

#### Cài đặt Skills:

```bash
npx skills add <owner/repo>
```

Ví dụ:
```bash
npx skills add obra/superpowers
npx skills add wshobson/agents
```

#### Các Skills phổ biến cho Developer:

**Frontend:**
- `react-expert` - Chuyên gia React
- `nextjs-expert` - Chuyên gia Next.js
- `vue-expert` - Chuyên gia Vue.js
- `angular-component` - Angular components
- `tailwind-css-expert` - Tailwind CSS chuyên sâu

**Backend:**
- `nodejs-expert` - Node.js best practices
- `python-expert` - Python development
- `golang-project` - Go project structure
- `database-design` - Database design patterns

**Testing:**
- `javascript-testing-patterns` - Testing patterns cho JavaScript
- `test-driven-development` - TDD methodology

**DevOps:**
- `docker-expert` - Docker best practices
- `kubernetes-expert` - Kubernetes deployment
- `ci-cd-pipelines` - CI/CD setup

**Architecture:**
- `microservices-architecture` - Microservices patterns
- `api-design` - RESTful API design
- `system-design` - System design patterns

**Security:**
- `security-best-practices` - Security guidelines
- `authentication-patterns` - Auth patterns

#### Cách tìm Skills:

1. Truy cập https://skills.sh/
2. Tìm kiếm theo keyword (ví dụ: "react", "testing", "api")
3. Xem mô tả và số lượng stars
4. Cài đặt bằng lệnh: `npx skills add <owner/repo>`

#### Ví dụ sử dụng:

```bash
# Cài đặt React expert skills
npx skills add wshobson/react-expert

# Sau đó trong Claude, bạn có thể hỏi:
"Tạo component React với best practices"
# Claude sẽ tự động áp dụng React expert knowledge
```

### So sánh Superpowers vs Skills.sh

| Tính năng | Superpowers | Skills.sh |
|-----------|-------------|-----------|
| **Mục đích** | Framework phát triển phần mềm hoàn chỉnh | Hệ sinh thái Skills mở |
| **Cài đặt** | Plugin cho Claude Code/Cursor | npm package (`npx skills add`) |
| **Workflow** | Tự động hóa toàn bộ workflow | Skills riêng lẻ, linh hoạt |
| **TDD** | Bắt buộc, tích hợp sâu | Có skills riêng |
| **Subagents** | Có, tự động | Không |
| **Số lượng Skills** | ~10 skills chính | 200+ skills từ cộng đồng |
| **Phù hợp với** | Project lớn, cần workflow nghiêm ngặt | Project nhỏ, cần skills cụ thể |

### Khi nào dùng gì?

**Dùng Superpowers khi:**
- Bạn muốn workflow tự động hoàn chỉnh
- Project lớn, cần TDD nghiêm ngặt
- Cần subagent-driven development
- Muốn code review tự động

**Dùng Skills.sh khi:**
- Bạn cần skills cụ thể cho một task
- Muốn linh hoạt chọn skills
- Project nhỏ, không cần workflow phức tạp
- Muốn thử nhiều skills khác nhau

**Có thể dùng cả hai:**
- Superpowers cho workflow chính
- Skills.sh cho các skills bổ sung (ví dụ: `react-expert`, `testing-patterns`)

### Hướng dẫn sử dụng kết hợp

1. **Cài đặt Superpowers trước:**
   ```
   /plugin-add superpowers
   ```

2. **Cài đặt Skills bổ sung từ Skills.sh:**
   ```bash
   npx skills add wshobson/react-expert
   npx skills add wshobson/javascript-testing-patterns
   ```

3. **Sử dụng:**
   - Superpowers sẽ tự động quản lý workflow
   - Skills từ Skills.sh sẽ bổ sung kiến thức chuyên sâu

### Tài liệu tham khảo

- **Superpowers GitHub:** https://github.com/obra/superpowers
- **Superpowers Docs:** Xem trong repository
- **Skills.sh:** https://skills.sh/
- **Skills Registry:** Tìm kiếm skills trên skills.sh

---

# PHẦN 8: KỸ THUẬT NÂNG CAO

## 1. Code Review với AI

**Prompt mẫu:**
```
Đóng vai một senior code reviewer. Review code này:

[Paste code]

Hãy review theo các tiêu chí:
1. Code quality: Clean code principles
2. Performance: Có thể optimize không?
3. Security: Có vulnerabilities không?
4. Maintainability: Code có dễ maintain không?
5. Testing: Có đủ tests không?

Format output:
- ✅ Điểm tốt
- ⚠️ Cần cải thiện
- ❌ Vấn đề nghiêm trọng
- 💡 Suggestions
```

## 2. Refactoring với AI

**Prompt mẫu:**
```
Refactor code này để:
1. Code dễ đọc hơn
2. Dễ test hơn
3. Dễ maintain hơn
4. Performance tốt hơn

[Paste code]

Sau khi refactor, giải thích:
- Những gì đã thay đổi
- Tại sao thay đổi
- Trade-offs (nếu có)
```

## 3. Testing với AI

**Prompt mẫu:**
```
Viết comprehensive tests cho code này:

[Paste code]

Requirements:
- Unit tests cho từng function
- Integration tests cho API endpoints
- Test cả happy path và edge cases
- Test error handling
- Mock external dependencies
- Test coverage > 90%

Tech stack: Jest, React Testing Library (nếu là React)
```

## 4. Architecture Design với AI

**Prompt mẫu:**
```
Tôi cần thiết kế architecture cho:
- Feature: Real-time chat application
- Tech stack: Next.js, WebSocket, PostgreSQL, Redis
- Scale: 10,000 concurrent users

Hãy:
1. Đề xuất architecture
2. Vẽ diagram (mô tả bằng text)
3. Giải thích từng component
4. Suggest cách scale
5. Suggest cách handle failures
```

## 5. Performance Optimization

**Prompt mẫu:**
```
Code này chạy chậm:
[Paste code]

Performance metrics:
- Current: 2s load time
- Target: < 500ms

Hãy:
1. Phân tích bottleneck
2. Suggest cách optimize
3. Viết code đã optimize
4. Estimate performance improvement
```

---

# PHẦN 9: NHỮNG SAI LẦM PHỔ BIẾN VÀ CÁCH TRÁNH

## 1. Copy-paste code mà không hiểu

**Sai lầm:** Copy code từ AI rồi dùng luôn mà không đọc

**Hậu quả:** 
- Code có bug
- Code không phù hợp với project
- Không biết cách maintain

**Cách tránh:**
- Luôn đọc và hiểu code trước khi dùng
- Test code kỹ trước khi commit
- Hỏi AI giải thích code nếu không hiểu

## 2. Prompt quá mơ hồ

**Sai lầm:** "Tạo API cho tôi"

**Hậu quả:** AI generate code không đúng requirements

**Cách tránh:** Dùng công thức 4C (Context, Command, Constraints, Criteria)

## 3. Không cung cấp đủ context

**Sai lầm:** Chỉ paste code mà không nói về project, tech stack, requirements

**Hậu quả:** AI suggest giải pháp không phù hợp

**Cách tránh:** Luôn mô tả đầy đủ context trước khi hỏi

## 4. Tin tưởng AI 100%

**Sai lầm:** Nghĩ AI luôn đúng, không cần verify

**Hậu quả:** 
- Code có bug
- API không tồn tại
- Syntax sai

**Cách tránh:**
- Luôn verify với documentation
- Luôn test code
- Luôn review code

## 5. Không sử dụng Custom Instructions

**Sai lầm:** Không setup Custom Instructions, mỗi lần phải nhắc lại requirements

**Hậu quả:** Mất thời gian, code không consistent

**Cách tránh:** Setup Custom Instructions ngay từ đầu

## 6. Không iterate

**Sai lầm:** Lấy code đầu tiên rồi dùng luôn

**Hậu quả:** Code chưa tối ưu, chưa đúng requirements

**Cách tránh:** Luôn yêu cầu AI improve, refactor, optimize

---

# PHẦN 10: VÍ DỤ THỰC TẾ

## Ví dụ 1: Tạo API Endpoint mới

**Prompt:**
```
CONTEXT:
Project: E-commerce backend
Tech: Node.js, Express, TypeScript, PostgreSQL
Auth: JWT

COMMAND:
Tạo API endpoint POST /api/products để tạo sản phẩm mới

CONSTRAINTS:
- Validate input: name (required, string), price (required, number > 0), description (optional)
- Check authentication (JWT token)
- Check authorization (chỉ admin mới được tạo)
- Error handling đầy đủ
- Logging với Winston
- TypeScript types đầy đủ

CRITERIA:
- Code phải pass ESLint
- Phải có JSDoc comments
- Phải có unit tests
- Response format: { success: boolean, data: Product, message?: string }
```

**Kết quả:** AI sẽ generate:
- Route handler với validation
- TypeScript types
- Error handling
- Tests
- Documentation

## Ví dụ 2: Fix Bug

**Prompt:**
```
Tôi gặp bug này:

Error: Cannot read property 'map' of undefined
Stack trace: [paste stack trace]

Code:
[Paste code có bug]

Hãy:
1. Giải thích tại sao lỗi
2. Fix bug
3. Prevent lỗi tương tự (thêm validation, default values)
4. Viết test case cho bug này
```

## Ví dụ 3: Refactor Component

**Prompt:**
```
Refactor component React này:

[Paste component code - có thể là component dài, nhiều logic]

Yêu cầu:
1. Tách thành các component nhỏ hơn
2. Extract custom hooks cho logic
3. Optimize re-renders
4. Improve TypeScript types
5. Add error boundaries
6. Add loading states

Sau đó giải thích những gì đã thay đổi và tại sao.
```

---

# PHẦN 11: MỘT NGÀY LÀM VIỆC MINH HỌA

## Buổi sáng: Feature mới

**9:00 AM - Planning với AI**
```
Tôi cần implement feature: User có thể đổi mật khẩu

Requirements:
- Form: current password, new password, confirm password
- Validation: new password phải khác current, confirm phải match
- API: POST /api/auth/change-password
- Security: Hash password với bcrypt

Hãy:
1. Đề xuất implementation plan
2. List các files cần tạo/sửa
3. Suggest cách test
```

**9:30 AM - Implement Backend**
```
Tạo API endpoint theo plan trên:
[Paste requirements từ bước trước]

Tech: Node.js, Express, TypeScript, bcrypt
```

**10:30 AM - Implement Frontend**
```
Tạo form component cho đổi mật khẩu:
- React, TypeScript
- Form validation với react-hook-form
- UI: Tailwind CSS
- Error handling
- Success message
```

## Buổi chiều: Bug Fix & Optimization

**2:00 PM - Fix Bug**
```
Bug: API /api/products chậm khi query nhiều products

[Paste code API]
[Paste database schema]

Hãy:
1. Phân tích bottleneck
2. Suggest cách optimize (index, pagination, caching)
3. Implement solution
```

**3:00 PM - Code Review**
```
Review PR này:
[Paste code changes]

Check:
- Code quality
- Performance
- Security
- Tests
```

**4:00 PM - Documentation**
```
Tạo API documentation cho endpoints:
- GET /api/products
- POST /api/products
- PUT /api/products/:id
- DELETE /api/products/:id

Format: Markdown với examples
```

---

# PHỤ LỤC A: BỘ PROMPT MẪU

## 1. Tạo Component React

```
Tạo component [ComponentName] với:
- Props: [list props với types]
- Features: [list features]
- Styling: [Tailwind CSS / styled-components / etc]
- States: [loading, error, success]
- Accessibility: [a11y requirements]

Tech: React, TypeScript, [other libraries]
```

## 2. Tạo API Endpoint

```
Tạo API endpoint [METHOD] /api/[path] với:
- Authentication: [JWT / OAuth / etc]
- Authorization: [roles required]
- Validation: [input validation rules]
- Business logic: [describe logic]
- Response: [response format]

Tech: [Node.js / Python / etc], [framework]
```

## 3. Write Tests

```
Viết tests cho [function/component/API]:
- Unit tests: [requirements]
- Integration tests: [requirements]
- Edge cases: [list edge cases]
- Mock: [what to mock]

Tech: [Jest / Mocha / etc]
```

## 4. Debug Error

```
Lỗi: [error message]
Stack trace: [stack trace]
Code: [paste code]
Environment: [Node version, OS, etc]

Hãy:
1. Giải thích lỗi
2. Nguyên nhân
3. Cách fix
4. Cách prevent
```

## 5. Optimize Performance

```
Code này chạy chậm:
[Paste code]

Metrics:
- Current: [current performance]
- Target: [target performance]

Hãy optimize và giải thích.
```

## 6. Refactor Code

```
Refactor code này để:
- Dễ đọc hơn
- Dễ test hơn
- Dễ maintain hơn
- Performance tốt hơn

[Paste code]
```

## 7. Generate Documentation

```
Tạo documentation cho:
- [API / Component / Library]

Include:
- Overview
- Usage examples
- API reference
- Error handling
- Best practices
```

---

# PHỤ LỤC B: TỪ ĐIỂN THUẬT NGỮ AI CHO DEVELOPER

## Prompt Engineering Terms

- **Prompt:** Câu lệnh/đoạn văn bạn viết để yêu cầu AI làm gì
- **Context Window:** Số lượng token AI có thể "nhớ" trong một cuộc trò chuyện
- **Token:** Đơn vị đo lường (1 token ≈ 0.75 từ tiếng Anh hoặc 1-2 từ tiếng Việt)
- **Hallucination:** Khi AI tạo ra thông tin không đúng (ví dụ: API không tồn tại, syntax sai)
- **Temperature:** Tham số điều chỉnh độ "sáng tạo" của AI (0 = chính xác, 1 = sáng tạo)
- **Few-shot Learning:** Cho AI xem vài ví dụ trước khi yêu cầu làm task tương tự

## Claude-specific Terms

- **Opus:** Phiên bản AI thông minh nhất của Claude
- **Sonnet:** Phiên bản AI cân bằng giữa tốc độ và chất lượng
- **Haiku:** Phiên bản AI nhanh nhất, phù hợp task đơn giản
- **Skills / Custom Instructions:** Tính năng cho phép "dạy" Claude code theo style của bạn
- **Memory:** Tính năng cho phép Claude nhớ thông tin qua các cuộc trò chuyện
- **Projects:** Tính năng chia sẻ cuộc trò chuyện giữa các thành viên trong team

## Best Practices Terms

- **Iteration:** Lặp lại - yêu cầu AI improve code nhiều lần
- **Code Review:** Để AI review code như một senior developer
- **Refactoring:** Yêu cầu AI viết lại code để tốt hơn nhưng giữ nguyên functionality
- **Pair Programming:** Dùng AI như một pair programming partner

---

# LỜI KẾT

## AI không phải phép màu. AI là công cụ khuếch đại.

Developer giỏi fundamentals dùng AI sẽ code nhanh gấp 3 lần và ít bug hơn. Developer giỏi architecture dùng AI sẽ thiết kế hệ thống tốt gấp 5 lần. Nhưng AI không thể thay bạn hiểu business logic, không thể thay bạn ra quyết định technical, và không thể thay bạn chịu trách nhiệm về code.

**Bắt đầu từ việc nhỏ:** Ngày mai, thay vì tự viết function đầu tiên trong ngày, hãy thử nhờ Claude viết nháp trước. Rồi bạn review và chỉnh sửa. Chỉ cần 1 tuần làm vậy, bạn sẽ thấy sự khác biệt.

---

**Tài liệu này được viết dựa trên kinh nghiệm thực tế sử dụng Claude AI cho development.**

**Phiên bản:** Tháng 2/2026  
**Dành cho:** Developer & Lập trình viên

---

# TÀI LIỆU THAM KHẢO

- Claude Documentation: docs.claude.com
- Prompt Engineering Guide: docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview
- Skills Guide: docs.claude.com/en/docs/claude-ai/skills
- Claude Pricing: claude.com/pricing
- Support Center: support.claude.com

---

**Lưu ý:** Tài liệu này là bản chuyển đổi từ tài liệu gốc dành cho CEO/Manager/Marketer sang phiên bản dành cho Developer. Nội dung đã được điều chỉnh để phù hợp với công việc lập trình và development.
