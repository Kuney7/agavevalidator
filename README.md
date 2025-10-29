<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>AGAVE++</title>
  <style>
    :root{
      --bg:#0a0a0a;
      --panel:#111319;
      --panel-2:#0e1016;
      --text:#e7ebff;
      --muted:#9aa4b2;
      --grad-a:#21d3c3;   /* turquoise */
      --grad-b:#6a42ff;   /* purple */
      --ring: rgba(106,66,255,.35);
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; background:radial-gradient(1200px 800px at 20% -10%,#122,transparent),
                         radial-gradient(1000px 700px at 100% 0,#181034,transparent),
                         var(--bg);
      color:var(--text); font:16px/1.5 ui-sans-serif,system-ui,-apple-system,Segoe UI,Roboto,Inter,Arial;
      -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale;
    }
    .wrap{display:grid; grid-template-columns:260px 1fr; gap:14px; height:100%; padding:16px}
    /* Sidebar */
    .side{
      background:linear-gradient(180deg,rgba(106,66,255,.08),rgba(33,211,195,.04));
      border:1px solid #202436; border-radius:16px; padding:16px; position:relative; overflow:hidden;
    }
    .brand{
      display:flex; align-items:baseline; gap:10px; margin-bottom:14px;
    }
    .logo{
      font-weight:800; letter-spacing:.04em; font-size:22px;
      background:linear-gradient(180deg,var(--grad-a),var(--grad-b));
      -webkit-background-clip:text; background-clip:text; color:transparent;
      text-shadow:0 0 24px rgba(106,66,255,.35);
    }
    .plus{
      font-size:.85em; margin-left:2px; padding:2px 6px; border-radius:10px;
      background:linear-gradient(90deg,rgba(33,211,195,.22),rgba(106,66,255,.22));
      border:1px solid rgba(106,66,255,.25); color:#b6c2ff;
    }
    .nav a{
      display:flex; align-items:center; gap:10px; padding:10px 12px; border-radius:10px;
      color:var(--text); text-decoration:none; border:1px solid transparent;
    }
    .nav a:hover{background:#131621; border-color:#262b3d}
    .nav .pill{
      margin-left:auto; font-size:12px; padding:2px 8px; border-radius:999px;
      background:rgba(106,66,255,.15); color:#cbd3ff; border:1px solid rgba(106,66,255,.3);
    }
    .foot{
      position:absolute; inset:auto 12px 12px; font-size:12px; color:var(--muted);
      border-top:1px solid #1d2233; padding-top:10px;
    }

    /* Main area */
    .main{
      display:grid; grid-template-rows:auto auto 1fr; gap:14px; min-height:0;
    }
    .hero{
      background:linear-gradient(180deg,rgba(33,211,195,.08),rgba(106,66,255,.06));
      border:1px solid #1e2336; border-radius:16px; padding:22px 24px; position:relative; overflow:hidden;
    }
    .title{
      font-weight:900; font-size:48px; line-height:1.05; letter-spacing:.02em; margin:0 0 6px;
      background:linear-gradient(180deg,var(--grad-a),var(--grad-b));
      -webkit-background-clip:text; background-clip:text; color:transparent;
      filter:drop-shadow(0 0 18px var(--ring));
    }
    .subtitle{color:#b7c1d7; margin:0}
    .cta{margin-top:16px; display:flex; gap:10px; flex-wrap:wrap}
    .btn{
      padding:10px 14px; border-radius:12px; border:1px solid #2a2f45; background:#131827; color:#e7ebff;
      text-decoration:none; font-weight:600; transition:transform .1s ease;
    }
    .btn:hover{transform:translateY(-1px); border-color:#38405f}
    .btn.grad{
      background:linear-gradient(90deg,var(--grad-a),var(--grad-b)); color:#051013; border:none;
      box-shadow:0 8px 30px -10px var(--ring);
    }

    .stats{display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:14px}
    .card{
      background:var(--panel); border:1px solid #1c2133; border-radius:14px; padding:14px;
    }
    .k{font-size:12px; color:var(--muted); margin-bottom:4px}
    .v{font-size:22px; font-weight:800}

    .viz{
      position:relative; min-height:0; background:var(--panel-2); border:1px solid #1b2031;
      border-radius:16px; ov
