# Gds
gds
<!DOCTYPE html>
<html lang="ar" dir="rtl" translate="no" class="notranslate">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="google" content="notranslate">
<meta http-equiv="Content-Language" content="ar">
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
<title>Al Bairaq — Flights & Hotels</title>
<style>
:root{
  --red:#e11d48;--red-dark:#be123c;--blue:#1e3a8a;--blue-mid:#1d4ed8;
  --green:#16a34a;--gray:#94a3b8;--border:#1e293b;--surface:#0f172a;
  --surface2:#1e293b;--surface3:#273449;--white:#f8fafc;
  --yellow:#fbbf24;
  --radius:14px;--radius-sm:10px;
}
*{box-sizing:border-box;margin:0;padding:0;}
body{font-family:'Cairo',sans-serif;background:var(--surface);min-height:100vh;padding:28px 16px;direction:rtl;color:var(--white);}
.container{max-width:860px;margin:auto;background:var(--surface2);border-radius:24px;padding:36px 32px;box-shadow:0 24px 64px rgba(0,0,0,.5);border:1px solid var(--border);}
.header{text-align:center;margin-bottom:32px;}
.header-title{font-size:21px;font-weight:800;color:var(--red);}
.section-label{font-weight:700;font-size:12px;color:var(--gray);text-transform:uppercase;letter-spacing:.8px;margin-top:22px;margin-bottom:6px;display:flex;align-items:center;gap:5px;}
input,select,textarea{width:100%;padding:11px 14px;border-radius:var(--radius-sm);border:1.5px solid var(--border);font-family:'Cairo';font-size:14px;background:var(--surface3);color:var(--white);transition:.2s;appearance:none;-webkit-appearance:none;}
textarea{direction:ltr;text-align:left;resize:vertical;min-height:140px;font-family:monospace;font-size:13px;}
input:focus,select:focus,textarea:focus{border-color:var(--blue-mid);outline:none;background:#1a2840;box-shadow:0 0 0 3px rgba(29,78,216,.15);}
input::placeholder,textarea::placeholder{color:#4b5563;}
select option{background:var(--surface2);color:var(--white);}
.hint{font-size:14px;color:#f1f5f9;margin-top:7px;padding-right:2px;font-weight:500;}
.hint-t{color:var(--yellow);font-weight:800;}
.row{display:flex;gap:10px;}.row>*{flex:1;}
.section-divider{height:1px;background:var(--border);margin:26px 0;}
.buttons{display:flex;gap:8px;margin-top:22px;flex-wrap:wrap;}
.btn{flex:1;min-width:90px;padding:12px 8px;border:none;border-radius:var(--radius);font-weight:700;font-size:13px;cursor:pointer;transition:.2s;font-family:'Cairo';display:flex;align-items:center;justify-content:center;gap:6px;}
.btn:active{transform:scale(.97);}
.btn-create{background:var(--red);color:#fff;box-shadow:0 2px 12px rgba(225,29,72,.3);}
.btn-create:hover{background:var(--red-dark);}
.btn-copy{background:#334155;color:#e2e8f0;border:1.5px solid #475569;}
.btn-copy:hover{background:#475569;}
.btn-rules{background:#1e3a5f;color:#93c5fd;border:1.5px solid #1d4ed8;}
.btn-rules:hover{background:#1e40af;}
.btn-reset{background:#1e293b;color:#94a3b8;border:1.5px solid #334155;flex:.5;}
.btn-reset:hover{background:#334155;color:#e2e8f0;}
.btn-undo{background:#1e293b;color:#60a5fa;border:1.5px solid #1d4ed844;flex:.5;}
.btn-undo:hover:not(:disabled){background:#1e3a8a33;}
.btn-undo:disabled{opacity:.3;cursor:not-allowed;}
.output{margin-top:22px;background:var(--surface);padding:22px;border-radius:var(--radius);border:1.5px solid var(--border);line-height:1.9;min-height:60px;}
.item{display:flex;align-items:flex-start;gap:7px;font-size:14px;color:#cbd5e1;padding:1px 0;}
.title{font-weight:900;font-size:17px;text-align:center;margin-bottom:10px;color:var(--white);}
.line{height:1px;background:var(--border);margin:10px 0;}
.small{font-size:12px;color:#64748b;margin-top:3px;}
.layover{color:#f87171;font-weight:800;margin:3px 0;font-size:13px;background:#1a0a0a;padding:3px 10px;border-radius:8px;display:inline-block;border:1px solid #3f1010;}
.leg-title{font-weight:800;color:var(--white);font-size:14.5px;}
.hotel-section{background:var(--surface);border:1.5px solid var(--border);border-radius:var(--radius);padding:18px;margin-top:12px;position:relative;}
.room-section{background:var(--surface2);border:1px solid var(--border);border-radius:var(--radius-sm);padding:14px;margin-top:10px;position:relative;}
.add-btn{display:inline-flex;align-items:center;gap:6px;background:var(--blue);color:#fff;border:none;border-radius:var(--radius-sm);padding:9px 16px;font-family:'Cairo';font-weight:700;font-size:13px;cursor:pointer;margin-top:10px;transition:.2s;}
.add-btn:hover{background:var(--blue-mid);}
.add-btn.green{background:#166534;border:1px solid var(--green);}
.add-btn.green:hover{background:var(--green);}
.remove-btn{position:absolute;top:10px;left:10px;background:#1a0a0a;color:#f87171;border:1px solid #3f1010;border-radius:7px;padding:3px 9px;font-family:'Cairo';font-weight:700;font-size:12px;cursor:pointer;transition:.2s;}
.remove-btn:hover{background:var(--red);color:#fff;border-color:var(--red);}
.toast{position:fixed;bottom:28px;left:50%;transform:translateX(-50%);padding:11px 24px;border-radius:12px;font-weight:800;font-size:14px;display:none;background:#1e293b;color:#e2e8f0;box-shadow:0 8px 24px rgba(0,0,0,.4);border:1px solid #334155;z-index:999;}
.modal-overlay{display:none;position:fixed;top:0;left:0;right:0;bottom:0;background:rgba(0,0,0,.75);z-index:1000;align-items:center;justify-content:center;backdrop-filter:blur(4px);}
.modal-overlay.show{display:flex;}
.modal-box{background:var(--surface2);border:1.5px solid var(--border);border-radius:20px;padding:28px;max-width:520px;width:90%;direction:rtl;max-height:90vh;overflow-y:auto;}
.modal-box h3{color:#60a5fa;font-size:17px;margin-bottom:16px;font-weight:800;}
.modal-box ol{padding-right:20px;color:#cbd5e1;font-size:14px;line-height:2.4;}
.modal-box ol li{margin-bottom:4px;}
.modal-close{display:block;width:100%;margin-top:16px;padding:10px;background:var(--surface3);color:#94a3b8;border:1px solid var(--border);border-radius:var(--radius-sm);font-family:'Cairo';font-weight:700;font-size:14px;cursor:pointer;transition:.2s;}
.modal-close:hover{background:#334155;color:var(--white);}
.modal-copy-rules{display:block;width:100%;margin-top:8px;padding:10px;background:transparent;color:#60a5fa;border:1.5px solid #1d4ed8;border-radius:var(--radius-sm);font-family:'Cairo';font-weight:700;font-size:14px;cursor:pointer;transition:.2s;}
.modal-copy-rules:hover{background:#1e3a8a22;}
.airport-modal-box{background:var(--surface2);border:1.5px solid #1d4ed8;border-radius:20px;padding:28px;max-width:400px;width:90%;direction:rtl;}
.airport-modal-box h3{color:#60a5fa;font-size:16px;margin-bottom:8px;font-weight:800;}
.airport-modal-box p{color:#94a3b8;font-size:13px;margin-bottom:16px;}
.airport-modal-box input{margin-bottom:10px;}
.airport-modal-save{width:100%;padding:11px;background:var(--blue-mid);color:#fff;border:none;border-radius:var(--radius-sm);font-family:'Cairo';font-weight:700;font-size:14px;cursor:pointer;transition:.2s;}
.airport-modal-save:hover{background:var(--blue);}
.airport-modal-skip{width:100%;padding:9px;margin-top:6px;background:transparent;color:#64748b;border:1px solid var(--border);border-radius:var(--radius-sm);font-family:'Cairo';font-weight:700;font-size:13px;cursor:pointer;}
.footer{text-align:center;margin-top:28px;padding-top:20px;border-top:1px solid var(--border);}
.footer-brand{font-size:15px;font-weight:800;color:var(--red);}
.footer-tagline{font-size:12px;color:#4b5563;margin-top:3px;font-family:'Inter';letter-spacing:.3px;}
.footer-name{font-size:13px;font-weight:600;color:#4b5563;margin-top:2px;}
</style>
</head>
<body>

<!-- Rules Modal -->
<div class="modal-overlay" id="rulesModal">
  <div class="modal-box">
    <h3>✅ قوانين الحجوزات</h3>
    <ol>
      <li>الحجز غير مسترجع.</li>
      <li>الحجز غير قابل للتعديل.</li>
      <li>التواجد بالمطار قبل الرحلة 3 ساعات.</li>
      <li>لابد أن يكون جواز السفر ساري 6 أشهر على الأقل من تاريخ رحلة العودة.</li>
      <li>في حالة عدم اكتمال إجراءات البصمة البيومترية، برجاء الحضور للمطار قبل 4 ساعات على الأقل من وقت المغادرة لتجنب فقدان الرحلة.</li>
      <li>في حالة السفر بالبطاقة المدنية، يرجى مراعاة الآتي لتجنب أي حظر بالمطار: أن يكون جواز السفر ساري "6 أشهر أو أقل من تاريخ العودة" وغير مفقود، أو تم سحبه.</li>
      <li>التأشيرة ومتطلبات السفر مسؤولية المسافر.</li>
    </ol>
    <button class="modal-copy-rules" onclick="copyRules()"><i class="fa-solid fa-copy"></i> نسخ القوانين</button>
    <button class="modal-close" onclick="document.getElementById('rulesModal').classList.remove('show')">إغلاق</button>
  </div>
</div>

<!-- Airport Modal -->
<div class="modal-overlay" id="airportModal">
  <div class="airport-modal-box">
    <h3>🛫 مطار غير معروف</h3>
    <p>الكود <strong id="unknownCode" style="color:#60a5fa;"></strong> غير موجود في قاعدة البيانات. ما اسم هذا المطار؟</p>
    <input id="airportNameInput" placeholder="مثال: مطار القاهرة الدولي" oninput="document.getElementById('airportSaveBtn').disabled=!this.value.trim()">
    <button class="airport-modal-save" id="airportSaveBtn" onclick="saveAirport()" disabled><i class="fa-solid fa-floppy-disk"></i> حفظ وإضافة للقاعدة</button>
    <button class="airport-modal-skip" onclick="skipAirport()">تخطي</button>
  </div>
</div>

<div class="container">
  <div class="header">
    <div class="header-title"><i class="fa-solid fa-plane-departure"></i> Al Bairaq — Flights & Hotels</div>
  </div>

  <div class="section-label"><i class="fa-solid fa-location-dot"></i> الوجهة</div>
  <input id="dest" placeholder="مثال: إسطنبول (اختياري)">

  <div class="section-label"><i class="fa-solid fa-paste"></i> بيانات الرحلة</div>
  <textarea id="input" placeholder="ضع بيانات نظام الحجز هنا GDS Segments&#10;مثال:&#10;&#10;for direct flights ...&#10;1  KU 671 L 26JUN 5 KWIDXB DK2  0905 1205  26JUN  E  0 339 BM&#10;2  KU 674 T 30JUN 2 DXBKWI DK2  1855 1945  30JUN  E  0 338 M&#10;&#10;for transit flights ...&#10;1  KU 671 L 26JUN 5 KWIDXB DK2  0905 1205  26JUN  E  0 339 BM&#10;T  KU 674 T 30JUN 2 DXBKWI DK2  1855 1945  30JUN  E  0 338 M"></textarea>
  <div class="hint">💡 اكتب حرف <span class="hint-t">T</span> بدلاً من رقم السطر في أول رحلة الترانزيت</div>

  <div class="row" style="margin-top:18px;">
    <div>
      <div class="section-label" style="margin-top:0;"><i class="fa-solid fa-star"></i> درجة الحجز — الذهاب</div>
      <select id="cabinClassGo">
        <option value="" selected>— اختر درجة الحجز —</option>
        <option value="سياحية">سياحية</option>
        <option value="بريميوم">بريميوم</option>
        <option value="بزنس">بزنس</option>
        <option value="فرست">فرست</option>
      </select>
    </div>
    <div>
      <div class="section-label" style="margin-top:0;"><i class="fa-solid fa-star"></i> درجة الحجز — العودة</div>
      <select id="cabinClassBack">
        <option value="" selected>— اختر درجة الحجز —</option>
        <option value="سياحية">سياحية</option>
        <option value="بريميوم">بريميوم</option>
        <option value="بزنس">بزنس</option>
        <option value="فرست">فرست</option>
      </select>
    </div>
  </div>

  <div class="section-label"><i class="fa-solid fa-luggage-cart"></i> وزن الأمتعة — الذهاب</div>
  <div class="row">
    <select id="goBags"><option value="1">1 حقيبة</option><option value="2">2 حقائب</option><option value="3">3 حقائب</option><option value="0">بدون حقائب شحن</option></select>
    <input id="goWeight" value="23" placeholder="الوزن كجم">
  </div>

  <div class="section-label"><i class="fa-solid fa-luggage-cart"></i> وزن الأمتعة — العودة</div>
  <div class="row">
    <select id="backBags"><option value="1">1 حقيبة</option><option value="2">2 حقائب</option><option value="3">3 حقائب</option><option value="0">بدون حقائب شحن</option></select>
    <input id="backWeight" value="23" placeholder="الوزن كجم">
  </div>

  <div class="section-divider"></div>

  <div class="section-label"><i class="fa-solid fa-hotel"></i> الفنادق</div>
  <div id="hotelsContainer"></div>
  <button class="add-btn green" onclick="addHotel()"><i class="fa-solid fa-plus"></i> إضافة فندق</button>

  <div class="section-divider"></div>

  <div class="section-label"><i class="fa-solid fa-coins"></i> السعر</div>
  <input id="price" placeholder="مثال: 250">

  <div class="buttons">
    <button class="btn btn-create" onclick="generate()"><i class="fa-solid fa-wand-magic-sparkles"></i> إنشاء العرض</button>
    <button class="btn btn-copy" onclick="copyText()"><i class="fa-solid fa-copy"></i> نسخ العرض</button>
    <button class="btn btn-rules" onclick="document.getElementById('rulesModal').classList.add('show')"><i class="fa-solid fa-circle-info"></i> قوانين</button>
    <button class="btn btn-reset" onclick="resetAll()"><i class="fa-solid fa-rotate-left"></i> reset</button>
    <button class="btn btn-undo" onclick="undoReset()" id="undoBtn" disabled><i class="fa-solid fa-clock-rotate-left"></i> undo</button>
  </div>

  <div class="output" id="out">سيظهر العرض المنسق هنا جاهز للنسخ...</div>

  <div class="footer">
    <div class="footer-brand">🌟 سفريات البيرق</div>
    <div class="footer-tagline">Keeping things simple.</div>
    <div class="footer-name">Mahmoud Elbanna</div>
  </div>
</div>
<div id="toast" class="toast"></div>

<script>
let hotelCount=0, roomCounts={}, lastSnapshot=null;
let pendingAirportCode="", pendingAirportResolve=null;

// ===== KEYBOARD =====
document.addEventListener("keydown",function(e){
    let tag=document.activeElement.tagName;
    if(e.key==="Enter"&&!e.shiftKey&&!e.ctrlKey&&!e.metaKey&&tag!=="TEXTAREA"&&tag!=="INPUT"){
        e.preventDefault(); generate(); return;
    }
    if(e.key==="Enter"&&e.shiftKey&&tag!=="TEXTAREA"){
        e.preventDefault(); copyText(); return;
    }
});

// ===== RULES =====
function copyRules(){
    let text=`✅ قوانين الحجوزات:\n\n1- الحجز غير مسترجع.\n2- الحجز غير قابل للتعديل.\n3- التواجد بالمطار قبل الرحلة 3 ساعات.\n4- لابد أن يكون جواز السفر ساري 6 أشهر على الأقل من تاريخ رحلة العودة.\n5- في حالة عدم اكتمال إجراءات البصمة البيومترية، برجاء الحضور للمطار قبل 4 ساعات على الأقل من وقت المغادرة لتجنب فقدان الرحلة.\n6- في حالة السفر بالبطاقة المدنية، يرجى مراعاة الآتي لتجنب أي حظر بالمطار: أن يكون جواز السفر ساري "6 أشهر أو أقل من تاريخ العودة" وغير مفقود، أو تم سحبه.\n7- التأشيرة ومتطلبات السفر مسؤولية المسافر.`;
    navigator.clipboard.writeText(text).then(()=>showToast("✅ تم نسخ القوانين"));
}

// ===== AIRPORT MODAL =====
function askAirport(code){
    return new Promise(resolve=>{
        pendingAirportCode=code;
        pendingAirportResolve=resolve;
        document.getElementById("unknownCode").innerText=code;
        document.getElementById("airportNameInput").value="";
        document.getElementById("airportSaveBtn").disabled=true;
        document.getElementById("airportModal").classList.add("show");
    });
}
function saveAirport(){
    let name=document.getElementById("airportNameInput").value.trim();
    if(!name)return;
    airports[pendingAirportCode]=name;
    document.getElementById("airportModal").classList.remove("show");
    if(pendingAirportResolve)pendingAirportResolve(name);
}
function skipAirport(){
    document.getElementById("airportModal").classList.remove("show");
    if(pendingAirportResolve)pendingAirportResolve(pendingAirportCode);
}

// ===== SNAPSHOT / UNDO =====
function getState(){
    // نجمع بيانات الغرف بشكل كامل
    let hotelData=[];
    document.querySelectorAll(".hotel-section").forEach(el=>{
        let hid=el.id.replace("hotel_","");
        let roomData=[];
        el.querySelectorAll(".room-section").forEach(rel=>{
            let rid=rel.id.replace(`room_${hid}_`,"");
            roomData.push({
                rid,
                name:document.getElementById(`roomName_${hid}_${rid}`)?.value||"",
                adults:document.getElementById(`roomAdults_${hid}_${rid}`)?.value||"",
                children:document.getElementById(`roomChildren_${hid}_${rid}`)?.value||"",
                meals:document.getElementById(`roomMeals_${hid}_${rid}`)?.value||""
            });
        });
        hotelData.push({
            hid,
            name:document.getElementById(`hotelName_${hid}`)?.value||"",
            address:document.getElementById(`hotelAddress_${hid}`)?.value||"",
            checkIn:document.getElementById(`hotelCheckIn_${hid}`)?.value||"",
            checkOut:document.getElementById(`hotelCheckOut_${hid}`)?.value||"",
            nightsText:document.getElementById(`nightsResult_${hid}`)?.dataset?.text||"",
            rooms:roomData
        });
    });
    return {
        dest:document.getElementById("dest").value,
        input:document.getElementById("input").value,
        price:document.getElementById("price").value,
        goBags:document.getElementById("goBags").value,
        goWeight:document.getElementById("goWeight").value,
        backBags:document.getElementById("backBags").value,
        backWeight:document.getElementById("backWeight").value,
        cabinClassGo:document.getElementById("cabinClassGo").value,
        cabinClassBack:document.getElementById("cabinClassBack").value,
        outHTML:document.getElementById("out").innerHTML,
        hotelCount:hotelCount,
        roomCounts:JSON.parse(JSON.stringify(roomCounts)),
        hotelData:JSON.parse(JSON.stringify(hotelData))
    };
}

function setState(s){
    document.getElementById("dest").value=s.dest||"";
    document.getElementById("input").value=s.input||"";
    document.getElementById("price").value=s.price||"";
    document.getElementById("goBags").value=s.goBags||"1";
    document.getElementById("goWeight").value=s.goWeight||"23";
    document.getElementById("backBags").value=s.backBags||"1";
    document.getElementById("backWeight").value=s.backWeight||"23";
    document.getElementById("cabinClassGo").value=s.cabinClassGo||"";
    document.getElementById("cabinClassBack").value=s.cabinClassBack||"";
    document.getElementById("out").innerHTML=s.outHTML||"سيظهر العرض المنسق هنا جاهز للنسخ...";
    hotelCount=s.hotelCount||0;
    roomCounts=JSON.parse(JSON.stringify(s.roomCounts||{}));

    // إعادة بناء الفنادق من البيانات المحفوظة
    let container=document.getElementById("hotelsContainer");
    container.innerHTML="";
    if(s.hotelData&&s.hotelData.length>0){
        s.hotelData.forEach(h=>{
            let hid=h.hid;
            let div=document.createElement("div");
            div.className="hotel-section"; div.id=`hotel_${hid}`;
            div.innerHTML=buildHotelHTML(hid);
            container.appendChild(div);
            // ملء بيانات الفندق
            if(document.getElementById(`hotelName_${hid}`))document.getElementById(`hotelName_${hid}`).value=h.name||"";
            if(document.getElementById(`hotelAddress_${hid}`))document.getElementById(`hotelAddress_${hid}`).value=h.address||"";
            if(document.getElementById(`hotelCheckIn_${hid}`))document.getElementById(`hotelCheckIn_${hid}`).value=h.checkIn||"";
            if(document.getElementById(`hotelCheckOut_${hid}`))document.getElementById(`hotelCheckOut_${hid}`).value=h.checkOut||"";
            let nEl=document.getElementById(`nightsResult_${hid}`);
            if(nEl&&h.nightsText){nEl.innerText=`✅ ${h.nightsText}`;nEl.dataset.text=h.nightsText;}
            // إعادة بناء الغرف
            h.rooms.forEach(r=>{
                let rid=r.rid;
                let rdiv=document.createElement("div");
                rdiv.className="room-section"; rdiv.id=`room_${hid}_${rid}`;
                rdiv.innerHTML=buildRoomHTML(hid,rid);
                document.getElementById(`roomsContainer_${hid}`).appendChild(rdiv);
                if(document.getElementById(`roomName_${hid}_${rid}`))document.getElementById(`roomName_${hid}_${rid}`).value=r.name||"";
                if(document.getElementById(`roomAdults_${hid}_${rid}`))document.getElementById(`roomAdults_${hid}_${rid}`).value=r.adults||"2";
                if(document.getElementById(`roomChildren_${hid}_${rid}`))document.getElementById(`roomChildren_${hid}_${rid}`).value=r.children||"";
                if(document.getElementById(`roomMeals_${hid}_${rid}`))document.getElementById(`roomMeals_${hid}_${rid}`).value=r.meals||"شامل الإفطار";
            });
        });
    }
}

function takeSnapshot(){
    lastSnapshot=getState();
    document.getElementById("undoBtn").disabled=false;
}
function undoReset(){
    if(!lastSnapshot)return;
    setState(lastSnapshot);
    lastSnapshot=null;
    document.getElementById("undoBtn").disabled=true;
    showToast("↩️ تم التراجع");
}
function resetAll(){
    takeSnapshot();
    document.getElementById("dest").value="";
    document.getElementById("input").value="";
    document.getElementById("price").value="";
    document.getElementById("goBags").value="1";
    document.getElementById("goWeight").value="23";
    document.getElementById("backBags").value="1";
    document.getElementById("backWeight").value="23";
    document.getElementById("cabinClassGo").value="";
    document.getElementById("cabinClassBack").value="";
    document.getElementById("hotelsContainer").innerHTML="";
    document.getElementById("out").innerHTML="سيظهر العرض المنسق هنا جاهز للنسخ...";
    hotelCount=0; roomCounts={};
}

// ===== NIGHTS CALC =====
const arMonths={"يناير":0,"جانفي":0,"فبراير":1,"فيفري":1,"مارس":2,"أبريل":3,"ابريل":3,"مايو":4,"ماي":4,"يونيو":5,"جوان":5,"يوليو":6,"جويلية":6,"أغسطس":7,"اوت":7,"سبتمبر":8,"أكتوبر":9,"اكتوبر":9,"نوفمبر":10,"ديسمبر":11,"jan":0,"feb":1,"mar":2,"apr":3,"may":4,"jun":5,"jul":6,"aug":7,"sep":8,"oct":9,"nov":10,"dec":11,"january":0,"february":1,"march":2,"april":3,"june":5,"july":6,"august":7,"september":8,"october":9,"november":10,"december":11};

function parseAnyDate(str){
    if(!str||!str.trim())return null;
    str=str.trim();
    let y=new Date().getFullYear();
    let m1=str.match(/^(\d{1,2})[\/\-\.](\d{1,2})(?:[\/\-\.](\d{2,4}))?$/);
    if(m1){let d=parseInt(m1[1]),mo=parseInt(m1[2])-1,yr=m1[3]?parseInt(m1[3]):y;if(yr<100)yr+=2000;return new Date(yr,mo,d);}
    let m2=str.match(/^(\d{1,2})\s+([^\d]+?)(?:\s+(\d{2,4}))?$/);
    if(m2){let d=parseInt(m2[1]),monStr=m2[2].trim().toLowerCase().replace(/[\.،,]/g,'');let mo=arMonths[monStr];if(mo===undefined)return null;let yr=m2[3]?parseInt(m2[3]):y;if(yr<100)yr+=2000;return new Date(yr,mo,d);}
    let m3=str.match(/^([A-Za-z]+)\s+(\d{1,2})(?:\s+(\d{2,4}))?$/);
    if(m3){let mo=arMonths[m3[1].toLowerCase()];if(mo===undefined)return null;let yr=m3[3]?parseInt(m3[3]):y;if(yr<100)yr+=2000;return new Date(yr,mo,parseInt(m3[2]));}
    return null;
}

function calcNights(hid){
    let d1=parseAnyDate(document.getElementById(`hotelCheckIn_${hid}`)?.value||"");
    let d2=parseAnyDate(document.getElementById(`hotelCheckOut_${hid}`)?.value||"");
    let el=document.getElementById(`nightsResult_${hid}`);
    if(!el)return;
    if(!d1||!d2||isNaN(d1)||isNaN(d2)){el.innerText="";el.dataset.text="";return;}
    let diff=Math.round((d2-d1)/86400000);
    if(diff<=0){el.innerText="⚠️ تاريخ الخروج قبل تاريخ الدخول!";el.dataset.text="";return;}
    let nights=diff,days=diff+1;
    let nT=nights===1?"ليلة":nights===2?"ليلتان":nights<=10?`${nights} ليالي`:`${nights} ليلة`;
    let text=`${nT} / ${days} أيام`;
    el.innerText=`✅ ${text}`;
    el.dataset.text=text;
}

// ===== HOTEL HTML BUILDERS =====
function buildHotelHTML(hid){
    return `
        <button class="remove-btn" onclick="removeHotel(${hid})">✕ حذف</button>
        <div style="font-weight:800;font-size:13px;color:#60a5fa;margin-bottom:10px;"><i class="fa-solid fa-hotel"></i> فندق</div>
        <div class="section-label" style="margin-top:0;">اسم الفندق</div>
        <input id="hotelName_${hid}" placeholder="مثال: Hilton Istanbul">
        <div class="section-label">عنوان الفندق</div>
        <input id="hotelAddress_${hid}" placeholder="مثال: Sheikh Zayed Road, Dubai">
        <div class="row" style="margin-top:8px;">
            <div><div class="section-label" style="margin-top:0;">تسجيل الدخول</div><input id="hotelCheckIn_${hid}" placeholder="مثال: 10 يونيو 2026" oninput="calcNights(${hid})"></div>
            <div><div class="section-label" style="margin-top:0;">تسجيل الخروج</div><input id="hotelCheckOut_${hid}" placeholder="مثال: 13 يونيو 2026" oninput="calcNights(${hid})"></div>
        </div>
        <div id="nightsResult_${hid}" style="font-size:13px;color:#4ade80;margin-top:6px;min-height:18px;font-weight:600;" data-text=""></div>
        <div id="roomsContainer_${hid}"></div>
        <button class="add-btn" onclick="addRoom(${hid})" style="margin-top:12px;"><i class="fa-solid fa-plus"></i> إضافة غرفة</button>
    `;
}
function buildRoomHTML(hid,rid){
    return `
        <button class="remove-btn" onclick="removeRoom(${hid},${rid})">✕ حذف</button>
        <div style="font-weight:700;font-size:12px;color:#64748b;margin-bottom:8px;">🛏 غرفة ${rid}</div>
        <div class="section-label" style="margin-top:0;">مسمى الغرفة</div>
        <input id="roomName_${hid}_${rid}" placeholder="مثال: غرفة ديلوكس / جناح عائلي">
        <div class="section-label">عدد البالغين</div>
        <input id="roomAdults_${hid}_${rid}" type="number" min="1" value="2">
        <div class="section-label">الأطفال وأعمارهم</div>
        <input id="roomChildren_${hid}_${rid}" placeholder="اتركها فارغة إن لم يكن هناك أطفال">
        <div class="section-label">الوجبات</div>
        <select id="roomMeals_${hid}_${rid}">
            <option value="شامل الإفطار">شامل الإفطار</option>
            <option value="إفطار وعشاء">إفطار وعشاء</option>
            <option value="شامل الوجبات">شامل الوجبات</option>
            <option value="بدون وجبات">بدون وجبات</option>
            <option value="All Inclusive">All Inclusive</option>
        </select>
    `;
}

function addHotel(){
    hotelCount++;
    const hid=hotelCount; roomCounts[hid]=0;
    const div=document.createElement("div");
    div.className="hotel-section"; div.id=`hotel_${hid}`;
    div.innerHTML=buildHotelHTML(hid);
    document.getElementById("hotelsContainer").appendChild(div);
    addRoom(hid);
}
function removeHotel(hid){document.getElementById(`hotel_${hid}`)?.remove();}
function addRoom(hid){
    roomCounts[hid]=(roomCounts[hid]||0)+1;
    const rid=roomCounts[hid];
    const div=document.createElement("div");
    div.className="room-section"; div.id=`room_${hid}_${rid}`;
    div.innerHTML=buildRoomHTML(hid,rid);
    document.getElementById(`roomsContainer_${hid}`).appendChild(div);
}
function removeRoom(hid,rid){document.getElementById(`room_${hid}_${rid}`)?.remove();}

// ===== DATA =====
const monthsMap={"JAN":"يناير","FEB":"فبراير","MAR":"مارس","APR":"أبريل","MAY":"مايو","JUN":"يونيو","JUL":"يوليو","AUG":"أغسطس","SEP":"سبتمبر","OCT":"أكتوبر","NOV":"نوفمبر","DEC":"ديسمبر"};
const monthsPattern="JAN|FEB|MAR|APR|MAY|JUN|JUL|AUG|SEP|OCT|NOV|DEC";
const monthIndex={"JAN":0,"FEB":1,"MAR":2,"APR":3,"MAY":4,"JUN":5,"JUL":6,"AUG":7,"SEP":8,"OCT":9,"NOV":10,"DEC":11};

const airlines=Object.fromEntries([["EK","طيران الإمارات"],["QR","الخطوط الجوية القطرية"],["SV","الخطوط الجوية السعودية"],["MS","مصر للطيران"],["FZ","فلاي دبي"],["WY","الطيران العُماني"],["GF","طيران الخليج"],["RJ","الملكية الأردنية"],["ME","طيران الشرق الأوسط"],["KU","الخطوط الجوية الكويتية"],["TK","الخطوط الجوية التركية"],["LH","لوفتهانزا الألمانية"],["AF","الخطوط الجوية الفرنسية"],["BA","الخطوط الجوية البريطانية"],["KL","الخطوط الملكية الهولندية KLM"],["AZ","ITA الإيطالية"],["IB","إيبيريا الإسبانية"],["TP","TAP البرتغالية"],["ET","الخطوط الجوية الإثيوبية"],["KQ","الخطوط الجوية الكينية"],["AT","الخطوط الملكية المغربية"],["TU","الخطوط التونسية"],["SQ","الخطوط السنغافورية"],["TG","الخطوط التايلاندية"],["MH","الماليزية"],["AI","الخطوط الهندية"],["CX","كاثي باسيفيك"],["JL","اليابانية"],["NH","ANA اليابانية"],["CA","الصينية"],["MU","شرقي الصين"],["CZ","جنوب الصين"],["QF","كانتاس"],["VA","فيرجن أستراليا"],["NZ","طيران نيوزيلندا"],["DL","دلتا"],["UA","يونايتد"],["AA","أمريكان إيرلاينز"],["AC","طيران كندا"],["AV","أفيانكا"],["LA","لاتام"],["SK","الاسكندنافية"],["AY","فين إير"],["OS","النمساوية"],["SN","بروكسل"],["LO","الخطوط الجوية البولندية"],["RO","تاروم"],["A3","إيجه اليونانية"],["VY","فيولينغ"],["W6","ويز إير"],["FR","رايان إير"],["U2","إيزي جيت"],["6E","إنديغو"],["SG","سبايس جيت"],["PR","الفلبينية"],["BR","إيفا للطيران"],["OZ","آسيانا"],["VN","الفيتنامية"],["KE","الكورية"],["PK","الباكستانية"],["BG","بنغلاديش"],["UL","سريلانكا"],["IR","إيران إير"],["OV","طيران السلام"],["J9","طيران الجزيرة"],["XY","طيران ناس"],["G9","العربية للطيران"],["NP","نيل إير"],["SM","إير كايرو"],["EY","الاتحاد للطيران"],["PC","بيغاسوس"],["JU","الخطوط الجوية الصربية"],["PS","الخطوط الأوكرانية"],["HY","الأوزبكستانية"],["KC","أستانا"],["FB","البلغارية"],["OU","الكرواتية"],["OK","التشيكية"],["UX","طيران أوروبا"],["DY","النرويجية"],["FI","طيران آيسلندا"],["KM","طيران مالطا"],["SU","أيروفلوت"],["S7","إس 7 روسيا"],["GA","جارودا إندونيسيا"],["AK","آسيا إير"],["D7","آسيا إير إكس"],["OD","باتيك إير ماليزيا"],["TR","سكوت سنغافورة"],["PG","بانكوك إيروايز"],["MK","طيران موريشيوس"],["AH","الخطوط الجزائرية"],["IX","إير إنديا إكسبريس"],["VJ","فيت جيت"],["5J","سيبو باسيفيك"],["CI","الخطوط الصينية تايوان"],["HX","هونغ كونغ إيرلاينز"],["QZ","إندونيسيا آسيا إير"],["JT","ليون إير"],["ID","باتيك إير"],["FD","تاي آسيا إير"],["XJ","تاي آسيا إكس"]]);

const airports=Object.fromEntries([
["KWI","مطار الكويت الدولي"],["DXB","مطار دبي الدولي"],["DWC","مطار آل مكتوم الدولي"],["AUH","مطار زايد الدولي - أبوظبي"],["SHJ","مطار الشارقة الدولي"],["RKT","مطار رأس الخيمة الدولي"],["AAN","مطار العين الدولي"],["FJR","مطار الفجيرة الدولي"],["DOH","مطار حمد الدولي"],["BAH","مطار البحرين الدولي"],["MCT","مطار مسقط الدولي"],["SLL","مطار صلالة الدولي"],["KHS","مطار خصب"],["DQM","مطار الدقم"],["OHS","مطار صحار"],
["RUH","مطار الملك خالد الدولي - الرياض"],["JED","مطار الملك عبدالعزيز الدولي - جدة"],["DMM","مطار الملك فهد الدولي - الدمام"],["MED","مطار الأمير محمد بن عبدالعزيز الدولي - المدينة المنورة"],["AHB","مطار أبها الدولي"],["TIF","مطار الطائف الدولي"],["ELQ","مطار الأمير نايف - القصيم"],["HOF","مطار الأحساء الدولي"],["HAS","مطار حائل الدولي"],["ULH","مطار العلا الدولي"],["NUM","مطار نيوم باي"],["YNB","مطار ينبع الدولي"],["GIZ","مطار جازان"],["AJF","مطار الجوف الدولي"],["TUU","مطار تبوك"],["EAM","مطار نجران"],["WAE","مطار وادي الدواسر"],["BHH","مطار بيشة"],["ABT","مطار الباحة"],["KMX","مطار خميس مشيط"],
["CAI","مطار القاهرة الدولي"],["HBE","مطار برج العرب الدولي"],["HRG","مطار الغردقة الدولي"],["SSH","مطار شرم الشيخ الدولي"],["LXR","مطار الأقصر الدولي"],["ASW","مطار أسوان الدولي"],["RMF","مطار مرسى علم الدولي"],["DBB","مطار العلمين الدولي"],["SPX","مطار العاصمة الإدارية"],["HMB","مطار سوهاج الدولي"],["ATZ","مطار أسيوط الدولي"],["TCP","مطار طابا الدولي"],["SKV","مطار سانت كاترين"],
["AMM","مطار الملكة علياء الدولي - عمان"],["AQJ","مطار الملك حسين الدولي - العقبة"],
["BEY","مطار رفيق الحريري الدولي - بيروت"],["DAM","مطار دمشق الدولي"],["ALP","مطار حلب الدولي"],["LTK","مطار اللاذقية الدولي"],
["BGW","مطار بغداد الدولي"],["EBL","مطار أربيل الدولي"],["BSR","مطار البصرة الدولي"],["NJF","مطار النجف الدولي"],["ISU","مطار السليمانية الدولي"],["OSM","مطار الموصل الدولي"],
["SAH","مطار صنعاء الدولي"],["ADE","مطار عدن الدولي"],["HOD","مطار الحديدة الدولي"],["RIY","مطار الريان - المكلا"],["TAI","مطار تعز الدولي"],["GXF","مطار سيئون"],["SCT","مطار سقطرى"],
["TUN","مطار تونس قرطاج الدولي"],["MIR","مطار المنستير الدولي"],["DJE","مطار جربة جرجيس الدولي"],["NBE","مطار النفيضة الحمامات"],["SFA","مطار صفاقس الدولي"],
["ALG","مطار هواري بومدين الدولي - الجزائر"],["ORN","مطار وهران الدولي"],["CZL","مطار قسنطينة"],["AAE","مطار عنابة"],["TLM","مطار تلمسان"],["TMR","مطار تمنراست"],
["CMN","مطار محمد الخامس الدولي - الدار البيضاء"],["RAK","مطار مراكش المنارة"],["RBA","مطار الرباط سلا"],["FEZ","مطار فاس سايس"],["TNG","مطار طنجة"],["AGA","مطار أكادير المسيرة"],
["TIP","مطار طرابلس الدولي"],["BEN","مطار بنينا الدولي - بنغازي"],["MJI","مطار معيتيقة الدولي"],["SEB","مطار سبها الدولي"],
["KRT","مطار الخرطوم الدولي"],["PZU","مطار بورتسودان الدولي"],
["MGQ","مطار مقديشو الدولي"],["HGA","مطار هرجيسا الدولي"],["JIB","مطار جيبوتي أمبولي الدولي"],
["NKC","مطار نواكشوط الدولي"],["NDB","مطار نواذيبو الدولي"],["HAH","مطار جزر القمر الدولي"],
["IST","مطار إسطنبول الدولي"],["SAW","مطار صبيحة كوكجن"],["ESB","مطار أنقرة إيسنبوجا"],["AYT","مطار أنطاليا الدولي"],
["LHR","مطار لندن هيثرو"],["LGW","مطار لندن جاتويك"],["STN","مطار لندن ستانستد"],["CDG","مطار باريس شارل ديغول"],["ORY","مطار باريس أورلي"],["FRA","مطار فرانكفورت الدولي"],["MUC","مطار ميونخ الدولي"],["BER","مطار برلين براندنبورغ"],["AMS","مطار أمستردام شيبول"],["MAD","مطار مدريد باراخاس"],["BCN","مطار برشلونة إل برات"],["FCO","مطار روما فيوميتشينو"],["MXP","مطار ميلانو مالبينسا"],["ZRH","مطار زيورخ الدولي"],["GVA","مطار جنيف الدولي"],["VIE","مطار فيينا الدولي"],["ATH","مطار أثينا الدولي"],["LIS","مطار لشبونة"],["OPO","مطار بورتو الدولي"],["BRU","مطار بروكسل الدولي"],["DUS","مطار دوسلدورف الدولي"],["HAM","مطار هامبورغ الدولي"],["PRG","مطار براغ"],["BUD","مطار بودابست"],["WAW","مطار وارسو"],["SOF","مطار صوفيا الدولي"],["VCE","مطار البندقية"],["NAP","مطار نابولي الدولي"],["DUB","مطار دبلن الدولي"],["CPH","مطار كوبنهاغن الدولي"],["ARN","مطار ستوكهولم أرلاندا"],["OSL","مطار أوسلو غاردرموين"],["HEL","مطار هلسنكي فانتا"],["LED","مطار سانت بطرسبرغ"],["SVO","مطار موسكو شيريميتييفو"],["DME","مطار موسكو دوموديدوفو"],["GYD","مطار باكو حيدر علييف"],["EVN","مطار يريفان الدولي"],["TBS","مطار تبليسي الدولي"],
["TAS","مطار طشقند الدولي"],["ALA","مطار ألماتي الدولي"],["KHI","مطار كراتشي الدولي"],["LHE","مطار لاهور الدولي"],["ISB","مطار إسلام آباد الدولي"],["DAC","مطار دكا الدولي"],["CMB","مطار كولومبو باندارانايكا"],["MLE","مطار ماليه جزر المالديف"],["KTM","مطار كاتماندو الدولي"],["DEL","مطار نيودلهي إنديرا غاندي"],["BOM","مطار مومباي تشاترافاتي"],["BLR","مطار بنغالور الدولي"],
["BKK","مطار بانكوك سوفارنابومي"],["DMK","مطار بانكوك دون موينغ"],["HKT","مطار بوكيت الدولي"],["SIN","مطار سنغافورة تشانغي"],["HKG","مطار هونغ كونغ الدولي"],["NRT","مطار طوكيو ناريتا"],["HND","مطار طوكيو هانيدا"],["KIX","مطار أوساكا كانساي"],["ICN","مطار سيول إنشيون"],["KUL","مطار كوالالمبور الدولي"],["HAN","مطار هانوي نوي باي"],["SGN","مطار هو تشي منه الدولي"],["CGK","مطار جاكرتا سوكارنو هاتا"],["DPS","مطار بالي دنباسار"],["MNL","مطار مانيلا نينوي أكوينو"],["TPE","مطار تايبيه تاويوان"],["PEK","مطار بكين العاصمة"],["PVG","مطار شنغهاي بودونغ"],["CAN","مطار غوانغتشو بايون"],
["SYD","مطار سيدني كينغسفورد"],["MEL","مطار ملبورن الدولي"],["BNE","مطار بريزبان الدولي"],["PER","مطار بيرث الدولي"],["AKL","مطار أوكلاند الدولي"],
["JNB","مطار جوهانسبرغ تامبو"],["CPT","مطار كيب تاون الدولي"],["NBO","مطار نيروبي جومو كينياتا"],["ADD","مطار أديس أبابا بول"],["LOS","مطار لاغوس الدولي"],["ABJ","مطار أبيدجان الدولي"],["COO","مطار كوتونو الدولي"],
["JFK","مطار نيويورك كينيدي"],["LAX","مطار لوس أنجلوس الدولي"],["SFO","مطار سان فرانسيسكو"],["ORD","مطار شيكاغو أوهير"],["MIA","مطار ميامي الدولي"],["IAD","مطار واشنطن دالس"],["YYZ","مطار تورونتو بيرسون"],["DEN","مطار دنفر الدولي"],["DFW","مطار دالاس فورت ورث"],["ATL","مطار أتلانتا هارتسفيلد"],["BOS","مطار بوسطن لوغان"],["CUN","مطار كانكون الدولي"],["GRU","مطار ساو باولو غواروليوس"],["BOG","مطار بوغوتا إلدورادو"],["LIM","مطار ليما خورخي تشافيز"]
]);

const cities=Object.fromEntries([["KWI","الكويت"],["DXB","دبي"],["AUH","أبوظبي"],["SHJ","الشارقة"],["DOH","الدوحة"],["RUH","الرياض"],["JED","جدة"],["DMM","الدمام"],["MED","المدينة المنورة"],["CAI","القاهرة"],["HRG","الغردقة"],["SSH","شرم الشيخ"],["AMM","عمان"],["BEY","بيروت"],["MCT","مسقط"],["SLL","صلالة"],["BAH","المنامة"],["IST","إسطنبول"],["AYT","أنطاليا"],["LON","لندن"],["PAR","باريس"],["FRA","فرانكفورت"],["MUC","ميونخ"],["BER","برلين"],["AMS","أمستردام"],["MAD","مدريد"],["BCN","برشلونة"],["ROM","روما"],["MIL","ميلانو"],["ZRH","زيورخ"],["GVA","جنيف"],["VIE","فيينا"],["ATH","أثينا"],["NYC","نيويورك"],["LAX","لوس أنجلوس"],["SFO","سان فرانسيسكو"],["MIA","ميامي"],["WAS","واشنطن"],["TOR","تورونتو"],["BKK","بانكوك"],["HKT","بوكيت"],["SIN","سنغافورة"],["HKG","هونغ كونغ"],["TOK","طوكيو"],["OSA","أوساكا"],["SEL","سيول"],["KUL","كوالالمبور"],["DEL","نيودلهي"],["BOM","مومباي"],["SYD","سيدني"],["MEL","ملبورن"],["AKL","أوكلاند"],["JNB","جوهانسبرغ"],["CPT","كيب تاون"],["NBO","نيروبي"],["ABJ","أبيدجان"],["COO","كوتونو"],["CAS","الدار البيضاء"],["RAK","مراكش"],["TUN","تونس"],["ALG","الجزائر"],["ADD","أديس أبابا"],["LOS","لاغوس"],["OSL","أوسلو"],["ARN","ستوكهولم"],["CPH","كوبنهاغن"],["HEL","هلسنكي"],["DUB","دبلن"],["PRG","براغ"],["BUD","بودابست"],["WAW","وارسو"],["LIS","لشبونة"],["BRU","بروكسل"],["HAM","هامبورغ"],["VCE","البندقية"],["NAP","نابولي"],["SOF","صوفيا"],["MOW","موسكو"],["GYD","باكو"],["EVN","يريفان"],["TBS","تبليسي"],["TAS","طشقند"],["ALA","ألماتي"],["KHI","كراتشي"],["LHE","لاهور"],["ISB","إسلام آباد"],["DAC","دكا"],["CMB","كولومبو"],["MLE","ماليه"],["KTM","كاتماندو"],["HAN","هانوي"],["SGN","هو تشي منه"],["CGK","جاكرتا"],["DPS","بالي"],["MNL","مانيلا"],["TPE","تايبيه"],["BJS","بكين"],["SHA","شنغهاي"],["CAN","غوانغتشو"],["PER","بيرث"],["SEA","سياتل"],["DEN","دنفر"],["DFW","دالاس"],["ATL","أتلانتا"],["BOS","بوسطن"],["CUN","كانكون"],["BOG","بوغوتا"],["LIM","ليما"],["BGW","بغداد"],["EBL","أربيل"],["BSR","البصرة"],["NJF","النجف"],["SAH","صنعاء"],["ADE","عدن"],["DAM","دمشق"],["KRT","الخرطوم"],["MGQ","مقديشو"],["JIB","جيبوتي"],["NKC","نواكشوط"]]);

function cleanFlexible(text){
    return text.split("\n").map(x=>x.trim()).filter(x=>/^(\d+|[tT])[\s\.]+[A-Za-z0-9]{2,3}/.test(x));
}

function to12(t){
    if(!t)return"";
    t=String(t).replace(/\+1$/,'').replace(/^#/,'').trim();
    if(t.length<4)return"";
    let h=parseInt(t.slice(0,2)),m=t.slice(2,4),p="صباحًا";
    if(isNaN(h)||h>23)return"";
    if(h>=12){p="مساءً";if(h>12)h-=12;}
    if(h===0)h=12;
    return`${h<10?"0"+h:h}:${m} ${p}`;
}

function calcLayover(a,d){
    if(!a||!d)return"";
    a=String(a).replace(/\+1$/,'').replace(/^#/,'');
    d=String(d).replace(/\+1$/,'').replace(/^#/,'');
    let aT=parseInt(a.slice(0,2))*60+parseInt(a.slice(2,4));
    let dT=parseInt(d.slice(0,2))*60+parseInt(d.slice(2,4));
    if(dT<aT)dT+=1440;
    let diff=dT-aT,h=Math.floor(diff/60),m=diff%60;
    let hT=h>0?(h===1?"ساعة":h===2?"ساعتان":h<=10?`${h} ساعات`:`${h} ساعة`):"";
    let mT=m>0?`${m} دقيقة`:"";
    return h>0&&m>0?`${hT} و ${mT}`:hT+mT;
}

function formatDate(r){
    if(!r)return"";
    let m=r.match(new RegExp(`(\\d{1,2})\\s*(${monthsPattern})`,'i'));
    return m?`${m[1]} ${monthsMap[m[2].toUpperCase()]||m[2]}`:r;
}

function getArrivalDate(dateRaw,depT,arrT){
    if(!dateRaw)return null;
    let hasNextDay=String(arrT).includes("+1")||String(arrT).includes("#");
    let dm=dateRaw.match(new RegExp(`(\\d{1,2})\\s*(${monthsPattern})`,'i'));
    if(!dm)return null;
    let day=parseInt(dm[1]),mi=monthIndex[dm[2].toUpperCase()];
    let needNext=hasNextDay;
    if(!needNext){
        let dH=parseInt(String(depT).replace(/\+1$/,'').replace(/^#/,'').slice(0,2)||"0");
        let dM=parseInt(String(depT).replace(/\+1$/,'').replace(/^#/,'').slice(2,4)||"0");
        let aH=parseInt(String(arrT).replace(/\+1$/,'').replace(/^#/,'').slice(0,2)||"0");
        let aM=parseInt(String(arrT).replace(/\+1$/,'').replace(/^#/,'').slice(2,4)||"0");
        if(aH*60+aM<dH*60+dM)needNext=true;
    }
    if(needNext){
        day++;
        let dim=[31,28,31,30,31,30,31,31,30,31,30,31];
        if(day>dim[mi]){day=1;mi=(mi+1)%12;}
        let nm=Object.keys(monthIndex).find(k=>monthIndex[k]===mi);
        return`${day} ${monthsMap[nm]}`;
    }
    return null;
}

function parseFlexible(line){
    let isTransit=/^[tT][\s\.]+/i.test(line.trim());
    let orig=line;
    // تنظيف البداية
    line=line.replace(/^[\s\d]+[\.\s]+/,'').replace(/^[tT][\.\s]+/i,'').trim();
    // كود الشركة - كابيتال أو سمول
    let acMatch=line.match(/^([A-Za-z]{2,3})\d{0,4}\b/);
    let ac=acMatch?acMatch[1].toUpperCase():"";
    line=line.replace(/^[A-Za-z]{2,3}\d{0,4}\b\s*/,`${ac} `).trim();
    // التاريخ
    let dateMatch=orig.match(new RegExp(`(\\d{1,2})\\s*(${monthsPattern})`,'i'));
    let dateRaw=dateMatch?dateMatch[0]:"";
    // المطارات - مرن
    let from="",to="";
    // 1) 6 أحرف KWICMB (كابيتال أو سمول)
    let sixM=orig.match(/\b([A-Za-z]{6})\b/);
    if(sixM){from=sixM[1].slice(0,3).toUpperCase();to=sixM[1].slice(3,6).toUpperCase();}
    // 2) كودين 3 حروف منفصلين
    if(!from||!to){
        let allCodes=(orig.match(/\b([A-Za-z]{3})\b/g)||[]).map(c=>c.toUpperCase());
        let monthKeys=Object.keys(monthsMap);
        let airlineCodes=Object.keys(airlines);
        let filtered=allCodes.filter(c=>!monthKeys.includes(c)&&c!==ac&&(airports[c]||cities[c]||c.match(/^[A-Z]{3}$/)));
        // استبعاد كلمات شائعة
        let skip=["DKS","DKT","DK1","DK2","BKD","HK1","HK2","HS1","HS2","THE","FOR","AND","NOT"];
        filtered=filtered.filter(c=>!skip.includes(c));
        if(filtered.length>=2){from=filtered[0];to=filtered[1];}
        else if(filtered.length===1&&(airports[filtered[0]]||cities[filtered[0]])){from=filtered[0];}
    }
    // المواعيد
    let timePattern=/#?(\d{4})(\+1)?/g;
    let allTimes=[];
    let tm;
    let tmpLine=orig;
    while((tm=timePattern.exec(tmpLine))!==null){
        let t=tm[1];
        let h=parseInt(t.slice(0,2)),m=parseInt(t.slice(2));
        if(h<=23&&m<=59)allTimes.push(tm[0].replace('#',''));
    }
    let rawDep=allTimes[0]||"";
    let rawArr=allTimes[1]||"";
    let cleanDep=rawDep.replace(/\+1$/,'');
    let cleanArr=rawArr.replace(/\+1$/,'').replace(/^#/,'');
    return{
        isTransit,
        airlineCode:ac,
        airline:airlines[ac]||ac,
        fromCode:from,toCode:to,
        from:airports[from]||cities[from]||from,
        to:airports[to]||cities[to]||to,
        date:formatDate(dateRaw),dateRaw,
        arrNextDay:getArrivalDate(dateRaw,cleanDep,rawArr),
        dep:to12(rawDep),arr:to12(rawArr),
        rawDep:cleanDep,rawArr:cleanArr
    };
}

async function checkUnknownCodes(parsedList){
    let asked=new Set();
    for(let p of parsedList){
        for(let code of [p.fromCode,p.toCode]){
            if(code&&code.length===3&&!airports[code]&&!cities[code]&&!asked.has(code)&&code.match(/^[A-Z]{3}$/)){
                asked.add(code);
                await askAirport(code);
            }
        }
    }
}

function getHotels(){
    let h=[];
    document.querySelectorAll(".hotel-section").forEach(el=>{
        let hid=el.id.replace("hotel_","");
        let name=document.getElementById(`hotelName_${hid}`)?.value||"";
        let address=document.getElementById(`hotelAddress_${hid}`)?.value||"";
        let checkIn=document.getElementById(`hotelCheckIn_${hid}`)?.value||"";
        let checkOut=document.getElementById(`hotelCheckOut_${hid}`)?.value||"";
        let nightsEl=document.getElementById(`nightsResult_${hid}`);
        let nightsText=nightsEl?.dataset?.text||"";
        let rooms=[];
        el.querySelectorAll(".room-section").forEach(rel=>{
            let rid=rel.id.replace(`room_${hid}_`,"");
            let rn=document.getElementById(`roomName_${hid}_${rid}`)?.value||"";
            let ml=document.getElementById(`roomMeals_${hid}_${rid}`)?.value||"";
            let ad=document.getElementById(`roomAdults_${hid}_${rid}`)?.value||"";
            let ch=document.getElementById(`roomChildren_${hid}_${rid}`)?.value||"";
            if(rn||ad)rooms.push({roomName:rn,meals:ml,adults:ad,children:ch});
        });
        if(name||rooms.length)h.push({name,address,checkIn,checkOut,nightsText,rooms});
    });
    return h;
}

function showToast(msg){
    let t=document.getElementById("toast");
    t.innerText=msg; t.style.display="block";
    setTimeout(()=>{t.style.display="none";},2500);
}

async function generate(){
    let raw=document.getElementById("input").value.trim();
    let hotels=getHotels();
    let hasHotel=hotels.length>0;
    let lines=cleanFlexible(raw);
    let hasFlights=lines.length>0;
    if(!hasFlights&&!hasHotel){document.getElementById("out").innerHTML="❌ يرجى لصق بيانات الرحلة أو إضافة فندق على الأقل.";return;}
    let destInput=document.getElementById("dest").value.trim();
    let isOmra=destInput.includes("عمرة");
    let cabinGo=document.getElementById("cabinClassGo").value;
    let cabinBack=document.getElementById("cabinClassBack").value;
    let trips=[],ci=-1;
    let allParsed=[];
    if(hasFlights){
        allParsed=lines.map(l=>parseFlexible(l));
        await checkUnknownCodes(allParsed);
        allParsed=lines.map(l=>parseFlexible(l));
        allParsed.forEach(p=>{
            if(!p.isTransit){ci++;trips[ci]=[];}
            if(ci>=0)trips[ci].push(p);
        });
    }
    let destCode=trips[0]&&trips[0][trips[0].length-1].toCode;
    let dest=destInput||cities[destCode]||airports[destCode]||destCode||"";
    let priceVal=document.getElementById("price").value.trim();
    let priceText=priceVal
        ?(hasHotel?`السعر شامل "الطيران والفندق" للشخص الواحد: ${priceVal} دينار كويتي`:`السعر: ${priceVal} دينار كويتي للشخص الواحد`)
        :"السعر والإمكانية غير ثابتين لحين إتمام الحجز";
    let goB=document.getElementById("goBags").value,goW=document.getElementById("goWeight").value;
    let backB=document.getElementById("backBags").value,backW=document.getElementById("backWeight").value;
    let icon=hasHotel?"✈️🏨":"✈️";

    // عنوان الصفحة
    let html=`<div class="title">${icon} عرض رحلة ${dest} من سفريات البيرق ${icon}</div>`;
    if(hasHotel&&hotels[0].checkIn&&hotels[0].checkOut){
        html+=`<div class="date-range-line" style="text-align:center;font-size:13px;color:#60a5fa;font-weight:800;margin-bottom:10px;">[ من تاريخ: ${hotels[0].checkIn} إلى ${hotels[0].checkOut} ]</div>`;
    }

    let tT=["الذهاب","العودة","الرحلة الثالثة","الرحلة الرابعة"];
    let lT=["الرحلة الأولى","الرحلة الثانية","الرحلة الثالثة","الرحلة الرابعة"];

    if(hasFlights){
        trips.forEach((trip,idx)=>{
            let isGo=idx===0,bc=isGo?goB:backB,wt=isGo?goW:backW;
            let cabin=isGo?cabinGo:cabinBack;
            let bt=bc=="0"?"بدون حقائب شحن + 7 كجم حقيبة يد بالطائرة":`${bc} حقيبة - ${wt} كجم وزن الحقيبة الواحدة بالشحن + 7 كجم حقيبة يد بالطائرة`;
            if(trip.length===1){
                let f=trip[0];
                html+=`<div class="line"></div>
<div class="item leg-title">🛫 ${tT[idx]||'مسار إضافي'} - ${f.airline}</div>
${f.date?`<div class="item">📅 تاريخ الرحلة: ${f.date}</div>`:''}
<div class="item">من مطار "${f.from}" ➔ إلى مطار "${f.to}"</div>
<div class="item">موعد الإقلاع ${f.dep}</div>
<div class="item">موعد الوصول ${f.arr}${f.arrNextDay?` (${f.arrNextDay})`:''}</div>
${cabin?`<div class="item">💺 درجة الحجز: ${cabin}</div>`:''}
<div class="item">🧳 ${bt}</div>`;
            } else {
                html+=`<div class="line"></div>
<div class="item" style="font-weight:900;color:#f87171;font-size:14px;">🔄 مسار ${tT[idx]||'الرحلة'} (ترانزيت)</div>`;
                trip.forEach((leg,i)=>{
                    html+=`<div class="item leg-title">✈️ ${lT[i]||'الرحلة'} - ${leg.airline}</div>
${leg.date?`<div class="item">📅 تاريخ الرحلة: ${leg.date}</div>`:''}
<div class="item">من مطار "${leg.from}" ➔ إلى مطار "${leg.to}"</div>
<div class="item">موعد الإقلاع ${leg.dep}</div>
<div class="item">موعد الوصول ${leg.arr}${leg.arrNextDay?` (${leg.arrNextDay})`:''}</div>
${i===0&&cabin?`<div class="item">💺 درجة الحجز: ${cabin}</div>`:''}
<div class="item">🧳 ${bt}</div>`;
                    if(i<trip.length-1){
                        let lv=calcLayover(leg.rawArr,trip[i+1].rawDep);
                        html+=`<div class="item layover">⏱ مدة التوقف (الترانزيت) في ${leg.to}: ${lv}</div>`;
                    }
                });
            }
        });
    }

    if(hasHotel){
        html+=`<div class="line"></div>
<div class="item hotels-header" style="font-weight:900;color:#60a5fa;font-size:14px;">🏨 تفاصيل الفنادق</div>`;
        hotels.forEach(h=>{
            html+=`<div class="line"></div>
<div class="item leg-title hotel-name">🏨 ${h.name}</div>`;
            if(h.address)html+=`<div class="item">📍 العنوان: ${h.address}</div>`;
            if(h.checkIn)html+=`<div class="item">📅 تسجيل الدخول: ${h.checkIn}</div>`;
            if(h.checkOut)html+=`<div class="item">📅 تسجيل الخروج: ${h.checkOut}</div>`;
            if(h.nightsText)html+=`<div class="item">🌙 ${h.nightsText}</div>`;
            h.rooms.forEach((r,ri)=>{
                html+=`<div class="item room-title" style="font-weight:800;color:#e2e8f0;">🛏 غرفة ${ri+1}: ${r.roomName}</div>`;
                let occ=`${r.adults} بالغ`;
                if(r.children)occ+=` - ${r.children}`;
                html+=`<div class="item">تتسع لـ: ${occ}</div>`;
                html+=`<div class="item">الوجبات: ${r.meals}</div>`;
            });
        });
    }

    html+=`<div class="line"></div>
<div class="item price-line" style="font-weight:800;font-size:14.5px;color:#4ade80;">💰 ${priceText}</div>`;
    if(isOmra){
        html+=`<div class="small">⚠️ ملاحظة: السعر والإمكانية غير ثابتين لحين إتمام الحجز.</div>`;
    } else if(hasHotel){
        html+=`<div class="small">⚠️ ملاحظة: السعر والإمكانية غير ثابتين لحين إتمام الحجز.</div>`;
        html+=`<div class="small">⚠️ ملاحظة: شامل السعر الأساسي والضرائب للفندق، وغير شامل ضريبة السياحة بالمدينة إن وُجدت.</div>`;
    } else {
        html+=`<div class="small">⚠️ ملاحظة: السعر والإمكانية غير ثابتين لحين إتمام الحجز.</div>`;
    }
    document.getElementById("out").innerHTML=html;
}

function copyText(){
    let out=document.getElementById("out"),lines=[],B="\u2063",S="************************";
    let hasHotel=document.querySelectorAll(".hotel-section").length>0||document.getElementById("out").innerHTML.includes("تفاصيل الفنادق");

    out.querySelectorAll(".title,.date-range-line,.item,.layover,.line,.small").forEach(el=>{
        if(el.classList.contains("line")){
            lines.push("────────────────");
            lines.push(B);
        } else if(el.classList.contains("title")){
            lines.push(`*${el.innerText.trim()}*`);
            lines.push(B);
        } else if(el.classList.contains("date-range-line")){
            lines.push(`*${el.innerText.trim()}*`);
            lines.push(B);
        } else if(el.classList.contains("layover")){
            lines.push(B);
            lines.push(S);
            lines.push(`*${el.innerText.trim()}*`);
            lines.push(S);
            lines.push(B);
        } else if(el.classList.contains("leg-title")){
            lines.push(B);
            lines.push(`*${el.innerText.trim()}*`);
        } else if(el.classList.contains("hotels-header")){
            lines.push(`*${el.innerText.trim()}*`);
        } else if(el.classList.contains("hotel-name")){
            lines.push(B);
            lines.push(`*${el.innerText.trim()}*`);
        } else if(el.classList.contains("room-title")){
            lines.push(`*${el.innerText.trim()}*`);
        } else if(el.classList.contains("price-line")){
            lines.push(`*${el.innerText.trim()}*`);
        } else if(el.style&&(el.style.fontWeight==="900"||el.style.fontWeight==="800")){
            lines.push(`*${el.innerText.trim()}*`);
        } else if(el.classList.contains("small")){
            lines.push(el.innerText.trim());
        } else {
            // تاريخ الرحلة يكون bold لو فيه فندق
            if(hasHotel&&el.innerText.includes("تاريخ الرحلة")){
                lines.push(`*${el.innerText.trim()}*`);
            } else {
                lines.push(el.innerText.trim());
            }
        }
    });
    navigator.clipboard.writeText(lines.join("\n")).then(()=>showToast("✅ تم نسخ العرض"));
}
</script>
</body>
</html>
