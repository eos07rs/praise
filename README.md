# 콘티 노트

더라이프 젊은이 찬양팀의 찬양 보관함 · 콘티 · 악보 뷰어. 빌드 없이 `index.html` 하나로 동작하고, Firebase Firestore로 기기 간 실시간 동기화합니다.

## 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 앱 전체 (UI + 로직) |
| `sw.js` | 서비스 워커: 오프라인에서도 앱이 열리게 캐시 |
| `manifest.webmanifest`, `icons/` | 홈 화면 설치(PWA) |
| `firestore.rules` | Firestore 보안 규칙. Firebase 콘솔 → Firestore → 규칙에 붙여넣고 게시 |
| `REVIEW.md` | 검수·개선 보고서 |

## 데이터 구조

```
praisenote_rooms/{방 코드}/
  categories/{id}  { name, color, order }
  songs/{id}       { title, key, bpm, categoryIds[], link, songForm, notes, sheets: [{ id, name, url? }], createdAt, updatedAt }
  sheets/{id}      { songId, src(data:image/jpeg), name, w, h, createdAt }   // 악보 1장 = 문서 1개, 볼 때만 로드
  setlists/{id}    { date, title, entries: { [uid]: { songId, memo, order, key? } }, createdAt, updatedAt }
```

예전 형식(`songs.sheetImages[]`, `setlists.items[]`)도 읽을 수 있고, 수정하면 새 형식으로 바뀝니다.

## 개발 메모

- 스타일은 Tailwind CSS v4 브라우저 빌드(`@tailwindcss/browser@4`)를 씁니다. 색·글자 크기는 `index.html` 머리의 `@theme` 블록에서 바꿉니다.
- 아이콘은 Lucide `0.468.0`으로 고정했습니다.
- 인라인 `onclick`에 값을 넣을 때는 반드시 `jsArg()`를, HTML에는 `escapeHtml()`을, 링크에는 `safeUrl()`을 씁니다.
- 로컬에서 볼 때는 `python3 -m http.server` 등으로 띄우세요(서비스 워커는 https 또는 localhost에서만 동작).
