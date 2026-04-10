# STUDENT RECORD SYSTEM: Merge Sort Web Application

**Developer:** Teererai Kagura | **Course:** Data Structures & Algorithms  
**Stack:** HTML5 + CSS3 + Vanilla JavaScript | **Hosting:** GitHub Pages

---

## 1. Project Overview
The Student Record System is a browser-based **Single Page Application (SPA)** built as a DSA mini-project. It demonstrates the **Merge Sort algorithm** applied to real student data, featuring full CRUD operations, live search, and persistent storage—all contained within a single `index.html` file. 

**Zero dependencies. No frameworks. No installation required.**

---

## 2. Tech Stack
| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Structure** | HTML5 | Page layout and DOM elements |
| **Styling** | CSS3 + CSS Variables | Dark theme, animations, responsive layout |
| **Logic** | Vanilla JavaScript (ES6+) | Merge Sort, rendering, state management |
| **Fonts** | Google Fonts (CDN) | Space Mono + DM Sans typefaces |
| **Storage** | localStorage (Browser API) | Persistent records across sessions |
| **Hosting** | GitHub Pages | Free static hosting with a public URL |

---

## 3. Features

### 3.1 Core Features
* **Dashboard:** Live statistics including total students, class average, highest mark, and top student.
* **Add Student:** Full validation, duplicate ID detection, and marks range enforcement (0–100).
* **Sort by Marks:** Merge Sort implementation (descending) for instant performance results.
* **Sort by Name:** Case-insensitive Merge Sort (ascending) for alphabetical organization.
* **Rankings:** Automatic Gold, Silver, and Bronze medal generation based on algorithm output.
* **Live Search:** Real-time table filtering on every keystroke.
* **Toast Notifications:** Non-intrusive slide-up feedback for every user action.

---

## 4. Code Logic

### 4.1 The Merge Sort Algorithm
This is a direct JavaScript port of `merge_sort.py`. It utilizes a **Divide and Conquer** strategy.

```javascript
function mergeSort(arr, sortByMarks) {
  if (arr.length <= 1) return arr; // Base case
  const mid = Math.floor(arr.length / 2); // Divide
  const left = mergeSort(arr.slice(0, mid), sortByMarks);
  const right = mergeSort(arr.slice(mid), sortByMarks);
  return merge(left, right, sortByMarks); // Conquer
}
