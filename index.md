<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{ page.title | default: "ห้องสมุดธรรมะ" }}</title>
  <link rel="preconnect" href="https://googleapis.com">
  <link rel="preconnect" href="https://gstatic.com" crossorigin>
  <link href="https://googleapis.com" rel="stylesheet">
  <link rel="stylesheet" href="{{ '/assets/css/style.css' | relative_url }}">
  <style>
    .custom-search-box { margin: 2em 0; }
    .custom-search-input {
      width: 100%; padding: 12px 16px; font-size: 16px;
      border-radius: 8px; border: 1px solid #b5ae9c; box-sizing: border-box;
    }
    .search-status { margin-top: 10px; font-size: 0.9em; opacity: 0.85; }
    .search-result-item { padding: 16px 0; border-bottom: 1px solid #bfb8a6; }
    .book-badge {
      display: inline-block; font-size: 0.8em; padding: 2px 8px;
      border-radius: 4px; background: #cfc9b8; margin-bottom: 4px; font-weight: bold;
    }
    body.dark-mode .book-badge { background: #33302b; color: #e0a958; }
    .search-result-chapter { font-size: 1.15em; font-weight: bold; text-decoration: none; display: block; }
    .search-sub-item { margin-left: 16px; margin-top: 8px; }
    .search-sub-title { font-weight: bold; font-size: 0.95em; text-decoration: none; display: block; }
    .search-excerpt { font-size: 0.92em; line-height: 1.6; margin-top: 2px; opacity: 0.9; }
    mark.hl { background-color: #fff3b0; color: #000; padding: 0 3px; border-radius: 3px; }
    body.dark-mode mark.hl { background-color: #e3b341; color: #000; }
  </style>
</head>
<body>
  <div class="container-lg px-3 my-5 markdown-body">
    <header style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1em; padding-bottom: 1em; border-bottom: 1px solid #bfb8a6;">
      <div>
        <h1 style="margin: 0; font-size: 1.8em;">ห้องสมุดธรรมะ</h1>
        <div style="opacity: 0.85;">Open-Dhamma-Texts</div>
      </div>
      <button id="theme-btn" class="theme-toggle">🌙 โหมดมืด</button>
    </header>

    <div class="custom-search-box">
      <input type="text" id="search-input" class="custom-search-input" placeholder="ค้นหาคำศัพท์ธรรมะข้ามหนังสือทุกเล่มในห้องสมุด...">
      <div id="search-status" class="search-status"></div>
      <div id="search-results"></div>
    </div>

    <main>
      {{ content }}
    </main>
  </div>

  <script>
    const BOOKS = [
      { title: "คัมภีร์วิสุทธิมรรค", repoUrl: "/visuddhimagga-thai-md" },
      // { title: "หลวงปู่สิม พุทฺธาจาโร", repoUrl: "/luangpu-sim" }
    ];

    const themeBtn = document.getElementById('theme-btn');
    if (localStorage.getItem('theme') === 'dark') {
      document.body.classList.add('dark-mode');
      themeBtn.textContent = '☀️ โหมดสว่าง';
    }
    themeBtn.addEventListener('click', () => {
      document.body.classList.toggle('dark-mode');
      const isDark = document.body.classList.contains('dark-mode');
      localStorage.setItem('theme', isDark ? 'dark' : 'light');
      themeBtn.textContent = isDark ? '☀️ โหมดสว่าง' : '🌙 โหมดมืด';
    });

    let globalIndex = [];
    Promise.all(BOOKS.map(book => 
      fetch(`${book.repoUrl}/search.json`)
        .then(res => res.json())
        .then(data => data.map(item => {
          const lines = item.content.split('\n');
          let chapterTitle = item.name.replace('.md', '');
          const sections = [];
          let currentSec = { heading: '', text: [] };

          lines.forEach(line => {
            const trimmed = line.trim();
            if (/^\[\^[^\]]+\]:/.test(trimmed)) return;
            const h1 = trimmed.match(/^#\s+(.+)/);
            const hSub = trimmed.match(/^#{2,4}\s+(.+)/);
            if (h1) chapterTitle = h1[1].trim();
            else if (hSub) {
              if (currentSec.heading || currentSec.text.length) sections.push(currentSec);
              currentSec = { heading: hSub[1].trim(), text: [] };
            } else if (trimmed && trimmed !== '---' && trimmed !== '***') {
              const cleanText = trimmed.replace(/\[\^[^\]]+\]/g, '').replace(/[*_`>]/g, '').trim();
              if (cleanText) currentSec.text.push(cleanText);
            }
          });
          if (currentSec.heading || currentSec.text.length) sections.push(currentSec);
          return { bookTitle: book.title, url: item.url, chapterTitle, sections };
        }))
        .catch(() => [])
    )).then(results => {
      globalIndex = results.flat();
    });

    function highlight(text, query) {
      const escaped = query.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
      return text.replace(new RegExp(`(${escaped})`, 'gi'), '<mark class="hl">$1</mark>');
    }

    function getSnippet(fullText, query) {
      const idx = fullText.toLowerCase().indexOf(query.toLowerCase());
      if (idx === -1) return '';
      const start = Math.max(0, idx - 60);
      const end = Math.min(fullText.length, idx + query.length + 100);
      return (start > 0 ? '...' : '') + fullText.slice(start, end) + (end < fullText.length ? '...' : '');
    }

    const searchInput = document.getElementById('search-input');
    const searchStatus = document.getElementById('search-status');
    const searchResults = document.getElementById('search-results');

    searchInput.addEventListener('input', () => {
      const q = searchInput.value.trim();
      searchResults.innerHTML = '';
      if (!q) { searchStatus.textContent = ''; return; }

      const matches = [];
      globalIndex.forEach(doc => {
        let score = 0;
        const matchedSubs = [];
        if (doc.chapterTitle.includes(q)) score += 50;

        doc.sections.forEach(sec => {
          const joinedText = sec.text.join(' ');
          const inHead = sec.heading.includes(q);
          const inBody = joinedText.includes(q);
          if (inHead || inBody) {
            if (inHead) score += 20;
            if (inBody) score += 5;
            matchedSubs.push({
              heading: sec.heading,
              snippet: inBody ? getSnippet(joinedText, q) : joinedText.slice(0, 120) + '...'
            });
          }
        });

        if (score > 0) {
          matches.push({ bookTitle: doc.bookTitle, url: doc.url, chapterTitle: doc.chapterTitle, score, subs: matchedSubs.slice(0, 2) });
        }
      });

      matches.sort((a, b) => b.score - a.score);
      searchStatus.textContent = matches.length ? `พบ ${matches.length} แห่งในห้องสมุดสำหรับคำว่า "${q}"` : `ไม่พบคำว่า "${q}" ในห้องสมุดธรรมะ`;

      matches.forEach(m => {
        const div = document.createElement('div');
        div.className = 'search-result-item';
        let subHtml = m.subs.map(s => {
          const jumpUrl = s.heading ? `${m.url}#${encodeURIComponent(s.heading)}` : m.url;
          return `
            <div class="search-sub-item">
              ${s.heading ? `<a href="${jumpUrl}" class="search-sub-title">↳ ${highlight(s.heading, q)}</a>` : ''}
              <div class="search-excerpt">${highlight(s.snippet, q)}</div>
            </div>
          `;
        }).join('');
        div.innerHTML = `
          <span class="book-badge">${m.bookTitle}</span>
          <a href="${m.url}" class="search-result-chapter">${highlight(m.chapterTitle, q)}</a>
          ${subHtml}
        `;
        searchResults.appendChild(div);
      });
    });
  </script>
</body>
</html>
