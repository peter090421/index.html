# index.html
모프 계산기
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>크레스티드게코 유전 계산기</title>
<style>
  :root{
    --card-bg:#fff;
    --bg:#f4f6fb;
    --primary:#3b6ec7;
    --text:#111;
  }
  html,body{height:100%;margin:0;background:var(--bg);color:var(--text);font-family:Inter,system-ui,-apple-system,'Noto Sans KR',sans-serif}
  .wrap{max-width:880px;margin:28px auto;padding:18px}
  .card{background:var(--card-bg);border-radius:12px;padding:18px;box-shadow:0 6px 20px rgba(20,30,50,0.08)}
  h1{margin:4px 0 12px;font-size:1.5rem;text-align:center}
  .cols{display:flex;gap:16px;flex-wrap:wrap}
  .col{flex:1;min-width:220px}
  label{display:block;font-weight:600;margin-bottom:8px}
  select{width:100%;height:220px;border-radius:10px;border:1px solid #ddd;padding:10px;font-size:0.95rem;background:#fff}
  button{width:100%;padding:12px;border-radius:10px;border:0;background:var(--primary);color:#fff;font-weight:700;margin-top:14px;cursor:pointer}
  .result{margin-top:14px;background:#fbfdff;padding:12px;border-radius:10px;border:1px solid #e6eefb;white-space:pre-wrap}
  .hint{font-size:0.9rem;color:#555;margin-top:8px}
  /* 모바일에서 선택 박스 높이 줄임 */
  @media (max-width:520px){
    select{height:160px}
    .cols{flex-direction:column}
  }
</style>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <h1>크레스티드게코 유전 계산기</h1>

      <div class="cols">
        <div class="col">
          <label>아빠 (여러 개 선택 가능)</label>
          <select id="father" multiple size="10" aria-label="아빠 특성 선택"></select>
          <div class="hint">선택하면 관련 모프는 같은 칸에서 비활성화됩니다.</div>
        </div>

        <div class="col">
          <label>엄마 (여러 개 선택 가능)</label>
          <select id="mother" multiple size="10" aria-label="엄마 특성 선택"></select>
          <div class="hint">선택 해제하면 다시 활성화됩니다.</div>
        </div>
      </div>

      <button id="run">결과 보기</button>

      <div id="output" class="result" aria-live="polite">아빠와 엄마의 특성을 선택한 뒤 '결과 보기'를 눌러주세요.</div>
    </div>
  </div>

<script>
/* ---- 모프 목록과 그룹 규칙 ----
   필요한 다른 조합/그룹 있으면 추가하면 됨 */
const TRAITS = [
  "노멀",
  "아잔틱","헷아잔틱",
  "초초","헷초초",
  "팬텀","헷팬텀",
  "세이블","슈퍼세이블",
  "카푸치노","슈퍼카푸치노",
  "릴리","슈퍼릴리(치사유전)",
  "하이포","핑키",
  "루왁","프랍","설악"
];

// 그룹: 특정 항목을 선택하면 비활성화할 관련 목록
const GROUPS = {
  "카푸치노": ["카푸치노","슈퍼카푸치노","프랍","루왁","설악"],
  "슈퍼카푸치노": ["카푸치노","슈퍼카푸치노","프랍","루왁","설악"],
  "프랍": ["카푸치노","슈퍼카푸치노","프랍","루왁","설악","릴리"],
  "루왁": ["카푸치노","슈퍼카푸치노","프랍","루왁","설악","세이블"],
  "릴리": ["릴리","슈퍼릴리(치사유전)","프랍","설악"],
  "슈퍼릴리(치사유전)": ["릴리","슈퍼릴리(치사유전)","프랍","설악"],
  "세이블": ["세이블","슈퍼세이블","루왁"],
  "슈퍼세이블": ["세이블","슈퍼세이블","루왁"]
};

/* 셋업: select에 옵션 추가 */
function addOptions(selectEl){
  TRAITS.forEach(t => {
    const opt = document.createElement("option");
    opt.value = t; opt.text = t;
    selectEl.add(opt);
  });
}

const fatherSel = document.getElementById("father");
const motherSel = document.getElementById("mother");
addOptions(fatherSel);
addOptions(motherSel);

/* 선택 변경 시 동일 셀렉트 안에서 관련 항목 비활성화 처리 */
function updateDisable(selectEl){
  const selected = Array.from(selectEl.selectedOptions).map(o=>o.value);
  const ban = new Set();

  selected.forEach(s=>{
    if(GROUPS[s]) GROUPS[s].forEach(x=>ban.add(x));
  });

  for(const opt of selectEl.options){
    // 선택된 항목은 항상 활성 상태로 유지 (선택 해제는 사용자가 직접 가능)
    if(selected.includes(opt.value)) { opt.disabled = false; continue; }
    opt.disabled = ban.has(opt.value);
  }
}

/* 이벤트 연결 (선택 변경 시) */
fatherSel.addEventListener("change", ()=> updateDisable(fatherSel));
motherSel.addEventListener("change", ()=> updateDisable(motherSel));

/* 결과 계산 (간단: 가능한 조합을 나열하고 각각 균등 확률 표시)
   너가 원하면 실제 유전형 모델(헷/동형/우성/열성 인정)으로 계산하도록 개선 가능 */
document.getElementById("run").addEventListener("click", ()=>{
  const father = Array.from(fatherSel.selectedOptions).map(o=>o.value);
  const mother = Array.from(motherSel.selectedOptions).map(o=>o.value);
  const out = document.getElementById("output");

  if(father.length === 0 || mother.length === 0){
    out.textContent = "아빠와 엄마의 유전(모프)을 각각 최소 하나씩 선택해주세요.";
    return;
  }

  // 가능한 조합 (중복 제거 없이 모든 쌍)
  const combos = [];
  father.forEach(f=>{
    mother.forEach(m=>{
      combos.push(f + " × " + m);
    });
  });

  const p = (100 / combos.length);
  const lines = combos.map(c => `${p.toFixed(2)}%  —  ${c}`);
  out.textContent = "가능한 조합 수: " + combos.length + "\\n\\n" + lines.join("\\n");
});
</script>
</body>
</html>
