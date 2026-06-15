import { useState, useCallback, useEffect } from "react";

/* ─────────────────────────────────────────────────────────────────
   DESIGN TOKENS
───────────────────────────────────────────────────────────────── */
const C = {
  navy:"#0B1F4B", navyMid:"#122566", blue:"#1A56DB", blueSoft:"#EFF4FF",
  green:"#047857", greenMid:"#059669", greenSoft:"#ECFDF5",
  gold:"#D97706", goldSoft:"#FEF3C7",
  white:"#FFFFFF", offWhite:"#F8FAFC",
  slate:"#64748B", slateLight:"#CBD5E1", border:"#E2E8F0",
  dark:"#0F172A", darkMid:"#1E293B",
  danger:"#DC2626", dangerSoft:"#FEE2E2",
  purple:"#7C3AED", purpleSoft:"#EDE9FE",
};

/* ─────────────────────────────────────────────────────────────────
   CONSTANTS
───────────────────────────────────────────────────────────────── */
const DAILY_ROI       = 10;   // %
const MIN_WITHDRAW    = 5000; // ₦
const REFERRAL_BONUS  = 3000; // ₦ per referral
const WELCOME_BONUS   = 10000;// ₦  (Nigeria only)
const ADMIN_EMAIL     = "admin@globalvestpro.com";
const ADMIN_PASS      = "Admin@2026";

const PLANS = [
  { name:"Starter", emoji:"🌱", min:5000,    max:49999,    dailyPct:10, days:30, investors:"14,820", featured:false },
  { name:"Growth",  emoji:"📈", min:50000,   max:199999,   dailyPct:10, days:30, investors:"6,340",  featured:true  },
  { name:"Premium", emoji:"💎", min:200000,  max:999999,   dailyPct:10, days:30, investors:"2,190",  featured:false },
  { name:"Elite",   emoji:"👑", min:1000000, max:10000000, dailyPct:10, days:30, investors:"740",    featured:false },
];

const COUNTRIES = [
  "Nigeria","United States","United Kingdom","Canada","Australia",
  "Germany","France","South Africa","Ghana","Kenya","India",
  "Singapore","UAE","Brazil","Japan","China","Other",
];

const getCD = (country) =>
  country === "Nigeria"
    ? { currency:"NGN", symbol:"₦", bonus:WELCOME_BONUS, bonusStr:`₦${WELCOME_BONUS.toLocaleString()}` }
    : { currency:"USD", symbol:"$",  bonus:3,             bonusStr:"$3" };

const fmt = (sym, n) => sym + Number(n).toLocaleString();
const calcReturns = (amount, dailyPct, days) => {
  const daily = (amount * dailyPct) / 100;
  return { daily, total: daily * days, net: amount + daily * days };
};

/* ─────────────────────────────────────────────────────────────────
   MOCK DATABASE (in-memory, persists during session)
───────────────────────────────────────────────────────────────── */
const DB = {
  users: [],          // registered users
  payments: [],       // pending / approved payment proofs
  withdrawals: [],    // withdrawal requests
  investments: [],    // active investments
};

/* seed one demo user */
DB.users.push({
  id:"u001", fullName:"Demo User", username:"demouser",
  email:"demo@globalvest.pro", phone:"08012345678",
  country:"Nigeria", symbol:"₦", currency:"NGN",
  password:"Demo@1234",
  balance:25000, bonusBalance:10000,
  totalInvestments:50000, totalEarnings:8500, totalWithdrawals:0,
  dailyInterest:5000, // earned but not yet withdrawn
  activated:true, hasDeposited:true,
  referralCode:"GVPDEM01", referralEarnings:6000, referrals:2,
  transactions:[
    {id:"t1",type:"Welcome Bonus",     amount:10000, status:"Credited", date:"06/10/2026"},
    {id:"t2",type:"Investment – Growth",amount:5000,  status:"Active",   date:"06/12/2026"},
    {id:"t3",type:"Referral Bonus",    amount:6000,  status:"Credited", date:"06/13/2026"},
  ]
});

/* ─────────────────────────────────────────────────────────────────
   GLOBE SVG
───────────────────────────────────────────────────────────────── */
const Globe = ({ size=56 }) => (
  <svg width={size} height={size} viewBox="0 0 56 56" fill="none">
    <circle cx="28" cy="28" r="25" stroke={C.blue} strokeWidth="1.5" fill={C.blueSoft}/>
    <ellipse cx="28" cy="28" rx="12" ry="25" stroke={C.blue} strokeWidth="1" fill="none" opacity=".5"/>
    <ellipse cx="28" cy="28" rx="25" ry="10" stroke={C.blue} strokeWidth="1" fill="none" opacity=".5"/>
    <line x1="3" y1="28" x2="53" y2="28" stroke={C.blue} strokeWidth="1" opacity=".4"/>
    <path d="M36 10 L46 2 M46 2 L38 2 M46 2 L46 10" stroke={C.green} strokeWidth="2.5" strokeLinecap="round"/>
    <circle cx="28" cy="28" r="3" fill={C.blue}/>
  </svg>
);

/* ─────────────────────────────────────────────────────────────────
   GLOBAL CSS
───────────────────────────────────────────────────────────────── */
const GLOBAL_CSS = `
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap');
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
html,body{font-family:'Plus Jakarta Sans',system-ui,sans-serif;background:${C.offWhite};color:${C.dark};-webkit-text-size-adjust:100%;overscroll-behavior:none;}

/* MOBILE INPUT FIX – font-size≥16px stops iOS zoom/keyboard-dismiss */
input,select,textarea{
  width:100%;padding:13px 16px;font-size:16px;font-family:inherit;font-weight:500;
  color:${C.dark};background:${C.white};border:1.5px solid ${C.border};border-radius:10px;
  outline:none;transition:border-color .15s,box-shadow .15s;
  -webkit-appearance:none;appearance:none;-webkit-user-select:text;user-select:text;
  touch-action:manipulation;
}
input:focus,select:focus,textarea:focus{border-color:${C.blue};box-shadow:0 0 0 3px rgba(26,86,219,.15);}
select option{color:${C.dark};background:${C.white};}
label{display:block;font-size:13px;font-weight:600;color:${C.slate};margin-bottom:6px;text-transform:uppercase;letter-spacing:.5px;}
.fg{margin-bottom:18px;}

/* BUTTONS */
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:13px 24px;border-radius:10px;font-size:15px;font-weight:700;cursor:pointer;border:none;transition:all .18s;touch-action:manipulation;text-decoration:none;white-space:nowrap;}
.btn-primary{background:${C.blue};color:#fff;}.btn-primary:hover{background:#1347BF;transform:translateY(-1px);}
.btn-success{background:${C.green};color:#fff;}.btn-success:hover{background:${C.greenMid};}
.btn-navy{background:${C.navy};color:#fff;}
.btn-outline{background:transparent;color:${C.blue};border:2px solid ${C.blue};}.btn-outline:hover{background:${C.blueSoft};}
.btn-ghost{background:transparent;color:${C.slate};border:1.5px solid ${C.border};}
.btn-danger{background:${C.danger};color:#fff;}
.btn-purple{background:${C.purple};color:#fff;}
.btn-gold{background:${C.gold};color:#fff;}
.btn-sm{padding:9px 18px;font-size:13px;}.btn-lg{padding:16px 32px;font-size:17px;}.btn-full{width:100%;}
.btn:disabled{opacity:.5;cursor:not-allowed;}

/* CARD */
.card{background:${C.white};border:1.5px solid ${C.border};border-radius:16px;padding:24px;}
.card-blue{border-color:${C.blue};}.card-green{border-color:${C.green};}

/* BADGE */
.badge{display:inline-flex;align-items:center;gap:4px;padding:3px 10px;border-radius:20px;font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.5px;}
.badge-green{background:${C.greenSoft};color:${C.green};}
.badge-blue{background:${C.blueSoft};color:${C.blue};}
.badge-gold{background:${C.goldSoft};color:${C.gold};}
.badge-red{background:${C.dangerSoft};color:${C.danger};}
.badge-purple{background:${C.purpleSoft};color:${C.purple};}

/* NAV */
.topnav{position:sticky;top:0;z-index:200;background:${C.navy};height:64px;display:flex;align-items:center;justify-content:space-between;padding:0 20px;box-shadow:0 2px 12px rgba(11,31,75,.3);}
.nav-brand{display:flex;align-items:center;gap:10px;font-size:18px;font-weight:800;color:#fff;}

/* BOTTOM NAV */
.bottom-nav{position:fixed;bottom:0;left:0;right:0;z-index:150;background:${C.white};border-top:1.5px solid ${C.border};display:flex;padding-bottom:env(safe-area-inset-bottom,0);}
.bnav-item{flex:1;display:flex;flex-direction:column;align-items:center;padding:10px 2px 8px;font-size:9px;font-weight:600;color:${C.slate};cursor:pointer;border:none;background:none;touch-action:manipulation;gap:3px;}
.bnav-item.active{color:${C.blue};}
.bnav-icon{font-size:19px;line-height:1;}

/* HERO */
.hero-wrap{background:linear-gradient(145deg,${C.navy} 0%,${C.navyMid} 55%,#0D3B8E 100%);padding:80px 20px 60px;text-align:center;}
.hero-tag{display:inline-flex;align-items:center;gap:8px;background:rgba(255,255,255,.1);border:1px solid rgba(255,255,255,.2);color:#93C5FD;font-size:12px;font-weight:700;padding:6px 16px;border-radius:100px;margin-bottom:24px;text-transform:uppercase;letter-spacing:1px;}
.hero-h1{font-size:clamp(30px,6vw,60px);font-weight:800;color:#fff;line-height:1.12;margin-bottom:16px;}
.hero-h1 span{color:#34D399;}
.hero-sub{font-size:17px;color:#93C5FD;line-height:1.65;max-width:580px;margin:0 auto 24px;}
.hero-bonus-note{display:inline-block;background:rgba(52,211,153,.15);border:1px solid rgba(52,211,153,.4);border-radius:10px;padding:12px 20px;color:#34D399;font-size:14px;font-weight:700;margin-bottom:28px;}
.hero-btns{display:flex;gap:12px;justify-content:center;flex-wrap:wrap;}

.trust-strip{display:flex;flex-wrap:wrap;justify-content:center;gap:20px;padding:28px 20px;background:${C.blueSoft};border-bottom:1.5px solid ${C.border};}
.trust-item{display:flex;align-items:center;gap:8px;font-size:13px;font-weight:600;color:${C.navy};}
.stats-row{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:16px;padding:32px 20px;background:${C.navy};}
.stat-v{font-size:28px;font-weight:800;color:#34D399;}.stat-l{font-size:11px;color:#93C5FD;font-weight:600;text-transform:uppercase;letter-spacing:.8px;margin-top:2px;}

/* PLAN CARDS */
.plans-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px;}
.plan-card{border-radius:16px;padding:28px 22px;border:1.5px solid ${C.border};background:${C.white};position:relative;overflow:hidden;transition:transform .2s,box-shadow .2s;}
.plan-card:hover{transform:translateY(-5px);box-shadow:0 16px 40px rgba(26,86,219,.12);}
.plan-card.featured{border-color:${C.blue};box-shadow:0 0 0 3px rgba(26,86,219,.12);}
.plan-card.featured::after{content:"MOST POPULAR";position:absolute;top:14px;right:-22px;background:${C.blue};color:#fff;font-size:9px;font-weight:800;letter-spacing:1px;padding:4px 36px;transform:rotate(45deg);}
.plan-emoji{font-size:32px;margin-bottom:8px;}.plan-name{font-size:18px;font-weight:800;color:${C.navy};}
.plan-roi{font-size:40px;font-weight:800;color:${C.green};margin:12px 0 4px;}
.plan-row{display:flex;justify-content:space-between;padding:9px 0;border-bottom:1px solid ${C.border};font-size:13px;}
.plan-row:last-of-type{border:none;}
.plan-lbl{color:${C.slate};font-weight:500;}.plan-val{color:${C.dark};font-weight:700;}

/* CALCULATOR */
.calc-box{background:linear-gradient(135deg,${C.navy} 0%,${C.navyMid} 100%);border-radius:20px;padding:32px;color:#fff;}
.calc-result-row{display:flex;justify-content:space-between;align-items:center;padding:12px 0;border-bottom:1px solid rgba(255,255,255,.1);font-size:15px;}
.calc-result-row:last-child{border:none;}
.calc-lbl{color:#93C5FD;font-weight:500;}.calc-val{font-weight:800;font-size:18px;color:#34D399;}

/* DASHBOARD */
.dash-shell{display:flex;min-height:100vh;background:${C.offWhite};}
.dash-sidebar{width:240px;min-height:100vh;background:${C.navy};padding:20px 0;flex-shrink:0;}
.dash-sidebar-logo{padding:0 20px 20px;border-bottom:1px solid rgba(255,255,255,.1);margin-bottom:12px;}
.sitem{display:flex;align-items:center;gap:12px;padding:12px 20px;cursor:pointer;font-size:14px;font-weight:600;color:rgba(255,255,255,.65);border-right:3px solid transparent;transition:all .15s;border:none;background:none;width:100%;text-align:left;touch-action:manipulation;}
.sitem:hover,.sitem.active{background:rgba(255,255,255,.08);color:#fff;border-right-color:#34D399;}
.sitem-icon{width:22px;text-align:center;font-size:17px;}
.dash-main{flex:1;padding:24px;padding-bottom:90px;overflow-y:auto;}
.dash-topbar{display:flex;justify-content:space-between;align-items:center;margin-bottom:24px;padding-bottom:18px;border-bottom:1.5px solid ${C.border};}
.dash-title{font-size:24px;font-weight:800;color:${C.navy};}

/* BALANCE CARDS */
.bals{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:14px;margin-bottom:24px;}
.bal-card{border-radius:14px;padding:20px;}
.bal-main{background:linear-gradient(135deg,${C.navy},${C.navyMid});color:#fff;grid-column:span 2;}
.bal-green{background:${C.greenSoft};border:1.5px solid #A7F3D0;}
.bal-gold{background:${C.goldSoft};border:1.5px solid #FCD34D;}
.bal-slate{background:${C.offWhite};border:1.5px solid ${C.border};}
.bal-purple{background:${C.purpleSoft};border:1.5px solid #C4B5FD;}
.bal-lbl{font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.8px;opacity:.7;margin-bottom:6px;}
.bal-val{font-size:26px;font-weight:800;}
.bal-main .bal-lbl{color:#93C5FD;opacity:1;}.bal-main .bal-val{color:#34D399;font-size:34px;}
.bal-green .bal-val{color:${C.green};}.bal-gold .bal-val{color:${C.gold};}
.bal-slate .bal-val{color:${C.slate};}.bal-purple .bal-val{color:${C.purple};}

/* TABS / METHODS */
.mtabs{display:flex;gap:4px;background:${C.offWhite};border-radius:10px;padding:4px;margin-bottom:20px;}
.mtab{flex:1;padding:10px;text-align:center;border-radius:8px;cursor:pointer;font-size:13px;font-weight:600;color:${C.slate};transition:all .15s;border:none;background:none;touch-action:manipulation;}
.mtab.active{background:${C.blue};color:#fff;}

/* TX TABLE */
.tx-wrap{overflow-x:auto;}
table.tx{width:100%;border-collapse:collapse;}
table.tx th{text-align:left;padding:10px 14px;font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.6px;color:${C.slate};border-bottom:1.5px solid ${C.border};}
table.tx td{padding:13px 14px;font-size:13px;border-bottom:1px solid ${C.border};}
table.tx tr:last-child td{border:none;}
table.tx tr:hover td{background:${C.blueSoft};}

/* MODAL */
.modal-bg{position:fixed;inset:0;background:rgba(11,31,75,.7);display:flex;align-items:center;justify-content:center;z-index:600;padding:16px;}
.modal-box{background:${C.white};border-radius:20px;padding:28px;width:100%;max-width:520px;max-height:92vh;overflow-y:auto;}
.modal-title{font-size:20px;font-weight:800;color:${C.navy};margin-bottom:6px;}
.modal-close{float:right;background:none;border:none;color:${C.slate};cursor:pointer;font-size:22px;padding:0;line-height:1;}

/* CONGRATS POPUP */
.congrats-overlay{position:fixed;inset:0;background:rgba(11,31,75,.85);display:flex;align-items:center;justify-content:center;z-index:700;padding:20px;}
.congrats-box{background:${C.white};border-radius:24px;padding:40px 32px;max-width:440px;width:100%;text-align:center;animation:popIn .4s cubic-bezier(.34,1.56,.64,1);}
@keyframes popIn{from{opacity:0;transform:scale(.7);}to{opacity:1;transform:scale(1);}}
.confetti{font-size:48px;margin-bottom:16px;animation:bounce 1s ease infinite alternate;}
@keyframes bounce{from{transform:translateY(0);}to{transform:translateY(-10px);}}

/* ACTIVATION BANNER */
.act-banner{background:${C.dangerSoft};border:1.5px solid #FCA5A5;border-radius:12px;padding:16px;margin-bottom:20px;}
.act-banner h4{color:${C.danger};font-size:14px;margin-bottom:4px;}
.act-banner p{font-size:13px;color:#7F1D1D;line-height:1.5;}

/* FAQ */
.faq-q{display:flex;justify-content:space-between;align-items:center;padding:15px 0;cursor:pointer;font-weight:600;font-size:14px;color:${C.dark};border-bottom:1px solid ${C.border};user-select:none;}
.faq-a{font-size:13px;color:${C.slate};line-height:1.7;padding:12px 0 4px;}

/* TOAST */
.toast{position:fixed;bottom:80px;left:50%;transform:translateX(-50%);z-index:999;background:${C.dark};color:#fff;padding:12px 22px;border-radius:40px;font-size:14px;font-weight:600;white-space:nowrap;box-shadow:0 8px 24px rgba(0,0,0,.25);animation:fadeUp .25s ease;}
@keyframes fadeUp{from{opacity:0;transform:translateX(-50%) translateY(10px);}to{opacity:1;transform:translateX(-50%) translateY(0);}}

/* SUPPORT */
.sup-card{text-align:center;padding:28px 20px;}
.sup-icon{font-size:40px;margin-bottom:10px;}.sup-title{font-size:16px;font-weight:700;color:${C.navy};margin-bottom:6px;}.sup-sub{font-size:13px;color:${C.slate};margin-bottom:16px;}
.wapp-btn{display:flex;align-items:center;justify-content:center;gap:10px;width:100%;padding:13px;border-radius:10px;background:#25D366;color:#fff;font-weight:700;font-size:15px;border:none;cursor:pointer;touch-action:manipulation;text-decoration:none;}
.wapp-btn:hover{background:#1DA851;}

/* MISC */
.copy-row{display:flex;gap:8px;}.copy-row input{font-family:monospace;font-size:13px;}
.ref-box{background:${C.blueSoft};border:2px dashed ${C.blue};border-radius:12px;padding:20px;text-align:center;margin-bottom:20px;}
.ref-link{font-family:monospace;font-size:13px;color:${C.blue};word-break:break-all;margin:10px 0;font-weight:600;}
.pub-section{padding:64px 20px;max-width:1080px;margin:0 auto;}
.pub-section-h{font-size:clamp(22px,4vw,34px);font-weight:800;color:${C.navy};margin-bottom:8px;}
.pub-section-sub{font-size:15px;color:${C.slate};margin-bottom:40px;}

/* ADMIN */
.admin-shell{display:flex;min-height:100vh;background:${C.offWhite};}
.admin-side{width:220px;background:#1E1B4B;padding:20px 0;flex-shrink:0;}
.admin-sitem{display:flex;align-items:center;gap:10px;padding:12px 18px;cursor:pointer;font-size:13px;font-weight:600;color:rgba(255,255,255,.65);border:none;background:none;width:100%;text-align:left;transition:all .15s;touch-action:manipulation;}
.admin-sitem:hover,.admin-sitem.active{background:rgba(255,255,255,.1);color:#fff;}
.admin-main{flex:1;padding:24px;overflow-y:auto;}
.admin-topbar{display:flex;justify-content:space-between;align-items:center;margin-bottom:24px;padding-bottom:16px;border-bottom:1.5px solid ${C.border};}
.stat-card{background:${C.white};border:1.5px solid ${C.border};border-radius:14px;padding:20px;}
.stat-card-v{font-size:28px;font-weight:800;margin-top:4px;}

@media(max-width:700px){
  .dash-sidebar,.admin-side{display:none;}
  .dash-main,.admin-main{padding:16px;padding-bottom:90px;}
  .bals{grid-template-columns:1fr 1fr;}
  .bal-main{grid-column:span 2;}
  .plans-grid{grid-template-columns:1fr;}
  .bal-main .bal-val{font-size:26px;}
  .hide-mobile{display:none!important;}
}
@media(min-width:701px){.bottom-nav{display:none;}}
`;

/* ─────────────────────────────────────────────────────────────────
   INVESTMENT CALCULATOR (isolated — no parent re-render)
───────────────────────────────────────────────────────────────── */
function InvestCalc({ inDash=false, sym="₦", onInvest }) {
  const [amount, setAmount] = useState("");
  const n  = parseFloat(amount) || 0;
  const r  = calcReturns(n, DAILY_ROI, 30);
  return (
    <div className="calc-box">
      <div style={{marginBottom:20}}>
        <label style={{color:"#93C5FD",marginBottom:8,display:"block",fontSize:13,fontWeight:600,textTransform:"uppercase",letterSpacing:".5px"}}>
          Enter Investment Amount ({sym})
        </label>
        <input type="number" inputMode="numeric" placeholder="e.g. 5000" value={amount}
          onChange={e => setAmount(e.target.value)}
          style={{background:"rgba(255,255,255,.1)",border:"1.5px solid rgba(255,255,255,.2)",color:"#fff",fontSize:18,fontWeight:700}}/>
        {n>0 && n<5000 && <p style={{color:"#FCA5A5",fontSize:12,marginTop:6}}>Minimum is ₦5,000</p>}
      </div>
      {n >= 5000 && (
        <div>
          {[["Daily Earnings (10%)",fmt(sym,Math.round(r.daily))],["30-Day Total Profit",fmt(sym,Math.round(r.total))],["Total Payout (capital + profit)",fmt(sym,Math.round(r.net))]].map(([l,v])=>(
            <div className="calc-result-row" key={l}>
              <span className="calc-lbl">{l}</span><span className="calc-val">{v}</span>
            </div>
          ))}
          <div style={{marginTop:20,padding:14,background:"rgba(52,211,153,.1)",borderRadius:10,border:"1px solid rgba(52,211,153,.3)",textAlign:"center"}}>
            <div style={{color:"#6EE7B7",fontSize:12,marginBottom:4}}>TOTAL RETURN</div>
            <div style={{color:"#34D399",fontSize:36,fontWeight:800}}>300%</div>
            <div style={{color:"#6EE7B7",fontSize:12}}>in 30 days</div>
          </div>
          <button className="btn btn-success btn-full" style={{marginTop:16}}
            onClick={() => onInvest ? onInvest(n) : null}>
            {inDash ? `Invest ${sym}${Math.round(n).toLocaleString()}` : "Start Earning Now →"}
          </button>
        </div>
      )}
    </div>
  );
}

/* ─────────────────────────────────────────────────────────────────
   MAIN APP
───────────────────────────────────────────────────────────────── */
export default function GlobalVestPro() {
  const [page,       setPage]       = useState("landing");
  const [user,       setUser]       = useState(null);
  const [activeTab,  setActiveTab]  = useState("dashboard");
  const [modal,      setModal]      = useState(null);
  const [toast,      setToast]      = useState("");
  const [faqOpen,    setFaqOpen]    = useState(null);
  const [depTab,     setDepTab]     = useState(0);
  const [showCongrats,setShowCongrats] = useState(false);

  // Admin state
  const [adminTab,   setAdminTab]   = useState("overview");

  const showToast = useCallback((msg)=>{ setToast(msg); setTimeout(()=>setToast(""),3200); },[]);

  const sym = user?.symbol || "₦";
  const f   = (n) => fmt(sym, n);

  /* update user in DB and local state */
  const updateUser = useCallback((updates) => {
    setUser(u => {
      const next = {...u, ...updates};
      const idx  = DB.users.findIndex(x => x.id === next.id);
      if (idx !== -1) DB.users[idx] = next;
      return next;
    });
  }, []);

  /* ── CONGRATULATIONS POPUP ──────────────────────────────────── */
  const CongratsPopup = () => (
    <div className="congrats-overlay">
      <div className="congrats-box">
        <div className="confetti">🎉</div>
        <h2 style={{fontSize:26,fontWeight:800,color:C.navy,marginBottom:8}}>Congratulations!</h2>
        <p style={{fontSize:15,color:C.slate,marginBottom:20,lineHeight:1.6}}>
          Welcome to GlobalVest Pro, <strong style={{color:C.navy}}>{user?.fullName?.split(" ")[0]}</strong>!
        </p>
        <div style={{background:"linear-gradient(135deg,#047857,#059669)",borderRadius:16,padding:24,marginBottom:20,color:"#fff"}}>
          <div style={{fontSize:36,marginBottom:4}}>🎁</div>
          <div style={{fontSize:14,opacity:.85,marginBottom:4}}>YOU HAVE RECEIVED</div>
          <div style={{fontSize:40,fontWeight:800}}>₦10,000</div>
          <div style={{fontSize:14,opacity:.85,marginTop:4}}>Welcome Bonus</div>
        </div>
        <div style={{background:C.goldSoft,border:`1.5px solid #FCD34D`,borderRadius:12,padding:14,marginBottom:20,fontSize:13,color:"#92400E"}}>
          🎁 <strong>Referral Bonus:</strong> Earn ₦3,000 for every friend you refer!<br/>
          💸 <strong>Free Withdrawal:</strong> Withdraw ₦500 from your bonus anytime — no deposit needed.
        </div>
        <div style={{background:C.blueSoft,borderRadius:12,padding:14,marginBottom:24,fontSize:13,color:C.navy}}>
          ⚡ Make your <strong>first deposit</strong> to fully activate your account and start earning <strong>10% daily</strong> for 30 days.
        </div>
        <button className="btn btn-success btn-full btn-lg" onClick={() => { setShowCongrats(false); setPage("dashboard"); setActiveTab("deposit"); }}>
          💳 Make First Deposit
        </button>
        <button className="btn btn-ghost btn-full" style={{marginTop:10}} onClick={() => { setShowCongrats(false); setPage("dashboard"); }}>
          Explore Dashboard First
        </button>
      </div>
    </div>
  );

  /* ─── LANDING ─────────────────────────────────────────────── */
  const Landing = () => (
    <div>
      <nav className="topnav">
        <div className="nav-brand"><Globe size={36}/>GlobalVest Pro</div>
        <div style={{display:"flex",gap:6}}>
          <button className="btn btn-ghost btn-sm" style={{color:"#CBD5E1",border:"1px solid rgba(255,255,255,.2)"}} onClick={()=>setPage("login")}>Login</button>
          <button className="btn btn-success btn-sm" onClick={()=>setPage("register")}>Register</button>
        </div>
      </nav>
      <div className="hero-wrap">
        <div style={{display:"flex",justifyContent:"center",marginBottom:20}}><Globe size={72}/></div>
        <div className="hero-tag">🔒 Trusted Investment Platform</div>
        <h1 className="hero-h1">Invest Smart.<br/><span>Grow Global.</span> Earn More.</h1>
        <p className="hero-sub">Earn <strong style={{color:"#34D399"}}>10% daily returns</strong> for 30 days. Trusted by investors in 50+ countries.</p>
        {/* REFERRAL LANDING NOTE */}
        <div className="hero-bonus-note">
          🎁 Register now & get <strong>₦10,000 Welcome Bonus</strong> — free to withdraw ₦500 instantly!
        </div>
        <div className="hero-btns">
          <button className="btn btn-success btn-lg" onClick={()=>setPage("register")}>🚀 Register & Get ₦10,000</button>
          <button className="btn btn-outline btn-lg" style={{borderColor:"rgba(255,255,255,.4)",color:"#fff"}} onClick={()=>setPage("login")}>Login</button>
        </div>
      </div>
      <div className="trust-strip">
        {[["🔒","SSL Secured"],["⚡","Fast Withdrawals"],["🌍","50+ Countries"],["🎁","₦3,000 Referral Bonus"],["💬","24/7 Support"],["📊","10% Daily ROI"]].map(([i,l])=>(
          <div className="trust-item" key={l}><span>{i}</span>{l}</div>
        ))}
      </div>
      <div className="stats-row">
        {[["₦2.4B+","Total Invested"],["120K+","Active Investors"],["50+","Countries"],["₦480M+","Paid Out"],["99.8%","Uptime"]].map(([v,l])=>(
          <div key={l} style={{textAlign:"center"}}><div className="stat-v">{v}</div><div className="stat-l">{l}</div></div>
        ))}
      </div>
      <div className="pub-section">
        <div style={{textAlign:"center"}}>
          <div className="pub-section-h">Investment Plans</div>
          <p className="pub-section-sub">Earn 10% daily for 30 days. Start from ₦5,000.</p>
        </div>
        <div className="plans-grid">
          {PLANS.map(p=>{
            const r=calcReturns(p.min,p.dailyPct,p.days);
            return(
              <div className={`plan-card${p.featured?" featured":""}`} key={p.name}>
                <div className="plan-emoji">{p.emoji}</div>
                <div className="plan-name">{p.name}</div>
                <div className="plan-roi">{p.dailyPct}%<span style={{fontSize:18,color:C.slate}}>/day</span></div>
                {[["Min Deposit","₦"+p.min.toLocaleString()],["Max Deposit","₦"+p.max.toLocaleString()],["Duration","30 Days"],["Total Return","300% ROI"],["Active Investors",p.investors]].map(([k,v])=>(
                  <div className="plan-row" key={k}><span className="plan-lbl">{k}</span><span className="plan-val">{v}</span></div>
                ))}
                <div style={{marginTop:16,padding:12,background:C.greenSoft,borderRadius:10,fontSize:13}}>
                  <span style={{color:C.slate}}>Profit on ₦{p.min.toLocaleString()}: </span>
                  <strong style={{color:C.green}}>₦{Math.round(r.total).toLocaleString()}</strong>
                </div>
                <button className="btn btn-primary btn-full" style={{marginTop:14}} onClick={()=>setPage("register")}>Get Started</button>
              </div>
            );
          })}
        </div>
      </div>
      <div style={{padding:"0 0 64px"}}>
        <div style={{maxWidth:560,margin:"0 auto",padding:"0 20px"}}>
          <div style={{textAlign:"center",marginBottom:28}}>
            <div className="pub-section-h">Investment Calculator</div>
            <p className="pub-section-sub">See your returns before you invest</p>
          </div>
          <InvestCalc sym="₦" onInvest={()=>setPage("register")}/>
        </div>
      </div>
      <footer style={{background:C.navy,padding:"40px 20px",textAlign:"center",color:"#93C5FD"}}>
        <div style={{display:"flex",justifyContent:"center",gap:10,alignItems:"center",marginBottom:12}}>
          <Globe size={32}/><span style={{color:"#fff",fontWeight:800,fontSize:18}}>GlobalVest Pro</span>
        </div>
        <p style={{marginBottom:8,fontSize:14}}>Invest Smart. Grow Global. Earn More.</p>
        <p style={{fontSize:12,opacity:.6}}>© 2026 GlobalVest Pro. All Rights Reserved.</p>
      </footer>
    </div>
  );

  /* ─── REGISTER ────────────────────────────────────────────── */
  function Register() {
    const [step,    setStep]    = useState(1);
    const [country, setCountry] = useState("");
    const [refCode, setRefCode] = useState("");
    const [fields,  setFields]  = useState({fullName:"",username:"",email:"",phone:"",password:"",confirm:""});
    const upd = k => e => setFields(f=>({...f,[k]:e.target.value}));
    const cd  = getCD(country);

    const submit = () => {
      if (!fields.fullName||!fields.username||!fields.email||!fields.phone||!fields.password) { showToast("Fill all required fields."); return; }
      if (fields.password !== fields.confirm) { showToast("Passwords do not match."); return; }
      if (DB.users.find(u=>u.email===fields.email)) { showToast("Email already registered."); return; }
      if (DB.users.find(u=>u.username===fields.username)) { showToast("Username taken."); return; }

      const isNigeria = country === "Nigeria";
      const newUser = {
        id:"u"+Date.now(),
        ...fields, country, ...cd,
        balance:0,
        bonusBalance: isNigeria ? WELCOME_BONUS : cd.bonus,
        totalInvestments:0, totalEarnings:0, totalWithdrawals:0,
        dailyInterest:0,
        activated:false, hasDeposited:false,
        referralCode:"GVP"+Math.random().toString(36).substr(2,6).toUpperCase(),
        referralEarnings:0, referrals:0,
        transactions:[
          isNigeria
            ? {id:"t"+Date.now(),type:"Welcome Bonus",amount:WELCOME_BONUS,status:"Credited",date:new Date().toLocaleDateString()}
            : {id:"t"+Date.now(),type:"Welcome Bonus",amount:3,status:"Credited",date:new Date().toLocaleDateString()}
        ]
      };
      DB.users.push(newUser);

      // credit referrer
      if (refCode) {
        const referrer = DB.users.find(u=>u.referralCode===refCode.toUpperCase());
        if (referrer) {
          referrer.referralEarnings = (referrer.referralEarnings||0) + REFERRAL_BONUS;
          referrer.referrals = (referrer.referrals||0)+1;
          referrer.balance   = (referrer.balance||0) + REFERRAL_BONUS;
          referrer.transactions.unshift({id:"t"+Date.now(),type:"Referral Bonus",amount:REFERRAL_BONUS,status:"Credited",date:new Date().toLocaleDateString()});
        }
      }

      setUser(newUser);
      if (isNigeria) { setShowCongrats(true); } else { setPage("activation"); }
    };

    return (
      <div style={{minHeight:"100vh",background:C.offWhite}}>
        <nav className="topnav">
          <div className="nav-brand"><Globe size={32}/>GlobalVest Pro</div>
          <button className="btn btn-ghost btn-sm" style={{color:"#CBD5E1",border:"1px solid rgba(255,255,255,.2)"}} onClick={()=>setPage("landing")}>← Back</button>
        </nav>
        <div style={{maxWidth:480,margin:"0 auto",padding:"32px 20px"}}>
          <div style={{textAlign:"center",marginBottom:24}}>
            <Globe size={52}/>
            <h2 style={{fontSize:24,fontWeight:800,color:C.navy,margin:"12px 0 4px"}}>Create Account</h2>
            <p style={{color:C.slate,fontSize:14}}>🎁 Register & get ₦10,000 Welcome Bonus (Nigeria)</p>
          </div>
          <div className="card">
            <div style={{display:"flex",gap:8,marginBottom:24}}>
              {[1,2].map(s=><div key={s} style={{flex:1,height:4,borderRadius:4,background:step>=s?C.blue:C.border}}/>)}
            </div>
            {step===1 ? (
              <>
                <h3 style={{fontWeight:700,color:C.navy,marginBottom:4}}>Select your country</h3>
                <p style={{fontSize:13,color:C.slate,marginBottom:20}}>This sets your currency and welcome bonus.</p>
                <div className="fg">
                  <label>Country *</label>
                  <select value={country} onChange={e=>setCountry(e.target.value)}>
                    <option value="">-- Choose country --</option>
                    {COUNTRIES.map(c=><option key={c} value={c}>{c}</option>)}
                  </select>
                </div>
                {country && (
                  <div style={{background:C.greenSoft,border:`1.5px solid #A7F3D0`,borderRadius:10,padding:14,marginBottom:20}}>
                    <div style={{fontWeight:700,color:C.green,marginBottom:6}}>🎁 Your Welcome Package</div>
                    <div style={{fontSize:13,color:C.dark}}>Welcome Bonus: <strong>{cd.bonusStr}</strong></div>
                    <div style={{fontSize:13,color:C.dark}}>Currency: <strong>{cd.currency} ({cd.symbol})</strong></div>
                    {country==="Nigeria" && <div style={{fontSize:13,color:C.green,marginTop:4}}>✅ Free ₦500 withdrawal from bonus!</div>}
                  </div>
                )}
                <button className="btn btn-primary btn-full" disabled={!country} onClick={()=>setStep(2)}>Continue →</button>
                <p style={{textAlign:"center",marginTop:16,fontSize:13,color:C.slate}}>Already have an account? <span style={{color:C.blue,cursor:"pointer",fontWeight:600}} onClick={()=>setPage("login")}>Login</span></p>
              </>
            ) : (
              <>
                <h3 style={{fontWeight:700,color:C.navy,marginBottom:16}}>Personal Information</h3>
                {[
                  {label:"Full Name *",key:"fullName",type:"text",ph:"John Doe"},
                  {label:"Username *",key:"username",type:"text",ph:"johndoe"},
                  {label:"Email Address *",key:"email",type:"email",ph:"john@example.com"},
                  {label:"Phone Number *",key:"phone",type:"tel",ph:"08012345678"},
                  {label:"Password *",key:"password",type:"password",ph:"Minimum 8 characters"},
                  {label:"Confirm Password *",key:"confirm",type:"password",ph:"Repeat password"},
                ].map(({label,key,type,ph})=>(
                  <div className="fg" key={key}>
                    <label>{label}</label>
                    <input type={type} placeholder={ph} value={fields[key]} onChange={upd(key)} autoComplete={type==="password"?"new-password":"on"}/>
                  </div>
                ))}
                <div className="fg">
                  <label>Referral Code (optional)</label>
                  <input type="text" placeholder="Enter referral code" value={refCode} onChange={e=>setRefCode(e.target.value)}/>
                </div>
                <div style={{display:"flex",gap:10}}>
                  <button className="btn btn-ghost" onClick={()=>setStep(1)}>← Back</button>
                  <button className="btn btn-primary" style={{flex:1}} onClick={submit}>Create Account 🚀</button>
                </div>
              </>
            )}
          </div>
        </div>
      </div>
    );
  }

  /* ─── LOGIN ───────────────────────────────────────────────── */
  function Login() {
    const [email,    setEmail]    = useState("");
    const [password, setPassword] = useState("");
    const [err,      setErr]      = useState("");

    const doLogin = useCallback(() => {
      setErr("");
      // Admin login
      if (email.trim()===ADMIN_EMAIL && password===ADMIN_PASS) {
        setPage("admin"); return;
      }
      const found = DB.users.find(u => u.email.trim().toLowerCase()===email.trim().toLowerCase());
      if (!found) { setErr("No account found with this email address."); return; }
      if (found.password !== password) { setErr("Incorrect password. Please try again."); return; }
      setUser(found);
      setPage("dashboard");
    },[email,password]);

    return (
      <div style={{minHeight:"100vh",background:C.offWhite}}>
        <nav className="topnav">
          <div className="nav-brand"><Globe size={32}/>GlobalVest Pro</div>
          <button className="btn btn-ghost btn-sm" style={{color:"#CBD5E1",border:"1px solid rgba(255,255,255,.2)"}} onClick={()=>setPage("landing")}>← Home</button>
        </nav>
        <div style={{maxWidth:440,margin:"0 auto",padding:"40px 20px"}}>
          <div style={{textAlign:"center",marginBottom:28}}>
            <Globe size={52}/>
            <h2 style={{fontSize:24,fontWeight:800,color:C.navy,margin:"12px 0 4px"}}>Welcome Back</h2>
            <p style={{color:C.slate,fontSize:14}}>Login to your GlobalVest Pro account</p>
          </div>
          <div className="card">
            {err && <div style={{background:C.dangerSoft,border:`1.5px solid #FCA5A5`,borderRadius:10,padding:12,marginBottom:16,color:C.danger,fontSize:14,fontWeight:600}}>⚠️ {err}</div>}
            <div className="fg">
              <label>Email Address</label>
              <input type="email" inputMode="email" autoComplete="email" placeholder="your@email.com" value={email} onChange={e=>setEmail(e.target.value)}/>
            </div>
            <div className="fg">
              <label>Password</label>
              <input type="password" autoComplete="current-password" placeholder="Your password" value={password} onChange={e=>setPassword(e.target.value)}/>
            </div>
            <div style={{textAlign:"right",marginBottom:20,marginTop:-10}}>
              <span style={{fontSize:13,color:C.blue,cursor:"pointer",fontWeight:600}}>Forgot password?</span>
            </div>
            <button className="btn btn-primary btn-full btn-lg" onClick={doLogin}>Login to Dashboard</button>
            <div style={{marginTop:14,padding:10,background:C.offWhite,borderRadius:8,fontSize:12,color:C.slate,textAlign:"center"}}>
              Demo account: demo@globalvest.pro / Demo@1234
            </div>
            <p style={{textAlign:"center",marginTop:14,fontSize:13,color:C.slate}}>
              No account? <span style={{color:C.blue,cursor:"pointer",fontWeight:600}} onClick={()=>setPage("register")}>Register free</span>
            </p>
          </div>
        </div>
      </div>
    );
  }

  /* ─── ACTIVATION PAGE ─────────────────────────────────────── */
  const Activation = () => (
    <div style={{minHeight:"100vh",background:C.offWhite}}>
      <nav className="topnav"><div className="nav-brand"><Globe size={32}/>GlobalVest Pro</div></nav>
      <div style={{maxWidth:520,margin:"0 auto",padding:"32px 20px"}}>
        <div style={{textAlign:"center",marginBottom:24}}>
          <div style={{fontSize:52}}>🔐</div>
          <h2 style={{fontSize:24,fontWeight:800,color:C.navy,margin:"8px 0 4px"}}>Account Created!</h2>
          <p style={{color:C.slate,fontSize:14}}>Complete your first deposit to activate your account</p>
        </div>
        <div style={{background:C.dangerSoft,border:"1.5px solid #FCA5A5",borderRadius:14,padding:20,marginBottom:16}}>
          <h3 style={{color:C.danger,marginBottom:8,fontSize:15}}>⚠️ First Deposit Verification Required</h3>
          <p style={{fontSize:13,color:"#7F1D1D",lineHeight:1.7}}>
            Every account must complete a <strong>First Deposit Verification</strong> before full activation. This protects all users from fraud and unauthorized access.
          </p>
        </div>
        <div className="card card-green">
          <div style={{background:C.greenSoft,borderRadius:10,padding:14,marginBottom:16}}>
            <div style={{fontWeight:700,color:C.green,marginBottom:4}}>✅ Account Created!</div>
            <div style={{fontSize:13,color:C.dark}}>Welcome <strong>{user?.fullName}</strong>! Your welcome bonus is pending activation.</div>
          </div>
          <div style={{background:C.goldSoft,border:`1.5px dashed ${C.gold}`,borderRadius:10,padding:14,marginBottom:20}}>
            <div style={{fontWeight:700,color:C.gold,marginBottom:4}}>⚠️ Withdrawal Notice</div>
            <div style={{fontSize:13,color:C.dark}}>You must make your <strong>first deposit</strong> before you can withdraw funds from this platform.</div>
          </div>
          <h4 style={{fontWeight:700,color:C.navy,marginBottom:12}}>Choose a deposit method to activate:</h4>
          <div style={{display:"flex",flexDirection:"column",gap:10}}>
            <button className="btn btn-primary btn-full" onClick={()=>{setUser(u=>({...u,activated:true}));setPage("dashboard");setActiveTab("deposit");}}>🪙 Deposit with Crypto</button>
            {user?.country==="Nigeria"
              ? <button className="btn btn-success btn-full" onClick={()=>{setUser(u=>({...u,activated:true}));setPage("dashboard");setActiveTab("deposit");}}>🏦 Pay via Nomba (Nigeria)</button>
              : <button className="btn btn-navy btn-full" onClick={()=>{setUser(u=>({...u,activated:true}));setPage("dashboard");setActiveTab("deposit");}}>🏛️ Bank Transfer</button>
            }
            <button className="btn btn-ghost btn-full" onClick={()=>{setUser(u=>({...u,activated:true}));setPage("dashboard");}}>Contact Support First</button>
          </div>
        </div>
      </div>
    </div>
  );

  /* ─── PAYMENT PROOF ───────────────────────────────────────── */
  const PayProof = () => (
    <div style={{marginTop:20}}>
      <div style={{background:"#F0FDF4",border:"1.5px solid #86EFAC",borderRadius:10,padding:14,marginBottom:14}}>
        <div style={{color:C.green,fontWeight:700,marginBottom:6}}>📋 Send Payment Proof via WhatsApp</div>
        <div style={{background:"rgba(0,0,0,.04)",borderRadius:8,padding:12,fontFamily:"monospace",fontSize:12,color:C.slate,lineHeight:1.9,whiteSpace:"pre-wrap"}}>
{`Hello GlobalVest Pro Support,

I have completed my deposit.

Name: ${user?.fullName}
Username: ${user?.username}
Country: ${user?.country}
Amount: [YOUR AMOUNT]
Payment Method: [METHOD]

Please verify and credit my account.`}
        </div>
      </div>
      <a href={`https://wa.me/16675269166?text=Hello%20GlobalVest%20Pro%20Support%2C%20I%20completed%20my%20deposit.%20Name%3A%20${encodeURIComponent(user?.fullName||"")}%20Username%3A%20${user?.username||""}%20Country%3A%20${user?.country||""}`}
        target="_blank" rel="noopener noreferrer" className="wapp-btn">
        💬 Send Proof via WhatsApp
      </a>
    </div>
  );

  /* ─── MODALS ──────────────────────────────────────────────── */
  function Modals() {
    const [amt, setAmt] = useState("");
    if (!modal) return null;
    return (
      <div className="modal-bg" onClick={e=>{if(e.target===e.currentTarget)setModal(null);}}>
        <div className="modal-box">
          <button className="modal-close" onClick={()=>setModal(null)}>✕</button>

          {modal.type==="invest" && (() => {
            const p=modal.plan;
            const n=parseFloat(amt)||0;
            const r=calcReturns(n,p.dailyPct,p.days);
            return(
              <>
                <div className="modal-title">Invest — {p.name} {p.emoji}</div>
                <p style={{color:C.slate,fontSize:13,marginBottom:20}}>Earn {p.dailyPct}% daily for {p.days} days</p>
                <div style={{background:C.greenSoft,borderRadius:10,padding:14,marginBottom:16,display:"flex",justifyContent:"space-between",fontSize:14}}>
                  <span style={{color:C.slate}}>Total ROI</span><strong style={{color:C.green}}>300% in 30 days</strong>
                </div>
                <div className="fg">
                  <label>Amount ({sym}) — Min: {sym}{p.min.toLocaleString()}</label>
                  <input type="number" inputMode="numeric" placeholder={String(p.min)} value={amt} onChange={e=>setAmt(e.target.value)}/>
                </div>
                {n>=p.min&&(
                  <div style={{background:C.blueSoft,borderRadius:10,padding:14,marginBottom:16}}>
                    {[["Daily Earnings",f(Math.round(r.daily))],["30-Day Profit",f(Math.round(r.total))],["Total Payout",f(Math.round(r.net))]].map(([l,v])=>(
                      <div key={l} style={{display:"flex",justifyContent:"space-between",marginBottom:6,fontSize:13}}>
                        <span style={{color:C.slate}}>{l}</span><strong style={{color:C.blue}}>{v}</strong>
                      </div>
                    ))}
                  </div>
                )}
                <button className="btn btn-primary btn-full" onClick={()=>{
                  if(n<p.min){showToast(`Min is ${sym}${p.min.toLocaleString()}`);return;}
                  const daily=Math.round(calcReturns(n,p.dailyPct,p.days).daily);
                  updateUser({
                    totalInvestments:(user.totalInvestments||0)+n,
                    balance:Math.max(0,(user.balance||0)-n),
                    dailyInterest:(user.dailyInterest||0)+daily,
                    transactions:[{id:"t"+Date.now(),type:`Investment – ${p.name}`,amount:n,status:"Active",date:new Date().toLocaleDateString()},...(user.transactions||[])]
                  });
                  DB.investments.push({userId:user.id,plan:p.name,amount:n,daily,date:new Date().toLocaleDateString(),status:"Active"});
                  showToast("Investment activated! Daily earnings added.");
                  setModal(null);
                }}>Confirm Investment</button>
              </>
            );
          })()}

          {modal.type==="ticket"&&(()=>{
            const [subj,setSubj]=useState("");
            const [cat,setCat]=useState("Deposit Issue");
            const [msg,setMsg]=useState("");
            return(
              <>
                <div className="modal-title">Submit Support Ticket 🎫</div>
                <div style={{height:8}}/>
                <div className="fg"><label>Subject</label><input type="text" placeholder="e.g. Deposit not credited" value={subj} onChange={e=>setSubj(e.target.value)}/></div>
                <div className="fg"><label>Category</label>
                  <select value={cat} onChange={e=>setCat(e.target.value)}>
                    {["Deposit Issue","Withdrawal Issue","Account Issue","Investment Issue","Other"].map(o=><option key={o}>{o}</option>)}
                  </select>
                </div>
                <div className="fg"><label>Message</label><textarea rows={4} placeholder="Describe your issue..." value={msg} onChange={e=>setMsg(e.target.value)} style={{resize:"vertical"}}/></div>
                <button className="btn btn-primary btn-full" onClick={()=>{showToast("Ticket submitted! Response within 24hrs.");setModal(null);}}>Submit Ticket</button>
              </>
            );
          })()}
        </div>
      </div>
    );
  }

  /* ─── DASHBOARD ───────────────────────────────────────────── */
  const DASH_TABS = [
    {key:"dashboard",icon:"🏠",label:"Home"},
    {key:"invest",   icon:"📈",label:"Invest"},
    {key:"deposit",  icon:"💳",label:"Deposit"},
    {key:"withdraw", icon:"💸",label:"Withdraw"},
    {key:"referral", icon:"🤝",label:"Refer"},
    {key:"transactions",icon:"📋",label:"History"},
    {key:"support",  icon:"💬",label:"Support"},
  ];

  function Dashboard() {
    const [depTabD, setDepTabD] = useState(0);

    /* Withdraw form — isolated state */
    function WithdrawForm() {
      const [amt,     setAmt]     = useState("");
      const [method,  setMethod]  = useState("bank");
      const [wType,   setWType]   = useState("interest"); // "interest" | "balance"
      const [bank,    setBank]    = useState({name:"",account:"",acctName:""});
      const [crypto,  setCrypto]  = useState({address:"",network:"BTC"});
      const ub = k => e => setBank(b=>({...b,[k]:e.target.value}));
      const uc = k => e => setCrypto(c=>({...c,[k]:e.target.value}));

      const isNigeria = user?.country==="Nigeria";
      const available = wType==="interest" ? (user?.dailyInterest||0) : (user?.balance||0);
      const minW      = isNigeria ? MIN_WITHDRAW : 5;
      const freeBonus = 500; // free withdrawal from bonus

      const handleWithdraw = () => {
        const n = parseFloat(amt)||0;
        // Gate: must have deposited first
        if (!user?.hasDeposited) {
          showToast("❌ Make your first deposit before withdrawing.");
          setActiveTab("deposit");
          return;
        }
        // Minimum check — but allow ₦500 from bonus if they haven't deposited
        if (n < minW) { showToast(`Minimum withdrawal is ${sym}${minW.toLocaleString()}`); return; }
        if (n > available) { showToast("Insufficient balance."); return; }

        const updates = wType==="interest"
          ? { dailyInterest:(user.dailyInterest||0)-n, totalWithdrawals:(user.totalWithdrawals||0)+n }
          : { balance:Math.max(0,(user.balance||0)-n), totalWithdrawals:(user.totalWithdrawals||0)+n };

        updates.transactions = [{id:"t"+Date.now(),type:`Withdrawal – ${wType==="interest"?"Daily Interest":"Balance"}`,amount:n,status:"Pending",date:new Date().toLocaleDateString()},...(user.transactions||[])];
        DB.withdrawals.push({userId:user.id,username:user.username,amount:n,method,type:wType,status:"Pending",date:new Date().toLocaleDateString()});
        updateUser(updates);
        showToast("Withdrawal request submitted! Processing in 1-3 days.");
        setAmt("");
      };

      return(
        <>
          {!user?.hasDeposited && (
            <div className="act-banner" style={{marginBottom:20}}>
              <h4>⚠️ First Deposit Required</h4>
              <p>You must make your <strong>first deposit</strong> on the platform before you can withdraw. This is required for account security and verification.</p>
              <button className="btn btn-danger btn-sm" style={{marginTop:10}} onClick={()=>setActiveTab("deposit")}>Make First Deposit →</button>
            </div>
          )}

          {/* Free bonus withdrawal notice */}
          {user?.hasDeposited && user?.bonusBalance>=500 && (
            <div style={{background:C.goldSoft,border:`1.5px solid #FCD34D`,borderRadius:10,padding:14,marginBottom:16,fontSize:13}}>
              🎁 You can withdraw <strong>₦500 free</strong> from your welcome bonus anytime!
            </div>
          )}

          <div className="fg">
            <label>Withdraw From</label>
            <select value={wType} onChange={e=>setWType(e.target.value)}>
              <option value="interest">Daily Interest ({sym}{(user?.dailyInterest||0).toLocaleString()} available)</option>
              <option value="balance">Main Balance ({sym}{(user?.balance||0).toLocaleString()} available)</option>
            </select>
          </div>
          <div style={{background:C.blueSoft,borderRadius:10,padding:12,marginBottom:16,fontSize:13}}>
            <strong style={{color:C.blue}}>Available:</strong> <span style={{color:C.navy,fontWeight:700}}>{sym}{available.toLocaleString()}</span>
            {" · "}<strong style={{color:C.blue}}>Min Withdrawal:</strong> <span style={{color:C.navy,fontWeight:700}}>{sym}{minW.toLocaleString()}</span>
          </div>
          <div className="fg">
            <label>Amount ({sym})</label>
            <input type="number" inputMode="numeric" placeholder={`Min ${sym}${minW.toLocaleString()}`} value={amt} onChange={e=>setAmt(e.target.value)}/>
          </div>
          <div className="fg">
            <label>Method</label>
            <select value={method} onChange={e=>setMethod(e.target.value)}>
              <option value="bank">Bank Transfer</option>
              <option value="crypto">Cryptocurrency</option>
            </select>
          </div>
          {method==="bank"&&<>
            <div className="fg"><label>Bank Name</label><input type="text" placeholder="e.g. Access Bank" value={bank.name} onChange={ub("name")}/></div>
            <div className="fg"><label>Account Number</label><input type="text" inputMode="numeric" placeholder="10-digit account number" value={bank.account} onChange={ub("account")}/></div>
            <div className="fg"><label>Account Name</label><input type="text" placeholder="Account holder name" value={bank.acctName} onChange={ub("acctName")}/></div>
          </>}
          {method==="crypto"&&<>
            <div className="fg"><label>Wallet Address</label><input type="text" placeholder="Your wallet address" value={crypto.address} onChange={uc("address")}/></div>
            <div className="fg"><label>Network</label>
              <select value={crypto.network} onChange={uc("network")}>
                <option value="BTC">Bitcoin (BTC)</option>
                <option value="USDT-TRC20">USDT (TRC20)</option>
                <option value="USDT-ERC20">USDT (ERC20)</option>
              </select>
            </div>
          </>}
          <button className="btn btn-primary btn-full" onClick={handleWithdraw}>Request Withdrawal</button>
        </>
      );
    }

    return(
      <div className="dash-shell">
        {/* SIDEBAR (desktop) */}
        <aside className="dash-sidebar">
          <div className="dash-sidebar-logo">
            <div style={{display:"flex",alignItems:"center",gap:10}}>
              <Globe size={34}/><span style={{color:"#fff",fontWeight:800,fontSize:16}}>GlobalVest Pro</span>
            </div>
          </div>
          {DASH_TABS.map(t=>(
            <button key={t.key} className={`sitem${activeTab===t.key?" active":""}`} onClick={()=>setActiveTab(t.key)}>
              <span className="sitem-icon">{t.icon}</span>{t.label}
            </button>
          ))}
          <button className="sitem" style={{marginTop:20}} onClick={()=>{setUser(null);setPage("landing");}}>
            <span className="sitem-icon">🚪</span>Logout
          </button>
        </aside>

        {/* MAIN */}
        <main className="dash-main">
          <div className="dash-topbar">
            <div className="dash-title">{DASH_TABS.find(t=>t.key===activeTab)?.icon} {DASH_TABS.find(t=>t.key===activeTab)?.label}</div>
            <div style={{display:"flex",alignItems:"center",gap:10}}>
              {!user?.hasDeposited&&<span className="badge badge-red">⚠️ Activate</span>}
              <div style={{width:38,height:38,borderRadius:"50%",background:C.blue,display:"flex",alignItems:"center",justifyContent:"center",color:"#fff",fontWeight:800,fontSize:15}}>
                {(user?.fullName||"U")[0]}
              </div>
              <div className="hide-mobile">
                <div style={{fontSize:14,fontWeight:700,color:C.dark}}>{user?.fullName}</div>
                <div style={{fontSize:11,color:C.slate}}>{user?.country}</div>
              </div>
            </div>
          </div>

          {!user?.hasDeposited&&activeTab!=="deposit"&&(
            <div className="act-banner">
              <h4>⚠️ Account Activation Required</h4>
              <p>Make your first deposit to unlock investments, withdrawals and full platform access.</p>
              <button className="btn btn-danger btn-sm" style={{marginTop:10}} onClick={()=>setActiveTab("deposit")}>Activate Now →</button>
            </div>
          )}

          {/* HOME */}
          {activeTab==="dashboard"&&(
            <div>
              <div className="bals">
                <div className="bal-card bal-main">
                  <div className="bal-lbl">Main Balance</div>
                  <div className="bal-val">{f(user?.balance||0)}</div>
                  <div style={{fontSize:12,color:"#6EE7B7",marginTop:4}}>Available to invest or withdraw</div>
                </div>
                <div className="bal-card bal-green">
                  <div className="bal-lbl" style={{color:C.green}}>Welcome Bonus</div>
                  <div className="bal-val">{f(user?.bonusBalance||0)}</div>
                </div>
                <div className="bal-card bal-purple">
                  <div className="bal-lbl" style={{color:C.purple}}>Daily Interest</div>
                  <div className="bal-val">{f(user?.dailyInterest||0)}</div>
                </div>
                <div className="bal-card bal-gold">
                  <div className="bal-lbl" style={{color:C.gold}}>Total Earnings</div>
                  <div className="bal-val">{f(user?.totalEarnings||0)}</div>
                </div>
                <div className="bal-card bal-slate">
                  <div className="bal-lbl">Withdrawn</div>
                  <div className="bal-val">{f(user?.totalWithdrawals||0)}</div>
                </div>
              </div>
              <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fit,minmax(220px,1fr))",gap:14,marginBottom:24}}>
                {[
                  {icon:"📈",title:"Investment Plans",sub:"Earn 10% daily / 30 days",color:C.blue,tab:"invest"},
                  {icon:"💳",title:"Deposit Funds",sub:"Add funds to start earning",color:C.green,tab:"deposit"},
                  {icon:"🤝",title:"Referral Program",sub:`${user?.referrals||0} referrals · ${f(user?.referralEarnings||0)} earned`,color:C.gold,tab:"referral"},
                ].map(x=>(
                  <div className="card" key={x.tab} style={{cursor:"pointer",borderLeft:`4px solid ${x.color}`}} onClick={()=>setActiveTab(x.tab)}>
                    <div style={{fontSize:28,marginBottom:8}}>{x.icon}</div>
                    <div style={{fontWeight:700,color:C.navy,marginBottom:4}}>{x.title}</div>
                    <div style={{fontSize:13,color:C.slate}}>{x.sub}</div>
                    <div style={{fontSize:13,color:x.color,marginTop:8,fontWeight:600}}>Open →</div>
                  </div>
                ))}
              </div>
              <div className="card">
                <div style={{fontWeight:700,color:C.navy,marginBottom:14}}>Recent Transactions</div>
                <div className="tx-wrap">
                  <table className="tx">
                    <thead><tr><th>Type</th><th>Amount</th><th>Status</th><th>Date</th></tr></thead>
                    <tbody>
                      {(user?.transactions||[]).slice(0,6).map((tx,i)=>(
                        <tr key={i}>
                          <td style={{fontWeight:600}}>{tx.type}</td>
                          <td style={{color:C.green,fontWeight:700}}>{sym}{Number(tx.amount).toLocaleString()}</td>
                          <td><span className={`badge ${tx.status==="Credited"||tx.status==="Completed"?"badge-green":tx.status==="Active"?"badge-blue":tx.status==="Pending"?"badge-gold":"badge-red"}`}>{tx.status}</span></td>
                          <td style={{color:C.slate}}>{tx.date}</td>
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>
              </div>
            </div>
          )}

          {/* INVEST */}
          {activeTab==="invest"&&(
            <div>
              <p style={{color:C.slate,fontSize:14,marginBottom:24}}>Earn 10% daily for 30 days. Minimum: ₦5,000. Withdraw your daily interest anytime after first deposit.</p>
              <div style={{marginBottom:32}}>
                <InvestCalc inDash sym={sym} onInvest={n=>{
                  if(!user?.hasDeposited){showToast("Make your first deposit to invest.");setActiveTab("deposit");return;}
                  const p=PLANS[0]; setModal({type:"invest",plan:p});
                }}/>
              </div>
              <div className="plans-grid">
                {PLANS.map(p=>{
                  const r=calcReturns(p.min,p.dailyPct,p.days);
                  return(
                    <div className={`plan-card${p.featured?" featured":""}`} key={p.name}>
                      <div className="plan-emoji">{p.emoji}</div>
                      <div className="plan-name">{p.name}</div>
                      <div className="plan-roi">{p.dailyPct}%<span style={{fontSize:16,color:C.slate}}>/day</span></div>
                      {[["Min",sym+p.min.toLocaleString()],["Max",sym+p.max.toLocaleString()],["Duration","30 Days"],["Total ROI","300%"],["Daily on Min",sym+Math.round(r.daily).toLocaleString()],["Total on Min",sym+Math.round(r.total).toLocaleString()]].map(([k,v])=>(
                        <div className="plan-row" key={k}><span className="plan-lbl">{k}</span><span className="plan-val">{v}</span></div>
                      ))}
                      <button className="btn btn-primary btn-full" style={{marginTop:14}}
                        onClick={()=>{if(!user?.hasDeposited){showToast("Make your first deposit first.");setActiveTab("deposit");return;}setModal({type:"invest",plan:p});}}>
                        Invest Now
                      </button>
                    </div>
                  );
                })}
              </div>
            </div>
          )}

          {/* DEPOSIT */}
          {activeTab==="deposit"&&(
            <div>
              {!user?.hasDeposited&&(
                <div style={{background:C.goldSoft,border:`1.5px solid #FCD34D`,borderRadius:12,padding:16,marginBottom:20}}>
                  <strong style={{color:C.gold}}>🔐 First Deposit Verification</strong>
                  <p style={{fontSize:13,color:"#92400E",marginTop:4}}>Make your first deposit to fully activate your account. All features including withdrawals will be unlocked.</p>
                </div>
              )}
              <div className="mtabs">
                {["🪙 Crypto (BTC)", user?.country==="Nigeria"?"🏦 Nomba":"🏛️ Bank Transfer"].map((t,i)=>(
                  <button key={i} className={`mtab${depTabD===i?" active":""}`} onClick={()=>setDepTabD(i)}>{t}</button>
                ))}
              </div>

              {depTabD===0&&(
                <div className="card card-blue">
                  <h3 style={{color:C.navy,marginBottom:4}}>🪙 Bitcoin (BTC) Deposit</h3>
                  <p style={{fontSize:13,color:C.slate,marginBottom:20}}>Send BTC then upload payment proof.</p>
                  <div className="fg">
                    <label>BTC Wallet Address</label>
                    <div className="copy-row">
                      <input readOnly value="13VkEZ6Sm9AgDUWRL9fmDDoUBGC4DShRqA" style={{fontFamily:"monospace",fontSize:13}}/>
                      <button className="btn btn-primary btn-sm" style={{flexShrink:0}} onClick={()=>{navigator.clipboard?.writeText("13VkEZ6Sm9AgDUWRL9fmDDoUBGC4DShRqA");showToast("Address copied!");}}>Copy</button>
                    </div>
                  </div>
                  <div className="fg"><label>Network</label><input readOnly value="Bitcoin (BTC)"/></div>
                  <div style={{background:C.blueSoft,borderRadius:10,padding:14,marginBottom:16}}>
                    <div style={{fontWeight:700,color:C.blue,marginBottom:8}}>Steps:</div>
                    {["Copy the wallet address above","Send your BTC payment","Screenshot the transaction confirmation","Send proof via WhatsApp below","Admin approves within 1-24 hrs"].map((s,i)=>(
                      <div key={i} style={{fontSize:13,color:C.dark,marginBottom:6,display:"flex",gap:10}}><span style={{color:C.blue,fontWeight:700}}>{i+1}.</span>{s}</div>
                    ))}
                  </div>
                  <PayProof/>
                  <button className="btn btn-success btn-full" style={{marginTop:14}} onClick={()=>{
                    updateUser({hasDeposited:true,activated:true,balance:(user.balance||0)+5000,transactions:[{id:"t"+Date.now(),type:"Crypto Deposit",amount:5000,status:"Pending",date:new Date().toLocaleDateString()},...(user.transactions||[])]});
                    DB.payments.push({userId:user.id,username:user.username,amount:"Pending verification",method:"Crypto",status:"Pending",date:new Date().toLocaleDateString()});
                    showToast("Deposit submitted! Awaiting admin approval.");
                  }}>✅ I Have Sent Payment — Notify Admin</button>
                </div>
              )}

              {depTabD===1&&user?.country==="Nigeria"&&(
                <div className="card card-green">
                  <h3 style={{color:C.navy,marginBottom:4}}>🏦 Pay with Nomba</h3>
                  <p style={{fontSize:13,color:C.slate,marginBottom:20}}>Quick NGN payment for Nigerian users.</p>
                  <a href="https://pay.nomba.com/pay/3392933783" target="_blank" rel="noopener noreferrer" className="btn btn-success btn-full" style={{display:"flex",marginBottom:20}}>💳 Pay via Nomba</a>
                  <div style={{background:C.greenSoft,borderRadius:10,padding:14,marginBottom:16}}>
                    <div style={{fontWeight:700,color:C.green,marginBottom:8}}>Steps:</div>
                    {["Click Pay via Nomba","Complete payment","Screenshot the receipt","Send proof via WhatsApp below","Account credited after admin approval"].map((s,i)=>(
                      <div key={i} style={{fontSize:13,color:C.dark,marginBottom:6,display:"flex",gap:10}}><span style={{color:C.green,fontWeight:700}}>{i+1}.</span>{s}</div>
                    ))}
                  </div>
                  <PayProof/>
                  <button className="btn btn-success btn-full" style={{marginTop:14}} onClick={()=>{
                    updateUser({hasDeposited:true,activated:true,transactions:[{id:"t"+Date.now(),type:"Nomba Deposit",amount:0,status:"Pending",date:new Date().toLocaleDateString()},...(user.transactions||[])]});
                    DB.payments.push({userId:user.id,username:user.username,amount:"Pending",method:"Nomba",status:"Pending",date:new Date().toLocaleDateString()});
                    showToast("Deposit submitted! Awaiting admin approval.");
                  }}>✅ I Have Paid — Notify Admin</button>
                </div>
              )}

              {depTabD===1&&user?.country!=="Nigeria"&&(
                <div className="card card-blue">
                  <h3 style={{color:C.navy,marginBottom:4}}>🏛️ Bank Transfer</h3>
                  {[["Bank Name","Lead Bank"],["Account Number","217723177257"],["Routing Number","101019644"],["Account Type","Personal Checking"],["Address","9450 SW Gemini Dr, Beaverton, OR 97008, USA"]].map(([k,v])=>(
                    <div key={k} style={{marginBottom:14}}>
                      <label>{k}</label>
                      <div className="copy-row">
                        <input readOnly value={v} style={{fontFamily:"monospace",fontSize:13}}/>
                        <button className="btn btn-primary btn-sm" style={{flexShrink:0}} onClick={()=>{navigator.clipboard?.writeText(v);showToast(`${k} copied!`);}}>Copy</button>
                      </div>
                    </div>
                  ))}
                  <div style={{height:12}}/>
                  <PayProof/>
                </div>
              )}
            </div>
          )}

          {/* WITHDRAW */}
          {activeTab==="withdraw"&&(
            <div style={{maxWidth:520}}>
              <div style={{background:C.goldSoft,border:`1.5px dashed ${C.gold}`,borderRadius:12,padding:14,marginBottom:20}}>
                <strong style={{color:C.gold}}>⚠️ Withdrawal Policy</strong>
                <p style={{fontSize:13,color:"#92400E",marginTop:4}}>
                  Min withdrawal: <strong>₦5,000</strong>. You can withdraw your <strong>daily interest</strong> or main balance. First deposit required.
                  Free ₦500 withdrawal from welcome bonus (Nigeria users).
                </p>
              </div>
              <div className="card"><h3 style={{fontWeight:700,color:C.navy,marginBottom:20}}>Request Withdrawal</h3><WithdrawForm/></div>
            </div>
          )}

          {/* REFERRAL */}
          {activeTab==="referral"&&(
            <div>
              <div style={{background:"linear-gradient(135deg,#047857,#059669)",borderRadius:16,padding:24,color:"#fff",marginBottom:24,textAlign:"center"}}>
                <div style={{fontSize:36,marginBottom:8}}>🤝</div>
                <h3 style={{fontSize:20,fontWeight:800,marginBottom:8}}>Earn ₦3,000 Per Referral!</h3>
                <p style={{fontSize:14,opacity:.85}}>Share your link. When a friend registers and makes their first deposit, you earn ₦3,000 instantly.</p>
              </div>
              <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fit,minmax(160px,1fr))",gap:14,marginBottom:24}}>
                {[["👥","Total Referrals",user?.referrals||0],["💰","Referral Earnings",f(user?.referralEarnings||0)],["✅","Active",user?.referrals||0]].map(([i,l,v])=>(
                  <div className="card" key={l} style={{textAlign:"center"}}>
                    <div style={{fontSize:28,marginBottom:6}}>{i}</div>
                    <div style={{fontWeight:800,fontSize:24,color:C.navy}}>{v}</div>
                    <div style={{fontSize:12,color:C.slate,marginTop:2}}>{l}</div>
                  </div>
                ))}
              </div>
              <div className="card">
                <h3 style={{fontWeight:700,color:C.navy,marginBottom:14}}>Your Referral Link</h3>
                <div style={{background:C.greenSoft,border:`1.5px solid #A7F3D0`,borderRadius:10,padding:14,marginBottom:16,fontSize:13,color:C.dark}}>
                  🎁 <strong>Your friends see:</strong> "Register now and get ₦10,000 Welcome Bonus — free to withdraw ₦500 instantly!"
                </div>
                <div className="ref-box">
                  <div style={{fontSize:13,color:C.slate}}>Share and earn ₦3,000 per successful referral</div>
                  <div className="ref-link">https://globalvestpro.com/ref/{user?.referralCode}</div>
                  <button className="btn btn-primary" onClick={()=>{navigator.clipboard?.writeText(`https://globalvestpro.com/ref/${user?.referralCode}`);showToast("Referral link copied!");}}>📋 Copy Link</button>
                </div>
                <a href={`https://wa.me/?text=Join%20GlobalVest%20Pro%20%26%20get%20%E2%82%A610%2C000%20Welcome%20Bonus%20%E2%80%94%20free%20to%20withdraw%20%E2%82%A6500%20instantly!%20Earn%2010%25%20daily.%20Register%3A%20https%3A%2F%2Fglobalvestpro.com%2Fref%2F${user?.referralCode}`}
                  target="_blank" rel="noopener noreferrer" className="wapp-btn">💬 Share via WhatsApp</a>
              </div>
            </div>
          )}

          {/* TRANSACTIONS */}
          {activeTab==="transactions"&&(
            <div className="card">
              <div className="tx-wrap">
                <table className="tx">
                  <thead><tr><th>Type</th><th>Amount</th><th>Status</th><th>Date</th></tr></thead>
                  <tbody>
                    {(user?.transactions||[]).map((tx,i)=>(
                      <tr key={i}>
                        <td style={{fontWeight:600}}>{tx.type}</td>
                        <td style={{color:C.green,fontWeight:700}}>{sym}{Number(tx.amount).toLocaleString()}</td>
                        <td><span className={`badge ${tx.status==="Credited"||tx.status==="Completed"?"badge-green":tx.status==="Active"?"badge-blue":tx.status==="Pending"?"badge-gold":"badge-red"}`}>{tx.status}</span></td>
                        <td style={{color:C.slate}}>{tx.date}</td>
                      </tr>
                    ))}
                    {!user?.transactions?.length&&<tr><td colSpan={4} style={{textAlign:"center",color:C.slate,padding:40}}>No transactions yet</td></tr>}
                  </tbody>
                </table>
              </div>
            </div>
          )}

          {/* SUPPORT */}
          {activeTab==="support"&&(
            <div>
              <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fit,minmax(200px,1fr))",gap:16,marginBottom:28}}>
                <div className="card sup-card">
                  <div className="sup-icon">💬</div><div className="sup-title">WhatsApp Support</div><div className="sup-sub">+1 (667) 526-9166</div>
                  <a href="https://wa.me/16675269166" target="_blank" rel="noopener noreferrer" className="wapp-btn">Open WhatsApp</a>
                </div>
                <div className="card sup-card">
                  <div className="sup-icon">💭</div><div className="sup-title">Live Chat</div><div className="sup-sub">Instant response</div>
                  <button className="btn btn-primary btn-full" onClick={()=>showToast("Connecting to live chat…")}>Start Chat</button>
                </div>
                <div className="card sup-card">
                  <div className="sup-icon">🎫</div><div className="sup-title">Support Ticket</div><div className="sup-sub">Track your issue</div>
                  <button className="btn btn-ghost btn-full" onClick={()=>setModal({type:"ticket"})}>Submit Ticket</button>
                </div>
              </div>
              <div className="card">
                <div style={{fontWeight:800,color:C.navy,fontSize:18,marginBottom:16}}>FAQ</div>
                {[
                  ["What is the minimum investment?","The minimum investment is ₦5,000. You earn 10% of your investment daily for 30 days."],
                  ["Can I withdraw my daily interest?","Yes! Once you have made your first deposit and activated your account, you can withdraw your daily interest anytime. Minimum withdrawal is ₦5,000."],
                  ["Do I need to deposit before withdrawing?","Yes — you must make your first deposit on the platform before any withdrawal is possible. This is a platform security requirement."],
                  ["How does the referral bonus work?","Share your referral link. When a friend registers using your link and makes their first deposit, you earn ₦3,000 instantly."],
                  ["Can I withdraw my welcome bonus?","Nigerian users receive a ₦10,000 welcome bonus. You can withdraw ₦500 from this bonus for free, without making a deposit first."],
                  ["How long does payment verification take?","Typically 1-24 hours. Send your payment proof via WhatsApp for faster processing."],
                ].map((item,i)=>(
                  <div className="faq-item" key={i}>
                    <div className="faq-q" onClick={()=>setFaqOpen(faqOpen===i?null:i)}>
                      <span>{item[0]}</span><span style={{color:C.blue,fontSize:18}}>{faqOpen===i?"−":"+"}</span>
                    </div>
                    {faqOpen===i&&<div className="faq-a">{item[1]}</div>}
                  </div>
                ))}
              </div>
            </div>
          )}
        </main>

        {/* BOTTOM NAV (mobile) */}
        <nav className="bottom-nav">
          {DASH_TABS.map(t=>(
            <button key={t.key} className={`bnav-item${activeTab===t.key?" active":""}`} onClick={()=>setActiveTab(t.key)}>
              <span className="bnav-icon">{t.icon}</span>{t.label}
            </button>
          ))}
        </nav>
      </div>
    );
  }

  /* ─── ADMIN PANEL ─────────────────────────────────────────── */
  function AdminPanel() {
    const [editUser, setEditUser] = useState(null);
    const [editFields, setEditFields] = useState({});
    const [refresh, setRefresh] = useState(0);
    const rerender = () => setRefresh(r=>r+1);

    const ADMIN_TABS = [
      {key:"overview",  icon:"📊",label:"Overview"},
      {key:"users",     icon:"👥",label:"Users"},
      {key:"payments",  icon:"💳",label:"Payments"},
      {key:"withdrawals",icon:"💸",label:"Withdrawals"},
      {key:"settings",  icon:"⚙️",label:"Settings"},
    ];

    const approvePayment = (idx) => {
      const p = DB.payments[idx];
      p.status = "Approved";
      const u = DB.users.find(x=>x.id===p.userId);
      if(u){u.hasDeposited=true;u.activated=true;}
      rerender(); showToast("Payment approved!");
    };

    const approveWithdrawal = (idx) => {
      DB.withdrawals[idx].status = "Completed";
      rerender(); showToast("Withdrawal approved!");
    };

    const saveEditUser = () => {
      const idx = DB.users.findIndex(u=>u.id===editUser.id);
      if(idx!==-1){ DB.users[idx]={...editUser,...editFields}; }
      setEditUser(null); rerender(); showToast("User updated!");
    };

    const totals = {
      users:    DB.users.length,
      deposits: DB.payments.filter(p=>p.status==="Approved").length,
      pending:  DB.payments.filter(p=>p.status==="Pending").length,
      withdrawals: DB.withdrawals.length,
    };

    return(
      <div className="admin-shell">
        {/* ADMIN SIDEBAR */}
        <aside className="admin-side">
          <div style={{padding:"16px 18px 20px",borderBottom:"1px solid rgba(255,255,255,.1)",marginBottom:12}}>
            <div style={{color:"#fff",fontWeight:800,fontSize:15}}>🛡️ Admin Panel</div>
            <div style={{color:"rgba(255,255,255,.5)",fontSize:12}}>GlobalVest Pro</div>
          </div>
          {ADMIN_TABS.map(t=>(
            <button key={t.key} className={`admin-sitem${adminTab===t.key?" active":""}`} onClick={()=>setAdminTab(t.key)}>
              <span>{t.icon}</span>{t.label}
            </button>
          ))}
          <button className="admin-sitem" style={{marginTop:20}} onClick={()=>setPage("landing")}>
            <span>🚪</span>Logout
          </button>
        </aside>

        {/* ADMIN MAIN */}
        <main className="admin-main">
          <div className="admin-topbar">
            <div style={{fontWeight:800,fontSize:22,color:C.navy}}>
              {ADMIN_TABS.find(t=>t.key===adminTab)?.icon} {ADMIN_TABS.find(t=>t.key===adminTab)?.label}
            </div>
            <span className="badge badge-purple">Admin</span>
          </div>

          {/* OVERVIEW */}
          {adminTab==="overview"&&(
            <div>
              <div style={{display:"grid",gridTemplateColumns:"repeat(auto-fit,minmax(180px,1fr))",gap:16,marginBottom:28}}>
                {[
                  {label:"Total Users",value:totals.users,color:C.blue,icon:"👥"},
                  {label:"Approved Deposits",value:totals.deposits,color:C.green,icon:"✅"},
                  {label:"Pending Payments",value:totals.pending,color:C.gold,icon:"⏳"},
                  {label:"Withdrawals",value:totals.withdrawals,color:C.purple,icon:"💸"},
                ].map(s=>(
                  <div className="stat-card" key={s.label} style={{borderLeft:`4px solid ${s.color}`}}>
                    <div style={{fontSize:24}}>{s.icon}</div>
                    <div className="stat-card-v" style={{color:s.color}}>{s.value}</div>
                    <div style={{fontSize:12,color:C.slate,fontWeight:600,marginTop:4}}>{s.label}</div>
                  </div>
                ))}
              </div>
              <div className="card">
                <div style={{fontWeight:700,color:C.navy,marginBottom:14}}>Recent Registered Users</div>
                <div className="tx-wrap">
                  <table className="tx">
                    <thead><tr><th>Name</th><th>Email</th><th>Country</th><th>Status</th><th>Joined</th></tr></thead>
                    <tbody>
                      {DB.users.slice(-5).reverse().map(u=>(
                        <tr key={u.id}>
                          <td style={{fontWeight:600}}>{u.fullName}</td>
                          <td style={{color:C.slate}}>{u.email}</td>
                          <td>{u.country}</td>
                          <td><span className={`badge ${u.activated?"badge-green":"badge-red"}`}>{u.activated?"Active":"Pending"}</span></td>
                          <td style={{color:C.slate}}>{new Date().toLocaleDateString()}</td>
                        </tr>
                      ))}
                    </tbody>
                  </table>
                </div>
              </div>
            </div>
          )}

          {/* USERS */}
          {adminTab==="users"&&(
            <div>
              {editUser ? (
                <div className="card" style={{maxWidth:520}}>
                  <h3 style={{fontWeight:700,color:C.navy,marginBottom:20}}>Edit User: {editUser.fullName}</h3>
                  {[
                    {label:"Full Name",key:"fullName",type:"text"},
                    {label:"Email",key:"email",type:"email"},
                    {label:"Phone",key:"phone",type:"tel"},
                    {label:"Balance (₦)",key:"balance",type:"number"},
                    {label:"Bonus Balance (₦)",key:"bonusBalance",type:"number"},
                    {label:"Daily Interest (₦)",key:"dailyInterest",type:"number"},
                    {label:"Total Investments (₦)",key:"totalInvestments",type:"number"},
                    {label:"Total Earnings (₦)",key:"totalEarnings",type:"number"},
                    {label:"Referral Earnings (₦)",key:"referralEarnings",type:"number"},
                  ].map(({label,key,type})=>(
                    <div className="fg" key={key}>
                      <label>{label}</label>
                      <input type={type} value={editFields[key]??editUser[key]??""} onChange={e=>setEditFields(f=>({...f,[key]:type==="number"?Number(e.target.value):e.target.value}))}/>
                    </div>
                  ))}
                  <div className="fg">
                    <label>Account Status</label>
                    <select value={editFields.activated??editUser.activated} onChange={e=>setEditFields(f=>({...f,activated:e.target.value==="true",hasDeposited:e.target.value==="true"}))}>
                      <option value="true">Active</option>
                      <option value="false">Pending</option>
                    </select>
                  </div>
                  <div style={{display:"flex",gap:10}}>
                    <button className="btn btn-ghost" onClick={()=>setEditUser(null)}>Cancel</button>
                    <button className="btn btn-primary" style={{flex:1}} onClick={saveEditUser}>Save Changes</button>
                  </div>
                </div>
              ) : (
                <div className="card">
                  <div style={{fontWeight:700,color:C.navy,marginBottom:16}}>All Registered Users ({DB.users.length})</div>
                  <div className="tx-wrap">
                    <table className="tx">
                      <thead><tr><th>Name</th><th>Username</th><th>Email</th><th>Country</th><th>Balance</th><th>Status</th><th>Actions</th></tr></thead>
                      <tbody>
                        {DB.users.map(u=>(
                          <tr key={u.id}>
                            <td style={{fontWeight:600}}>{u.fullName}</td>
                            <td style={{color:C.slate}}>@{u.username}</td>
                            <td style={{color:C.slate,fontSize:12}}>{u.email}</td>
                            <td>{u.country}</td>
                            <td style={{fontWeight:700,color:C.green}}>₦{(u.balance||0).toLocaleString()}</td>
                            <td><span className={`badge ${u.activated?"badge-green":"badge-red"}`}>{u.activated?"Active":"Pending"}</span></td>
                            <td>
                              <button className="btn btn-primary btn-sm" onClick={()=>{setEditUser(u);setEditFields({});}}>Edit</button>
                            </td>
                          </tr>
                        ))}
                      </tbody>
                    </table>
                  </div>
                </div>
              )}
            </div>
          )}

          {/* PAYMENTS */}
          {adminTab==="payments"&&(
            <div className="card">
              <div style={{fontWeight:700,color:C.navy,marginBottom:16}}>Payment Proofs ({DB.payments.length})</div>
              {DB.payments.length===0&&<p style={{color:C.slate,textAlign:"center",padding:32}}>No payments submitted yet.</p>}
              <div className="tx-wrap">
                <table className="tx">
                  <thead><tr><th>User</th><th>Method</th><th>Amount</th><th>Date</th><th>Status</th><th>Action</th></tr></thead>
                  <tbody>
                    {DB.payments.map((p,i)=>(
                      <tr key={i}>
                        <td style={{fontWeight:600}}>{p.username}</td>
                        <td>{p.method}</td>
                        <td style={{fontWeight:700}}>{p.amount}</td>
                        <td style={{color:C.slate}}>{p.date}</td>
                        <td><span className={`badge ${p.status==="Approved"?"badge-green":"badge-gold"}`}>{p.status}</span></td>
                        <td>
                          {p.status==="Pending"
                            ?<button className="btn btn-success btn-sm" onClick={()=>approvePayment(i)}>✅ Approve</button>
                            :<span style={{color:C.green,fontWeight:700,fontSize:13}}>Done</span>
                          }
                        </td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </div>
          )}

          {/* WITHDRAWALS */}
          {adminTab==="withdrawals"&&(
            <div className="card">
              <div style={{fontWeight:700,color:C.navy,marginBottom:16}}>Withdrawal Requests ({DB.withdrawals.length})</div>
              {DB.withdrawals.length===0&&<p style={{color:C.slate,textAlign:"center",padding:32}}>No withdrawal requests yet.</p>}
              <div className="tx-wrap">
                <table className="tx">
                  <thead><tr><th>User</th><th>Amount</th><th>Method</th><th>Type</th><th>Date</th><th>Status</th><th>Action</th></tr></thead>
                  <tbody>
                    {DB.withdrawals.map((w,i)=>(
                      <tr key={i}>
                        <td style={{fontWeight:600}}>{w.username}</td>
                        <td style={{color:C.green,fontWeight:700}}>₦{Number(w.amount).toLocaleString()}</td>
                        <td>{w.method}</td>
                        <td><span className="badge badge-blue">{w.type}</span></td>
                        <td style={{color:C.slate}}>{w.date}</td>
                        <td><span className={`badge ${w.status==="Completed"?"badge-green":"badge-gold"}`}>{w.status}</span></td>
                        <td>
                          {w.status==="Pending"
                            ?<button className="btn btn-success btn-sm" onClick={()=>approveWithdrawal(i)}>✅ Pay</button>
                            :<span style={{color:C.green,fontWeight:700,fontSize:13}}>Paid</span>
                          }
                        </td>
                      </tr>
                    ))}
                  </tbody>
                </table>
              </div>
            </div>
          )}

          {/* SETTINGS */}
          {adminTab==="settings"&&(
            <div style={{maxWidth:480}}>
              <div className="card">
                <h3 style={{fontWeight:700,color:C.navy,marginBottom:20}}>Platform Settings</h3>
                {[["Daily ROI (%)","10"],["Min Withdrawal (₦)","5,000"],["Referral Bonus (₦)","3,000"],["Welcome Bonus (₦)","10,000"],["Free Bonus Withdrawal (₦)","500"],["WhatsApp Support","+1 (667) 526-9166"]].map(([k,v])=>(
                  <div className="fg" key={k}>
                    <label>{k}</label>
                    <input defaultValue={v}/>
                  </div>
                ))}
                <button className="btn btn-primary btn-full" onClick={()=>showToast("Settings saved!")}>Save Settings</button>
              </div>
              <div className="card" style={{marginTop:20}}>
                <h3 style={{fontWeight:700,color:C.navy,marginBottom:16}}>Send Notification to All Users</h3>
                <div className="fg"><label>Notification Message</label><textarea rows={4} placeholder="Type your announcement here..."/></div>
                <button className="btn btn-success btn-full" onClick={()=>showToast("Notification sent to all users!")}>📢 Send Notification</button>
              </div>
            </div>
          )}
        </main>

        {/* ADMIN BOTTOM NAV mobile */}
        <nav className="bottom-nav">
          {ADMIN_TABS.map(t=>(
            <button key={t.key} className={`bnav-item${adminTab===t.key?" active":""}`} onClick={()=>setAdminTab(t.key)}>
              <span className="bnav-icon">{t.icon}</span>{t.label}
            </button>
          ))}
        </nav>
      </div>
    );
  }

  /* ─── RENDER ──────────────────────────────────────────────── */
  return(
    <>
      <style>{GLOBAL_CSS}</style>
      {toast&&<div className="toast">✅ {toast}</div>}
      <Modals/>
      {showCongrats&&<CongratsPopup/>}
      {page==="landing"    &&<Landing/>}
      {page==="register"   &&<Register/>}
      {page==="login"      &&<Login/>}
      {page==="activation" &&<Activation/>}
      {page==="dashboard"  &&user&&<Dashboard/>}
      {page==="admin"      &&<AdminPanel/>}
    </>
  );
}
