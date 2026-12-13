<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Kado Divisi Maintenance</title>
<meta name="claude:search" content="Halaman kado terima kasih untuk ketua dan wakil ketua Divisi Maintenance and Property E-Radio FEB UNAIR. Ada kotak kado, kartu apresiasi, bintang berisi pesan, album foto, surat, dan voucher photobooth bernuansa ungu biru.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Caveat:wght@600&family=Fredoka:wght@500;600&family=Nunito:wght@500;700&display=swap">
<style>
/* satu tampilan: langit senja ungu-biru, kertas lembut, bintang dan pita */
:root{--ink:#2f2a63;--soft:#6a65a0;--paper:#fffcff;--ungu:#8f7bea;--lilac:#d9ccff;--biru:#b9d9ff;--pink:#ffc9e4;--kuning:#ffe9a3;--shadow:rgba(72,54,160,.22);color-scheme:light}
html{background:#cfd3ff}
body{background:linear-gradient(180deg,#d9ccff 0%,#c6d4ff 55%,#b9e0ff 100%) fixed;color:var(--ink);font:500 16px/1.65 "Nunito",system-ui,sans-serif;min-height:100%;overflow-x:hidden}
main{position:relative;z-index:1;max-width:560px;margin:0 auto;padding-block:28px 56px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px))}
h1,h2,h3{font-family:"Fredoka",system-ui,sans-serif;font-weight:600;line-height:1.2;text-wrap:balance;margin:0}
h1{font-size:clamp(30px,8.5vw,44px)}h2{font-size:28px}h3{font-size:19px}
p{margin:0}
.view{display:flex;flex-direction:column;gap:22px;text-align:center;animation:masuk .6s ease-out}
[hidden]{display:none!important}
@keyframes masuk{from{transform:translateY(20px);filter:blur(5px)}}
.soft{color:var(--soft)}
.chip{align-self:center;background:var(--paper);border-radius:99px;padding:5px 16px;font:500 14px "Fredoka",sans-serif;box-shadow:0 4px 14px var(--shadow)}
.btn{align-self:center;display:inline-block;border:0;border-radius:99px;background:var(--ungu);color:#fff;padding:12px 24px;font:600 16px "Fredoka",sans-serif;text-decoration:none;cursor:pointer;box-shadow:0 6px 0 #6652c4}
.btn:active{translate:0 4px;box-shadow:0 2px 0 #6652c4}
.ghost{background:var(--paper);color:var(--ink);box-shadow:0 6px 0 #a9a2d8}
.nav{display:flex;flex-wrap:wrap;gap:14px;justify-content:center}
a:focus-visible,button:focus-visible,input:focus-visible{outline:3px solid var(--ink);outline-offset:3px}

#kado{align-self:center;position:relative;width:190px;height:190px;background:none;border:0;padding:0;cursor:pointer;margin-top:36px;animation:ayun 2.4s ease-in-out infinite}
#kado span{position:absolute;display:block}
.kotak{left:15px;bottom:0;width:160px;height:120px;border-radius:12px;background:linear-gradient(90deg,transparent 64px,var(--pink) 64px 96px,transparent 96px),var(--ungu);box-shadow:0 14px 26px var(--shadow)}
.tutup{left:3px;top:44px;width:184px;height:36px;border-radius:10px;background:linear-gradient(90deg,transparent 76px,var(--pink) 76px 108px,transparent 108px),#a996f5;transition:transform .7s cubic-bezier(.3,1.6,.5,1),opacity .7s}
.pita{top:-30px;left:52px;width:40px;height:30px;border:9px solid var(--pink);border-radius:50% 50% 8px 50%}
.pita+.pita{left:90px;border-radius:50% 50% 50% 8px}
#kado.buka{animation:none}
#kado.buka .tutup{transform:translate(70px,-130px) rotate(38deg);opacity:0}
@keyframes ayun{0%,100%{rotate:-3deg}50%{rotate:3deg;translate:0 -8px}}

.envs{display:flex;flex-direction:column;gap:20px}
.env{position:relative;display:block;overflow:hidden;background:var(--paper);color:var(--ink);text-decoration:none;border-radius:20px;padding:88px 14px 20px;box-shadow:0 10px 26px var(--shadow);transition:transform .25s}
.env:hover{transform:translateY(-5px) rotate(-1deg)}
.env::before{content:"";position:absolute;inset:0 0 auto;height:74px;background:var(--lilac);clip-path:polygon(0 0,100% 0,50% 100%)}
.env+.env::before{background:var(--biru)}
.seal{position:absolute;top:44px;left:calc(50% - 22px);width:44px;height:44px;border-radius:50%;background:var(--pink);display:grid;place-items:center;font-size:22px}
.env b{display:block;font:600 24px "Fredoka",sans-serif}

.cert{background:var(--paper);border-radius:26px;padding:12px;box-shadow:0 16px 36px var(--shadow)}
.cert>div{border:3px dotted var(--ungu);border-radius:18px;padding:28px 16px;display:flex;flex-direction:column;gap:12px;align-items:center}
.cert .nama{font:600 clamp(26px,7.5vw,34px)/1.25 "Fredoka",sans-serif;text-wrap:balance;background:linear-gradient(transparent 62%,var(--kuning) 62%);padding:0 6px}
.medali{width:72px;height:72px;border-radius:50%;background:var(--kuning);border:5px solid #fff;box-shadow:0 0 0 3px var(--ungu);display:grid;place-items:center;font-size:32px}
.sign{font:600 28px "Caveat",cursive}

.stars{display:grid;grid-template-columns:repeat(4,1fr);gap:8px}
.star{aspect-ratio:1;border:0;background:none;padding:0;cursor:pointer;animation:kelip 2s ease-in-out infinite}
.star::before{content:"";display:block;width:100%;height:100%;background:#fff;clip-path:polygon(50% 0,63% 33%,98% 35%,71% 58%,80% 93%,50% 73%,20% 93%,29% 58%,2% 35%,37% 33%)}
.star:nth-child(even){animation-delay:1s}
.star[aria-pressed=true]::before{background:#ffd75e}
@keyframes kelip{50%{scale:1.12}}
.catatan{background:var(--paper);border-radius:22px;padding:22px 18px;min-height:190px;display:flex;flex-direction:column;justify-content:center;gap:10px;box-shadow:0 10px 26px var(--shadow)}

.album{display:flex;overflow-x:auto;scroll-snap-type:x mandatory;gap:18px;padding:22px 8px 28px;scrollbar-width:none}
.pol{position:relative;flex:0 0 min(78%,300px);scroll-snap-align:center;margin:0;background:var(--paper);padding:12px 12px 14px;border-radius:6px;box-shadow:0 10px 22px var(--shadow);rotate:-2.5deg}
.pol:nth-child(even){rotate:2.5deg}
.pol::before{content:"";position:absolute;top:-11px;left:33%;width:34%;height:23px;background:rgba(185,217,255,.9);rotate:-4deg;z-index:1}
.pol:nth-child(even)::before{background:rgba(255,201,228,.9)}
.ph{aspect-ratio:4/5;background:var(--lilac);display:grid;place-items:center;overflow:hidden}
.ph img{width:100%;height:100%;object-fit:cover}
.pol figcaption{font:600 26px/1.15 "Caveat",cursive;padding-top:10px}

.letter{background:var(--paper) repeating-linear-gradient(transparent 0 31px,#e4deff 31px 32px);border-radius:18px;padding:26px 22px;text-align:left;font:600 23px/32px "Caveat",cursive;box-shadow:0 16px 36px var(--shadow)}
.letter p{margin-bottom:32px}.letter p:last-child{margin:0;text-align:right}
.voucher{position:relative;filter:drop-shadow(0 14px 18px var(--shadow));animation:melayang 3.5s ease-in-out infinite}
@keyframes melayang{50%{translate:0 -7px;rotate:.8deg}}
.v-atas{position:relative;overflow:hidden;display:flex;flex-direction:column;align-items:center;gap:8px;padding:20px 16px 22px;border-radius:24px 24px 0 0;color:#fff;background:radial-gradient(rgba(255,255,255,.22) 2px,transparent 2.5px) 0 0/18px 18px,linear-gradient(135deg,#6d55d9,#5f86e8)}
.v-atas::after{content:"";position:absolute;inset:0;background:linear-gradient(110deg,transparent 40%,rgba(255,255,255,.35) 50%,transparent 60%);transform:translateX(-100%);animation:kilau 3.5s infinite;pointer-events:none}
@keyframes kilau{60%,100%{transform:translateX(100%)}}
.v-pita{background:var(--kuning);color:var(--ink);font:600 13px "Fredoka",sans-serif;padding:4px 16px;border-radius:99px;rotate:-3deg}
.v-judul{font:600 clamp(44px,14vw,68px)/1 "Fredoka",sans-serif;letter-spacing:.06em;color:var(--kuning);text-shadow:0 4px 0 var(--ink)}
.v-foto{font-size:30px}
.v-sobek{height:28px;background:radial-gradient(circle at 0 50%,transparent 14px,var(--paper) 15px) left/51% 100% no-repeat,radial-gradient(circle at 100% 50%,transparent 14px,var(--paper) 15px) right/51% 100% no-repeat;position:relative}
.v-sobek::after{content:"";position:absolute;left:22px;right:22px;top:13px;border-top:3px dashed var(--ungu)}
.v-bawah{background:var(--paper);border-radius:0 0 24px 24px;padding:8px 20px 20px;display:flex;flex-direction:column;gap:12px}
.v-bawah dl{margin:0;display:flex;flex-direction:column;gap:6px}
.v-bawah dl div{display:flex;justify-content:space-between;gap:12px;text-align:left}
.v-bawah dt{color:var(--soft)}.v-bawah dd{margin:0;text-align:right;font-weight:700}
.v-syarat{font-size:13px;background:var(--lilac);border-radius:10px;padding:6px 10px}
.v-barcode{height:46px;background:repeating-linear-gradient(90deg,var(--ink) 0 2px,transparent 2px 5px,var(--ink) 5px 9px,transparent 9px 11px,var(--ink) 11px 12px,transparent 12px 16px)}
.v-kode{font:600 12px "Fredoka",sans-serif;letter-spacing:.2em}
.cal{display:grid;grid-template-columns:repeat(7,1fr);gap:6px}
.hari{font:600 13px "Fredoka",sans-serif}
.cal button{aspect-ratio:1;border:0;border-radius:12px;background:var(--paper);color:var(--ink);font:600 15px "Fredoka",sans-serif;cursor:pointer;padding:0}
.cal button[aria-pressed=true]{background:var(--ungu);color:#fff}
input{font:700 16px "Nunito",sans-serif;padding:12px 16px;border-radius:14px;border:2px solid var(--ungu);background:var(--paper);color:var(--ink);width:100%;box-sizing:border-box;text-align:center}
.apung{position:fixed;bottom:-40px;pointer-events:none;color:#fff;animation:naik 16s linear infinite}
@keyframes naik{to{transform:translateY(-120vh) rotate(180deg)}}
.conf{position:fixed;top:-20px;pointer-events:none;z-index:5;animation:jatuh 3s linear forwards}
@keyframes jatuh{to{transform:translateY(108vh) rotate(360deg)}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}.conf,.apung{display:none}}
body{margin:0}
</style>

</head>
<body>
<main>
<section class="view" id="v-home">
  <div class="chip">🎙️ E-Radio FEB UNAIR</div>
  <h1>Ada kado kecil buat Kak Evannove &amp; Kak Uais</h1>
  <button id="kado" aria-label="Buka kado"><span class="kotak"></span><span class="tutup"><span class="pita"></span><span class="pita"></span></span></button>
  <p class="soft">Ketuk kadonya yaa ✨</p>
</section>

<section class="view" id="v-pilih" hidden>
  <h2>Ini punya siapa?</h2>
  <p class="soft">Buka amplop sesuai nama Kakak.</p>
  <div class="envs" id="envs"></div>
</section>

<section class="view" id="v-person" hidden>
  <div class="cert"><div>
    <div class="medali">💜</div>
    <h2>Kartu Apresiasi</h2>
    <p class="soft">dengan penuh terima kasih, untuk</p>
    <div class="nama" id="nama"></div>
    <p>atas kerja dan dedikasinya sebagai<br><b id="jabatan"></b></p>
    <p id="pesan"></p>
    <div class="sign" id="ttd"></div>
  </div></div>
  <a class="btn" href="#bintang">Lanjut ⭐</a>
  <a class="btn ghost" href="#pilih">Kembali</a>
</section>

<section class="view" id="v-bintang" hidden>
  <h2>Empat bintang dari kami</h2>
  <p class="soft">Ketuk satu-satu yaa.</p>
  <div class="stars" id="stars"></div>
  <div class="catatan" aria-live="polite"><h3 id="bj">Pilih bintang pertama</h3><p id="bt">Ada yang mau kami sampaikan di tiap bintang.</p></div>
  <a class="btn" href="#album">Lihat album kita 📸</a>
</section>

<section class="view" id="v-album" hidden>
  <h2>Cerita kita</h2>
  <p class="soft">Geser fotonya ke samping.</p>
  <div class="album" id="album"></div>
  <div class="nav"><button class="btn ghost" id="prev" aria-label="Foto sebelumnya">←</button><button class="btn ghost" id="next" aria-label="Foto berikutnya">→</button></div>
  <a class="btn" href="#surat">Baca surat dari kami 💌</a>
</section>

<section class="view" id="v-surat" hidden>
  <article class="letter" id="surat"></article>
  <a class="btn" href="#voucher">Masih ada satu lagi 🎁</a>
</section>

<section class="view" id="v-voucher" hidden>
  <div class="voucher">
    <div class="v-atas">
      <span class="v-pita">★ SPECIAL GIFT ★</span>
      <p class="v-judul">VOUCHER</p>
      <h2>Photobooth Bareng</h2>
      <p class="v-foto" aria-hidden="true">📸 ✨ 🎞️</p>
    </div>
    <div class="v-sobek" aria-hidden="true"></div>
    <div class="v-bawah">
      <dl>
        <div><dt>Untuk</dt><dd>Kak Evannove &amp; Kak Uais</dd></div>
        <div><dt>Dari</dt><dd>Staff tersayang</dd></div>
        <div><dt>Berlaku</dt><dd>Februari 2027</dd></div>
      </dl>
      <p class="v-syarat">S&amp;K: wajib datang, wajib senyum, dilarang wacana 💜</p>
      <div class="v-barcode" aria-hidden="true"></div>
      <p class="v-kode">NO. MNP-022027</p>
    </div>
  </div>
  <p>Ketuk tanggal yang kamu bisa, lalu kirim ke grup.</p>
  <label for="siapa">Nama kamu</label>
  <input id="siapa" autocomplete="off">
  <div class="cal hari" aria-hidden="true"><span>Sen</span><span>Sel</span><span>Rab</span><span>Kam</span><span>Jum</span><span>Sab</span><span>Min</span></div>
  <div class="cal" id="cal"></div>
  <a class="btn" id="wa" target="_blank" rel="noopener">Kirim ke WhatsApp</a>
  <button class="btn ghost" id="salin">Salin teks</button>
  <p id="hasil" role="status"></p>
  <a class="btn ghost" href="#home">Ulang dari awal</a>
</section>
</main>

<script>
// ===== GANTI TULISAN DI SINI =====
// Ubah hanya yang ada di antara tanda kutip "...". Jangan hapus koma.
// Foto: taruh di folder "foto" dengan nama 1.jpg, 2.jpg, 3.jpg, dst.
const ISI = {
  orang: [
    { panggilan: "Kak Evannove", nama: "Evannove Raditya Hendrianto", jabatan: "Ketua Divisi Maintenance and Property", singkat: "Kadiv",
      pesan: "Terima kasih sudah memimpin kami dengan sabar, membimbing pelan-pelan, dan membuat kami merasa diterima." },
    { panggilan: "Kak Uais", nama: "Uais Sheva Alqarsani", jabatan: "Wakil Ketua Divisi Maintenance and Property", singkat: "Wakadiv",
      pesan: "Terima kasih sudah selalu ada, membantu dan membimbing kami, dan membuat divisi ini terasa nyaman." }
  ],
  bintang: [
    { judul: "Untuk kerja kerasnya", teks: "Makasih udah ngejalanin amanah ini sebaik mungkin, termasuk capek-capek yang mungkin nggak kami lihat." },
    { judul: "Untuk bimbingannya", teks: "Makasih udah ngajarin dan ngarahin kami, apalagi waktu kami masih bingung harus ngapain." },
    { judul: "Untuk penerimaannya", teks: "Makasih udah nerima kami apa adanya dan bikin kami merasa punya tempat di sini." },
    { judul: "Maaf yaa", teks: "Maaf kalau selama ini kami masih banyak kurangnya, kadang lambat atau kurang membantu." }
  ],
  // Tambah atau kurangi baris sesuai jumlah foto
  foto: [
    "awal kita kenal",
    "waktu lagi bareng-bareng",
    "capek, tapi seru",
    "salah satu hari favorit",
    "kita, apa adanya",
    "tulis cerita fotonya di sini"
  ],
  surat: [
    "Halo Kak Evannove dan Kak Uais,",
    "Nggak kerasa ya, kita udah sampai di sini. Kami cuma mau bilang makasih karena Kakak berdua udah jadi Kadiv dan Wakadiv kami.",
    "Makasih udah membimbing kami, sabar sama kami, dan menerima kami di divisi ini. Banyak hal yang kami pelajari dari Kakak berdua.",
    "Maaf kalau selama ini masih ada kekurangan dari kami. Semoga kebersamaan kita tetap jadi cerita yang hangat buat diingat.",
    "Sehat dan bahagia selalu yaa, Kak. Jangan lupain kami!"
  ],
  pengirim: "Staff Maintenance and Property"
};
</script>
<script>
const $=id=>document.getElementById(id);
const el=(tag,cls,text)=>{const e=document.createElement(tag);if(cls)e.className=cls;if(text)e.textContent=text;return e};
const acak=a=>a[Math.floor(Math.random()*a.length)];
function hujan(){for(let i=0;i<50;i++){const e=el("i","conf",acak(["💜","💙","✨","⭐","🌸"]));e.style.left=Math.random()*96+"vw";e.style.animationDelay=Math.random()+"s";e.style.fontSize=14+Math.random()*14+"px";document.body.appendChild(e);setTimeout(()=>e.remove(),4200)}}
for(let i=0;i<12;i++){const e=el("i","apung",acak(["✦","♡","✧"]));e.setAttribute("aria-hidden","true");e.style.left=Math.random()*96+"%";e.style.fontSize=16+Math.random()*20+"px";e.style.animationDelay=-Math.random()*16+"s";document.body.appendChild(e)}

$("kado").onclick=()=>{$("kado").classList.add("buka");hujan();setTimeout(()=>location.hash="pilih",1100)};
$("ttd").textContent="dari "+ISI.pengirim;
ISI.orang.forEach((o,i)=>{const a=el("a","env");a.href="#orang"+i;a.append(el("span","seal",i?"💙":"💜"),el("b","",o.panggilan),el("span","soft",o.singkat));$("envs").append(a)});

ISI.bintang.forEach((n,i)=>{const b=el("button","star");b.type="button";b.setAttribute("aria-label",n.judul);b.setAttribute("aria-pressed","false");
  b.onclick=()=>{b.setAttribute("aria-pressed","true");$("bj").textContent=n.judul;$("bt").textContent=n.teks;if(!document.querySelector('.star[aria-pressed=false]'))hujan()};$("stars").append(b)});

ISI.foto.forEach((cap,i)=>{
  const f=el("figure","pol"),ph=el("div","ph"),img=el("img"),ext=["jpg","jpeg","png","JPG"];let n=0;
  img.alt=cap;img.onerror=()=>{if(++n<ext.length)img.src=`foto/${i+1}.${ext[n]}`;else ph.textContent=`Foto ${i+1}`};
  img.src=`foto/${i+1}.jpg`;ph.append(img);f.append(ph,el("figcaption","",cap));$("album").append(f)});
const geser=d=>$("album").scrollBy({left:d*$("album").firstElementChild.offsetWidth,behavior:"smooth"});
$("prev").onclick=()=>geser(-1);$("next").onclick=()=>geser(1);

ISI.surat.forEach(t=>$("surat").append(el("p","",t)));
$("surat").append(el("p","","— "+ISI.pengirim));

const pilih=new Set();
const teks=()=>`Photobooth Februari 2027\n${$("siapa").value.trim()||"Aku"} bisa tanggal: ${[...pilih].sort((a,b)=>a-b).join(", ")||"(belum pilih)"}`;
const update=()=>{$("wa").href="https://wa.me/?text="+encodeURIComponent(teks())};
for(let d=1;d<=28;d++){const b=el("button","",String(d));b.type="button";b.setAttribute("aria-pressed","false");
  b.onclick=()=>{pilih.has(d)?pilih.delete(d):pilih.add(d);b.setAttribute("aria-pressed",pilih.has(d));update()};$("cal").append(b)}
$("siapa").oninput=update;update();
$("salin").onclick=()=>{const t=teks();(navigator.clipboard?navigator.clipboard.writeText(t):Promise.reject()).then(()=>$("hasil").textContent="Tersalin, tinggal tempel di grup.").catch(()=>$("hasil").textContent=t)};

function show(){
  const h=location.hash.slice(1),m=h.match(/^orang(\d)$/),o=m&&ISI.orang[m[1]];
  const all=["home","pilih","person","bintang","album","surat","voucher"];
  const v=o?"person":all.includes(h)&&h!=="person"?h:"home";
  for(const k of all)$("v-"+k).hidden=k!==v;
  if(v==="home")$("kado").classList.remove("buka");
  if(o){for(const k of ["nama","jabatan","pesan"])$(k).textContent=o[k]}
  if(o||v==="voucher")hujan();
  window.scrollTo(0,0)
}
addEventListener("hashchange",show);show();
</script>
</body>
</html>
