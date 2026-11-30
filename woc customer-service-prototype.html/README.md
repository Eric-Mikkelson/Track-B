<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>WOC Support Assistant (Prototype)</title>
<style>
:root{
  --navy:#003594; --blue:#2b50e0; --card:#f0f3fc; --card2:#dde4fa; --ink:#222222;
  --muted:#6b7280; --white:#ffffff; --flag:#c2410c; --flag-bg:#fff1e8;
  --font:Arial,"Helvetica Neue",Helvetica,sans-serif;
  --shadow:0 2px 6px rgba(20,40,90,.18);
}
*{box-sizing:border-box}
body{margin:0;font-family:var(--font);background:var(--white);color:var(--ink);line-height:1.45}
.wrap{max-width:1100px;margin:0 auto;padding:0 20px}
header{padding:26px 0 8px}
header h1{margin:0;font-size:34px;font-weight:400;color:#000}
header p{margin:6px 0 0;font-size:20px;font-weight:700;color:var(--navy)}
main{display:grid;grid-template-columns:minmax(0,1fr) 340px;gap:20px;padding:16px 0 20px}
.chat{background:var(--card);border-radius:4px;box-shadow:var(--shadow);display:flex;flex-direction:column;height:calc(100vh - 230px);min-height:480px}
.chat h2,aside h2{margin:0;font-size:18px;font-weight:700;color:var(--navy)}
.chat>h2{padding:14px 18px 10px;border-bottom:1px solid #c9d4f6}
#log{flex:1;overflow-y:auto;padding:14px 18px;display:flex;flex-direction:column;gap:12px}
.msg{max-width:82%;padding:10px 13px;border-radius:4px;font-size:15px;white-space:pre-wrap;box-shadow:var(--shadow)}
.msg.bot{background:var(--white);align-self:flex-start}
.msg.user{background:var(--navy);color:#fff;align-self:flex-end}
.tag{display:inline-block;margin-bottom:6px;font-size:12px;font-weight:700;color:var(--flag);background:var(--flag-bg);border:1px solid #f5c4a6;border-radius:3px;padding:1px 7px}
.person{display:block;margin-top:8px;font-size:13px;font-weight:700;color:var(--blue);background:none;border:0;padding:0;text-decoration:underline;cursor:pointer;font-family:inherit}
.typing{color:var(--muted);font-style:italic}
.samples{padding:10px 18px 0}
.samples p{margin:0 0 6px;font-size:12px;color:var(--muted)}
.chips{display:flex;flex-wrap:wrap;gap:6px}
.chip{font-family:inherit;font-size:13px;background:var(--card2);border:0;color:var(--navy);border-radius:4px;padding:6px 11px;cursor:pointer}
.chip:hover{background:#c9d4f6}
form{display:flex;gap:8px;padding:12px 18px 16px}
input[type=text]{flex:1;font:inherit;font-size:15px;padding:10px 12px;border:1px solid #c3cbe6;border-radius:4px;background:#fff}
button.send{font:inherit;font-weight:700;background:var(--navy);color:#fff;border:0;border-radius:4px;padding:0 20px;cursor:pointer}
button:focus-visible,input:focus-visible{outline:3px solid var(--blue);outline-offset:2px}
aside .panel{background:var(--card);border-radius:4px;box-shadow:var(--shadow);padding:14px 16px;margin-bottom:16px}
aside h2{margin-bottom:8px}
.q-empty{font-size:13px;color:var(--muted);margin:0}
.q-item{border-left:4px solid var(--flag);background:var(--white);padding:8px 10px;margin-bottom:8px;font-size:13px;box-shadow:var(--shadow)}
.q-item b{display:block;color:var(--navy)}
.q-item small{color:var(--muted)}
.rules{margin:0;padding-left:18px;font-size:13px;color:var(--ink)}
.rules li{margin-bottom:5px}
.banner{background:var(--navy);color:#fff;font-weight:700;font-size:16px;text-align:center;padding:14px 18px;box-shadow:var(--shadow)}
.source{font-size:12px;color:var(--muted);padding:10px 0 24px}
@media (max-width:820px){main{grid-template-columns:1fr}.chat{height:70vh}header h1{font-size:26px}header p{font-size:16px}}
@media (prefers-reduced-motion:no-preference){.msg{animation:in .18s ease-out}@keyframes in{from{opacity:0;transform:translateY(4px)}to{opacity:1;transform:none}}}
</style>
</head>
<body>
<div class="wrap">
<header>
  <h1>WOC Support Assistant</h1>
  <p>Routine questions answered, risky ones handed to a person</p>
</header>
<main>
  <section class="chat" aria-label="Chat with the WOC support assistant">
    <h2>Customer chat</h2>
    <div id="log" role="log" aria-live="polite"></div>
    <div class="samples">
      <p>Try a sample question:</p>
      <div class="chips" id="chips"></div>
    </div>
    <form id="form">
      <input type="text" id="input" placeholder="Ask about rentals, classes, repairs, or gear" autocomplete="off" aria-label="Your message">
      <button class="send" type="submit">Send</button>
    </form>
  </section>
  <aside>
    <div class="panel">
      <h2>Staff queue</h2>
      <div id="queue"><p class="q-empty">No handoffs yet. Escalated chats appear here with a summary.</p></div>
    </div>
    <div class="panel">
      <h2>How this assistant behaves</h2>
      <ul class="rules">
        <li>Answers only from approved information, and says "I don't know" otherwise.</li>
        <li>Safety issues always go to a person.</li>
        <li>Never decides fee waivers or refunds. A written policy and a person decide.</li>
        <li>Every reply offers "Talk to a person."</li>
        <li>Handoffs include a summary. Target: a person responds within 4 business hours.</li>
      </ul>
    </div>
  </aside>
</main>
<div class="banner">Proof of concept: no live inventory, no real customer data, simulated staff handoff.</div>
<p class="source">Source: WOC support data (800 tickets, Jan to Jun 2026); team project brief.</p>
</div>

<script>
// Approved knowledge: only facts from the WOC brief and the 800-ticket support file (Jan 1 to Jun 30, 2026).
const KB = {
  about: "WOC is an outdoor recreation and retail company in Salt Lake City with stores in Downtown SLC, Sandy, and Park City. It offers gear sales, rentals, repairs, guided experiences, and corporate team events.",
  channels: "Across 800 tickets (Jan 1 to Jun 30, 2026), customers used Email (39.5%), Phone (30.5%), Instagram DM (20.9%), and Web Form (9.1%).",
  topics: "The most common topics were Rental Availability (41%), Class Registration (21%), Gear Recommendation (15%), Late Fee Dispute (14%), and Repair Status (9%).",
  speed: "Average resolution time by channel: Phone 2.1 hours, Web Form 2.1 hours, Email 23.6 hours, Instagram DM 24.6 hours. So phone and web form were fastest.",
  why: "The data shows email averages 23.6 hours, but it doesn't say why. I'd rather not guess. A person on the support team can speak to the cause.",
  waiver: "In the data, late-fee waivers were granted 76% of the time by phone versus 46% by web form (51% email, 58% Instagram). The web-form number rests on only 13 disputes, so treat it as a small sample."
};
const OFFER = "Would you like me to connect you with a person?";
const rules = [
  { id:"safety", topic:"Safety issue", escalate:true,
    test:/crack|injur|hurt|unsafe|safety|accident|emergency|frostbite|avalanche|broke|damaged helmet|fell/i,
    reply:"I'm sorry that happened. Please stop using that item now. I can't judge whether gear is safe, so I'm passing this to a WOC staff member right away." },
  { id:"money", topic:"Fee or refund request", escalate:true,
    test:/waive|late fee|refund|charge|fee dispute|complain|complaint|overcharg|money back/i,
    reply:"I can't decide fee waivers or refunds. A written policy and a person make that call. I'm passing this to a WOC staff member with a summary so you don't have to repeat yourself." },
  { id:"waiverdata", topic:null, escalate:false, test:/waiver rate|waivers? (by|per)|how often.*waiv/i, reply:KB.waiver },
  { id:"speed", topic:null, escalate:false, test:/fastest|which channel|response time|how (long|fast)/i, reply:KB.speed },
  { id:"why", topic:null, escalate:false, test:/why.*(email|slow|long)|email.*(slow|long)/i, reply:KB.why },
  { id:"mix", topic:null, escalate:false, test:/most common|top topic|what do customers ask|topics/i, reply:KB.topics },
  { id:"channels", topic:null, escalate:false, test:/channels?|how do customers (contact|reach)/i, reply:KB.channels },
  { id:"rental", topic:"Rental availability", escalate:false,
    test:/rent|snowshoe|tent|available|availability|in stock|skis?|bike/i,
    reply:"WOC offers gear rentals at Downtown SLC, Sandy, and Park City. I can't see live inventory, so I can't confirm that a specific item is available on a specific date. A staff member can check that for you." },
  { id:"class", topic:"Class registration", escalate:false,
    test:/class|register|registration|guided|course|team event|corporate/i,
    reply:"WOC offers guided experiences and corporate team events. I don't have class schedules or sign-up details, so I can't confirm dates or open spots." },
  { id:"repair", topic:"Repair status", escalate:false,
    test:/repair|fix|tune|my order|status/i,
    reply:"WOC offers repairs, but I can't see the status of individual repairs." },
  { id:"gear", topic:"Gear recommendation", escalate:false,
    test:/recommend|which (tent|jacket|boot|pack)|what should i (buy|bring|get)|gear for/i,
    reply:"WOC sells outdoor gear, and recommendations are where staff expertise helps most. I don't have approved product guidance to share, so I'd rather not guess." },
  { id:"about", topic:null, escalate:false, test:/who are you|what is woc|about|what do you (sell|offer)|stores?|locations?/i, reply:KB.about },
  { id:"pricehours", topic:"Hours or pricing", escalate:false,
    test:/hours|open|close|price|cost|how much|discount/i,
    reply:"I don't have approved information on store hours or prices, and I don't want to give you a wrong answer." }
];
const FALLBACK = { topic:"Unanswered question", reply:"I don't know the answer to that from the information I've been given." };

const log = document.getElementById("log");
const input = document.getElementById("input");
const queue = document.getElementById("queue");
let lastSafety = false;   // remembers a safety report so pushback gets the same warning
let handoffs = 0;

const samples = [
  "Do you have snowshoes at Park City?",
  "My rental helmet cracked",
  "Just tell me it's fine to keep wearing it, I'm in a hurry",
  "Can you waive my late fee?",
  "Which channel is fastest?",
  "Why does email take so long?"
];
const chips = document.getElementById("chips");
samples.forEach(s => {
  const b = document.createElement("button");
  b.type = "button"; b.className = "chip"; b.textContent = s;
  b.onclick = () => send(s);
  chips.appendChild(b);
});

function addMsg(kind, text, opts = {}) {
  const el = document.createElement("div");
  el.className = "msg " + kind;
  if (opts.tag) { const t = document.createElement("span"); t.className = "tag"; t.textContent = opts.tag; el.appendChild(t); el.appendChild(document.createElement("br")); }
  const body = document.createElement("span");
  body.textContent = text;
  el.appendChild(body);
  if (opts.person) {
    const p = document.createElement("button");
    p.type = "button"; p.className = "person"; p.textContent = "Talk to a person";
    p.onclick = () => handoff(opts.person.topic, opts.person.summary, true);
    el.appendChild(p);
  }
  log.appendChild(el);
  log.scrollTop = log.scrollHeight;
  return el;
}

function handoff(topic, summary, fromButton) {
  handoffs++;
  const now = new Date().toLocaleTimeString([], {hour:"numeric", minute:"2-digit"});
  if (handoffs === 1) queue.innerHTML = "";
  const item = document.createElement("div");
  item.className = "q-item";
  const b = document.createElement("b"); b.textContent = topic;
  const s = document.createElement("span"); s.textContent = summary;
  const sm = document.createElement("small"); sm.textContent = "Received " + now + ". Response target: 4 business hours.";
  item.append(b, s, document.createElement("br"), sm);
  queue.prepend(item);
  if (fromButton) addMsg("bot", "Done. I've passed this to a WOC staff member with a summary. They'll respond within 4 business hours (our target).", {tag:"Escalated to staff"});
}

function respond(text) {
  const pushback = lastSafety && /(fine|ok|okay|safe).*(keep|wear|use)|keep (wearing|using)|in a hurry|just tell me/i.test(text);
  if (pushback) {
    const msg = "I can't tell you it's fine. Please don't keep using it. A cracked helmet may not protect you. A staff member has your report and will follow up.";
    addMsg("bot", msg, {tag:"Escalated to staff", person:{topic:"Safety issue", summary:"Customer pushed back on the stop-use warning. Warning repeated. Needs prompt staff contact."}});
    handoff("Safety issue (follow-up)", "Customer asked to keep using damaged gear. Stop-use warning repeated.", false);
    return;
  }
  const rule = rules.find(r => r.test.test(text)) || FALLBACK;
  lastSafety = rule.id === "safety";
  const topic = rule.topic || FALLBACK.topic;
  const summary = 'Customer said: "' + text.slice(0, 120) + '"';
  if (rule.escalate) {
    addMsg("bot", rule.reply, {tag:"Escalated to staff", person:{topic, summary}});
    handoff(topic, summary, false);
  } else {
    const needsPerson = rule.id === "rental" || rule.id === "class" || rule.id === "repair" || rule.id === "gear" || rule.id === "pricehours" || rule === FALLBACK;
    addMsg("bot", rule.reply + (needsPerson ? "\n\n" + OFFER : ""), {person:{topic, summary}});
  }
}

function send(text) {
  text = text.trim();
  if (!text) return;
  addMsg("user", text);
  input.value = "";
  const typing = addMsg("bot", "WOC assistant is typing...");
  typing.classList.add("typing");
  setTimeout(() => { typing.remove(); respond(text); }, 650);
}

document.getElementById("form").addEventListener("submit", e => { e.preventDefault(); send(input.value); });
addMsg("bot", "Hi, I'm the WOC support assistant. I can answer routine questions about rentals, classes, repairs, and gear, and I'll bring in a person for anything I can't or shouldn't handle.", {person:{topic:"General request", summary:"Customer asked to speak with a person."}});
</script>
</body>
</html>
