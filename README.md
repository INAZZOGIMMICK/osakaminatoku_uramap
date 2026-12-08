# osakaminatoku_uramap

<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, user-scalable=yes" />
  <title>港区ウラMAP｜大阪市港区のローカル発見SNS</title>

  <!-- Google Fonts: ポップで丸みのある日本語フォント -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=M+PLUS+Rounded+1c:wght@500;700;800;900&display=swap" rel="stylesheet">

  <!-- Leaflet CSS -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-p4NxAoJBhIIN+hmNHrzRCf9tD/miZyoHS5obTRR9BMY=" crossorigin="" />

  <style>
    :root {
      --bg-sky: #bfe8f7;
      --grid-line: rgba(255, 255, 255, 0.72);
      --navy: #14244b;
      --white: #ffffff;
      --coral: #ff5d5d;
      --coral-dark: #e04343;
      --blue: #1e88e5;
      --yellow: #ffd43b;
      --mint: #2ec4b6;
      --gray-bg: #f3f7fa;
      --text-muted: #536482;

      /* カテゴリカラー */
      --cat-gourmet: #ff6b6b;
      --cat-sightseeing: #ff9f1c;
      --cat-monument: #845ec2;
      --cat-maniac: #e83e8c;
      --cat-sunset: #0096c7;
      --cat-park: #2ec4b6;
      --cat-other: #6c757d;

      --border-w: 3px;
      --shadow-offset: 5px;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      padding: 0;
      font-family: 'M PLUS Rounded 1c', sans-serif;
      color: var(--navy);
      background-color: var(--bg-sky);
      /* パステル水色に白い格子模様 */
      background-image:
        linear-gradient(to right, var(--grid-line) 2px, transparent 2px),
        linear-gradient(to bottom, var(--grid-line) 2px, transparent 2px);
      background-size: 28px 28px;
      padding-bottom: 96px;
      line-height: 1.5;
    }

    /* 共通ハードシャドウカード */
    .pop-card {
      background: var(--white);
      border: var(--border-w) solid var(--navy);
      border-radius: 20px;
      box-shadow: var(--shadow-offset) var(--shadow-offset) 0 var(--navy);
    }

    /* 黒いリボン風ラベル見出し */
    .ribbon-wrap {
      display: flex;
      justify-content: center;
      margin: 22px 0 14px;
    }

    .ribbon-label {
      position: relative;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: var(--navy);
      color: var(--white);
      font-weight: 900;
      font-size: 1.05rem;
      padding: 8px 26px;
      border-radius: 8px;
      letter-spacing: 0.04em;
      box-shadow: 0 3px 0 rgba(20, 36, 75, 0.25);
    }

    .ribbon-label::before,
    .ribbon-label::after {
      content: "";
      position: absolute;
      top: 50%;
      transform: translateY(-50%);
      width: 0;
      height: 0;
      border-style: solid;
    }

    .ribbon-label::before {
      left: -10px;
      border-width: 14px 10px 14px 0;
      border-color: transparent var(--navy) transparent transparent;
    }

    .ribbon-label::after {
      right: -10px;
      border-width: 14px 0 14px 10px;
      border-color: transparent transparent transparent var(--navy);
    }

    /* コンテナ */
    .container {
      max-width: 760px;
      margin: 0 auto;
      padding: 12px 14px;
    }

    /* ヘッダー */
    .site-header {
      padding: 14px 16px;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: var(--white);
      border: var(--border-w) solid var(--navy);
      border-radius: 24px;
      box-shadow: 6px 6px 0 var(--navy);
    }

    .header-left {
      flex: 1 1 auto;
      min-width: 0; /* フレックス縮小許可 */
    }

    .app-title {
      margin: 0;
      font-weight: 900;
      line-height: 1.15;
      white-space: nowrap; /* 改行禁止 */
      font-size: clamp(1.35rem, 6.2vw, 2.35rem);
      letter-spacing: -0.02em;
      text-shadow: 2px 2px 0 rgba(20, 36, 75, 0.12);
    }

    .title-ku {
      color: var(--navy);
    }
    .title-ura {
      color: var(--coral);
    }
    .title-map {
      color: var(--blue);
    }

    .header-subtitle {
      margin: 6px 0 8px;
      font-size: clamp(0.75rem, 2.9vw, 0.92rem);
      font-weight: 700;
      color: var(--text-muted);
    }

    .pin-counter-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--yellow);
      border: 2.5px solid var(--navy);
      border-radius: 999px;
      padding: 4px 12px;
      font-size: 0.82rem;
      font-weight: 800;
      box-shadow: 2px 2px 0 var(--navy);
    }

    .pin-counter-badge strong {
      font-size: 1.05rem;
      color: var(--coral-dark);
    }

    .header-right {
      flex: 0 0 auto;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* 犬のキャラクター枠（少し大きめ） */
    .mascot-box {
      width: clamp(86px, 23vw, 124px);
      height: clamp(86px, 23vw, 124px);
      border-radius: 22px;
      border: 3px solid var(--navy);
      background: #e6f7ff;
      box-shadow: 4px 4px 0 var(--navy);
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
    }

    .mascot-box img,
    .mascot-box svg {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    /* メイン地図パネル */
    .map-panel {
      padding: 10px;
      margin-bottom: 14px;
    }

    .map-frame {
      position: relative;
      width: 100%;
      height: 390px;
      border-radius: 16px;
      border: 3px solid var(--navy);
      overflow: hidden;
      background: #cfe9f5;
    }

    @media (min-width: 600px) {
      .map-frame {
        height: 460px;
      }
    }

    #main-map {
      width: 100%;
      height: 100%;
      z-index: 1;
    }

    .map-status-chip {
      position: absolute;
      top: 10px;
      right: 10px;
      z-index: 500;
      background: rgba(255, 255, 255, 0.94);
      border: 2px solid var(--navy);
      border-radius: 999px;
      padding: 4px 10px;
      font-size: 0.72rem;
      font-weight: 800;
      box-shadow: 2px 2px 0 var(--navy);
      pointer-events: none;
    }

    .map-caption {
      margin: 10px 4px 2px;
      font-size: 0.82rem;
      font-weight: 800;
      color: var(--navy);
      display: flex;
      align-items: center;
      gap: 6px;
      background: #fff6d6;
      border: 2px solid var(--navy);
      border-radius: 12px;
      padding: 7px 12px;
    }

    .legend-line {
      display: inline-block;
      width: 22px;
      height: 6px;
      background: #ff2a2a;
      border: 1.5px solid #ffffff;
      outline: 1.5px solid var(--navy);
      border-radius: 4px;
      flex-shrink: 0;
    }

    /* カスタム番号つきピン */
    .custom-pin-wrapper {
      background: transparent;
      border: none;
    }

    .pin-marker {
      position: relative;
      width: 34px;
      height: 34px;
      border-radius: 50% 50% 50% 0;
      transform: rotate(-45deg);
      border: 3px solid var(--navy);
      box-shadow: -2px 3px 0 rgba(20, 36, 75, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.15s ease;
    }

    .pin-marker span {
      transform: rotate(45deg);
      color: #ffffff;
      font-weight: 900;
      font-size: 0.85rem;
      text-shadow: 1px 1px 0 var(--navy), -1px -1px 0 var(--navy), 1px -1px 0 var(--navy), -1px 1px 0 var(--navy);
      line-height: 1;
    }

    .pin-marker.active-pin {
      transform: rotate(-45deg) scale(1.22);
      z-index: 999;
      box-shadow: -3px 5px 0 var(--navy);
    }

    /* カテゴリバッジ色 */
    .cat-bg-1 { background-color: var(--cat-gourmet); }
    .cat-bg-2 { background-color: var(--cat-sightseeing); }
    .cat-bg-3 { background-color: var(--cat-monument); }
    .cat-bg-4 { background-color: var(--cat-maniac); }
    .cat-bg-5 { background-color: var(--cat-sunset); }
    .cat-bg-6 { background-color: var(--cat-park); }
    .cat-bg-7 { background-color: var(--cat-other); }

    /* フィルタ＆並び替えバー */
    .controls-panel {
      padding: 12px;
      margin-bottom: 14px;
    }

    .filter-scroll {
      display: flex;
      gap: 8px;
      overflow-x: auto;
      padding-bottom: 8px;
      scrollbar-width: thin;
    }

    .filter-chip {
      flex: 0 0 auto;
      border: 2.5px solid var(--navy);
      border-radius: 999px;
      padding: 7px 14px;
      font-family: inherit;
      font-size: 0.82rem;
      font-weight: 800;
      background: var(--white);
      color: var(--navy);
      cursor: pointer;
      box-shadow: 2px 2px 0 var(--navy);
      transition: transform 0.1s, background-color 0.15s;
    }

    .filter-chip:active {
      transform: translate(2px, 2px);
      box-shadow: 0 0 0 var(--navy);
    }

    .filter-chip.active {
      background: var(--navy);
      color: var(--white);
    }

    .sort-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-top: 8px;
      padding-top: 8px;
      border-top: 2px dashed #cbd8e6;
      gap: 8px;
    }

    .result-count {
      font-size: 0.84rem;
      font-weight: 800;
      color: var(--text-muted);
    }

    .sort-buttons {
      display: flex;
      gap: 6px;
    }

    .sort-btn {
      border: 2px solid var(--navy);
      border-radius: 12px;
      padding: 5px 12px;
      font-family: inherit;
      font-size: 0.8rem;
      font-weight: 800;
      background: var(--gray-bg);
      color: var(--navy);
      cursor: pointer;
    }

    .sort-btn.active {
      background: var(--yellow);
      box-shadow: 2px 2px 0 var(--navy);
    }

    /* スポット一覧カード */
    .spots-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 14px;
    }

    @media (min-width: 640px) {
      .spots-grid {
        grid-template-columns: 1fr 1fr;
      }
    }

    .spot-card {
      padding: 14px;
      cursor: pointer;
      transition: transform 0.12s ease, box-shadow 0.12s ease;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      position: relative;
    }

    .spot-card:hover {
      transform: translate(-2px, -2px);
      box-shadow: 7px 7px 0 var(--navy);
    }

    .spot-card:active {
      transform: translate(3px, 3px);
      box-shadow: 2px 2px 0 var(--navy);
    }

    .spot-card-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 8px;
    }

    .spot-num-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 30px;
      height: 30px;
      padding: 0 8px;
      border-radius: 999px;
      border: 2.5px solid var(--navy);
      color: var(--white);
      font-weight: 900;
      font-size: 0.88rem;
      text-shadow: 1px 1px 0 var(--navy);
    }

    .cat-pill {
      display: inline-block;
      padding: 3px 10px;
      border-radius: 999px;
      border: 2px solid var(--navy);
      color: var(--white);
      font-size: 0.74rem;
      font-weight: 800;
      text-shadow: 1px 1px 0 rgba(20, 36, 75, 0.65);
    }

    .official-tag {
      font-size: 0.68rem;
      font-weight: 900;
      background: var(--yellow);
      border: 1.5px solid var(--navy);
      border-radius: 6px;
      padding: 1px 6px;
      margin-left: auto;
    }

    .spot-card-body {
      display: flex;
      gap: 10px;
      align-items: flex-start;
      margin-bottom: 10px;
    }

    .spot-card-text {
      flex: 1;
      min-width: 0;
    }

    .spot-title {
      margin: 0 0 5px;
      font-size: 1.05rem;
      font-weight: 900;
      color: var(--navy);
      line-height: 1.3;
    }

    .spot-excerpt {
      margin: 0;
      font-size: 0.84rem;
      color: var(--text-muted);
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .spot-thumb {
      width: 74px;
      height: 74px;
      border-radius: 14px;
      border: 2.5px solid var(--navy);
      object-fit: cover;
      flex-shrink: 0;
      background: #e9f2f9;
    }

    .spot-card-footer {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-top: 8px;
      border-top: 2px solid #edf2f7;
      font-size: 0.78rem;
      font-weight: 800;
      gap: 6px;
      flex-wrap: wrap;
    }

    .meta-stats {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .stat-like {
      color: var(--coral-dark);
    }

    .stat-comment {
      color: var(--blue);
    }

    .stat-report {
      background: #f1f3f5;
      border: 1.5px solid #adb5bd;
      border-radius: 8px;
      padding: 2px 7px;
      color: #495057;
      font-size: 0.72rem;
    }

    .stat-report.warn {
      background: #fff0f0;
      border-color: var(--coral);
      color: var(--coral-dark);
    }

    /* 固定の赤い「ピンを立てる」ボタン */
    .floating-cta-wrap {
      position: fixed;
      bottom: 16px;
      left: 0;
      right: 0;
      z-index: 900;
      display: flex;
      justify-content: center;
      pointer-events: none;
      padding: 0 16px;
    }

    .btn-post-pin {
      pointer-events: auto;
      background: var(--coral);
      color: var(--white);
      border: 3.5px solid var(--navy);
      border-radius: 999px;
      padding: 14px 32px;
      font-family: inherit;
      font-size: 1.12rem;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 0 6px 0 var(--navy);
      display: inline-flex;
      align-items: center;
      gap: 8px;
      transition: transform 0.1s, box-shadow 0.1s, background-color 0.15s;
    }

    .btn-post-pin:hover {
      background: var(--coral-dark);
    }

    .btn-post-pin:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 var(--navy);
    }

    /* モーダル共通 */
    .modal-backdrop {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(20, 36, 75, 0.65);
      z-index: 1200;
      overflow-y: auto;
      padding: 14px 10px 40px;
      align-items: flex-start;
      justify-content: center;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-box {
      width: 100%;
      max-width: 600px;
      background: var(--white);
      border: 3.5px solid var(--navy);
      border-radius: 24px;
      box-shadow: 7px 7px 0 var(--navy);
      padding: 18px 16px 24px;
      position: relative;
      margin: auto 0;
      animation: popIn 0.18s ease-out;
    }

    @keyframes popIn {
      from { transform: scale(0.94); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }

    .modal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
      padding-bottom: 10px;
      border-bottom: 2.5px solid var(--navy);
    }

    .modal-title {
      margin: 0;
      font-size: 1.18rem;
      font-weight: 900;
    }

    .btn-close {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      border: 2.5px solid var(--navy);
      background: var(--yellow);
      color: var(--navy);
      font-size: 1.2rem;
      font-weight: 900;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 2px 2px 0 var(--navy);
      flex-shrink: 0;
    }

    /* 投稿フォーム内地図 */
    .picker-map-wrap {
      position: relative;
      width: 100%;
      height: 290px;
      border-radius: 16px;
      border: 3px solid var(--navy);
      overflow: hidden;
      margin-bottom: 10px;
    }

    #picker-map {
      width: 100%;
      height: 100%;
    }

    /* 地図中央の照準クロスヘア */
    .center-crosshair {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      z-index: 500;
      pointer-events: none;
      width: 28px;
      height: 28px;
      border: 2.5px dashed rgba(20, 36, 75, 0.7);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .center-crosshair::after {
      content: "+";
      font-weight: 900;
      color: var(--coral);
      font-size: 1.1rem;
    }

    .picker-tools {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 10px;
    }

    .btn-sub {
      border: 2.5px solid var(--navy);
      border-radius: 14px;
      padding: 10px 10px;
      font-family: inherit;
      font-size: 0.82rem;
      font-weight: 800;
      background: #e6f7ff;
      color: var(--navy);
      cursor: pointer;
      box-shadow: 2px 2px 0 var(--navy);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
    }

    .btn-sub:active {
      transform: translate(2px, 2px);
      box-shadow: 0 0 0 var(--navy);
    }

    .coord-box {
      background: var(--gray-bg);
      border: 2px solid var(--navy);
      border-radius: 12px;
      padding: 8px 12px;
      font-size: 0.82rem;
      font-weight: 800;
      margin-bottom: 12px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 6px;
    }

    .boundary-alert {
      display: none;
      background: #ffe3e3;
      border: 2.5px solid var(--coral-dark);
      color: #b01818;
      border-radius: 14px;
      padding: 10px 12px;
      font-size: 0.86rem;
      font-weight: 900;
      margin-bottom: 12px;
    }

    .boundary-alert.show {
      display: block;
    }

    .boundary-ok {
      color: #13795b;
    }

    /* フォームパーツ */
    .form-group {
      margin-bottom: 14px;
    }

    .form-label {
      display: block;
      font-weight: 900;
      font-size: 0.9rem;
      margin-bottom: 5px;
    }

    .req-badge {
      background: var(--coral);
      color: var(--white);
      font-size: 0.7rem;
      padding: 1px 6px;
      border-radius: 6px;
      margin-left: 6px;
      vertical-align: middle;
    }

    .opt-badge {
      background: #adb5bd;
      color: var(--white);
      font-size: 0.7rem;
      padding: 1px 6px;
      border-radius: 6px;
      margin-left: 6px;
      vertical-align: middle;
    }

    .form-input,
    .form-select,
    .form-textarea {
      width: 100%;
      border: 2.5px solid var(--navy);
      border-radius: 14px;
      padding: 11px 12px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--navy);
      background: var(--white);
    }

    .form-textarea {
      min-height: 92px;
      resize: vertical;
    }

    .photo-preview-wrap {
      margin-top: 8px;
      display: none;
      position: relative;
      width: fit-content;
    }

    .photo-preview-wrap.show {
      display: block;
    }

    .photo-preview-img {
      max-width: 100%;
      max-height: 190px;
      border-radius: 14px;
      border: 2.5px solid var(--navy);
      display: block;
    }

    .btn-remove-photo {
      margin-top: 6px;
      border: 2px solid var(--navy);
      background: #ffe3e3;
      border-radius: 10px;
      padding: 4px 10px;
      font-family: inherit;
      font-size: 0.78rem;
      font-weight: 800;
      cursor: pointer;
    }

    .btn-submit {
      width: 100%;
      background: var(--coral);
      color: var(--white);
      border: 3px solid var(--navy);
      border-radius: 16px;
      padding: 14px;
      font-family: inherit;
      font-size: 1.08rem;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 4px 4px 0 var(--navy);
      margin-top: 6px;
    }

    .btn-submit:disabled {
      background: #b8c2cc;
      color: #5c6773;
      cursor: not-allowed;
      box-shadow: none;
    }

    /* 詳細モーダル */
    .detail-photo {
      width: 100%;
      max-height: 290px;
      object-fit: cover;
      border-radius: 16px;
      border: 3px solid var(--navy);
      margin-bottom: 12px;
      background: #eef5fb;
    }

    .detail-meta-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      margin-bottom: 8px;
    }

    .detail-author-date {
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--text-muted);
      margin-bottom: 12px;
    }

    .detail-comment-body {
      background: var(--gray-bg);
      border: 2px solid var(--navy);
      border-radius: 16px;
      padding: 12px 14px;
      font-size: 0.96rem;
      font-weight: 700;
      white-space: pre-wrap;
      margin-bottom: 14px;
    }

    .btn-google-maps {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      width: 100%;
      text-decoration: none;
      background: var(--blue);
      color: var(--white);
      border: 3px solid var(--navy);
      border-radius: 16px;
      padding: 12px;
      font-weight: 900;
      font-size: 0.98rem;
      box-shadow: 3px 3px 0 var(--navy);
      margin-bottom: 14px;
    }

    .reaction-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 18px;
    }

    .btn-reaction {
      border: 2.5px solid var(--navy);
      border-radius: 16px;
      padding: 11px 8px;
      font-family: inherit;
      font-size: 0.88rem;
      font-weight: 900;
      background: var(--white);
      color: var(--navy);
      cursor: pointer;
      box-shadow: 3px 3px 0 var(--navy);
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }

    .btn-reaction.liked {
      background: #ffe3e8;
      color: var(--coral-dark);
      border-color: var(--navy);
    }

    .btn-reaction.reported {
      background: #fff3bf;
      color: #9c6b00;
    }

    /* コメント欄 */
    .comments-section {
      border-top: 2.5px dashed #cbd8e6;
      padding-top: 14px;
    }

    .comments-heading {
      margin: 0 0 10px;
      font-size: 1rem;
      font-weight: 900;
    }

    .comment-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin-bottom: 14px;
      max-height: 240px;
      overflow-y: auto;
    }

    .comment-item {
      background: #f8fbff;
      border: 2px solid var(--navy);
      border-radius: 14px;
      padding: 9px 12px;
    }

    .comment-item-head {
      display: flex;
      justify-content: space-between;
      font-size: 0.76rem;
      font-weight: 800;
      color: var(--text-muted);
      margin-bottom: 4px;
    }

    .comment-item-text {
      font-size: 0.88rem;
      font-weight: 700;
      margin: 0;
      white-space: pre-wrap;
    }

    .comment-form-box {
      background: #eef8fc;
      border: 2px solid var(--navy);
      border-radius: 16px;
      padding: 10px;
    }

    .comment-form-row {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .btn-send-comment {
      background: var(--mint);
      color: var(--white);
      border: 2.5px solid var(--navy);
      border-radius: 12px;
      padding: 10px;
      font-family: inherit;
      font-size: 0.92rem;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 2px 2px 0 var(--navy);
      text-shadow: 1px 1px 0 var(--navy);
    }

    /* トースト通知 */
    .toast-banner {
      position: fixed;
      top: 16px;
      left: 50%;
      transform: translateX(-50%) translateY(-140%);
      z-index: 2000;
      background: var(--navy);
      color: var(--white);
      border: 3px solid var(--yellow);
      border-radius: 999px;
      padding: 10px 20px;
      font-size: 0.88rem;
      font-weight: 800;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.25);
      transition: transform 0.25s ease;
      max-width: 92vw;
      text-align: center;
    }

    .toast-banner.show {
      transform: translateX(-50%) translateY(0);
    }

    .empty-state {
      text-align: center;
      padding: 32px 16px;
      font-weight: 800;
      color: var(--text-muted);
    }
  </style>
</head>
<body>

  <!-- お知らせトースト -->
  <div id="toast-banner" class="toast-banner" role="status" aria-live="polite"></div>

  <div class="container">
    <!-- ヘッダー -->
    <header class="site-header">
      <div class="header-left">
        <h1 class="app-title">
          <span class="title-ku">港区</span><span class="title-ura">ウラ</span><span class="title-map">MAP</span>
        </h1>
        <p class="header-subtitle">港区の“ウラ”なスポットを、みんなでピン留め。</p>
        <div class="pin-counter-badge">
          <span>📍 現在のピン数：</span>
          <strong id="total-pin-count">8</strong>
          <span>件</span>
        </div>
      </div>

      <div class="header-right">
        <!-- 添付犬キャラクター画像エリア（外部画像URLに差し替え可能・フォールバックSVG内蔵） -->
        <div class="mascot-box" title="港区ウラMAP マスコット犬">
          <svg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg" aria-label="港区ウラMAPの犬キャラクター">
            <rect width="200" height="200" fill="#dff5ff"/>
            <!-- 浮き輪＆海モチーフ -->
            <circle cx="100" cy="155" r="56" fill="#ff5d5d" stroke="#14244b" stroke-width="6"/>
            <circle cx="100" cy="155" r="32" fill="#ffffff" stroke="#14244b" stroke-width="5"/>
            <!-- 耳 -->
            <ellipse cx="48" cy="86" rx="22" ry="38" transform="rotate(-18 48 86)" fill="#d99b52" stroke="#14244b" stroke-width="6"/>
            <ellipse cx="152" cy="86" rx="22" ry="38" transform="rotate(18 152 86)" fill="#d99b52" stroke="#14244b" stroke-width="6"/>
            <!-- 顔 -->
            <circle cx="100" cy="96" r="52" fill="#f7c873" stroke="#14244b" stroke-width="6"/>
            <!-- マズル -->
            <ellipse cx="100" cy="112" rx="26" ry="20" fill="#fff8eb" stroke="#14244b" stroke-width="4"/>
            <!-- 目 -->
            <circle cx="80" cy="88" r="7" fill="#14244b"/>
            <circle cx="82" cy="86" r="2.5" fill="#ffffff"/>
            <circle cx="120" cy="88" r="7" fill="#14244b"/>
            <circle cx="122" cy="86" r="2.5" fill="#ffffff"/>
            <!-- 鼻と口 -->
            <ellipse cx="100" cy="105" rx="9" ry="6" fill="#14244b"/>
            <path d="M88 117 Q100 128 112 117" fill="none" stroke="#14244b" stroke-width="4.5" stroke-linecap="round"/>
            <!-- セーラー帽子 -->
            <path d="M68 48 Q100 28 132 48 L124 62 L76 62 Z" fill="#ffffff" stroke="#14244b" stroke-width="5" stroke-linejoin="round"/>
            <rect x="74" y="54" width="52" height="9" rx="4" fill="#1e88e5" stroke="#14244b" stroke-width="4"/>
          </svg>
        </div>
      </div>
    </header>

    <!-- 地図エリア -->
    <section class="pop-card map-panel" aria-label="大阪市港区マップ">
      <div class="map-frame">
        <div id="main-map"></div>
        <div id="boundary-status" class="map-status-chip">区境データ読込中...</div>
      </div>
      <div class="map-caption">
        <span class="legend-line"></span>
        <span>赤い線の内側が大阪市港区です。区の外側は暗く表示しています。</span>
      </div>
    </section>

    <!-- スポット一覧セクション -->
    <div class="ribbon-wrap">
      <h2 class="ribbon-label">📌 みんなの港区スポット一覧</h2>
    </div>

    <section class="pop-card controls-panel" aria-label="絞り込みと並び替え">
      <div id="category-filters" class="filter-scroll"></div>
      <div class="sort-row">
        <span id="filtered-count" class="result-count">全 8 件表示中</span>
        <div class="sort-buttons">
          <button type="button" class="sort-btn active" data-sort="newest">新着順</button>
          <button type="button" class="sort-btn" data-sort="likes">いいね順</button>
        </div>
      </div>
    </section>

    <main id="spots-list" class="spots-grid" aria-live="polite"></main>
  </div>

  <!-- 画面下部固定の「ピンを立てる」CTAボタン -->
  <div class="floating-cta-wrap">
    <button type="button" id="open-post-modal-btn" class="btn-post-pin">
      <span>📍</span>
      <span>ピンを立てる</span>
    </button>
  </div>

  <!-- 新規ピン投稿モーダル -->
  <div id="post-modal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="post-modal-title">
    <div class="modal-box">
      <div class="modal-header">
        <h2 id="post-modal-title" class="modal-title">📍 新しいピンを立てる</h2>
        <button type="button" id="close-post-modal-btn" class="btn-close" aria-label="閉じる">✕</button>
      </div>

      <form id="post-form" novalidate>
        <div class="form-group">
          <label class="form-label">① 地図で場所を選ぶ<span class="req-badge">必須</span></label>
          <p style="margin:0 0 8px; font-size:0.78rem; color:var(--text-muted); font-weight:700;">
            地図をタップ、ドラッグして「表示中心にピンを置く」、または現在地から選べます（2本指ピンチで拡大OK）。
          </p>

          <div class="picker-map-wrap">
            <div id="picker-map"></div>
            <div class="center-crosshair" aria-hidden="true"></div>
          </div>

          <div class="picker-tools">
            <button type="button" id="btn-pin-center" class="btn-sub">🎯 表示中心にピンを置く</button>
            <button type="button" id="btn-pin-gps" class="btn-sub">📡 現在地から置く</button>
          </div>

          <div class="coord-box">
            <span id="picked-coords-text">緯度: 34.65950 / 経度: 135.44850</span>
            <span id="picked-area-badge" class="boundary-ok">✅ 港区エリア内</span>
          </div>

          <div id="out-of-bounds-alert" class="boundary-alert">
            ⚠️ 大阪市港区の外側が選ばれています！赤い線の内側にピンを移動してください（区外には投稿できません）。
          </div>
        </div>

        <div class="form-group">
          <label for="input-title" class="form-label">② スポット名<span class="req-badge">必須</span></label>
          <input type="text" id="input-title" class="form-input" maxlength="40" placeholder="例：謎のタコ滑り台、路地裏のレトロ自販機" required />
        </div>

        <div class="form-group">
          <label for="input-category" class="form-label">③ カテゴリ<span class="req-badge">必須</span></label>
          <select id="input-category" class="form-select" required></select>
        </div>

        <div class="form-group">
          <label for="input-comment" class="form-label">④ 紹介コメント<span class="req-badge">必須</span></label>
          <textarea id="input-comment" class="form-textarea" maxlength="400" placeholder="どんな場所か、おすすめポイントやウラ情報を教えてください！" required></textarea>
        </div>

        <div class="form-group">
          <label for="input-nickname" class="form-label">⑤ ニックネーム<span class="opt-badge">任意</span></label>
          <input type="text" id="input-nickname" class="form-input" maxlength="20" placeholder="未入力なら「匿名」になります" />
        </div>

        <div class="form-group">
          <label for="input-photo" class="form-label">⑥ 写真<span class="opt-badge">任意</span></label>
          <input type="file" id="input-photo" class="form-input" accept="image/*" />
          <div id="photo-preview-wrap" class="photo-preview-wrap">
            <img id="photo-preview-img" class="photo-preview-img" alt="アップロード画像のプレビュー" />
            <button type="button" id="btn-remove-photo" class="btn-remove-photo">✕ 写真を削除する</button>
          </div>
        </div>

        <button type="submit" id="submit-post-btn" class="btn-submit">この場所にピンを立てる！</button>
      </form>
    </div>
  </div>

  <!-- スポット詳細モーダル -->
  <div id="detail-modal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="detail-title">
    <div class="modal-box">
      <div class="modal-header">
        <h2 id="detail-title" class="modal-title">スポット詳細</h2>
        <button type="button" id="close-detail-modal-btn" class="btn-close" aria-label="閉じる">✕</button>
      </div>
      <div id="detail-content"></div>
    </div>
  </div>

  <!-- Leaflet JS -->
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-20nQCchB9co0qIjJZRGuk2/Z9VM+kNiyxNV1lvTlZBo=" crossorigin=""></script>

  <script>
    /**
     * =========================================================================
     * 1. 定数・カテゴリ定義・初期公式ガイドピン（大阪市港区の正確な実座標）
     * =========================================================================
     */
    const CATEGORIES = [
      { id: 1, name: 'お店・グルメ', className: 'cat-bg-1', color: '#ff6b6b' },
      { id: 2, name: '定番・観光', className: 'cat-bg-2', color: '#ff9f1c' },
      { id: 3, name: 'モニュメント・史跡', className: 'cat-bg-3', color: '#845ec2' },
      { id: 4, name: 'マニアック・変わり種', className: 'cat-bg-4', color: '#e83e8c' },
      { id: 5, name: '景色・夕日', className: 'cat-bg-5', color: '#0096c7' },
      { id: 6, name: '公園・自然', className: 'cat-bg-6', color: '#2ec4b6' },
      { id: 7, name: 'その他', className: 'cat-bg-7', color: '#6c757d' }
    ];

    // 大阪市港区の初期中心座標（弁天町〜朝潮橋〜天保山をバランス良く収める位置）
    const MINATO_CENTER = [34.6592, 135.4475];

    // 初期表示する公式ガイドピン8件（実際の正確な緯度・経度）
    const INITIAL_OFFICIAL_SPOTS = [
      {
        id: 'official-1',
        title: '海遊館',
        categoryId: 2,
        comment: '世界最大級の水族館。ジンベエザメが泳ぐ巨大な太平洋水槽は圧巻！夕方以降のライトアップされた外観と海風も最高です。',
        nickname: '港区ウラMAP公式',
        lat: 34.654518,
        lng: 135.428965,
        photo: '',
        createdAt: '2026-01-01T10:00:00.000Z',
        isOfficial: true,
        likedBy: [],
        reportedBy: [],
        comments: [
          { id: 'c-init-1', nickname: '天保山キッズ', text: 'ワモンアザラシのユキちゃんが丸くて可愛すぎます！', createdAt: '2026-01-05T14:20:00.000Z' }
        ]
      },
      {
        id: 'official-2',
        title: '天保山大観覧車',
        categoryId: 2,
        comment: '高さ112.5mの港区のシンボル。晴れた日は明石海峡大橋や六甲山、関西空港まで一望できます。足元まで透明なシースルーゴンドラはスリル満点！',
        nickname: '港区ウラMAP公式',
        lat: 34.656272,
        lng: 135.430989,
        photo: '',
        createdAt: '2026-01-01T10:01:00.000Z',
        isOfficial: true,
        likedBy: [],
        reportedBy: [],
        comments: []
      },
      {
        id: 'official-3',
        title: '天保山山頂',
        categoryId: 5,
        comment: '天保山公園内にある標高4.53mの「日本一低い山」のひとつ。二等三角点があり、近くの商店で登山証明書も発行してもらえる隠れ人気スポットです。',
        nickname: '港区ウラMAP公式',
        lat: 34.658176,
        lng: 135.432775,
        photo: '',
        createdAt: '2026-01-01T10:02:00.000Z',
        isOfficial: true,
        likedBy: [],
        reportedBy: [],
        comments: []
      },
      {
        id: 'official-4',
        title: '築港赤レンガ倉庫',
        categoryId: 3,
        comment: '1923年（大正12年）に建てられた歴史ある赤レンガ倉庫。現在はクラシックカーミュージアム「GLION MUSEUM」として映画のワンシーンのような空間が広がります。',
        nickname: '港区ウラMAP公式',
        lat: 34.650226,
        lng: 135.433742,
        photo: '',
        createdAt: '2026-01-01T10:03:00.000Z',
        isOfficial: true,
        likedBy: [],
        reportedBy: [],
        comments: []
      },
      {
        id: 'official-5',
        title: '中央突堤',
        categoryId: 5,
        comment: '大阪港の海と空を独り占めできる穴場の絶景ポイント。赤い港大橋や大型船の行き来を眺めながら、大阪湾に沈む真っ赤な夕日を堪能できます。',
        nickname: '港区ウラMAP公式',
        lat: 34.649450,
        lng: 135.425850,
        photo: '',
        createdAt: '2026-01-01T10:04:00.000Z',
        isOfficial: true,
        likedBy: [],
        reportedBy: [],
        comments: []
      },
      {
        id: 'official-6',
        title: '八幡屋公園',
        categoryId: 6,
        comment: '朝潮橋駅すぐの広大な都市公園。芝生広場や緑豊かな散策路のほか、建築美が光るAsueアリーナ大阪や大阪プールがあり区民の憩いの場です。',
        nickname: '港区ウラMAP公式',
        lat: 34.661985,
        lng: 135.446155,
        photo: '',
        createdAt: '2026-01-01T10:05:00.000Z',
        isOfficial: true,
        likedBy: [],
        reportedBy: [],
        comments: []
      },
      {
        id: 'official-7',
        title: '空庭温泉',
        categoryId: 2,
        comment: '弁天町駅直結の関西最大級の温泉型テーマパーク。安土桃山時代をイメージした館内や、約1,000坪の広大な天空日本庭園で非日常気分を味わえます。',
        nickname: '港区ウラMAP公式',
        lat: 34.668380,
        lng: 135.461480,
        photo: '',
        createdAt: '2026-01-01T10:06:00.000Z',
        isOfficial: true,
        likedBy: [],
        reportedBy: [],
        comments: []
      },
      {
        id: 'official-8',
        title: '甚兵衛渡船場',
        categoryId: 4,
        comment: '港区福崎と大正区泉尾を結ぶ、大阪市営の無料渡し船！自転車ごと乗船でき、わずか数分の小さな船旅が味わえるローカル感たっぷりの移動手段です。',
        nickname: '港区ウラMAP公式',
        lat: 34.646840,
        lng: 135.465520,
        photo: '',
        createdAt: '2026-01-01T10:07:00.000Z',
        isOfficial: true,
        likedBy: [],
        reportedBy: [],
        comments: []
      }
    ];

    // OpenStreetMap Relation 358682 取得失敗時のフォールバック用・大阪市港区概形ポリゴン（[lng, lat]形式）
    const FALLBACK_MINATO_POLYGON = [[
      [135.4235, 34.6490],
      [135.4240, 34.6565],
      [135.4290, 34.6598],
      [135.4365, 34.6635],
      [135.4445, 34.6688],
      [135.4535, 34.6745],
      [135.4645, 34.6752],
      [135.4692, 34.6710],
      [135.4685, 34.6630],
      [135.4675, 34.6530],
      [135.4660, 34.6458],
      [135.4580, 34.6455],
      [135.4485, 34.6462],
      [135.4385, 34.6470],
      [135.4285, 34.6475],
      [135.4235, 34.6490]
    ]];

    /**
     * =========================================================================
     * 2. データアクセス層（将来 Firebase / Supabase に差し替えやすい分離設計）
     * =========================================================================
     */
    const STORAGE_KEYS = {
      SPOTS: 'minato_uramap_spots_v1',
      CLIENT_ID: 'minato_uramap_client_id_v1',
      BOUNDARY_CACHE: 'minato_uramap_rel_358682_v1'
    };

    const DataRepository = {
      // ブラウザ固有の匿名クライアントIDを取得・生成
      getClientId() {
        let cid = localStorage.getItem(STORAGE_KEYS.CLIENT_ID);
        if (!cid) {
          cid = 'client_' + Date.now().toString(36) + '_' + Math.random().toString(36).slice(2, 10);
          localStorage.setItem(STORAGE_KEYS.CLIENT_ID, cid);
        }
        return cid;
      },

      // 全スポット一覧を取得（DB差し替え対象①）
      async fetchSpots() {
        const raw = localStorage.getItem(STORAGE_KEYS.SPOTS);
        if (!raw) {
          localStorage.setItem(STORAGE_KEYS.SPOTS, JSON.stringify(INITIAL_OFFICIAL_SPOTS));
          return [...INITIAL_OFFICIAL_SPOTS];
        }
        try {
          const parsed = JSON.parse(raw);
          return Array.isArray(parsed) && parsed.length > 0 ? parsed : [...INITIAL_OFFICIAL_SPOTS];
        } catch (e) {
          console.error('保存データの読み込みに失敗しました:', e);
          return [...INITIAL_OFFICIAL_SPOTS];
        }
      },

      // スポット一覧を保存（DB差し替え対象②）
      async saveAllSpots(spots) {
        try {
          localStorage.setItem(STORAGE_KEYS.SPOTS, JSON.stringify(spots));
        } catch (e) {
          throw new Error('保存容量の上限に達しました。写真のサイズを小さくしてお試しください。');
        }
      },

      // 新規スポットを追加（DB差し替え対象③）
      async createSpot(newSpotData) {
        const spots = await this.fetchSpots();
        const spot = {
          id: 'spot_' + Date.now() + '_' + Math.random().toString(36).slice(2, 7),
          title: newSpotData.title,
          categoryId: Number(newSpotData.categoryId),
          comment: newSpotData.comment,
          nickname: newSpotData.nickname.trim() || '匿名',
          lat: Number(newSpotData.lat),
          lng: Number(newSpotData.lng),
          photo: newSpotData.photo || '',
          createdAt: new Date().toISOString(),
          isOfficial: false,
          likedBy: [],
          reportedBy: [],
          comments: []
        };
        // 新着順で先頭に追加
        spots.unshift(spot);
        await this.saveAllSpots(spots);
        return spot;
      },

      // いいねトグル（DB差し替え対象④）
      async toggleLike(spotId, clientId) {
        const spots = await this.fetchSpots();
        const target = spots.find(s => s.id === spotId);
        if (!target) return null;

        target.likedBy = target.likedBy || [];
        const idx = target.likedBy.indexOf(clientId);
        if (idx >= 0) {
          target.likedBy.splice(idx, 1);
        } else {
          target.likedBy.push(clientId);
        }
        await this.saveAllSpots(spots);
        return target;
      },

      // 「事実と違う」報告トグル＆5件自動削除（DB差し替え対象⑤）
      async toggleReport(spotId, clientId) {
        const spots = await this.fetchSpots();
        const targetIndex = spots.findIndex(s => s.id === spotId);
        if (targetIndex < 0) return { deleted: false, spot: null };

        const target = spots[targetIndex];
        target.reportedBy = target.reportedBy || [];
        const idx = target.reportedBy.indexOf(clientId);
        if (idx >= 0) {
          target.reportedBy.splice(idx, 1);
        } else {
          target.reportedBy.push(clientId);
        }

        // 5件集まったら自動削除
        if (target.reportedBy.length >= 5) {
          spots.splice(targetIndex, 1);
          await this.saveAllSpots(spots);
          return { deleted: true, deletedTitle: target.title, spot: null };
        }

        await this.saveAllSpots(spots);
        return { deleted: false, spot: target };
      },

      // コメント追加（DB差し替え対象⑥）
      async addComment(spotId, nickname, text) {
        const spots = await this.fetchSpots();
        const target = spots.find(s => s.id === spotId);
        if (!target) return null;

        target.comments = target.comments || [];
        target.comments.push({
          id: 'cmt_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
          nickname: nickname.trim() || '匿名',
          text: text.trim(),
          createdAt: new Date().toISOString()
        });
        await this.saveAllSpots(spots);
        return target;
      }
    };

    /**
     * =========================================================================
     * 3. アプリケーション状態管理
     * =========================================================================
     */
    const AppState = {
      spots: [],
      selectedCategory: 'all', // 'all' または 1〜7
      sortBy: 'newest',        // 'newest' または 'likes'
      activeSpotId: null,
      clientId: DataRepository.getClientId(),
      minatoPolygons: FALLBACK_MINATO_POLYGON, // [[[lng, lat], ...], ...]
      pickedLatLng: { lat: MINATO_CENTER[0], lng: MINATO_CENTER[1] },
      isPickedInside: true,
      uploadedPhotoBase64: ''
    };

    let mainMap = null;
    let mainMarkersLayer = null;
    let mainBoundaryLayer = null;

    let pickerMap = null;
    let pickerMarker = null;
    let pickerBoundaryLayer = null;

    /**
     * =========================================================================
     * 4. 行政界（OpenStreetMap Relation 358682）取得＆内外判定（Ray-Casting）
     * =========================================================================
     */
    async function loadMinatoBoundary() {
      const statusChip = document.getElementById('boundary-status');

      // まずローカルキャッシュ確認
      const cached = localStorage.getItem(STORAGE_KEYS.BOUNDARY_CACHE);
      if (cached) {
        try {
          const rings = JSON.parse(cached);
          if (Array.isArray(rings) && rings.length > 0) {
            AppState.minatoPolygons = rings;
            statusChip.textContent = '港区行政界表示中';
            return;
          }
        } catch (_) {}
      }

      // Overpass API から OpenStreetMap Relation 358682 のジオメトリを取得
      try {
        const query = `[out:json][timeout:15];relation(358682);out geom;`;
        const url = 'https://overpass-api.de/api/interpreter?data=' + encodeURIComponent(query);
        const res = await fetch(url);
        if (!res.ok) throw new Error('Overpass API error');
        const data = await res.json();

        const rel = data.elements && data.elements.find(el => el.type === 'relation' && el.id === 358682);
        if (!rel || !rel.members) throw new Error('Relation 358682 not found');

        const outerWays = rel.members
          .filter(m => m.type === 'way' && (m.role === 'outer' || m.role === '') && Array.isArray(m.geometry))
          .map(m => m.geometry.map(pt => [pt.lon, pt.lat]));

        const stitchedRings = stitchWaySegments(outerWays);
        if (stitchedRings.length > 0) {
          AppState.minatoPolygons = stitchedRings;
          localStorage.setItem(STORAGE_KEYS.BOUNDARY_CACHE, JSON.stringify(stitchedRings));
          statusChip.textContent = '港区行政界（OSM 358682）';
          return;
        }
        throw new Error('Polygon stitching failed');
      } catch (err) {
        console.warn('OSM Relation 358682 のリアルタイム取得をフォールバックで補完します:', err);
        AppState.minatoPolygons = FALLBACK_MINATO_POLYGON;
        statusChip.textContent = '港区エリア表示中';
      }
    }

    // Overpass APIのバラバラなouter way線分を閉じたポリゴンリングに結合
    function stitchWaySegments(segments) {
      const unused = segments.map(seg => [...seg]);
      const rings = [];
      const isSamePt = (a, b) => Math.abs(a[0] - b[0]) < 1e-6 && Math.abs(a[1] - b[1]) < 1e-6;

      while (unused.length > 0) {
        let current = unused.shift();
        let changed = true;

        while (changed && !isSamePt(current[0], current[current.length - 1])) {
          changed = false;
          const tail = current[current.length - 1];
          const head = current[0];

          for (let i = 0; i < unused.length; i++) {
            const seg = unused[i];
            const sHead = seg[0];
            const sTail = seg[seg.length - 1];

            if (isSamePt(tail, sHead)) {
              current = current.concat(seg.slice(1));
              unused.splice(i, 1);
              changed = true;
              break;
            } else if (isSamePt(tail, sTail)) {
              current = current.concat([...seg].reverse().slice(1));
              unused.splice(i, 1);
              changed = true;
              break;
            } else if (isSamePt(head, sTail)) {
              current = seg.slice(0, -1).concat(current);
              unused.splice(i, 1);
              changed = true;
              break;
            } else if (isSamePt(head, sHead)) {
              current = [...seg].reverse().slice(0, -1).concat(current);
              unused.splice(i, 1);
              changed = true;
              break;
            }
          }
        }

        if (current.length >= 4) {
          if (!isSamePt(current[0], current[current.length - 1])) {
            current.push([...current[0]]);
          }
          rings.push(current);
        }
      }
      return rings;
    }

    // 点がポリゴン内部にあるか判定（Ray-Castingアルゴリズム）
    function isPointInRing(lng, lat, ring) {
      let inside = false;
      for (let i = 0, j = ring.length - 1; i < ring.length; j = i++) {
        const xi = ring[i][0], yi = ring[i][1];
        const xj = ring[j][0], yj = ring[j][1];
        const intersect = ((yi > lat) !== (yj > lat)) &&
          (lng < (xj - xi) * (lat - yi) / ((yj - yi) || 1e-12) + xi);
        if (intersect) inside = !inside;
      }
      return inside;
    }

    function isInsideMinatoWard(lat, lng) {
      return AppState.minatoPolygons.some(ring => isPointInRing(lng, lat, ring));
    }

    // 港区の外側を暗く覆い、区境を「白＋赤」の二重線で強調描画するレイヤー生成
    function createMaskAndBoundaryGroup(polygons) {
      const group = L.layerGroup();

      // 世界全体を覆う外側矩形（反時計回り）
      const worldOuter = [
        [-180, -90],
        [180, -90],
        [180, 90],
        [-180, 90],
        [-180, -90]
      ];

      // 港区ポリゴンを「穴（ホール）」としてくり抜いたマスクGeoJSON
      const maskGeoJson = {
        type: 'Feature',
        geometry: {
          type: 'Polygon',
          coordinates: [worldOuter, ...polygons]
        }
      };

      // 区外を暗くするオーバーレイ
      L.geoJSON(maskGeoJson, {
        style: {
          stroke: false,
          fillColor: '#0c1833',
          fillOpacity: 0.56
        },
        interactive: false
      }).addTo(group);

      // 港区の境界線ポリゴン
      const boundaryGeoJson = {
        type: 'Feature',
        geometry: {
          type: 'MultiPolygon',
          coordinates: polygons.map(ring => [ring])
        }
      };

      // 下地の太い白線
      L.geoJSON(boundaryGeoJson, {
        style: {
          color: '#ffffff',
          weight: 7,
          opacity: 0.95,
          fill: false
        },
        interactive: false
      }).addTo(group);

      // 上に重ねる鮮やかな赤線
      L.geoJSON(boundaryGeoJson, {
        style: {
          color: '#ff2a2a',
          weight: 3.5,
          opacity: 1,
          fill: false
        },
        interactive: false
      }).addTo(group);

      return group;
    }

    /**
     * =========================================================================
     * 5. 地図初期化（メイン地図 ＆ 投稿用ピッカー地図）
     * =========================================================================
     */
    function initMainMap() {
      mainMap = L.map('main-map', {
        center: MINATO_CENTER,
        zoom: 14,
        zoomControl: true,
        tap: true
      });

      L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        maxZoom: 19,
        attribution: '&copy; OpenStreetMap contributors'
      }).addTo(mainMap);

      mainBoundaryLayer = createMaskAndBoundaryGroup(AppState.minatoPolygons).addTo(mainMap);
      mainMarkersLayer = L.layerGroup().addTo(mainMap);
    }

    function refreshMainBoundaryLayer() {
      if (!mainMap) return;
      if (mainBoundaryLayer) {
        mainMap.removeLayer(mainBoundaryLayer);
      }
      mainBoundaryLayer = createMaskAndBoundaryGroup(AppState.minatoPolygons).addTo(mainMap);
    }

    function initOrResetPickerMap() {
      const startLat = MINATO_CENTER[0];
      const startLng = MINATO_CENTER[1];

      if (!pickerMap) {
        pickerMap = L.map('picker-map', {
          center: [startLat, startLng],
          zoom: 15,
          zoomControl: true,       // ＋／−ボタン
          touchZoom: 'center',     // スマホ2本指ピンチ対応
          bounceAtZoomLimits: false
        });

        // 2本指ピンチイン／ピンチアウトで「指の間の地点」を中心に拡大縮小
        pickerMap.options.touchZoom = true;

        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
          maxZoom: 19,
          attribution: '&copy; OpenStreetMap'
        }).addTo(pickerMap);

        pickerBoundaryLayer = createMaskAndBoundaryGroup(AppState.minatoPolygons).addTo(pickerMap);

        // ピッカー用マーカー
        const pickerIcon = L.divIcon({
          className: 'custom-pin-wrapper',
          html: `<div class="pin-marker" style="background:#ff5d5d;"><span>★</span></div>`,
          iconSize: [34, 34],
          iconAnchor: [17, 34]
        });

        pickerMarker = L.marker([startLat, startLng], {
          icon: pickerIcon,
          draggable: true
        }).addTo(pickerMap);

        // 1. 地図タップでピンを移動
        pickerMap.on('click', (e) => {
          setPickedLocation(e.latlng.lat, e.latlng.lng, false);
        });

        // マーカードラッグでも座標更新
        pickerMarker.on('dragend', () => {
          const pos = pickerMarker.getLatLng();
          setPickedLocation(pos.lat, pos.lng, false);
        });
      } else {
        if (pickerBoundaryLayer) {
          pickerMap.removeLayer(pickerBoundaryLayer);
        }
        pickerBoundaryLayer = createMaskAndBoundaryGroup(AppState.minatoPolygons).addTo(pickerMap);
        pickerMap.setView([startLat, startLng], 15);
      }

      setTimeout(() => {
        pickerMap.invalidateSize();
        setPickedLocation(startLat, startLng, true);
      }, 120);
    }

    // 選択位置の更新と港区内外判定
    function setPickedLocation(lat, lng, panToCenter = false) {
      AppState.pickedLatLng = { lat, lng };
      if (pickerMarker) {
        pickerMarker.setLatLng([lat, lng]);
      }
      if (panToCenter && pickerMap) {
        pickerMap.panTo([lat, lng]);
      }

      document.getElementById('picked-coords-text').textContent =
        `緯度: ${lat.toFixed(5)} / 経度: ${lng.toFixed(5)}`;

      const inside = isInsideMinatoWard(lat, lng);
      AppState.isPickedInside = inside;

      const badge = document.getElementById('picked-area-badge');
      const alertBox = document.getElementById('out-of-bounds-alert');
      const submitBtn = document.getElementById('submit-post-btn');

      if (inside) {
        badge.textContent = '✅ 港区エリア内';
        badge.className = 'boundary-ok';
        alertBox.classList.remove('show');
        submitBtn.disabled = false;
      } else {
        badge.textContent = '❌ 港区のエリア外';
        badge.className = '';
        badge.style.color = '#d92626';
        alertBox.classList.add('show');
        submitBtn.disabled = true;
      }
    }

    /**
     * =========================================================================
     * 6. 画面描画（ピン・一覧カード・フィルタ・詳細モーダル）
     * =========================================================================
     */
    function getCategoryInfo(categoryId) {
      return CATEGORIES.find(c => c.id === Number(categoryId)) || CATEGORIES[6];
    }

    function getDisplaySpots() {
      // 全スポットに対して通しの表示番号を付与（新着順ベースで1〜N）
      const sortedByNewest = [...AppState.spots].sort(
        (a, b) => new Date(b.createdAt) - new Date(a.createdAt)
      );

      const numbered = sortedByNewest.map((spot, idx) => ({
        ...spot,
        displayNumber: idx + 1
      }));

      // カテゴリ絞り込み
      const filtered = AppState.selectedCategory === 'all'
        ? numbered
        : numbered.filter(s => Number(s.categoryId) === Number(AppState.selectedCategory));

      // 並び替え
      if (AppState.sortBy === 'likes') {
        filtered.sort((a, b) => {
          const diff = (b.likedBy?.length || 0) - (a.likedBy?.length || 0);
          return diff !== 0 ? diff : new Date(b.createdAt) - new Date(a.createdAt);
        });
      }

      return filtered;
    }

    function renderAll() {
      const displaySpots = getDisplaySpots();

      // ヘッダーの総ピン件数更新
      document.getElementById('total-pin-count').textContent = AppState.spots.length;
      document.getElementById('filtered-count').textContent =
        `${displaySpots.length} 件表示中（全 ${AppState.spots.length} 件）`;

      renderMapMarkers(displaySpots);
      renderSpotCards(displaySpots);
    }

    function renderMapMarkers(spots) {
      if (!mainMarkersLayer) return;
      mainMarkersLayer.clearLayers();

      spots.forEach(spot => {
        const cat = getCategoryInfo(spot.categoryId);
        const isActive = spot.id === AppState.activeSpotId;

        const icon = L.divIcon({
          className: 'custom-pin-wrapper',
          html: `<div class="pin-marker ${cat.className} ${isActive ? 'active-pin' : ''}"><span>${spot.displayNumber}</span></div>`,
          iconSize: [34, 34],
          iconAnchor: [17, 34]
        });

        const marker = L.marker([spot.lat, spot.lng], { icon });
        marker.on('click', () => {
          openDetailModal(spot.id, false);
        });
        marker.addTo(mainMarkersLayer);
      });
    }

    function renderSpotCards(spots) {
      const listEl = document.getElementById('spots-list');
      listEl.innerHTML = '';

      if (spots.length === 0) {
        listEl.innerHTML = `
          <div class="pop-card empty-state" style="grid-column: 1 / -1;">
            このカテゴリのスポットはまだありません。<br>下の「ピンを立てる」から最初の投稿をしてみよう！
          </div>
        `;
        return;
      }

      spots.forEach(spot => {
        const cat = getCategoryInfo(spot.categoryId);
        const likeCount = spot.likedBy ? spot.likedBy.length : 0;
        const commentCount = spot.comments ? spot.comments.length : 0;
        const reportCount = spot.reportedBy ? spot.reportedBy.length : 0;

        const card = document.createElement('article');
        card.className = 'pop-card spot-card';
        card.setAttribute('tabindex', '0');
        card.setAttribute('role', 'button');
        card.setAttribute('aria-label', `${spot.title}の詳細を開く`);

        card.innerHTML = `
          <div>
            <div class="spot-card-top">
              <div style="display:flex; align-items:center; gap:6px; flex-wrap:wrap;">
                <span class="spot-num-badge ${cat.className}">${spot.displayNumber}</span>
                <span class="cat-pill ${cat.className}">${escapeHtml(cat.name)}</span>
              </div>
              ${spot.isOfficial ? '<span class="official-tag">★公式ガイド</span>' : ''}
            </div>

            <div class="spot-card-body">
              <div class="spot-card-text">
                <h3 class="spot-title">${escapeHtml(spot.title)}</h3>
                <p class="spot-excerpt">${escapeHtml(spot.comment)}</p>
              </div>
              ${spot.photo ? `<img class="spot-thumb" src="${spot.photo}" alt="${escapeHtml(spot.title)}の写真" loading="lazy" />` : ''}
            </div>
          </div>

          <div class="spot-card-footer">
            <div class="meta-stats">
              <span class="stat-like">♥ ${likeCount}</span>
              <span class="stat-comment">💬 ${commentCount}</span>
            </div>
            <span class="stat-report ${reportCount >= 3 ? 'warn' : ''}">事実と違う ${reportCount}/5</span>
          </div>
        `;

        // カードタップで地図上のピンと連動して詳細を開く
        card.addEventListener('click', () => {
          openDetailModal(spot.id, true);
        });

        listEl.appendChild(card);
      });
    }

    function renderCategoryControls() {
      // フィルタチップ生成
      const filterContainer = document.getElementById('category-filters');
      filterContainer.innerHTML = '';

      const allBtn = document.createElement('button');
      allBtn.type = 'button';
      allBtn.className = 'filter-chip active';
      allBtn.textContent = 'すべて';
      allBtn.dataset.cat = 'all';
      filterContainer.appendChild(allBtn);

      CATEGORIES.forEach(cat => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'filter-chip';
        btn.textContent = cat.name;
        btn.dataset.cat = String(cat.id);
        filterContainer.appendChild(btn);
      });

      filterContainer.addEventListener('click', (e) => {
        const target = e.target.closest('.filter-chip');
        if (!target) return;
        AppState.selectedCategory = target.dataset.cat;
        filterContainer.querySelectorAll('.filter-chip').forEach(b => b.classList.remove('active'));
        target.classList.add('active');
        renderAll();
      });

      // 投稿フォームのカテゴリ選択肢生成
      const selectEl = document.getElementById('input-category');
      selectEl.innerHTML = CATEGORIES.map(
        cat => `<option value="${cat.id}">${cat.id}. ${escapeHtml(cat.name)}</option>`
      ).join('');
    }

    /**
     * =========================================================================
     * 7. スポット詳細モーダル（いいね・事実と違う・経路案内・コメント）
     * =========================================================================
     */
    function openDetailModal(spotId, flyToMap = true) {
      const spot = AppState.spots.find(s => s.id === spotId);
      if (!spot) return;

      AppState.activeSpotId = spotId;
      renderAll();

      if (flyToMap && mainMap) {
        mainMap.flyTo([spot.lat, spot.lng], 16, { duration: 0.6 });
      }

      renderDetailModalContent(spot);
      document.getElementById('detail-modal').classList.add('open');
    }

    function renderDetailModalContent(spot) {
      const cat = getCategoryInfo(spot.categoryId);
      const liked = (spot.likedBy || []).includes(AppState.clientId);
      const reported = (spot.reportedBy || []).includes(AppState.clientId);
      const likeCount = (spot.likedBy || []).length;
      const reportCount = (spot.reportedBy || []).length;
      const comments = spot.comments || [];

      // Googleマップ経路案内URL
      const googleMapsDirUrl = `https://www.google.com/maps/dir/?api=1&destination=${spot.lat},${spot.lng}`;

      document.getElementById('detail-title').textContent = spot.title;

      const contentEl = document.getElementById('detail-content');
      contentEl.innerHTML = `
        ${spot.photo ? `<img class="detail-photo" src="${spot.photo}" alt="${escapeHtml(spot.title)}" />` : ''}

        <div class="detail-meta-row">
          <span class="cat-pill ${cat.className}">${escapeHtml(cat.name)}</span>
          ${spot.isOfficial ? '<span class="official-tag">★港区ウラMAP公式ガイド</span>' : ''}
        </div>

        <div class="detail-author-date">
          投稿者：<strong>${escapeHtml(spot.nickname || '匿名')}</strong> ／ 投稿日時：${formatDateTime(spot.createdAt)}
        </div>

        <div class="detail-comment-body">${escapeHtml(spot.comment)}</div>

        <a href="${googleMapsDirUrl}" target="_blank" rel="noopener noreferrer" class="btn-google-maps">
          <span>🗺️</span>
          <span>ここへ行く（Googleマップ経路案内）</span>
        </a>

        <div class="reaction-row">
          <button type="button" id="btn-toggle-like" class="btn-reaction ${liked ? 'liked' : ''}">
            <span>${liked ? '❤️' : '🤍'}</span>
            <span>いいね ${likeCount}</span>
          </button>

          <button type="button" id="btn-toggle-report" class="btn-reaction ${reported ? 'reported' : ''}">
            <span>⚠️</span>
            <span>事実と違う ${reportCount}/5</span>
          </button>
        </div>

        <section class="comments-section">
          <h3 class="comments-heading">💬 みんなのコメント（${comments.length}件）</h3>
          <div id="detail-comment-list" class="comment-list">
            ${
              comments.length === 0
                ? '<p style="margin:4px 0; font-size:0.84rem; color:var(--text-muted); font-weight:700;">まだコメントはありません。最初のコメントを書いてみよう！</p>'
                : comments.map(c => `
                    <div class="comment-item">
                      <div class="comment-item-head">
                        <span>${escapeHtml(c.nickname || '匿名')}</span>
                        <span>${formatDateTime(c.createdAt)}</span>
                      </div>
                      <p class="comment-item-text">${escapeHtml(c.text)}</p>
                    </div>
                  `).join('')
            }
          </div>

          <form id="detail-comment-form" class="comment-form-box">
            <div class="comment-form-row">
              <input type="text" id="comment-nickname-input" class="form-input" style="padding:8px 10px; font-size:0.86rem;" maxlength="20" placeholder="ニックネーム（未入力なら「匿名」）" />
              <textarea id="comment-text-input" class="form-textarea" style="min-height:64px; padding:8px 10px; font-size:0.88rem;" maxlength="250" placeholder="行った感想や補足情報をコメントしよう！" required></textarea>
              <button type="submit" class="btn-send-comment">コメントを投稿する</button>
            </div>
          </form>
        </section>
      `;

      // いいねボタンイベント
      document.getElementById('btn-toggle-like').addEventListener('click', async () => {
        const updated = await DataRepository.toggleLike(spot.id, AppState.clientId);
        AppState.spots = await DataRepository.fetchSpots();
        renderAll();
        if (updated) renderDetailModalContent(updated);
      });

      // 「事実と違う」ボタンイベント
      document.getElementById('btn-toggle-report').addEventListener('click', async () => {
        const result = await DataRepository.toggleReport(spot.id, AppState.clientId);
        AppState.spots = await DataRepository.fetchSpots();
        renderAll();

        if (result.deleted) {
          closeDetailModal();
          showToast(`「${result.deletedTitle}」は「事実と違う」が5件集まったため自動削除されました。`);
        } else if (result.spot) {
          renderDetailModalContent(result.spot);
        }
      });

      // コメント投稿イベント
      document.getElementById('detail-comment-form').addEventListener('submit', async (e) => {
        e.preventDefault();
        const nickEl = document.getElementById('comment-nickname-input');
        const textEl = document.getElementById('comment-text-input');
        const text = textEl.value.trim();
        if (!text) {
          showToast('コメント内容を入力してください。');
          return;
        }

        const updated = await DataRepository.addComment(spot.id, nickEl.value, text);
        AppState.spots = await DataRepository.fetchSpots();
        renderAll();
        if (updated) {
          renderDetailModalContent(updated);
          showToast('コメントを追加しました！');
        }
      });
    }

    function closeDetailModal() {
      document.getElementById('detail-modal').classList.remove('open');
      AppState.activeSpotId = null;
      renderAll();
    }

    /**
     * =========================================================================
     * 8. 投稿フォーム・画像圧縮リサイズ・バリデーション
     * =========================================================================
     */
    function openPostModal() {
      document.getElementById('post-form').reset();
      AppState.uploadedPhotoBase64 = '';
      document.getElementById('photo-preview-wrap').classList.remove('show');
      document.getElementById('post-modal').classList.add('open');
      initOrResetPickerMap();
    }

    function closePostModal() {
      document.getElementById('post-modal').classList.remove('open');
    }

    // スマホ撮影写真でもlocalStorageに収まるようCanvasで適度に圧縮リサイズ
    function compressImageFile(file) {
      return new Promise((resolve, reject) => {
        if (!file.type.startsWith('image/')) {
          reject(new Error('画像ファイルを選択してください。'));
          return;
        }
        const reader = new FileReader();
        reader.onload = (ev) => {
          const img = new Image();
          img.onload = () => {
            const maxDim = 900;
            let w = img.width;
            let h = img.height;
            if (w > maxDim || h > maxDim) {
              if (w > h) {
                h = Math.round((h * maxDim) / w);
                w = maxDim;
              } else {
                w = Math.round((w * maxDim) / h);
                h = maxDim;
              }
            }
            const canvas = document.createElement('canvas');
            canvas.width = w;
            canvas.height = h;
            const ctx = canvas.getContext('2d');
            ctx.drawImage(img, 0, 0, w, h);
            resolve(canvas.toDataURL('image/jpeg', 0.78));
          };
          img.onerror = () => reject(new Error('画像の読み込みに失敗しました。別の画像をお試しください。'));
          img.src = ev.target.result;
        };
        reader.onerror = () => reject(new Error('ファイルの読み込みに失敗しました。'));
        reader.readAsDataURL(file);
      });
    }

    function bindEvents() {
      // 並び替え切り替え
      document.querySelectorAll('.sort-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          AppState.sortBy = btn.dataset.sort;
          document.querySelectorAll('.sort-btn').forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          renderAll();
        });
      });

      // モーダル開閉
      document.getElementById('open-post-modal-btn').addEventListener('click', openPostModal);
      document.getElementById('close-post-modal-btn').addEventListener('click', closePostModal);
      document.getElementById('close-detail-modal-btn').addEventListener('click', closeDetailModal);

      // モーダル背景タップで閉じる
      document.getElementById('post-modal').addEventListener('click', (e) => {
        if (e.target.id === 'post-modal') closePostModal();
      });
      document.getElementById('detail-modal').addEventListener('click', (e) => {
        if (e.target.id === 'detail-modal') closeDetailModal();
      });

      // 2.「表示中心にピンを置く」ボタン
      document.getElementById('btn-pin-center').addEventListener('click', () => {
        if (!pickerMap) return;
        const center = pickerMap.getCenter();
        setPickedLocation(center.lat, center.lng, false);
        showToast('地図の中心にピンを移動しました！');
      });

      // 3.「現在地から置く」ボタン
      document.getElementById('btn-pin-gps').addEventListener('click', () => {
        if (!navigator.geolocation) {
          showToast('お使いのブラウザは現在地取得に対応していません。');
          return;
        }
        showToast('現在地を取得しています...');
        navigator.geolocation.getCurrentPosition(
          (pos) => {
            const { latitude, longitude } = pos.coords;
            if (pickerMap) {
              pickerMap.setView([latitude, longitude], 17);
            }
            setPickedLocation(latitude, longitude, true);
            if (!isInsideMinatoWard(latitude, longitude)) {
              showToast('現在地は大阪市港区の外側のようです。赤い線の内側を選んでください。');
            } else {
              showToast('現在地にピンを置きました！');
            }
          },
          (err) => {
            let msg = '現在地を取得できませんでした。';
            if (err.code === 1) msg = '位置情報の利用が許可されていません。端末の設定をご確認ください。';
            showToast(msg);
          },
          { enableHighAccuracy: true, timeout: 10000 }
        );
      });

      // 写真アップロードプレビュー
      document.getElementById('input-photo').addEventListener('change', async (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        try {
          const dataUrl = await compressImageFile(file);
          AppState.uploadedPhotoBase64 = dataUrl;
          document.getElementById('photo-preview-img').src = dataUrl;
          document.getElementById('photo-preview-wrap').classList.add('show');
        } catch (err) {
          showToast(err.message);
          e.target.value = '';
        }
      });

      document.getElementById('btn-remove-photo').addEventListener('click', () => {
        AppState.uploadedPhotoBase64 = '';
        document.getElementById('input-photo').value = '';
        document.getElementById('photo-preview-wrap').classList.remove('show');
      });

      // 投稿フォーム送信
      document.getElementById('post-form').addEventListener('submit', async (e) => {
        e.preventDefault();

        if (!AppState.isPickedInside) {
          showToast('大阪市港区の範囲外には投稿できません。赤い線の内側を選んでください。');
          return;
        }

        const title = document.getElementById('input-title').value.trim();
        const categoryId = document.getElementById('input-category').value;
        const comment = document.getElementById('input-comment').value.trim();
        const nickname = document.getElementById('input-nickname').value.trim();

        if (!title) {
          showToast('スポット名を入力してください。');
          return;
        }
        if (!comment) {
          showToast('紹介コメントを入力してください。');
          return;
        }

        try {
          const created = await DataRepository.createSpot({
            title,
            categoryId,
            comment,
            nickname,
            lat: AppState.pickedLatLng.lat,
            lng: AppState.pickedLatLng.lng,
            photo: AppState.uploadedPhotoBase64
          });

          // フィルタや並び替えを新着順・すべてに戻して先頭に表示させる
          AppState.selectedCategory = 'all';
          AppState.sortBy = 'newest';
          document.querySelectorAll('.filter-chip').forEach(b => {
            b.classList.toggle('active', b.dataset.cat === 'all');
          });
          document.querySelectorAll('.sort-btn').forEach(b => {
            b.classList.toggle('active', b.dataset.sort === 'newest');
          });

          AppState.spots = await DataRepository.fetchSpots();
          closePostModal();
          renderAll();
          showToast('新しいピンを立てました！');

          // 投稿完了後、そのスポットの詳細を自動で開く
          openDetailModal(created.id, true);
        } catch (err) {
          showToast(err.message || '投稿の保存中にエラーが発生しました。');
        }
      });
    }

    /**
     * =========================================================================
     * 9. ユーティリティ関数
     * =========================================================================
     */
    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    function formatDateTime(isoStr) {
      const d = new Date(isoStr);
      if (Number.isNaN(d.getTime())) return '';
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      const hh = String(d.getHours()).padStart(2, '0');
      const mm = String(d.getMinutes()).padStart(2, '0');
      return `${y}/${m}/${day} ${hh}:${mm}`;
    }

    let toastTimer = null;
    function showToast(message) {
      const el = document.getElementById('toast-banner');
      el.textContent = message;
      el.classList.add('show');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        el.classList.remove('show');
      }, 3400);
    }

    /**
     * =========================================================================
     * 10. アプリ起動処理
     * =========================================================================
     */
    async function bootstrapApp() {
      renderCategoryControls();
      bindEvents();

      // 初期データを先に読み込み即座に地図と一覧を表示
      AppState.spots = await DataRepository.fetchSpots();
      initMainMap();
      renderAll();

      // OpenStreetMap Relation 358682 の正確な区境ポリゴンを非同期取得して反映
      await loadMinatoBoundary();
      refreshMainBoundaryLayer();
    }

    window.addEventListener('DOMContentLoaded', bootstrapApp);

    /**
     * =========================================================================
     * 【外部データベース（Firebase / Supabase）へ差し替える際の変更箇所メモ】
     * =========================================================================
     * 1. 上記 `DataRepository` オブジェクト内の以下5つの非同期メソッドを、
     *    Firebase Firestore / Storage または Supabase のクライアント処理に書き換えます。
     *    - `DataRepository.fetchSpots()`     : DBの `spots` テーブル（またはコレクション）から全件取得
     *    - `DataRepository.createSpot(data)` : 新規レコードの INSERT（写真は Storage にアップロードしてURL保存に変更）
     *    - `DataRepository.toggleLike(id, cid)` : `likedBy` 配列の更新（または `likes` 中間テーブルの追加/削除）
     *    - `DataRepository.toggleReport(id, cid)`: `reportedBy` の更新、および 5件到達時の DELETE 処理
     *    - `DataRepository.addComment(id, nick, text)`: `comments` 配列またはサブコレクションへの追加
     *
     * 2. リアルタイム反映したい場合は、`bootstrapApp()` 内で `onSnapshot`（Firebase）や
     *    `supabase.channel().on('postgres_changes', ...)` を購読し、`AppState.spots` を更新して
     *    `renderAll()` を呼ぶだけで全ユーザーの画面に即時反映されます。
     *
     * 3. キャラクター画像を実画像ファイルに差し替える場合は、`<div class="mascot-box">` 内の
     *    `<svg>...</svg>` を `<img src="./dog-mascot.png" alt="港区ウラMAP犬キャラクター">` に置き換えてください。
     * =========================================================================
     */
  </script>
</body>
</html>
