# Home Scene Control — Garmin + FIBARO Home Center 2

**Installation guide / Instalační návod**

- [English instructions](#english)
- [Český návod](#česky)
- [Worker JavaScript](#a--workerjs)
- [D1 SQL](#b--schemasql)
- [HC2 Lua](#c--garminbridgelua)

A self-hosted relay for the Home Scene Control Connect IQ app. Each household sets up its **own** Cloudflare Worker and database. No shared or developer-operated relay is required. The watch sends HTTPS requests via its connected smartphone; the HC2 retrieves commands using outbound HTTPS.

**Compatibility:** FIBARO HC2 with Lua scenes and HTTPS access, a compatible Garmin watch (tested on fēnix 6 Sapphire; see the app's Compatible Devices list), and a paired smartphone with Garmin Connect and Internet access. HC3 and Home Center Lite are not covered by this guide.

## English

### 1. Create your own HTTPS relay

Everything can be set up in a web browser. No SDK, GitHub account or programming tools are required for an app user.

1. Sign up or log in at [Cloudflare](https://dash.cloudflare.com/). You may start on the Free plan; check its current quotas before use.
2. Open **Workers & Pages → Create application → Start with Hello World!**. Choose a name, for example `home-scene-control`, and select **Deploy**.
3. Open the Worker, choose **Edit code**, replace the entire contents of `worker.js` with the JavaScript in **Appendix A** below, then select **Deploy** again.
4. Save the HTTPS address of your deployed Worker, for example `https://home-scene-control.YOUR-SUBDOMAIN.workers.dev`. Do not add `/command` or `/health`.
5. Visit that address in your browser. The test page includes the **Generate random keys / Vygenerovat náhodné klíče** button. Generate two different keys and save them in your password manager. Each key contains 64 lowercase hexadecimal characters.
   - `WATCH_TOKEN`: used by the watch app and browser test.
   - `HC2_TOKEN`: used by the local HC2 bridge only.
   Neither key is uploaded by the key generator; the keys are generated locally in the browser.

### 2. Create and connect the database

1. In Cloudflare, locate **D1 SQL Database** and select **Create database**. Name it `home-scene-control-db`.
2. Open the database **Console**. Execute the two SQL statements in **Appendix B**, one at a time.
3. Return to your Worker. Open **Bindings** (or Settings → Bindings), choose **Add binding → D1 database**.
4. Enter the variable name exactly as `DB`, select your database and save/deploy.
5. In **Settings → Variables and Secrets**, add both secrets in the **Production** environment. Choose type **Secret** (or tick the Secret checkbox) and use the exact names `WATCH_TOKEN` and `HC2_TOKEN`. Paste your respective key values and deploy the changes.

| Setting | Name | Value |
|---|---|---|
| D1 binding | DB | Your newly created database |
| Secret | WATCH_TOKEN | Your first generated key |
| Secret | HC2_TOKEN | Your second generated key |

The two keys must be different. Never use your FIBARO password as a key. Visiting `https://YOUR-WORKER.workers.dev/health` should return a small JSON service response. This confirms Worker availability only, not the database or HC2 connection.

### 3. Set up your FIBARO HC2

1. Connect your computer/phone to the HC2's local network and sign in to the HC2 administration interface.
2. Go to **Scenes → Add scene → Lua scene**. Name the new scene `Garmin Bridge`.
3. Paste the entire Lua script from **Appendix C** into the scene editor.
4. Replace `https://YOUR-WORKER.workers.dev` with your own Worker URL and replace `YOUR_HC2_TOKEN` with your HC2 key. Keep the quotes around both values.
5. Leave the local `ALLOWED` table empty for the first test.
6. In the scene's basic settings, set maximum running instances to **1**, enable the scene and ensure it starts automatically when HC2 starts. Save and run it manually once. Verify the debug output shows `Home Scene Control: cekam na prikaz.` (waiting for commands).
7. Keep this bridge scene running. Check that the HC2's clock and Internet connection are correct. Do not disable TLS certificate validation.

The bridge makes outbound HTTPS requests. Do not expose the HC2's HTTP/admin interface to the Internet, forward ports or put credentials in the Worker source.

### 4. Test without a Garmin watch

1. On your smartphone, turn off Wi-Fi and use mobile data.
2. Open your own Worker's base URL.
3. Enter your `WATCH_TOKEN` in the test page and select **Send test / Odeslat test**.
4. The response should progress from `pending` to `test_ok`. In HC2's debug log, the bridge should also report TEST OK.

Test command ID `0` does not operate any household device. Do not proceed to real scenes until this test works.

### 5. Install and configure Home Scene Control

1. Download **Home Scene Control** from the Garmin Connect IQ Store on your phone. Select your compatible watch and sync it.
2. In Connect IQ Store, open your device's installed apps, choose Home Scene Control and select **Settings**.
3. Enter the following:

| App setting | Value |
|---|---|
| HTTPS relay URL | Your own Worker base HTTPS URL |
| Watch token (64 hex chars) | WATCH_TOKEN, not HC2_TOKEN |
| Scene 1 name | Test |
| Scene 1 ID | 0 |
| Scene 2–10 IDs | -1 (hidden) |

4. Save, sync, and launch the app from the watch's START/activity-app menu.
5. Select Test using UP/DOWN. Press START to select and START once more to confirm. The watch should report **Test OK**.

### 6. Add your own existing HC2 scenes

You do not need to convert block scenes to Lua. Start with a harmless manually runnable scene such as switching a light on.

1. In the HC2 Scenes list, open the desired scene and find its numeric **ID** in the basic settings. Confirm it behaves as expected when started manually.
2. Open the Garmin Bridge's Lua code. Edit its `ALLOWED` table. Example only:

```lua
local ALLOWED = {
    [42] = true,  -- your first allowed scene
    [57] = true   -- your second allowed scene
}
```

Replace the example IDs with your actual IDs. Do not add the bridge's own ID. Save, stop and restart the bridge.

3. In the Garmin app settings, fill in scene names and matching IDs. The displayed names can be different from the HC2 names. Up to 10 entries are supported, including the optional Test entry; ID `-1` hides an entry. Use short names (maximum 28 characters).
4. Save and sync, then select and confirm a scene from the watch while you can physically verify the result.

**Important:** "Sent to HC2" means the bridge dispatched the scene without a Lua exception. It is not confirmation that a physical device moved or that a scene completed successfully. If the result is unknown, check the device's actual state before repeating an action. Do not use this app as the only means of controlling safety-critical equipment; keep all local protection, access controls and interlocks.

### Troubleshooting

| Symptom | Check |
|---|---|
| Set up connection | Own HTTPS base URL and 64-character WATCH_TOKEN in Garmin settings, then sync. |
| Unauthorized / HTTP 401 | Match each key with the corresponding Cloudflare Secret; no spaces or extra quotes in settings. |
| HTTP 503 / not_configured | Verify DB binding, both different secrets, SQL initialization and deployment. |
| Result unknown / expired | Check that the bridge is running, HC2 clock is correct, HTTPS works and the phone is online. Verify the physical state before repeating. |
| Not allowed | Add the scene's actual ID to the local ALLOWED table and restart the bridge. |
| Relay busy | Wait for the previous command to finish; do not repeatedly submit commands. |
| Test works but scene has no effect | Check that it runs manually in HC2, is enabled, and is not blocked by conditions/instance limits. |

### Operating notes

- The relay is intended for one household, with one active command at a time. Commands expire after 20 seconds; no automatic command replay.
- HC2 polls about every 2 seconds (roughly 43,200 HTTP requests per day if continuously running). Cloudflare Free currently allows 100,000 Worker requests per day per account; D1 has separate limits. Other account traffic counts too. Check [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/) and [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/) before deployment. Free-tier limits and pricing may change.
- Your Worker temporarily stores the latest command ID, scene ID, state and expiry in your D1 database. The relay has no need for your HC2 username/password, LAN address or device list. Cloudflare and Garmin process data under their own services and policies. The app developer does not operate this personal relay.
- Keep keys private. A watch token provides authority to request your allowed scenes. Do not publish it in screenshots or repositories. Rotate it in Cloudflare and on all clients if lost or disclosed. Rotate HC2_TOKEN in both the Worker and bridge if disclosed. Use unique keys for every household.
- Tested with a fēnix 6 Sapphire and an HC2. The public setup should first be tested on a fresh Cloudflare account/environment before being offered widely. No guarantee of compatibility with every firmware version.

## Česky

### 1. Vytvoření vlastního Cloudflare Workeru

Uživatel aplikace nepotřebuje SDK, GitHub ani instalovat vývojářské nástroje; pracuje v prohlížeči.

1. Založte účet nebo se přihlaste na [Cloudflare](https://dash.cloudflare.com/). Pro začátek lze použít Free tarif; zkontrolujte aktuální limity.
2. Otevřete **Workers & Pages → Create application → Start with Hello World!**, zvolte např. název `home-scene-control` a klikněte na **Deploy**.
3. Otevřete Worker, vyberte **Edit code**. Nahraďte celý obsah `worker.js` kódem z **přílohy A** a opět klikněte na **Deploy**.
4. Zkopírujte si vlastní HTTPS adresu Workeru, např. `https://home-scene-control.VASE-SUBDOMENA.workers.dev`. Nepřidávejte cestu `/command` ani `/health`.
5. Otevřete tuto adresu a na testovací stránce klikněte na **Vygenerovat náhodné klíče**. Uložte si dva odlišné klíče o délce 64 znaků (malé hexadecimální znaky). `WATCH_TOKEN` je klíč hodinek, `HC2_TOKEN` je klíč Lua scény. Generátor je vytváří místně v prohlížeči.

### 2. Databáze a přístupové klíče

1. V Cloudflare otevřete **D1 SQL Database → Create database**, pojmenujte databázi `home-scene-control-db`.
2. Otevřete **Console** a postupně spusťte oba SQL příkazy z **přílohy B**.
3. Vraťte se do Workeru, otevřete **Bindings** (případně Settings → Bindings), klikněte na **Add binding → D1 database**.
4. Zadejte název proměnné přesně `DB`, vyberte vytvořenou databázi a uložte/nasaďte.
5. Ve **Settings → Variables and Secrets** přidejte do prostředí **Production** dva klíče typu **Secret** (nebo zaškrtněte Secret). Názvy musí být `WATCH_TOKEN` a `HC2_TOKEN`, hodnoty odpovídají právě vygenerovaným klíčům. Potvrďte nasazení.
6. Na vlastní adrese s cestou `/health` ověřte dostupnost Workeru. Databázi ani Fibaro tento krok ještě neověřuje.

### 3. Instalace komunikační scény do HC2

1. Připojte se k domácí síti a otevřete webové rozhraní HC2.
2. V menu **Scény → Přidat scénu** založte novou Lua scénu, např. **Garmin Bridge**.
3. Vložte kompletní kód z **přílohy C**. Upravte hodnotu `BASE` na vlastní HTTPS adresu Workeru a `TOKEN` na svůj HC2_TOKEN. Uvozovky ponechte.
4. Tabulku `ALLOWED` zatím nechte prázdnou.
5. Ve vlastnostech nové scény nastavte **max. spuštěných instancí 1**, povolte scénu a její spuštění po startu HC2. Uložte a jednou ručně spusťte.
6. V debug výpisu očekávejte `Home Scene Control: cekam na prikaz.` Scénu nechte běžet.

HC2 musí mít internet a správný čas. Nevypínejte ověřování HTTPS certifikátu a neotvírejte porty do domácí sítě.

### 4. Test z telefonu

1. Vypněte v telefonu Wi-Fi, zapněte mobilní data a otevřete vlastní adresu Workeru v prohlížeči.
2. Zadejte WATCH_TOKEN a klikněte na **Odeslat test**.
3. Vyčkejte na stav `test_ok`. V debug výpisu HC2 má být TEST OK.

Testovací ID 0 nic doma neovládá.

### 5. Nastavení aplikace Garmin

1. Nainstalujte Home Scene Control z Connect IQ Store a synchronizujte hodinky.
2. V aplikaci Connect IQ Store v telefonu otevřete nainstalované aplikace svého zařízení → Home Scene Control → Nastavení.
3. Vyplňte:

| Nastavení | Hodnota |
|---|---|
| HTTPS adresa služby | URL vašeho Workeru (bez cesty) |
| Klíč hodinek (64 znaků) | WATCH_TOKEN (ne HC2_TOKEN) |
| Název scény 1 | Test |
| ID scény 1 | 0 |
| ID scén 2–10 | -1 (skryté) |

4. Uložte nastavení, synchronizujte a spusťte aplikaci na hodinkách tlačítkem START.
5. Pomocí UP/DOWN vyberte Test. Stiskněte START pro výběr a znovu START pro potvrzení. Správný výsledek je **Test OK**.

### 6. Přidání vlastních scén

Není nutné předělávat blokové scény do Lua. Vyzkoušejte nejprve neškodnou scénu, například světlo.

1. Ve Fibaru v záložce Základní u požadované scény zjistěte její číselné ID a ověřte, že se při ručním spuštění chová správně.
2. V Lua kódu Garmin Bridge upravte pouze tabulku povolených scén, např.:

```lua
local ALLOWED = {
    [42] = true,  -- první povolená scéna
    [57] = true   -- druhá povolená scéna
}
```

Čísla jsou příklad; nahraďte vlastními ID. Nevkládejte ID samotného bridge. Uložte, zastavte a znovu spusťte Garmin Bridge.

3. V nastavení aplikace Garmin zadejte stejná ID a vlastní krátké názvy (nemusí být stejné jako ve Fibaru, max. 28 znaků). Nastavit lze až 10 položek včetně případného testu. ID -1 položku skryje.
4. Uložte, synchronizujte a opatrně vyzkoušejte vybranou scénu z hodinek.

**Předáno HC2** neznamená potvrzenou fyzickou změnu stavu zařízení. Při neznámém výsledku ověřte skutečný stav a příkaz neopakujte automaticky. Zachovejte místní bezpečnostní podmínky, blokace a ochrany. Nepoužívejte toto řešení jako jediný způsob ovládání bezpečnostně kritických zařízení.

### Řešení problémů

| Problém | Kontrola |
|---|---|
| Nastav připojení | Vlastní HTTPS URL a WATCH_TOKEN v nastavení Garminu; synchronizace. |
| Neplatný klíč / HTTP 401 | Správné odlišné klíče v Cloudflare, Fibaru a hodinkách. |
| HTTP 503 / not_configured | DB binding, oba Secrets, vytvořená tabulka a nasazená konfigurace. |
| Vypršel čas / neznámý výsledek | Běžící bridge, čas HC2, funkční HTTPS, internet v telefonu. Před opakováním ověřte stav. |
| Nepovolená scéna | ID v tabulce ALLOWED, po změně restart bridge. |
| Jiný příkaz běží | Počkejte na zpracování prvního příkazu. |
| Test OK, ale skutečná scéna nic nedělá | Ruční spuštění v HC2, povolení scény, její podmínky a limit instancí. |

### Provoz a soukromí

- Relay je určen pro jednu domácnost, najednou zpracovává jediný příkaz. Platnost příkazu je 20 sekund; není automatické opakování příkazů.
- HC2 požaduje data přibližně každé 2 sekundy, tedy při nepřetržitém běhu cca 43 200 HTTP požadavků denně. Free plán má aktuálně limit 100 000 požadavků na Workers denně na účet a další limity D1; zkontrolujte [ceník Workers](https://developers.cloudflare.com/workers/platform/pricing/) a [ceník D1](https://developers.cloudflare.com/d1/platform/pricing/). Limity i ceny se mohou změnit.
- Ve vlastní databázi D1 se uchovává poslední příkaz: jeho ID, ID scény, stav a čas expirace. Služba nepotřebuje přihlašovací údaje k HC2, seznam zařízení ani jeho lokální IP adresu. Vlastní relay neprovozuje autor aplikace. Cloudflare a Garmin zpracovávají data v rámci svých služeb a podmínek.
- Klíče nikdy nezveřejňujte ani neposílejte v obrázcích. Při ztrátě nebo prozrazení klíče hodinek změňte WATCH_TOKEN v Cloudflare a na všech klientech; při prozrazení HC2_TOKEN jej změňte v Cloudflare i Lua scéně.
- Ověřeno na Garmin fēnix 6 Sapphire a HC2; další modely Garmin podle seznamu kompatibility aplikace. HC3 a Home Center Lite nejsou tímto návodem pokryty. Funkčnost na každé verzi firmwaru není zaručena.

---

## A — worker.js

Copy the entire code block into the Worker editor. / Zkopírujte celý blok do editoru Workeru.

```javascript
// Home Scene Control — single-household relay v0.1.
// Never configure equal tokens; no Fibaro passwords or IP addresses on the cloud.
const TTL = 20000;
const json = (body, status=200) => Response.json(body,{status,headers:{
  'Cache-Control':'no-store','X-Content-Type-Options':'nosniff'
}});
const err = (code,status) => json({error:code},status);
const hex = /^[a-f0-9]{64}$/;
function matches(header, token) {
  if(typeof token!=='string'||!hex.test(token)||typeof header!=='string') return false;
  const expected='Bearer '+token;
  if(header.length!==expected.length) return false;
  let diff=0;
  for(let i=0;i<expected.length;i++) diff|=header.charCodeAt(i)^expected.charCodeAt(i);
  return diff===0;
}
async function body(req) {
  if(Number(req.headers.get('content-length')||0)>1024) throw Error('body');
  const raw=await req.text();
  if(raw.length>1024) throw Error('body');
  const parsed=JSON.parse(raw);
  if(!parsed||typeof parsed!=='object'||Array.isArray(parsed)) throw Error('body');
  return parsed;
}
const TEST = `<!doctype html><html lang="cs"><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>Home Scene Control — test</title>
<style>body{font:16px system-ui;max-width:480px;margin:40px auto;padding:16px;background:#f5f7f9;color:#182230}h1{font-size:26px}input,button{box-sizing:border-box;font:inherit;width:100%;margin:7px 0;padding:12px;border:1px solid #adbac4;border-radius:8px}button{background:#176b52;color:white;border:0}pre{white-space:pre-wrap;overflow-wrap:anywhere;background:white;padding:12px;border-radius:8px}</style>
<h1>Home Scene Control</h1><p>Bezpečný test: pošle pouze testovací příkaz 0, který neovládá žádné zařízení.</p>
<label>WATCH_TOKEN <input id="token" type="password" autocomplete="off" placeholder="64 znaků"></label>
<button id="send">Odeslat test</button><pre id="result">Připraveno.</pre>
<hr><h2>Vytvoření klíčů</h2><p>Vygeneruj dva různé klíče a bezpečně si je ulož. Neukládají se na server.</p>
<button id="gen">Vygenerovat náhodné klíče</button><pre id="keys"></pre>
<script>
const el=id=>document.getElementById(id);
el('gen').onclick=()=>{const key=()=>Array.from(crypto.getRandomValues(new Uint8Array(32)),x=>x.toString(16).padStart(2,'0')).join('');el('keys').textContent='WATCH_TOKEN: '+key()+'\\nHC2_TOKEN: '+key()};
el('send').onclick=async()=>{const btn=el('send'), token=el('token').value.trim(),result=el('result');if(!/^[a-f0-9]{64}$/.test(token)){result.textContent='Neplatný formát klíče.';return}btn.disabled=true;const headers={'Authorization':'Bearer '+token,'Content-Type':'application/json'};try{const r=await fetch('/command',{method:'POST',headers,body:JSON.stringify({scene:0})});const d=await r.json();if(!r.ok)throw Error(d.error||r.status);result.textContent='Odesláno. Čekám na HC2…';for(let i=0;i<14;i++){await new Promise(r=>setTimeout(r,2000));const res=await fetch('/status?id='+encodeURIComponent(d.id),{headers});const s=await res.json();result.textContent=JSON.stringify(s,null,2);if(!res.ok||!['pending','claimed'].includes(s.state))break}}catch(e){result.textContent='Chyba: '+e.message+' — příkaz neopakuj, pokud není jasný výsledek.'}finally{btn.disabled=false}};
</script></html>`;
export default {
 async fetch(req,env) {
   const url=new URL(req.url), route=url.pathname, method=req.method;
   if(method==='GET'&&route==='/') return new Response(TEST,{headers:{
     'Content-Type':'text/html;charset=UTF-8','Cache-Control':'no-store',
     'Content-Security-Policy':"default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; connect-src 'self'; frame-ancestors 'none'; base-uri 'none'; form-action 'none'",
     'Referrer-Policy':'no-referrer','X-Content-Type-Options':'nosniff'
   }});
   if(method==='GET'&&route==='/health') return json({service:'home-scene-control',version:'0.1'});
   if(!env.DB||!hex.test(env.WATCH_TOKEN||'')||!hex.test(env.HC2_TOKEN||'')||env.WATCH_TOKEN===env.HC2_TOKEN)
     return err('not_configured',503);
   const watchRoute=(route==='/command'&&method==='POST')||(route==='/status'&&method==='GET');
   const hc2Route=(route==='/poll'&&method==='POST')||(route==='/ack'&&method==='POST');
   if(!watchRoute&&!hc2Route) return err('not_found',404);
   if(!matches(req.headers.get('authorization'),watchRoute?env.WATCH_TOKEN:env.HC2_TOKEN))return err('unauthorized',401);
   const now=Date.now(), db=env.DB;
   try {
     if(route==='/command') {
       let b;try{b=await body(req)}catch{return err('invalid_body',400)}
       const scene=b.scene;
       if(!Number.isInteger(scene)||scene<0||scene>999999) return err('invalid_scene',400);
       const id=crypto.randomUUID();
       const row=await db.prepare("UPDATE relay SET id=?,scene=?,state='pending',expires=? WHERE slot=1 AND (state NOT IN ('pending','claimed') OR expires<=?) RETURNING id").bind(id,scene,now+TTL,now).first();
       if(!row)return err('busy',409);
       return json({id,state:'pending',expires:now+TTL});
     }
     if(route==='/status') {
       const id=url.searchParams.get('id');
       if(!id||!/^[-a-f0-9]{36}$/.test(id))return err('invalid_id',400);
       const row=await db.prepare('SELECT id,state,expires FROM relay WHERE slot=1 AND id=?').bind(id).first();
       if(!row)return err('unknown_or_superseded',404);
       // A claimed command without ack may have executed; never represent it as a guaranteed failure.
       let state=row.state;
       if(row.expires<=now&&state==='pending')state='expired';
       if(row.expires<=now&&state==='claimed')state='unknown';
       return json({id,state});
     }
     if(route==='/poll') {
       // Atomic claim: at most one HTTP response can contain this command.
       const candidate=await db.prepare("SELECT id FROM relay WHERE slot=1 AND state='pending' AND expires>?").bind(now).first();
       if(!candidate)return json({command:null});
       const row=await db.prepare("UPDATE relay SET state='claimed' WHERE slot=1 AND id=? AND state='pending' AND expires>? RETURNING id,scene,expires").bind(candidate.id,Date.now()).first();
       return json({command:row||null});
     }
     if(route==='/ack') {
       let b;try{b=await body(req)}catch{return err('invalid_body',400)}
       if(typeof b.id!=='string'||!/^[-a-f0-9]{36}$/.test(b.id)||!['accepted','test_ok','rejected','error','expired'].includes(b.state))return err('invalid_ack',400);
       const row=await db.prepare("UPDATE relay SET state=? WHERE slot=1 AND id=? AND state='claimed' RETURNING id").bind(b.state,b.id).first();
       return row?json({ok:true}):err('stale_ack',409);
     }
   } catch { return err('service_unavailable',503); }
 }
};
```

## B — schema.sql

Execute both statements in the D1 database console. / Spusťte oba příkazy v konzoli D1.

```sql
CREATE TABLE IF NOT EXISTS relay (
 slot INTEGER PRIMARY KEY CHECK(slot=1),
 id TEXT NOT NULL DEFAULT '',
 scene INTEGER NOT NULL DEFAULT 0,
 state TEXT NOT NULL DEFAULT 'idle'
   CHECK(state IN ('idle','pending','claimed','accepted','test_ok','rejected','error','expired')),
 expires INTEGER NOT NULL DEFAULT 0
);
INSERT OR IGNORE INTO relay(slot) VALUES(1);
```

## C — GarminBridge.lua

Paste into the new HC2 Lua scene. Update BASE and TOKEN; start with an empty ALLOWED list. / Vložte do nové Lua scény, upravte BASE a TOKEN; začněte s prázdnou tabulkou ALLOWED.

```lua
--[[
%% autostart
%% properties
%% globals
--]]
-- Home Scene Control / HC2 v0.1
-- Fill in YOUR URL and the separate HC2_TOKEN. Never share this token.
-- First test only scenario 0. No existing scenes are enabled by default.
local BASE = "https://YOUR-WORKER.workers.dev"
local TOKEN = "YOUR_HC2_TOKEN"
local ALLOWED = {
  -- [42] = true,  -- Example only; replace with your actual allowed scene IDs.
}
local INTERVAL = 2000
local ERROR_INTERVAL = 10000
if fibaro:countScenes() > 1 then fibaro:abort() end
if not BASE:match("^https://") or BASE:find("YOUR%-WORKER") or #TOKEN ~= 64 or not TOKEN:match("^[a-f0-9]+$") then
  fibaro:debug("Dopln URL a HC2_TOKEN.")
  fibaro:abort()
end
BASE = BASE:gsub("/+$","")
local http = net.HTTPClient({timeout=4000})
local function post(path, payload, success, failure)
  http:request(BASE .. path, {
    options = {
      method="POST",
      checkCertificate=true,
      headers={["Authorization"]="Bearer "..TOKEN, ["Content-Type"]="application/json", ["Accept"]="application/json"},
      data=json.encode(payload)
    },
    success=function(r)
      if r.status~=200 then failure("HTTP "..tostring(r.status)); return end
      local ok,data=pcall(json.decode,r.data)
      if not ok or type(data)~="table" then failure("Neplatna odpoved"); return end
      success(data)
    end,
    error=function(e) failure(tostring(e)) end
  })
end
local poll
local function schedule(delay)
  setTimeout(poll,delay)
end
local function warn(e)
  fibaro:debug("Spojeni: "..tostring(e))
  schedule(ERROR_INTERVAL)
end
local function ack(id,state)
  post("/ack",{id=id,state=state},function() schedule(INTERVAL) end,warn)
end
local lastId = nil
poll = function()
  post("/poll",{poll=true},function(resp)
    local c=resp.command
    if type(c)~="table" then schedule(INTERVAL); return end
    if type(c.id)~="string" or type(c.scene)~="number" or type(c.expires)~="number" then
      warn("Neplatny prikaz");return
    end
    if c.id==lastId then ack(c.id,"rejected");return end
    lastId=c.id
    -- Fail closed on expired commands, even after a delayed network response.
    if (os.time()+1)*1000>=c.expires then ack(c.id,"expired");return end
    if c.scene==0 then
      fibaro:debug("TEST OK - bez ovladani zarizeni.")
      ack(c.id,"test_ok")
    elseif ALLOWED[c.scene]~=true then
      fibaro:debug("Odmitnuta nepovolena scena: "..tostring(c.scene))
      ack(c.id,"rejected")
    else
      -- This reports dispatch to Fibaro, NOT physical completion.
      local ok=pcall(function() fibaro:startScene(c.scene) end)
      fibaro:debug("Scene "..tostring(c.scene)..(ok and ": predana HC2" or ": chyba"))
      ack(c.id,ok and "accepted" or "error")
    end
  end,warn)
end
fibaro:debug("Home Scene Control: cekam na prikaz.")
poll()
```

## Further reading / Další dokumentace

- [Cloudflare D1: Getting started](https://developers.cloudflare.com/d1/get-started/)
- [Cloudflare Workers: Secrets](https://developers.cloudflare.com/workers/configuration/secrets/)
- [Cloudflare Workers: Pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [Cloudflare D1: Pricing](https://developers.cloudflare.com/d1/platform/pricing/)
- [Garmin Connect IQ: mobile settings](https://developer.garmin.com/connect-iq/user-experience-guidelines/designing-workflows-and-interactions/)

Home Scene Control is an independent project. It is not an official FIBARO or Garmin product.
