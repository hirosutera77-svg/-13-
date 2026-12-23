<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>日の呼吸（ヒノカミ神楽）コンボ検証プロトタイプ</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; }
  body {
    background: #0d0707;
    color: #fff3e0;
    font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", "Meiryo", sans-serif;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    padding: 10px;
    overflow-x: hidden;
  }
  #app {
    width: 100%;
    max-width: 1120px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: linear-gradient(90deg, #1f0a0a, #2e0f0a, #1f0a0a);
    border: 1px solid #6b2416;
    border-radius: 8px;
    padding: 8px 14px;
    flex-wrap: wrap;
    gap: 8px;
  }
  header h1 {
    font-size: 16px;
    letter-spacing: 0.08em;
    color: #ffca64;
    text-shadow: 0 0 10px rgba(255, 110, 20, 0.7);
  }
  .controls {
    display: flex;
    gap: 8px;
    align-items: center;
  }
  button.ctrl-btn {
    background: linear-gradient(180deg, #8b1e10, #4e0e08);
    color: #fff3d6;
    border: 1px solid #ff944d;
    border-radius: 6px;
    padding: 6px 14px;
    font-size: 13px;
    font-weight: bold;
    cursor: pointer;
    transition: transform 0.08s, filter 0.15s;
    box-shadow: 0 0 8px rgba(255, 90, 20, 0.35);
  }
  button.ctrl-btn:hover { filter: brightness(1.2); }
  button.ctrl-btn:active { transform: scale(0.96); }
  button.ctrl-btn.active {
    background: linear-gradient(180deg, #ff7b00, #a81c00);
    box-shadow: 0 0 16px rgba(255, 180, 40, 0.9);
  }
  button.ctrl-btn.reset {
    background: #2b1d1d;
    border-color: #775555;
    box-shadow: none;
  }
  .stage-wrap {
    position: relative;
    width: 100%;
    border: 2px solid #752717;
    border-radius: 8px;
    overflow: hidden;
    background: #140808;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.8);
  }
  canvas {
    display: block;
    width: 100%;
    height: auto;
    aspect-ratio: 1100 / 500;
  }
  /* 12型チェックリスト HUD */
  .checklist {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 4px;
    background: #1a0b09;
    border: 1px solid #591f14;
    border-radius: 6px;
    padding: 6px;
  }
  .check-item {
    text-align: center;
    font-size: 11px;
    padding: 4px 2px;
    border-radius: 4px;
    background: #2a1512;
    color: #8f6b63;
    border: 1px solid #3f211c;
    transition: all 0.15s;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }
  .check-item.lit {
    background: linear-gradient(180deg, #ff9900, #c42300);
    color: #fffde6;
    border-color: #ffe082;
    font-weight: bold;
    box-shadow: 0 0 10px rgba(255, 120, 20, 0.85);
    transform: translateY(-1px);
  }
  .check-item.last {
    border-color: #ffffff;
    box-shadow: 0 0 14px rgba(255, 220, 120, 1);
  }
  /* 技ボタン群 */
  .move-grid {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 6px;
  }
  .move-btn {
    background: linear-gradient(180deg, #2d1410, #1a0b08);
    border: 1px solid #6b2c1d;
    border-radius: 6px;
    padding: 7px 6px;
    color: #ffd8b0;
    cursor: pointer;
    text-align: left;
    transition: all 0.1s;
    position: relative;
  }
  .move-btn:hover {
    border-color: #ff9f43;
    background: linear-gradient(180deg, #471d14, #260e0a);
  }
  .move-btn:active, .move-btn.pressed {
    transform: scale(0.96);
    border-color: #fff0b3;
    box-shadow: 0 0 12px rgba(255, 120, 20, 0.8);
  }
  .move-btn.used {
    border-color: #ff8c00;
    background: linear-gradient(180deg, #5c1e0c, #2d0d06);
  }
  .move-btn.disabled {
    opacity: 0.45;
  }
  .move-key {
    display: inline-block;
    background: #592014;
    color: #ffd580;
    font-size: 11px;
    font-weight: bold;
    padding: 1px 5px;
    border-radius: 3px;
    margin-right: 4px;
    border: 1px solid #a8482d;
  }
  .move-name {
    font-size: 13px;
    font-weight: bold;
    color: #fff2dc;
  }
  .move-role {
    display: block;
    font-size: 10px;
    color: #d19c8a;
    margin-top: 2px;
  }
  @media (max-width: 900px) {
    .move-grid { grid-template-columns: repeat(4, 1fr); }
    .checklist { grid-template-columns: repeat(6, 1fr); }
  }
  @media (max-width: 560px) {
    .move-grid { grid-template-columns: repeat(3, 1fr); }
  }
</style>
</head>
<body>
<div id="app">
  <header>
    <h1>☀ 日の呼吸（ヒノカミ神楽）コンボ検証プロトタイプ</h1>
    <div class="controls">
      <button id="btn-yoriichi" class="ctrl-btn">▶ 縁一モード（自動実演）</button>
      <button id="btn-reset" class="ctrl-btn reset">↺ リセット</button>
    </div>
  </header>

  <div class="stage-wrap">
    <canvas id="game" width="1100" height="500"></canvas>
  </div>

  <div id="checklist" class="checklist"></div>
  <div id="move-grid" class="move-grid"></div>
</div>

<script>
(() => {
  const canvas = document.getElementById("game");
  const ctx = canvas.getContext("2d");

  const W = canvas.width;
  const H = canvas.height;
  const GROUND_Y = 430;
  const LEFT_WALL = 45;
  const RIGHT_WALL = W - 45;
  const GRAVITY = 0.72;

  // 12の型 定義
  // hitFrames: ヒット発生フレーム帯, dur: 総フレーム, cancelFrom: ヒット時キャンセル可能開始
  // whiffCancel: 空振りでもキャンセル可能か
  const MOVES = [
    {
      id: 1, key: "1", code: ["Digit1"],
      name: "円舞", role: "突進・横〜斜め斬り",
      dur: 28, hitStart: 6, hitEnd: 16, cancelFrom: 7, whiffCancel: false,
      dmg: 95, hitstop: 5, hitstun: 36,
      vxSelf: 13, vySelf: 0,
      kbx: 5.5, kby: -3.5, wallBounce: false, groundBounce: false,
      hits: 1, rangeX: 115, rangeY: 85, offsetY: -50,
      color: "#ff6a00", trailType: "arc_slash"
    },
    {
      id: 2, key: "2", code: ["Digit2"],
      name: "碧羅の天", role: "打ち上げ・縦回転斬り",
      dur: 32, hitStart: 6, hitEnd: 18, cancelFrom: 8, whiffCancel: false,
      dmg: 105, hitstop: 6, hitstun: 44,
      vxSelf: 5, vySelf: -7.5,
      kbx: 2.2, kby: -15.5, wallBounce: false, groundBounce: false,
      hits: 1, rangeX: 105, rangeY: 135, offsetY: -75,
      color: "#ff9d00", trailType: "vertical_ring"
    },
    {
      id: 3, key: "3", code: ["Digit3"],
      name: "烈日紅鏡", role: "二連水平斬り・横押し",
      dur: 30, hitStart: 5, hitEnd: 20, cancelFrom: 12, whiffCancel: false,
      dmg: 65, hitstop: 4, hitstun: 36,
      vxSelf: 8, vySelf: 0,
      kbx: 6.5, kby: -2.5, wallBounce: false, groundBounce: false,
      hits: 2, rangeX: 145, rangeY: 75, offsetY: -50,
      color: "#ff2a00", trailType: "double_h"
    },
    {
      id: 4, key: "4", code: ["Digit4"],
      name: "灼骨炎陽", role: "広範囲回転・壁バウンド",
      dur: 34, hitStart: 7, hitEnd: 20, cancelFrom: 9, whiffCancel: false,
      dmg: 120, hitstop: 7, hitstun: 48,
      vxSelf: 6, vySelf: -2,
      kbx: 16.5, kby: -6.5, wallBounce: true, groundBounce: false,
      hits: 1, rangeX: 145, rangeY: 125, offsetY: -55,
      color: "#ff4800", trailType: "whirl_fire"
    },
    {
      id: 5, key: "5", code: ["Digit5"],
      name: "陽華突", role: "長リーチ突き・拾い直し",
      dur: 28, hitStart: 6, hitEnd: 15, cancelFrom: 7, whiffCancel: false,
      dmg: 90, hitstop: 5, hitstun: 40,
      vxSelf: 10, vySelf: 0,
      kbx: 2.0, kby: -9.5, wallBounce: false, groundBounce: false,
      hits: 1, rangeX: 215, rangeY: 60, offsetY: -50,
      color: "#ffba00", trailType: "thrust"
    },
    {
      id: 6, key: "6", code: ["Digit6"],
      name: "日暈の龍・頭舞い", role: "炎龍高速突進・多段",
      dur: 38, hitStart: 4, hitEnd: 28, cancelFrom: 14, whiffCancel: false,
      dmg: 48, hitstop: 3, hitstun: 34,
      vxSelf: 16, vySelf: -1.5,
      kbx: 4.5, kby: -5.5, wallBounce: false, groundBounce: false,
      hits: 4, rangeX: 135, rangeY: 95, offsetY: -55,
      color: "#ff3300", trailType: "dragon"
    },
    {
      id: 7, key: "7", code: ["Digit7"],
      name: "斜陽転身", role: "空中跳躍・逆さ斬り",
      dur: 32, hitStart: 8, hitEnd: 19, cancelFrom: 9, whiffCancel: true,
      dmg: 100, hitstop: 5, hitstun: 40,
      vxSelf: 7, vySelf: -12.5,
      kbx: 3.5, kby: -8.5, wallBounce: false, groundBounce: false,
      hits: 1, rangeX: 120, rangeY: 110, offsetY: -55,
      color: "#ff7700", trailType: "invert_arc"
    },
    {
      id: 8, key: "8", code: ["Digit8"],
      name: "飛輪陽炎", role: "変則軌道斬撃・崩し",
      dur: 30, hitStart: 7, hitEnd: 18, cancelFrom: 8, whiffCancel: false,
      dmg: 95, hitstop: 5, hitstun: 38,
      vxSelf: 9, vySelf: -2,
      kbx: 3.0, kby: -9.0, wallBounce: false, groundBounce: false,
      hits: 2, rangeX: 130, rangeY: 100, offsetY: -55,
      color: "#ff5511", trailType: "wavy"
    },
    {
      id: 9, key: "9", code: ["Digit9"],
      name: "輝輝恩光", role: "螺旋上昇・再打ち上げ",
      dur: 34, hitStart: 6, hitEnd: 22, cancelFrom: 10, whiffCancel: false,
      dmg: 60, hitstop: 4, hitstun: 44,
      vxSelf: 5, vySelf: -13.5,
      kbx: 2.0, kby: -13.5, wallBounce: false, groundBounce: false,
      hits: 2, rangeX: 115, rangeY: 140, offsetY: -65,
      color: "#ffd000", trailType: "spiral"
    },
    {
      id: 10, key: "0", code: ["Digit0"],
      name: "火車", role: "縦回転振下ろし・床バウンド",
      dur: 34, hitStart: 8, hitEnd: 22, cancelFrom: 10, whiffCancel: false,
      dmg: 125, hitstop: 7, hitstun: 48,
      vxSelf: 7, vySelf: 12.5,
      kbx: 2.5, kby: 17.5, wallBounce: false, groundBounce: true,
      hits: 1, rangeX: 120, rangeY: 125, offsetY: -45,
      color: "#ff2200", trailType: "wheel_down"
    },
    {
      id: 11, key: "-", code: ["Minus"],
      name: "幻日虹", role: "残像移動・無敵＆裏回り",
      dur: 18, hitStart: -1, hitEnd: -1, cancelFrom: 4, whiffCancel: true,
      dmg: 0, hitstop: 0, hitstun: 0,
      vxSelf: 22, vySelf: -2,
      kbx: 0, kby: 0, wallBounce: false, groundBounce: false,
      hits: 0, rangeX: 0, rangeY: 0, offsetY: 0,
      color: "#ff9955", trailType: "mirage"
    },
    {
      id: 12, key: "^", code: ["Equal", "Caret", "BracketLeft"],
      name: "炎舞", role: "素早い二連撃・隙消し",
      dur: 24, hitStart: 4, hitEnd: 16, cancelFrom: 8, whiffCancel: true,
      dmg: 60, hitstop: 4, hitstun: 36,
      vxSelf: 8, vySelf: 0,
      kbx: 3.5, kby: -6.5, wallBounce: false, groundBounce: false,
      hits: 2, rangeX: 115, rangeY: 95, offsetY: -50,
      color: "#ffaa00", trailType: "twin_flame"
    }
  ];

  // ゲーム状態
  let state = {};
  let yoriichiMode = false;
  let yoriichiQueue = [];
  let yoriichiTimer = 0;

  function initState() {
    state = {
      frame: 0,
      hitstop: 0,
      shake: 0,
      combo: 0,
      totalDamage: 0,
      usedMoves: new Set(),
      lastMoveId: null,
      wallBounced: false,
      groundBounced: false,
      banner: { text: "", sub: "", timer: 0, color: "#ffca64" },
      finisher: { active: false, timer: 0, cuts: [] },
      particles: [],
      trails: [],
      afterimages: [],
      popups: [],
      player: {
        x: 320, y: GROUND_Y, vx: 0, vy: 0, facing: 1,
        move: null, moveFrame: 0, hitCount: 0, hasHitCurrent: false,
        invuln: 0
      },
      dummy: {
        x: 680, y: GROUND_Y, vx: 0, vy: 0, facing: -1,
        hitstun: 0, flash: 0, air: false
      }
    };
    updateHUD();
  }

  // UI生成
  const checklistEl = document.getElementById("checklist");
  const moveGridEl = document.getElementById("move-grid");

  MOVES.forEach(m => {
    const item = document.createElement("div");
    item.className = "check-item";
    item.id = `chk-${m.id}`;
    item.textContent = `${m.id}.${m.name.slice(0, 4)}`;
    checklistEl.appendChild(item);

    const btn = document.createElement("button");
    btn.className = "move-btn";
    btn.id = `btn-m-${m.id}`;
    btn.innerHTML = `<span class="move-key">${m.key}</span><span class="move-name">${m.id}. ${m.name}</span><span class="move-role">${m.role}</span>`;
    btn.addEventListener("pointerdown", e => {
      e.preventDefault();
      if (!yoriichiMode) triggerMove(m.id);
    });
    moveGridEl.appendChild(btn);
  });

  function updateHUD() {
    MOVES.forEach(m => {
      const chk = document.getElementById(`chk-${m.id}`);
      const btn = document.getElementById(`btn-m-${m.id}`);
      const lit = state.usedMoves.has(m.id);
      chk.classList.toggle("lit", lit);
      chk.classList.toggle("last", state.lastMoveId === m.id && lit);
      btn.classList.toggle("used", lit);
      btn.classList.toggle("disabled", state.lastMoveId === m.id && state.player.move !== null);
    });
  }

  function showBanner(text, sub = "", color = "#ffca64", timer = 70) {
    state.banner = { text, sub, color, timer };
  }

  function spawnParticles(x, y, color, count = 14, speed = 7) {
    for (let i = 0; i < count; i++) {
      const a = Math.random() * Math.PI * 2;
      const s = (Math.random() * 0.8 + 0.3) * speed;
      state.particles.push({
        x, y,
        vx: Math.cos(a) * s,
        vy: Math.sin(a) * s - 1.5,
        life: 16 + Math.random() * 18,
        maxLife: 34,
        size: 2.5 + Math.random() * 4.5,
        color
      });
    }
  }

  function addPopup(x, y, text, color = "#fff3b0", size = 18) {
    state.popups.push({ x, y, text, color, size, life: 45, vy: -1.4 });
  }

  function addAfterimage(p, color = "rgba(255, 80, 20, 0.5)") {
    state.afterimages.push({
      x: p.x, y: p.y, facing: p.facing, life: 16, maxLife: 16, color
    });
  }

  // 技発動・相互キャンセル判定
  function triggerMove(id, force = false) {
    if (state.finisher.active) return false;
    const m = MOVES.find(v => v.id === id);
    if (!m) return false;

    const p = state.player;
    // 同じ型の連続入力は不可
    if (state.lastMoveId === id && (p.move !== null || state.dummy.hitstun > 0)) {
      addPopup(p.x, p.y - 105, "同一技不可", "#ff7777", 14);
      return false;
    }

    // キャンセル可否チェック
    if (!force && p.move !== null) {
      const cur = p.move;
      const canHitCancel = p.hasHitCurrent && p.moveFrame >= cur.cancelFrom;
      const canWhiffCancel = cur.whiffCancel && p.moveFrame >= cur.cancelFrom;
      if (!canHitCancel && !canWhiffCancel) {
        return false;
      }
      // キャンセル成功演出
      addAfterimage(p, "rgba(255, 160, 40, 0.6)");
    }

    // 相手方向へ向き直り
    p.facing = state.dummy.x >= p.x ? 1 : -1;

    // 幻日虹（11番）：高速裏回り＆無敵
    if (m.id === 11) {
      for (let i = 0; i < 4; i++) {
        state.afterimages.push({
          x: p.x + (state.dummy.x - p.x) * (i / 4),
          y: p.y - (i % 2) * 8,
          facing: p.facing,
          life: 24, maxLife: 24,
          color: "rgba(255, 120, 40, 0.55)"
        });
      }
      const targetX = state.dummy.x + p.facing * 95;
      p.x = Math.max(LEFT_WALL + 25, Math.min(RIGHT_WALL - 25, targetX));
      p.facing = state.dummy.x >= p.x ? 1 : -1;
      p.invuln = 20;
      p.vx = 0;
      p.vy = -1.5;
      // 幻日虹はヒット判定なしで即チェック点灯
      if (state.combo > 0 || yoriichiMode) {
        state.usedMoves.add(m.id);
        checkThirteenthForm();
      }
      spawnParticles(p.x, p.y - 45, "#ffae52", 16, 6);
      addPopup(p.x, p.y - 95, "幻日虹・裏回り", "#ffd480", 14);
    } else {
      p.vx = p.facing * m.vxSelf;
      if (m.vySelf < 0) p.vy = m.vySelf;
      else if (m.vySelf > 0 && p.y < GROUND_Y) p.vy = m.vySelf;
      else if (m.vySelf > 0) {
        p.y -= 55;
        p.vy = m.vySelf;
      }
    }

    p.move = m;
    p.moveFrame = 0;
    p.hitCount = 0;
    p.hasHitCurrent = false;
    state.lastMoveId = m.id;

    // 炎の軌跡登録
    state.trails.push({
      type: m.trailType,
      x: p.x, y: p.y - 48,
      facing: p.facing,
      color: m.color,
      life: 22, maxLife: 22
    });

    // ボタン押下フィードバック
    const btn = document.getElementById(`btn-m-${m.id}`);
    if (btn) {
      btn.classList.add("pressed");
      setTimeout(() => btn.classList.remove("pressed"), 140);
    }

    updateHUD();
    return true;
  }

  // 拾参ノ型 発動チェック
  function checkThirteenthForm() {
    if (state.usedMoves.size >= 12 && !state.finisher.active) {
      state.finisher.active = true;
      state.finisher.timer = 110;
      state.finisher.cuts = [];
      state.hitstop = 10;
      state.shake = 14;
      showBanner("拾参ノ型", "全十二型 連結完了・超高速終局演出", "#fff0a6", 110);
      // ランダムな超高速斬撃線を準備
      for (let i = 0; i < 16; i++) {
        state.finisher.cuts.push({
          delay: i * 3,
          angle: Math.random() * Math.PI,
          len: 260 + Math.random() * 220,
          ox: (Math.random() - 0.5) * 90,
          oy: (Math.random() - 0.5) * 110,
          color: i % 2 === 0 ? "#ffea88" : "#ff4500"
        });
      }
    }
  }

  // 縁一モード開始
  function startYoriichiMode() {
    if (yoriichiMode) {
      stopYoriichiMode();
      return;
    }
    initState();
    yoriichiMode = true;
    const btn = document.getElementById("btn-yoriichi");
    btn.classList.add("active");
    btn.textContent = "■ 縁一モード停止";
    // 繋がりやすい美しい順番で12型を自動実演
    yoriichiQueue = [1, 3, 5, 2, 7, 9, 10, 12, 4, 8, 6, 11];
    yoriichiTimer = 10;
    state.player.x = 460;
    state.dummy.x = 590;
    showBanner("縁一モード起動", "十二の型・高速連続実演", "#ff9933", 65);
  }

  function stopYoriichiMode() {
    yoriichiMode = false;
    yoriichiQueue = [];
    const btn = document.getElementById("btn-yoriichi");
    btn.classList.remove("active");
    btn.textContent = "▶ 縁一モード（自動実演）";
  }

  document.getElementById("btn-yoriichi").addEventListener("click", startYoriichiMode);
  document.getElementById("btn-reset").addEventListener("click", () => {
    stopYoriichiMode();
    initState();
  });

  // キーボード操作
  window.addEventListener("keydown", e => {
    if (e.repeat || yoriichiMode) return;
    if (e.code === "KeyR") { initState(); return; }
    const move = MOVES.find(m => m.code.includes(e.code) || m.key === e.key);
    if (move) {
      e.preventDefault();
      triggerMove(move.id);
    }
  });

  // メイン更新ループ
  function update() {
    state.frame++;

    if (state.banner.timer > 0) state.banner.timer--;
    if (state.shake > 0) state.shake *= 0.85;

    // 拾参ノ型演出中
    if (state.finisher.active) {
      const f = state.finisher;
      const elapsed = 110 - f.timer;
      f.timer--;
      const d = state.dummy;
      const p = state.player;
      if (elapsed % 3 === 0 && elapsed < 54) {
        p.x = d.x + (Math.random() - 0.5) * 180;
        p.y = Math.min(GROUND_Y, d.y + (Math.random() - 0.5) * 80);
        p.facing = d.x >= p.x ? 1 : -1;
        addAfterimage(p, "rgba(255, 220, 120, 0.7)");
        spawnParticles(d.x, d.y - 50, "#ffea88", 10, 10);
        state.combo++;
        state.totalDamage += 55;
        state.shake = 10;
        d.flash = 5;
      }
      if (f.timer === 30) {
        // 最後の吹き飛ばし
        d.vx = p.facing * 14;
        d.vy = -12;
        d.hitstun = 60;
        state.totalDamage += 500;
        state.shake = 20;
        spawnParticles(d.x, d.y - 50, "#ff4500", 40, 14);
        addPopup(d.x, d.y - 110, "拾参ノ型 終!", "#fff6b3", 28);
      }
      if (f.timer <= 0) {
        f.active = false;
        state.usedMoves.clear();
        state.lastMoveId = null;
        if (yoriichiMode) stopYoriichiMode();
        updateHUD();
      }
      updateParticles();
      return;
    }

    // ヒットストップ
    if (state.hitstop > 0) {
      state.hitstop--;
      return;
    }

    // 縁一モード自動入力
    if (yoriichiMode && yoriichiQueue.length > 0) {
      yoriichiTimer--;
      if (yoriichiTimer <= 0) {
        const nextId = yoriichiQueue.shift();
        // 距離が離れすぎていたら詰める
        const p = state.player;
        const d = state.dummy;
        if (Math.abs(d.x - p.x) > 170) {
          addAfterimage(p, "rgba(255, 80, 20, 0.5)");
          p.x = d.x - (d.x > p.x ? 95 : -95);
        }
        triggerMove(nextId, true);
        yoriichiTimer = nextId === 6 ? 22 : nextId === 11 ? 10 : 14;
      }
    }

    const p = state.player;
    const d = state.dummy;

    if (p.invuln > 0) p.invuln--;

    // プレイヤー移動・物理
    p.x += p.vx;
    p.y += p.vy;
    if (p.y < GROUND_Y) {
      p.vy += GRAVITY;
    } else {
      p.y = GROUND_Y;
      p.vy = 0;
    }
    p.vx *= 0.86;
    p.x = Math.max(LEFT_WALL + 20, Math.min(RIGHT_WALL - 20, p.x));

    // 技フレーム更新と当たり判定
    if (p.move) {
      const m = p.move;
      p.moveFrame++;
      if (p.moveFrame % 4 === 0 && (Math.abs(p.vx) > 4 || Math.abs(p.vy) > 4)) {
        addAfterimage(p, "rgba(255, 100, 30, 0.35)");
      }
      // 炎の軌跡をプレイヤーに追従更新
      if (state.trails.length > 0) {
        const t = state.trails[state.trails.length - 1];
        if (t.maxLife - t.life < 10) {
          t.x = p.x;
          t.y = p.y - 48;
        }
      }

      if (m.hits > 0 && p.moveFrame >= m.hitStart && p.moveFrame <= m.hitEnd) {
        const interval = Math.max(2, Math.floor((m.hitEnd - m.hitStart) / m.hits));
        const expectedHits = Math.min(m.hits, Math.floor((p.moveFrame - m.hitStart) / interval) + 1);
        if (p.hitCount < expectedHits) {
          const hitCenterX = p.x + p.facing * (m.rangeX * 0.55);
          const hitCenterY = p.y + m.offsetY;
          const dx = Math.abs(d.x - hitCenterX);
          const dy = Math.abs((d.y - 50) - hitCenterY);
          if (dx <= m.rangeX * 0.65 && dy <= m.rangeY * 0.78) {
            p.hitCount++;
            p.hasHitCurrent = true;
            d.hitstun = m.hitstun;
            d.flash = 5;
            d.vx = p.facing * m.kbx;
            d.vy = m.kby;
            d.air = d.y < GROUND_Y || m.kby < -2;

            state.combo++;
            state.totalDamage += m.dmg;
            state.hitstop = yoriichiMode ? 1 : m.hitstop;
            state.shake = Math.min(12, 3 + m.dmg / 25);

            // 壁・床バウンドフラグ
            if (m.wallBounce) d.pendingWallBounce = true;
            if (m.groundBounce) d.pendingGroundBounce = true;

            spawnParticles(d.x, d.y - 50, m.color, 12, 8);
            addPopup(d.x + (Math.random() - 0.5) * 30, d.y - 85, `${m.dmg}`, "#ffe680", 18);

            // 初回ヒットでチェックリスト点灯
            if (!state.usedMoves.has(m.id)) {
              state.usedMoves.add(m.id);
              updateHUD();
              checkThirteenthForm();
            }
          }
        }
      }

      if (p.moveFrame >= m.dur) {
        p.move = null;
        p.moveFrame = 0;
        updateHUD();
      }
    }

    // ダミー物理・壁/床バウンド
    d.x += d.vx;
    d.y += d.vy;
    if (d.flash > 0) d.flash--;

    if (d.y < GROUND_Y) {
      d.vy += GRAVITY * 0.85;
      d.air = true;
    } else {
      d.y = GROUND_Y;
      if (d.pendingGroundBounce && d.vy > 4) {
        d.vy = -12.5;
        d.vx *= 0.6;
        d.pendingGroundBounce = false;
        state.shake = 10;
        spawnParticles(d.x, GROUND_Y, "#ff7700", 20, 9);
        addPopup(d.x, GROUND_Y - 30, "床バウンド!", "#ffaa44", 16);
      } else {
        d.vy = 0;
        d.air = false;
        d.vx *= 0.82;
      }
    }

    // 壁バウンド
    if (d.x <= LEFT_WALL + 22) {
      d.x = LEFT_WALL + 22;
      if (d.pendingWallBounce || Math.abs(d.vx) > 10) {
        d.vx = 9.5;
        d.vy = Math.min(d.vy, -8.5);
        d.pendingWallBounce = false;
        state.shake = 10;
        spawnParticles(LEFT_WALL + 10, d.y - 50, "#ff4800", 18, 9);
        addPopup(LEFT_WALL + 55, d.y - 80, "壁バウンド!", "#ff8844", 16);
      } else {
        d.vx = 0;
      }
    }
    if (d.x >= RIGHT_WALL - 22) {
      d.x = RIGHT_WALL - 22;
      if (d.pendingWallBounce || Math.abs(d.vx) > 10) {
        d.vx = -9.5;
        d.vy = Math.min(d.vy, -8.5);
        d.pendingWallBounce = false;
        state.shake = 10;
        spawnParticles(RIGHT_WALL - 10, d.y - 50, "#ff4800", 18, 9);
        addPopup(RIGHT_WALL - 65, d.y - 80, "壁バウンド!", "#ff8844", 16);
      } else {
        d.vx = 0;
      }
    }

    // ヒットスタン終了 -> コンボリセット
    if (d.hitstun > 0) {
      d.hitstun--;
    } else if (!d.air && state.combo > 0 && !yoriichiMode) {
      state.combo = 0;
      state.totalDamage = 0;
      state.usedMoves.clear();
      state.lastMoveId = null;
      updateHUD();
    }

    updateParticles();
  }

  function updateParticles() {
    state.particles = state.particles.filter(pt => {
      pt.x += pt.vx;
      pt.y += pt.vy;
      pt.vy += 0.12;
      pt.life--;
      return pt.life > 0;
    });
    state.trails = state.trails.filter(t => {
      t.life--;
      return t.life > 0;
    });
    state.afterimages = state.afterimages.filter(a => {
      a.life--;
      return a.life > 0;
    });
    state.popups = state.popups.filter(pp => {
      pp.y += pp.vy;
      pp.life--;
      return pp.life > 0;
    });
  }

  // 描画
  function drawFighter(x, y, facing, isPlayer, flash = false, alpha = 1, tint = null) {
    ctx.save();
    ctx.globalAlpha = alpha;
    ctx.translate(x, y);
    ctx.scale(facing, 1);

    // 足元の影
    ctx.fillStyle = "rgba(0,0,0,0.45)";
    ctx.beginPath();
    ctx.ellipse(0, 0, 26, 7, 0, 0, Math.PI * 2);
    ctx.fill();

    const bodyColor = tint ? tint : (flash ? "#ffffff" : (isPlayer ? "#260f0c" : "#3a3a44"));
    const accent = tint ? tint : (isPlayer ? "#d63b1f" : "#6c6c7d");

    // 胴体（羽織イメージ）
    ctx.fillStyle = bodyColor;
    ctx.fillRect(-16, -72, 32, 46);
    ctx.fillStyle = accent;
    ctx.fillRect(-16, -72, 14, 46);

    // 脚
    ctx.fillStyle = tint ? tint : "#170b0a";
    ctx.fillRect(-14, -26, 10, 26);
    ctx.fillRect(4, -26, 10, 26);

    // 頭
    ctx.fillStyle = tint ? tint : (flash ? "#fff" : (isPlayer ? "#ffd8b5" : "#a8a8b5"));
    ctx.beginPath();
    ctx.arc(0, -86, 14, 0, Math.PI * 2);
    ctx.fill();

    // プレイヤーの日輪刀
    if (isPlayer) {
      ctx.strokeStyle = tint ? tint : "#ff5511";
      ctx.lineWidth = 4;
      ctx.beginPath();
      ctx.moveTo(8, -50);
      ctx.lineTo(54, -74);
      ctx.stroke();
      ctx.strokeStyle = "#fff1b8";
      ctx.lineWidth = 1.5;
      ctx.stroke();
    }

    ctx.restore();
  }

  function drawTrail(t) {
    const a = t.life / t.maxLife;
    ctx.save();
    ctx.translate(t.x, t.y);
    ctx.scale(t.facing, 1);
    ctx.globalAlpha = a;
    ctx.strokeStyle = t.color;
    ctx.lineCap = "round";
    ctx.shadowColor = t.color;
    ctx.shadowBlur = 16;

    switch (t.type) {
      case "arc_slash":
        ctx.lineWidth = 16 * a;
        ctx.beginPath();
        ctx.arc(20, 10, 82, -Math.PI * 0.85, Math.PI * 0.25);
        ctx.stroke();
        break;
      case "vertical_ring":
        ctx.lineWidth = 14 * a;
        ctx.beginPath();
        ctx.ellipse(25, -20, 52, 95, 0.15, 0, Math.PI * 2);
        ctx.stroke();
        break;
      case "double_h":
        ctx.lineWidth = 12 * a;
        ctx.beginPath();
        ctx.moveTo(-20, -16); ctx.lineTo(145, -10);
        ctx.moveTo(-10, 14); ctx.lineTo(150, 18);
        ctx.stroke();
        break;
      case "whirl_fire":
        ctx.lineWidth = 18 * a;
        ctx.beginPath();
        ctx.arc(10, 0, 105, 0, Math.PI * 1.8);
        ctx.stroke();
        break;
      case "thrust":
        ctx.lineWidth = 18 * a;
        ctx.beginPath();
        ctx.moveTo(0, 0); ctx.lineTo(220, 0);
        ctx.stroke();
        ctx.strokeStyle = "#fff5b8";
        ctx.lineWidth = 6 * a;
        ctx.stroke();
        break;
      case "dragon":
        ctx.lineWidth = 16 * a;
        ctx.beginPath();
        for (let i = 0; i <= 14; i++) {
          const px = -20 + i * 14;
          const py = Math.sin(i * 0.85 + state.frame * 0.25) * 32;
          if (i === 0) ctx.moveTo(px, py); else ctx.lineTo(px, py);
        }
        ctx.stroke();
        break;
      case "invert_arc":
        ctx.lineWidth = 14 * a;
        ctx.beginPath();
        ctx.arc(20, -25, 85, Math.PI * 0.1, Math.PI * 1.15);
        ctx.stroke();
        break;
      case "wavy":
        ctx.lineWidth = 13 * a;
        ctx.beginPath();
        ctx.moveTo(-10, -30);
        ctx.bezierCurveTo(45, 50, 85, -75, 145, 20);
        ctx.stroke();
        break;
      case "spiral":
        ctx.lineWidth = 11 * a;
        ctx.beginPath();
        for (let i = 0; i < 24; i++) {
          const r = 12 + i * 2.5;
          const ang = i * 0.55;
          const px = Math.cos(ang) * r + 15;
          const py = -i * 5.2 + 25;
          if (i === 0) ctx.moveTo(px, py); else ctx.lineTo(px, py);
        }
        ctx.stroke();
        break;
      case "wheel_down":
        ctx.lineWidth = 16 * a;
        ctx.beginPath();
        ctx.arc(25, 10, 75, -Math.PI * 0.9, Math.PI * 0.5);
        ctx.stroke();
        break;
      case "twin_flame":
        ctx.lineWidth = 12 * a;
        ctx.beginPath();
        ctx.arc(20, 0, 78, -Math.PI * 0.5, Math.PI * 0.5);
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(38, -8, 62, -Math.PI * 0.6, Math.PI * 0.4);
        ctx.stroke();
        break;
    }
    ctx.restore();
  }

  function draw() {
    ctx.save();
    if (state.shake > 0.5) {
      ctx.translate((Math.random() - 0.5) * state.shake, (Math.random() - 0.5) * state.shake);
    }

    // 背景
    const bg = ctx.createLinearGradient(0, 0, 0, H);
    bg.addColorStop(0, state.finisher.active ? "#2a0900" : "#120608");
    bg.addColorStop(0.7, state.finisher.active ? "#5c1400" : "#260d0b");
    bg.addColorStop(1, "#0d0404");
    ctx.fillStyle = bg;
    ctx.fillRect(0, 0, W, H);

    // 太陽モチーフの背景輪
    ctx.save();
    ctx.globalAlpha = state.finisher.active ? 0.35 : 0.1;
    ctx.fillStyle = "#ff4500";
    ctx.beginPath();
    ctx.arc(W / 2, 220, 175, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();

    // 壁・床
    ctx.fillStyle = "#2b130f";
    ctx.fillRect(0, GROUND_Y, W, H - GROUND_Y);
    ctx.strokeStyle = "#8a3119";
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(0, GROUND_Y); ctx.lineTo(W, GROUND_Y);
    ctx.stroke();

    // 壁ライン
    ctx.strokeStyle = "rgba(255, 110, 40, 0.25)";
    ctx.beginPath();
    ctx.moveTo(LEFT_WALL, 0); ctx.lineTo(LEFT_WALL, GROUND_Y);
    ctx.moveTo(RIGHT_WALL, 0); ctx.lineTo(RIGHT_WALL, GROUND_Y);
    ctx.stroke();

    // 残像
    state.afterimages.forEach(a => {
      drawFighter(a.x, a.y, a.facing, true, false, (a.life / a.maxLife) * 0.55, a.color);
    });

    // 炎の軌跡
    state.trails.forEach(drawTrail);

    // ファイター
    drawFighter(state.dummy.x, state.dummy.y, state.dummy.facing, false, state.dummy.flash > 0);
    drawFighter(state.player.x, state.player.y, state.player.facing, true, false);

    // 拾参ノ型の斬撃線
    if (state.finisher.active) {
      const elapsed = 110 - state.finisher.timer;
      state.finisher.cuts.forEach(c => {
        if (elapsed >= c.delay && elapsed <= c.delay + 28) {
          const al = 1 - (elapsed - c.delay) / 28;
          ctx.save();
          ctx.globalAlpha = al;
          ctx.translate(state.dummy.x + c.ox, state.dummy.y - 50 + c.oy);
          ctx.rotate(c.angle);
          ctx.strokeStyle = c.color;
          ctx.lineWidth = 6 * al;
          ctx.shadowColor = c.color;
          ctx.shadowBlur = 18;
          ctx.beginPath();
          ctx.moveTo(-c.len / 2, 0); ctx.lineTo(c.len / 2, 0);
          ctx.stroke();
          ctx.restore();
        }
      });
    }

    // パーティクル
    state.particles.forEach(pt => {
      ctx.save();
      ctx.globalAlpha = pt.life / pt.maxLife;
      ctx.fillStyle = pt.color;
      ctx.beginPath();
      ctx.arc(pt.x, pt.y, pt.size, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();
    });

    // ポップアップ
    state.popups.forEach(pp => {
      ctx.save();
      ctx.globalAlpha = Math.min(1, pp.life / 20);
      ctx.font = `bold ${pp.size}px sans-serif`;
      ctx.textAlign = "center";
      ctx.fillStyle = pp.color;
      ctx.strokeStyle = "#000";
      ctx.lineWidth = 3;
      ctx.strokeText(pp.text, pp.x, pp.y);
      ctx.fillText(pp.text, pp.x, pp.y);
      ctx.restore();
    });

    // HUD: コンボ・ダメージ・進捗
    ctx.textAlign = "left";
    ctx.fillStyle = "#ffe2a8";
    ctx.font = "bold 20px sans-serif";
    ctx.fillText(`COMBO: ${state.combo}`, 22, 36);
    ctx.font = "bold 16px sans-serif";
    ctx.fillStyle = "#ffae66";
    ctx.fillText(`TOTAL DMG: ${state.totalDamage}`, 22, 60);
    ctx.fillStyle = "#ffd580";
    ctx.fillText(`十二型点灯: ${state.usedMoves.size} / 12`, 22, 84);

    if (state.player.move) {
      ctx.textAlign = "right";
      ctx.font = "bold 22px sans-serif";
      ctx.fillStyle = "#ffcf70";
      ctx.fillText(`ヒノカミ神楽・${state.player.move.name}`, W - 24, 38);
    }

    // 中央バナー
    if (state.banner.timer > 0) {
      const alpha = Math.min(1, state.banner.timer / 20);
      ctx.save();
      ctx.globalAlpha = alpha;
      ctx.textAlign = "center";
      ctx.font = "bold 46px serif";
      ctx.fillStyle = state.banner.color;
      ctx.shadowColor = "#ff4500";
      ctx.shadowBlur = 24;
      ctx.fillText(state.banner.text, W / 2, 160);
      if (state.banner.sub) {
        ctx.font = "bold 18px sans-serif";
        ctx.fillStyle = "#ffe8b3";
        ctx.fillText(state.banner.sub, W / 2, 192);
      }
      ctx.restore();
    }

    ctx.restore();
  }

  function loop() {
    update();
    draw();
    requestAnimationFrame(loop);
  }

  initState();
  loop();
})();
</script>
</body>
</html>
