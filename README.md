<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>ClipFinder – AI-Powered Video & Audio Moment Detection</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg: #0d0d0f;
      --surface: #18181c;
      --surface2: #222228;
      --border: #2e2e38;
      --accent: #7c5cfc;
      --accent2: #a78bfa;
      --text: #f0f0f5;
      --muted: #8888a0;
      --green: #22c55e;
      --red: #ef4444;
      --yellow: #f59e0b;
    }

    body { background: var(--bg); color: var(--text); font-family: 'Segoe UI', system-ui, sans-serif; min-height: 100vh; }

    nav {
      display: flex; align-items: center; justify-content: space-between;
      padding: 16px 32px; border-bottom: 1px solid var(--border);
      background: var(--surface); position: sticky; top: 0; z-index: 100;
    }
    .logo { font-size: 1.3rem; font-weight: 700; letter-spacing: -0.5px; }
    .logo span { color: var(--accent2); }
    .logo small { font-size: 0.65rem; background: var(--accent); color: #fff; padding: 2px 7px; border-radius: 999px; margin-left: 8px; vertical-align: middle; font-weight: 700; }
    nav .pill { background: var(--accent); color: #fff; border: none; padding: 8px 20px; border-radius: 999px; font-size: 0.85rem; font-weight: 600; cursor: pointer; transition: opacity .2s; }
    nav .pill:hover { opacity: 0.85; }

    .hero { text-align: center; padding: 64px 24px 40px; }
    .hero h1 { font-size: clamp(2rem, 5vw, 3.2rem); font-weight: 800; line-height: 1.15; margin-bottom: 16px; letter-spacing: -1px; }
    .hero h1 em { font-style: normal; background: linear-gradient(90deg, var(--accent), var(--accent2)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
    .hero p { color: var(--muted); font-size: 1.1rem; max-width: 560px; margin: 0 auto 32px; line-height: 1.6; }

    .dropzone { border: 2px dashed var(--border); border-radius: 12px; padding: 40px 24px; text-align: center; cursor: pointer; transition: border-color .2s, background .2s; position: relative; max-width: 560px; margin: 0 auto; }
    .dropzone:hover, .dropzone.dragover { border-color: var(--accent); background: rgba(124,92,252,0.06); }
    .dropzone input[type="file"] { position: absolute; inset: 0; opacity: 0; cursor: pointer; width: 100%; height: 100%; }
    .dropzone-icon { font-size: 2.5rem; margin-bottom: 12px; }
    .dropzone p { color: var(--muted); font-size: 0.9rem; }
    .dropzone strong { color: var(--text); }

    /* API KEY SETUP */
    .api-setup { max-width: 560px; margin: 20px auto 0; background: var(--surface); border: 1px solid var(--border); border-radius: 14px; padding: 20px 24px; }
    .api-setup label { font-size: 0.8rem; color: var(--muted); display: block; margin-bottom: 6px; font-weight: 600; text-transform: uppercase; letter-spacing: 1px; }
    .api-key-row { display: flex; gap: 8px; }
    .api-key-row input { flex: 1; background: var(--surface2); border: 1px solid var(--border); color: var(--text); border-radius: 8px; padding: 9px 12px; font-size: 0.87rem; outline: none; font-family: monospace; }
    .api-key-row input:focus { border-color: var(--accent); }
    .api-key-row button { background: var(--accent); border: none; color: #fff; border-radius: 8px; padding: 9px 16px; font-size: 0.85rem; font-weight: 600; cursor: pointer; }
    .api-status { font-size: 0.78rem; margin-top: 8px; color: var(--muted); }
    .api-status.ok { color: var(--green); }
    .api-status.err { color: var(--red); }

    .app { display: grid; grid-template-columns: 1fr 400px; gap: 24px; max-width: 1280px; margin: 0 auto; padding: 0 24px 60px; }
    @media (max-width: 960px) { .app { grid-template-columns: 1fr; } }

    .card { background: var(--surface); border: 1px solid var(--border); border-radius: 16px; padding: 24px; }
    .card-title { font-size: 0.78rem; font-weight: 700; text-transform: uppercase; letter-spacing: 1.5px; color: var(--muted); margin-bottom: 16px; }

    .player-wrap { background: #000; border-radius: 12px; overflow: hidden; position: relative; min-height: 180px; display: flex; align-items: center; justify-content: center; }
    #mediaPlayer { width: 100%; max-height: 340px; display: none; }
    #audioPlayer { width: 100%; display: none; padding: 20px; }
    .player-placeholder { color: var(--muted); font-size: 0.9rem; padding: 40px; text-align: center; }

    .timeline-wrap { margin-top: 16px; }
    .timeline-bar { height: 8px; background: var(--surface2); border-radius: 999px; position: relative; cursor: pointer; overflow: visible; }
    .timeline-progress { height: 100%; background: linear-gradient(90deg, var(--accent), var(--accent2)); border-radius: 999px; width: 0%; transition: width .1s linear; pointer-events: none; }
    .timeline-marker { position: absolute; top: 50%; transform: translate(-50%, -50%); width: 12px; height: 12px; border-radius: 50%; border: 2px solid #fff; cursor: pointer; z-index: 5; transition: transform .15s; }
    .timeline-marker:hover { transform: translate(-50%, -50%) scale(1.5); }
    .timeline-marker.type-highlight { background: var(--yellow); }
    .timeline-marker.type-quote { background: var(--green); }
    .timeline-marker.type-action { background: var(--red); }
    .timeline-marker.type-custom { background: var(--accent2); }
    .time-labels { display: flex; justify-content: space-between; font-size: 0.75rem; color: var(--muted); margin-top: 6px; }

    .player-controls { display: flex; align-items: center; gap: 10px; margin-top: 14px; flex-wrap: wrap; }
    .ctrl-btn { background: var(--surface2); border: 1px solid var(--border); color: var(--text); border-radius: 8px; padding: 8px 14px; font-size: 0.82rem; cursor: pointer; transition: background .15s; display: flex; align-items: center; gap: 6px; white-space: nowrap; }
    .ctrl-btn:hover { background: var(--border); }
    .ctrl-btn.primary { background: var(--accent); border-color: var(--accent); color: #fff; }
    .ctrl-btn.primary:hover { opacity: 0.85; }
    .speed-select { background: var(--surface2); border: 1px solid var(--border); color: var(--text); border-radius: 8px; padding: 8px 10px; font-size: 0.82rem; cursor: pointer; }

    /* AI PANEL */
    .ai-panel { border: 1px solid var(--accent); border-radius: 14px; padding: 20px; background: rgba(124,92,252,0.05); margin-top: 4px; }
    .ai-panel-title { font-size: 0.8rem; font-weight: 700; text-transform: uppercase; letter-spacing: 1.5px; color: var(--accent2); margin-bottom: 14px; display: flex; align-items: center; gap: 8px; }
    .ai-input-row { display: flex; gap: 8px; margin-bottom: 12px; }
    .ai-input-row input { flex: 1; background: var(--surface2); border: 1px solid var(--border); color: var(--text); border-radius: 10px; padding: 10px 14px; font-size: 0.88rem; outline: none; }
    .ai-input-row input:focus { border-color: var(--accent); }
    .ai-input-row input::placeholder { color: var(--muted); }
    .ai-btn { background: linear-gradient(90deg, var(--accent), #9f6eff); border: none; color: #fff; border-radius: 10px; padding: 10px 18px; font-size: 0.85rem; font-weight: 700; cursor: pointer; white-space: nowrap; transition: opacity .2s; }
    .ai-btn:hover { opacity: 0.85; }
    .ai-btn:disabled { opacity: 0.4; cursor: not-allowed; }
    .ai-actions { display: flex; gap: 8px; flex-wrap: wrap; }
    .ai-action-btn { background: var(--surface2); border: 1px solid var(--border); color: var(--text); border-radius: 8px; padding: 8px 14px; font-size: 0.82rem; cursor: pointer; transition: all .15s; }
    .ai-action-btn:hover { border-color: var(--accent); color: var(--accent2); }
    .ai-action-btn:disabled { opacity: 0.4; cursor: not-allowed; }

    /* AI RESULT */
    .ai-result { margin-top: 14px; background: var(--surface2); border-radius: 10px; padding: 16px; font-size: 0.87rem; line-height: 1.7; color: var(--text); display: none; max-height: 280px; overflow-y: auto; }
    .ai-result::-webkit-scrollbar { width: 4px; }
    .ai-result::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }
    .ai-result.visible { display: block; }
    .ai-loading { display: flex; align-items: center; gap: 10px; color: var(--accent2); font-size: 0.87rem; padding: 12px 0; }
    .spinner { width: 16px; height: 16px; border: 2px solid var(--border); border-top-color: var(--accent); border-radius: 50%; animation: spin .7s linear infinite; flex-shrink: 0; }
    @keyframes spin { to { transform: rotate(360deg); } }

    /* TRANSCRIPT */
    .transcript-wrap { margin-top: 4px; }
    .transcript-box { background: var(--surface2); border-radius: 10px; padding: 16px; font-size: 0.87rem; line-height: 1.8; color: var(--muted); max-height: 220px; overflow-y: auto; display: none; }
    .transcript-box::-webkit-scrollbar { width: 4px; }
    .transcript-box::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }
    .transcript-box.visible { display: block; }
    .t-segment { display: inline; cursor: pointer; border-radius: 4px; padding: 1px 2px; transition: background .15s; }
    .t-segment:hover { background: rgba(124,92,252,0.2); color: var(--text); }
    .t-segment .t-time { font-size: 0.72rem; color: var(--accent2); font-weight: 700; margin-right: 4px; font-variant-numeric: tabular-nums; }
    .t-segment.highlighted { background: rgba(245,158,11,0.2); color: var(--text); }

    /* KEYWORDS */
    .keyword-cloud { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 10px; }
    .kw-tag { font-size: 0.78rem; padding: 4px 12px; border-radius: 999px; background: rgba(124,92,252,0.12); border: 1px solid rgba(124,92,252,0.3); color: var(--accent2); cursor: pointer; transition: all .15s; }
    .kw-tag:hover, .kw-tag.active { background: var(--accent); border-color: var(--accent); color: #fff; }
    .kw-tag .kw-count { font-size: 0.68rem; opacity: 0.7; margin-left: 4px; }

    .search-row { display: flex; gap: 8px; margin-bottom: 14px; }
    .search-row input { flex: 1; background: var(--surface2); border: 1px solid var(--border); color: var(--text); border-radius: 10px; padding: 10px 14px; font-size: 0.9rem; outline: none; transition: border-color .2s; }
    .search-row input:focus { border-color: var(--accent); }
    .search-row input::placeholder { color: var(--muted); }

    .filter-tabs { display: flex; gap: 6px; margin-bottom: 14px; flex-wrap: wrap; }
    .ftab { font-size: 0.78rem; padding: 5px 12px; border-radius: 999px; border: 1px solid var(--border); background: transparent; color: var(--muted); cursor: pointer; transition: all .15s; }
    .ftab.active, .ftab:hover { background: var(--accent); border-color: var(--accent); color: #fff; }

    .moments-list { display: flex; flex-direction: column; gap: 10px; max-height: 380px; overflow-y: auto; padding-right: 4px; }
    .moments-list::-webkit-scrollbar { width: 4px; }
    .moments-list::-webkit-scrollbar-thumb { background: var(--border); border-radius: 4px; }

    .moment-item { background: var(--surface2); border: 1px solid var(--border); border-radius: 12px; padding: 14px; cursor: pointer; transition: border-color .2s, background .2s; }
    .moment-item:hover { border-color: var(--accent); background: rgba(124,92,252,0.05); }
    .moment-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 6px; gap: 8px; }
    .moment-time { font-size: 0.8rem; font-weight: 700; color: var(--accent2); font-variant-numeric: tabular-nums; white-space: nowrap; }
    .moment-type-badge { font-size: 0.68rem; font-weight: 700; text-transform: uppercase; letter-spacing: 1px; padding: 2px 8px; border-radius: 999px; white-space: nowrap; }
    .badge-highlight { background: rgba(245,158,11,0.15); color: var(--yellow); }
    .badge-quote { background: rgba(34,197,94,0.15); color: var(--green); }
    .badge-action { background: rgba(239,68,68,0.15); color: var(--red); }
    .badge-custom { background: rgba(167,139,250,0.15); color: var(--accent2); }
    .badge-ai { background: rgba(124,92,252,0.2); color: var(--accent2); }
    .moment-text { font-size: 0.87rem; color: var(--muted); line-height: 1.5; }
    .moment-text strong { color: var(--text); }
    .moment-ai-note { font-size: 0.78rem; color: var(--accent2); margin-top: 5px; font-style: italic; }
    .moment-actions { display: flex; gap: 6px; margin-top: 10px; flex-wrap: wrap; }
    .moment-actions button { font-size: 0.75rem; padding: 4px 10px; border-radius: 6px; border: 1px solid var(--border); background: var(--surface); color: var(--text); cursor: pointer; transition: background .15s; }
    .moment-actions button:hover { background: var(--border); }
    .moment-actions .btn-clip { background: var(--accent); border-color: var(--accent); color: #fff; }
    .moment-actions .btn-clip:hover { opacity: 0.85; }

    .clip-range { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 10px; }
    .clip-range label { font-size: 0.75rem; color: var(--muted); display: block; margin-bottom: 4px; }
    .clip-range input[type="number"] { width: 100%; background: var(--surface2); border: 1px solid var(--border); color: var(--text); border-radius: 8px; padding: 8px 10px; font-size:
