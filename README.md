# photo-collection-pro
Real Photo Search, Collection and ZIP Creator

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Photo Collection Pro</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101522;color:#fff;
 font-family:Arial,sans-serif
}
header{
 background:#172b48;padding:20px;text-align:center
}
header h2{margin:0;font-size:23px}
header p{color:#c6d9ed;margin-bottom:0}
main{max-width:1000px;margin:auto;padding:14px}
.card{
 background:#1b2638;border:1px solid #34445c;
 border-radius:12px;padding:15px;margin-bottom:15px
}
h3{margin:0 0 14px}
h4{margin-bottom:5px}
label{display:block;color:#cbd5e1;font-size:13px;margin:9px 0 5px}
input,select{
 width:100%;padding:12px;border-radius:7px;
 border:1px solid #526078;background:#fff;color:#111;
 font-size:15px
}
input[type=range]{padding:0;accent-color:#2495ff}
button{
 background:#1685ed;color:white;border:0;
 padding:12px 15px;border-radius:7px;
 font-size:14px;font-weight:bold;margin:5px 3px 5px 0;
 cursor:pointer
}
button.secondary{background:#46546a}
button.download{background:#119c65}
button:disabled{opacity:.5}
.row{display:flex;gap:10px}
.row>*{flex:1;min-width:0}
.status{color:#8ed4ff;font-size:13px;overflow-wrap:anywhere}
.results{
 display:grid;grid-template-columns:repeat(3,minmax(0,1fr));
 gap:9px;margin-top:12px
}
.result{
 background:#111c2c;padding:6px;border-radius:8px;
 border:1px solid #35445a;min-width:0
}
.result img{
 width:100%;height:115px;object-fit:cover;
 border-radius:5px;cursor:pointer
}
.result p{font-size:11px;overflow-wrap:anywhere}
.result button{width:100%;font-size:12px}
a{color:#75bdff}
#stage{
 position:relative;width:100%;aspect-ratio:1080/1180;
 background:#080808;overflow:hidden;
 border:1px solid #536078;touch-action:none
}
#mainImg{
 position:absolute;width:100%;height:100%;
 object-fit:cover;left:0;top:0;
 transform-origin:center;pointer-events:none;
 user-select:none
}
#circle{
 position:absolute;width:35%;height:35%;
 left:58%;top:58%;border:4px solid white;
 border-radius:50%;overflow:hidden;
 touch-action:none;cursor:move;
}
#circleImg{
 width:100%;height:100%;object-fit:cover;
 transform-origin:center;pointer-events:auto;
 user-select:none;touch-action:none
}
.controls{
 display:grid;grid-template-columns:1fr 1fr;gap:12px
}
.control{
 background:#111c2c;padding:10px;border-radius:8px
}
.small{font-size:12px;color:#aabbd0}
hr{border:0;border-top:1px solid #3b4960;margin:16px 0}
@media(max-width:500px){
 .results{grid-template-columns:repeat(2,minmax(0,1fr))}
 .row{gap:6px}
}
</style>
</head>

<body>

<header>
<h2>PHOTO COLLECTION PRO</h2>
<p>Real Character Photo Search & HD Editor</p>
</header>

<main>

<!-- MAIN SEARCH -->
<section class="card">
<h3>1. Main Photo Search</h3>

<label>Enter character names</label>
<input id="mainQuery"
 placeholder="Example: Paul Wesley and Ethan Peck">

<p class="small">
You can search one, two or three characters together.
</p>

<button onclick="searchImages('main')">
SEARCH MAIN PHOTOS
</button>

<p id="mainStatus" class="status">
Enter names and search for photos.
</p>

<div id="mainResults" class="results"></div>
</section>

<!-- CIRCLE SEARCH -->
<section class="card">
<h3>2. Circle Photo Search</h3>

<label>Enter character name or multiple names</label>
<input id="circleQuery"
 placeholder="Example: Paul Wesley and Ethan Peck">

<button onclick="searchImages('circle')">
SEARCH CIRCLE PHOTOS
</button>

<p id="circleStatus" class="status"></p>
<div id="circleResults" class="results"></div>
</section>

<!-- IMAGE DIMENSIONS -->
<section class="card">
<h3>3. Main Image Size</h3>

<div class="row">
<div>
<label>Width (Pixels)</label>
<input id="outW" type="number" value="1080" min="100" max="5000">
</div>
<div>
<label>Height (Pixels)</label>
<input id="outH" type="number" value="1180" min="100" max="5000">
</div>
</div>

<button onclick="updateDimensions()">APPLY SIZE</button>

<hr>

<h3>4. Circle Position & Size</h3>

<div class="controls">

<div class="control">
<label>Circle Size</label>
<input id="circleSize" type="range" min="10" max="75" value="35">
</div>

<div class="control">
<label>Circle Left / Right</label>
<input id="circleX" type="range" min="0" max="95" value="58">
</div>

<div class="control">
<label>Circle Top / Bottom</label>
<input id="circleY" type="range" min="0" max="95" value="58">
</div>

<div class="control">
<label>Circle Border</label>
<input id="circleBorder" type="range" min="0" max="20" value="4">
</div>

</div>

<p class="small">
You can also drag the circle directly in the preview.
</p>
</section>

<!-- EDITOR -->
<section class="card">
<h3>5. Live Photo Editor</h3>

<p class="small">
Drag the main photo to adjust its position.
Drag inside the circle to move its photo.
Drag the circle border to move the entire circle.
</p>

<div id="stage">
<img id="mainImg" alt="Main photo">
<div id="circle">
<img id="circleImg" alt="Circle photo">
</div>
</div>

<h4>Main Photo Zoom</h4>
<input id="mainZoom" type="range"
 min="1" max="5" step=".05" value="1">

<h4>Circle Photo Zoom</h4>
<input id="circleZoom" type="range"
 min="1" max="5" step=".05" value="1">

<div class="row">
<button class="secondary" onclick="resetMain()">
RESET MAIN
</button>
<button class="secondary" onclick="resetCircle()">
RESET CIRCLE
</button>
</div>

<button class="secondary" onclick="resetAll()">
RESET ALL SETTINGS
</button>

</section>

<!-- DOWNLOAD -->
<section class="card">
<h3>6. Download Final Image</h3>

<button class="download" onclick="downloadImage()">
DOWNLOAD HD PNG
</button>

<p id="downloadStatus" class="status">
Your final image will be exported in your selected dimensions.
</p>

</section>

<footer class="small" style="text-align:center;padding:15px">
PHOTO COLLECTION PRO
</footer>

</main>

<script>
const $=id=>document.getElementById(id);

let mainImage=null;
let circleImage=null;

let mainPan={x:0,y:0};
let circlePan={x:0,y:0};

let circlePosition={x:58,y:58};

let activePointers={};
let dragMode=null;
let last={x:0,y:0};

let searchCounter={main:0,circle:0};

// LOAD IMAGE
function loadImage(url){
 return new Promise((resolve,reject)=>{
  const img=new Image();
  img.crossOrigin="anonymous";
  img.onload=()=>resolve(img);
  img.onerror=reject;
  img.src=url;
 });
}

// SEARCH IMAGES USING WIKIMEDIA COMMONS
async function searchImages(which){

 const query=$(which+"Query").value.trim();

 if(!query){
  alert("Please enter character names first!");
  return;
 }

 const requestNumber=++searchCounter[which];

 say(which+"Status","Searching original photographs...");

 const results=$(which+"Results");
 results.innerHTML="";

 try{

  const params=new URLSearchParams({
   action:"query",
   generator:"search",
   gsrsearch:query,
   gsrnamespace:"6",
   gsrlimit:"50",
   prop:"imageinfo",
   iiprop:"url",
   iiurlwidth:"1000",
   format:"json",
   origin:"*"
  });

  const response=await fetch(
   "https://commons.wikimedia.org/w/api.php?"+params
  );

  if(!response.ok)throw new Error("Network error");

  const data=await response.json();

  if(requestNumber!==searchCounter[which])return;

  const pages=Object.values(data.query?.pages||{});

  if(!pages.length){
   say(which+"Status",
   "No photos found. Try another spelling or search term.");
   return;
  }

  let count=0;

  for(const page of pages){

   const info=page.imageinfo?.[0];
   if(!info?.thumburl)continue;

   const card=document.createElement("div");
   card.className="result";

   const image=document.createElement("img");
   image.src=info.thumburl;
   image.loading="lazy";
   image.alt=page.title;

   const title=document.createElement("p");
   title.textContent=page.title.replace("File:","");

   const select=document.createElement("button");
   select.textContent="USE THIS PHOTO";

   select.onclick=()=>selectPhoto(
    which,
    info.thumburl,
    info.url
   );

   card.append(image,title,select);
   results.appendChild(card);
   count++;
  }

  if(!count){
   say(which+"Status","No usable photos found.");
  }else{
   say(which+"Status",
    count+" photos found. Select the original photo you want.");
  }

 }catch(error){

  say(which+"Status",
   "Search failed. Check internet and try again.");

 }
}

// SELECT IMAGE
async function selectPhoto(which,thumbUrl,originalUrl){

 try{

  say(which+"Status","Loading selected photo...");

  const image=await loadImage(thumbUrl);

  if(which==="main"){
   mainImage=image;
   mainPan={x:0,y:0};
   $("mainImg").src=thumbUrl;
   $("mainZoom").value=1;
  }else{
   circleImage=image;
   circlePan={x:0,y:0};
   $("circleImg").src=thumbUrl;
   $("circleZoom").value=1;
  }

  updatePreview();

  say(which+"Status","Photo selected successfully!");

 }catch(error){

  say(which+"Status","Unable to load this photo.");

 }
}

function say(id,message){
 $(id).textContent=message;
}

// PREVIEW
function updatePreview(){

 $("mainImg").style.transform=
 `translate(${mainPan.x}px,${mainPan.y}px) scale(${$("mainZoom").value})`;

 $("circleImg").style.transform=
 `translate(${circlePan.x}px,${circlePan.y}px) scale(${$("circleZoom").value})`;

 const c=$("circle");

 c.style.width=$("circleSize").value+"%";
 c.style.height=$("circleSize").value+"%";

 c.style.left=$("circleX").value+"%";
 c.style.top=$("circleY").value+"%";

 c.style.borderWidth=$("circleBorder").value+"px";
}

// SIZE SETTINGS
function updateDimensions(){

 const w=+$("outW").value;
 const h=+$("outH").value;

 if(!w||!h||w<100||h<100||w>5000||h>5000){
  alert("Enter valid dimensions between 100 and 5000.");
  return;
 }

 $("stage").style.aspectRatio=w+"/"+h;

 say("downloadStatus","New image size applied: "+w+" × "+h);

}

// SLIDERS
[
 "mainZoom",
 "circleZoom",
 "circleSize",
 "circleX",
 "circleY",
 "circleBorder"
].forEach(id=>{
 $(id).addEventListener("input",updatePreview);
});

// RESET
function resetMain(){
 mainPan={x:0,y:0};
 $("mainZoom").value=1;
 updatePreview();
}

function resetCircle(){
 circlePan={x:0,y:0};
 $("circleZoom").value=1;
 updatePreview();
}

function resetAll(){

 resetMain();
 resetCircle();

 $("circleSize").value=35;
 $("circleX").value=58;
 $("circleY").value=58;
 $("circleBorder").value=4;

 updatePreview();
}

// DRAG EDITING
const stage=$("stage");
const circle=$("circle");

stage.addEventListener("pointerdown",e=>{

 if(e.target.closest("#circle")){

  if(e.target=== $("circleImg")){
   dragMode="circleImage";
  }else{
   dragMode="circlePosition";
  }

 }else{
  dragMode="main";
 }

 last={x:e.clientX,y:e.clientY};

 activePointers[e.pointerId]=true;

 stage.setPointerCapture(e.pointerId);

 e.preventDefault();

});

stage.addEventListener("pointermove",e=>{

 if(!activePointers[e.pointerId]||!dragMode)return;

 const dx=e.clientX-last.x;
 const dy=e.clientY-last.y;

 last={x:e.clientX,y:e.clientY};

 if(dragMode==="main"){

  mainPan.x+=dx;
  mainPan.y+=dy;

 }else if(dragMode==="circleImage"){

  circlePan.x+=dx;
  circlePan.y+=dy;

 }else if(dragMode==="circlePosition"){

  const rect=stage.getBoundingClientRect();

  let x=+$("circleX").value+dx/rect.width*100;
  let y=+$("circleY").value+dy/rect.height*100;

  $("circleX").value=Math.max(0,Math.min(95,x));
  $("circleY").value=Math.max(0,Math.min(95,y));

 }

 updatePreview();

});

function stopDrag(e){
 delete activePointers[e.pointerId];

 if(Object.keys(activePointers).length===0){
  dragMode=null;
 }
}

stage.addEventListener("pointerup",stopDrag);
stage.addEventListener("pointercancel",stopDrag);

// DRAW IMAGE WITH COVER
function drawCover(ctx,img,w,h,zoom,pan){

 const scale=Math.max(
  w/img.width,
  h/img.height
 )*zoom;

 const dw=img.width*scale;
 const dh=img.height*scale;

 const x=(w-dw)/2+pan.x;
 const y=(h-dh)/2+pan.y;

 ctx.drawImage(img,x,y,dw,dh);

}

// DOWNLOAD FINAL IMAGE
async function downloadImage(){

 if(!mainImage){
  alert("Please select a main photo first.");
  return;
 }

 const W=+$("outW").value;
 const H=+$("outH").value;

 if(!W||!H||W<100||H<100||W>5000||H>5000){
  alert("Invalid image dimensions.");
  return;
 }

 try{

  say("downloadStatus","Creating HD image...");

  const canvas=document.createElement("canvas");
  canvas.width=W;
  canvas.height=H;

  const ctx=canvas.getContext("2d");

  const rect=stage.getBoundingClientRect();

  const sx=W/rect.width;
  const sy=H/rect.height;

  ctx.fillStyle="#000";
  ctx.fillRect(0,0,W,H);

  // MAIN PHOTO
  ctx.save();
  ctx.scale(sx,sy);

  drawCover(
   ctx,
   mainImage,
   rect.width,
   rect.height,
   +$("mainZoom").value,
   mainPan
  );

  ctx.restore();

  // CIRCLE PHOTO
  if(circleImage){

   const size=+$("circleSize").value/100*rect.width;
   const left=+$("circleX").value/100*rect.width;
   const top=+$("circleY").value/100*rect.height;

   ctx.save();
   ctx.scale(sx,sy);

   ctx.beginPath();
   ctx.arc(
    left+size/2,
    top+size/2,
    size/2,
    0,
    Math.PI*2
   );
   ctx.clip();

   drawCover(
    ctx,
    circleImage,
    size,
    size,
    +$("circleZoom").value,
    circlePan
   );

   ctx.restore();

   // CIRCLE BORDER
   const border=+$("circleBorder").value;

   if(border>0){

    ctx.save();
    ctx.scale(sx,sy);

    ctx.beginPath();
    ctx.arc(
     left+size/2,
     top+size/2,
     size/2,
     0,
     Math.PI*2
    );

    ctx.lineWidth=border;
    ctx.strokeStyle="#ffffff";
    ctx.stroke();

    ctx.restore();
   }

  }

  canvas.toBlob(blob=>{

   if(!blob){
    say("downloadStatus","Image export failed.");
    return;
   }

   const url=URL.createObjectURL(blob);
   const link=document.createElement("a");

   link.href=url;
   link.download="Photo-Collection-Pro.png";
   link.click();

   setTimeout(()=>URL.revokeObjectURL(url),5000);

   say("downloadStatus",
    "HD image downloaded successfully! "+W+" × "+H);

  },"image/png");

 }catch(error){

  say("downloadStatus",
   "Download failed. Try another photo.");

 }

}

// INITIALIZE
updatePreview();

</script>

</body>
</html>
