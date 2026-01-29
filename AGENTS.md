# AGENTS.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a vanilla JavaScript (ES6 modules) frontend for an educational community platform. The application provides user authentication, post browsing with infinite scroll, post creation/editing, comments, and user profile management. It uses a component-based architecture with no framework, communicating with a REST API backend running on port 3000.

## Development Commands

### Running the Application
```bash
# Development with auto-reload
npm run dev

# Production
npm start
```

The frontend server runs on port 8080 by default and serves static files from the project root.

## Architecture

### Component-Based Architecture Without a Framework
The application uses vanilla JavaScript with ES6 modules organized into components, but does NOT use React, Vue, or any framework. Components are functions that return DOM elements (not JSX):

**component/**: Reusable UI components that return DOM elements or HTML strings
- `header/header.js`: Returns a header DOM element with navigation and dropdown menu
- `board/boardItem.js`: Returns an HTML string for board list items
- `comment/comment.js`: Comment display component
- `dialog/dialog.js`: Modal dialog component

**html/**: Static HTML pages that load JavaScript modules
- Each page loads a corresponding JS file from `js/` directory via `<script type="module">`
- Pages include: index.html (main board list), board.html (post detail), board-write.html (create/edit posts), login.html, signup.html, modifyInfo.html, modifyPassword.html

**js/**: Page-level JavaScript that initializes and orchestrates components
- Files follow pattern: `<page-name>.js` (e.g., `index.js`, `board.js`, `login.js`)
- Each file typically has an `init()` function that runs on page load
- Handles authentication checks, data fetching, event binding, and component rendering

**api/**: API request functions that communicate with the backend
- All functions use native `fetch()` API (no axios)
- Functions return raw fetch Response objects; callers handle JSON parsing
- Naming pattern: `<resource>Request.js` (e.g., `loginRequest.js`, `boardRequest.js`)

**utils/**: Shared utility functions
- `function.js`: Contains cookie management, authentication, validation, and image processing utilities

**css/**: Styles for pages and components
- Page-specific styles: `index.css`, `board.css`, `board-write.css`, `login.css`
- Component styles co-located with components (e.g., `component/board/boardItem.css`)
- Common styles in `css/common/`

### Key Architectural Patterns

**Dynamic Backend URL Resolution**: The `getServerUrl()` function in `utils/function.js` detects the hostname and returns `http://localhost:3000` for localhost, or `http://${host}:3000` for other hostnames. This allows the frontend to work in different environments without configuration changes.

**Session-Based Authentication**: Authentication uses cookies (`session` and `userId`) set by the backend. The `authCheck()` function in `utils/function.js` validates the session on protected pages by calling `/users/auth/check` with session/userId headers. If validation fails, the user is redirected to `/html/login.html`.

**Component Rendering Pattern**: There are two component patterns in this codebase:
1. **DOM Element Components** (e.g., `Header`): Return actual DOM elements created via `document.createElement()`. Used when components need to be dynamically inserted or when event listeners must be attached.
2. **HTML String Components** (e.g., `BoardItem`): Return HTML strings that are inserted via `innerHTML`. Used for list items and simpler display-only components.

**Infinite Scroll Implementation**: The main board list (`js/index.js`) implements infinite scroll by listening to the window scroll event. When the user scrolls to 90% of the page height, it fetches the next batch of posts (5 items per load, starting at offset 5) and appends them to the board list.

**Form Validation Pattern**: All forms implement real-time validation using the validation utilities from `utils/function.js`:
- `validEmail()`: Standard email regex validation
- `validPassword()`: 8-20 chars, requires uppercase, lowercase, digit, and special character
- `validNickname()`: 2-10 Korean/English/numeric characters
Validation typically disables submit buttons until all fields are valid.

**Image Processing**: The `fileToBase64()` function in `utils/function.js` converts uploaded images to base64 and optionally resizes them to 1/4 size for thumbnails. This is used for profile pictures and post attachments.

**Routing**: The application uses traditional multi-page architecture. Navigation is handled via standard `<a>` tags and `location.href` assignments. There is no client-side router.

### API Communication Pattern

All API requests follow this pattern:
```javascript
import { getServerUrl, getCookie } from '../utils/function.js';

const result = await fetch(`${getServerUrl()}/endpoint`, {
    method: 'GET/POST/PUT/DELETE',
    headers: {
        'Content-Type': 'application/json', // for POST/PUT with JSON body
        session: getCookie('session'),      // authentication
        userId: getCookie('userId'),        // authentication
    },
    body: JSON.stringify(data) // for POST/PUT requests
});
```

The backend expects `session` and `userId` headers (not `userid`) for authenticated requests.

## Git Commit Message Convention

This project follows a Korean commit message convention (defined in `.gitmessage.txt`):

**주제 (Subject) types:**
- `feat`: 새로운 기능 추가 (new feature)
- `fix`: 버그 수정 (bug fix)
- `docs`: 문서 수정 (documentation)
- `style`: 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우 (formatting, no code change)
- `comment`: 주석 추가 및 변경 (comment changes)
- `remove`: 파일, 폴더 삭제 (file/folder deletion)
- `rename`: 파일, 폴더명 수정 (rename)

**꼬리말 (Footer) types:**
- `resolve`: 단일 이슈 해결 (resolves single issue)
- `#ISSUE-NUMBER`: 이슈 연결 (link to issue)

When making commits, include co-author attribution:
```
Co-Authored-By: Warp <agent@warp.dev>
```

## Common Development Workflows

### Adding a New Page
1. Create HTML file in `html/` directory with `<script type="module">` tag
2. Create corresponding JavaScript file in `js/` directory with `init()` function
3. Create corresponding CSS file in `css/` directory
4. If authentication is required, call `authCheck()` in the init function
5. Add navigation links from existing pages if needed

### Adding API Integration
1. Create or update request function in `api/` directory
2. Import `getServerUrl()` and `getCookie()` from `utils/function.js`
3. Use native fetch API with proper headers (session, userId for authenticated requests)
4. Return the raw fetch Response; let the caller handle JSON parsing and error checking

### Modifying Components
- For DOM element components: Modify the function to return updated DOM elements
- For HTML string components: Modify the function to return updated HTML strings
- If adding event listeners, prefer DOM element components over HTML string components
- Component styles are co-located with the component (e.g., `component/header/header.css`)

## Security and Best Practices

**Cookie Management**: The application uses custom cookie utilities (`setCookie`, `getCookie`, `deleteCookie`) in `utils/function.js`. Cookies are used for session management, not localStorage.

**XSS Prevention**: When rendering user-generated content, use `textContent` instead of `innerHTML` to prevent XSS attacks. Only use `innerHTML` for trusted HTML strings from components.

**Image Handling**: The application serves user-uploaded images from the backend at `${getServerUrl()}/path/to/image`. Default profile image is at `../public/image/profile/default.jpg`.

**Session Validation**: Protected pages should call `authCheck()` in their init function. This redirects unauthenticated users to login page automatically.

## Backend Integration Notes

The backend API runs on port 3000 and expects:
- Session-based authentication via `session` and `userId` headers
- JSON request bodies for POST/PUT requests
- The backend returns responses in format: `{ message: string, data: any }` for success or `{ error: { message: string, data: null } }` for errors

Main API endpoints used by this frontend:
- `GET /posts?offset=<n>&limit=<m>`: Paginated post list
- `GET /posts/:id`: Single post detail with comments
- `POST /posts`: Create new post
- `PUT /posts/:id`: Update post
- `DELETE /posts/:id`: Delete post
- `POST /posts/:id/comments`: Add comment
- `GET /posts/:id/comments`: Get comments for post
- `POST /users/login`: Login
- `POST /users/signup`: Create account
- `GET /users/auth/check`: Validate session
- `GET /users/:id`: Get user info
- `PUT /users/:id`: Update user profile
- `PUT /users/:id/password`: Change password

## Testing Notes

There are no automated tests currently in this project. When adding tests, consider using a testing framework like Jest or Vitest for JavaScript module testing.
