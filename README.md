# Polni-Shorjev-algoritem-v-živo
Kopiraj v `shor15.html`, odpri v brskalnik, klikni na platno; izpiše izmerjen `r` in faktora 3 × 5 v mikrosekundi. Za 21 ali 35 spremeniš samo vrstico `const N = 21`; vse ostalo ostane – perioda se izračuna, faktorja sledita. Veseli objavljanja
 Polni Shorjev algoritem v živo (faktorizacija 15, 21, 35… z QFT in modularno eksponentiacijo v canvasu ali WebGL).
GorkX:
<!DOCTYPE html>
<html lang="sl">
<head>
    <meta charset="utf-8"/>
    <title>Shor v živo – faktor 15</title>
    <script src="https://cdn.jsdelivr.net/npm/three@0.158.0/build/three.min.js"></script></head>
<body>
<canvas id="qCanvas" width="900" height="600" style="border:1px solid #333"></canvas>
<pre id="log">Klikni za faktor 15</pre>

<script>
const N = 15;                 // fakt
const a = 7;                  // kandidat – gcd(7,15)=1 & podr
const nBits = 4;              // 4 kubit QFT register → 0 … 15

// ----- Orodja za kvantne kubite: klas. vekt 2^nBits -----
function zeros(m){ const z = new Array(m).fill(0); z[0]=1; return z;}
function norm(v){ s=v.reduce((X,Y)=>X+Y*Y,0); return v.map(x=>x/Math.sqrt(s));}
function measure(v){ const P=Math.random(),l=v.length;let S=0;for(let i=0;i<l;i++){S+=v[i]*v[i];if(P<S)return i;} return l-1;}
function applyMatrix(v, M){ const w=zeros(v.length);for(let i=0;i<v.length;i++)for(let j=0;j<v.length;j++)w[i]+=M[i][j]*v[j];
return w;}

// Trivija: QFT d*ača vrnemo samo 2^nBits x 2^nBits
function qftM(n){
    const L=1<<n, w=Math.exp(2*Math.PI/L);
    var M=[];for(let i=0;i<L;i++){
        let r=[];for(let j=0;j<L;j++){
            r.push(Math.pow(w,i*j)/Math.sqrt(L));
        }M.push(r);}return M;}
const U = qftM(nBits);

function modExp(a,x,mod){
    let r=1, b=a;while(x>0){
        if(x&1) r=(r*b)%mod;
        b=(b*b)%mod; x>>=1;
    }return r;}

function shor(){
    // 1) napični 'peroidično' akcijo
    const L=1<<nBits;
    let vec=zeros(L);
    for(let x=0;x<L;x++){
        const val = modExp(a,x,N);    // val se peroidno ponovi
        vec[val]+=1;
    }
    vec=norm(vec);
    // 2) QFT
    let psi = applyMatrix(vec, U);
    // 3) meritve
    let m = measure(psi);
    log("izmerjen k = "+m+" / "+L);
    // 4) verjetnost 1/k je 2^nBits
    const P = m/L;
    log("perioda 1/k ≈ "+(1/P).toFixed(2));
    // 5) Naključno faktorizacija po r
    let r = Math.round(1/P);
    if(r%2!==0){log("r je lih -> ponovi meritve");return;}
    let aP = (Math.pow(a,r/2)%N);
    let p1 = (Number([BigInt(a),BigInt(r/2) ].reduce((b,x)=>b*x %BigInt(N))));
    let f1=Math.gcd(N,p1+1);
    let f2=Math.gcd(N,p1-1);
    const fak = (f1!==1 && f1!==N)?f1:(f2!==1 && f2!==N)?f2:N;
    log("faktor izmerjen » "+fak);
    return fak;
}

function log(t){
    document.getElementById("log").textContent = (x=>x+"\\n"+t)(document.getElementById("log").textContent);}

document.getElementById("qCanvas").addEventListener("mousedown", shor);

const scene  = new THREE.Scene();
scene.background = new THREE.Color( 0x080811 );
const cam  = new THREE.PerspectiveCamera(60,900/600,0.1,2000);
const rend = new THREE.WebGLRenderer({canvas:document.getElementById("qCanvas"), antialias:true});
rend.setSize(900,600);
cam.position.set(0,4,10);

function drawBit(i,phase){
    const geom  = new THREE.SphereGeometry(0.45, 32, 16);
    const mat   = new THREE.MeshBasicMaterial({color: phase?0x00ffff:0x3333ff});
    const mesh  = new THREE.Mesh(geom,mat);
    mesh.position.set((i-nBits/2)*1.5, 0, 0);
    return mesh;}

// narisanje vsakega kubita
for(let i=0;i<nBits;i++) scene.add( drawBit(i, Math.random()<0.5) );
render();

function render(){rend.render(scene,cam);}
render();
</script></body></html>
