<!DOCTYPE html>
<html lang="si">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CineMoviez - Your Movie Universe</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;800&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}
body{background:#0f0f0f;color:#fff}
a{color:#fff;text-decoration:none}
header{position:sticky;top:0;z-index:100;background:rgba(0,0,0,.9);backdrop-filter:blur(10px);padding:15px 5%;display:flex;align-items:center;justify-content:space-between}
.logo{font-size:26px;font-weight:800;color:#e50914}
.logo span{color:#fff}
nav{display:flex;gap:20px}
nav a{font-size:14px;opacity:.8}
nav a:hover{color:#e50914;opacity:1}
.search-box{display:flex;background:#222;border-radius:30px;overflow:hidden}
.search-box input{background:transparent;border:0;outline:0;color:#fff;padding:10px 15px;width:200px}
.search-box button{background:#e50914;border:0;color:#fff;padding:10px 18px;cursor:pointer;font-weight:600}
.hero{background:linear-gradient(to right,rgba(0,0,0,.9),rgba(0,0,0,.3)),url('https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?w=1200');background-size:cover;background-position:center;padding:90px 5%}
.hero h1{font-size:48px;line-height:1.1;max-width:600px}
.hero h1 span{color:#e50914}
.hero p{margin:15px 0 25px;color:#ccc;max-width:500px}
.btn{padding:12px 25px;border-radius:30px;border:0;cursor:pointer;font-weight:700;font-size:15px}
.btn-red{background:#e50914;color:#fff}
.btn-white{background:#fff;color:#000;margin-left:10px}
.categories{padding:20px 5%;display:flex;gap:10px;flex-wrap:wrap}
.cat{background:#1f1f1f;border:1px solid #333;padding:8px 18px;border-radius:20px;cursor:pointer;font-size:13px}
.cat.active,.cat:hover{background:#e50914;border-color:#e50914}
.section{padding:20px 5%}
.section h2{margin-bottom:15px;font-size:22px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(170px,1fr));gap:18px}
.card{background:#1a1a1a;border-radius:12px;overflow:hidden;cursor:pointer;transition:.3s}
.card:hover{transform:translateY(-6px);box-shadow:0 10px 30px rgba(229,9,20,.3)}
.card img{width:100%;height:250px;object-fit:cover}
.card-body{padding:12px}
.card-body h3{font-size:14px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.card-body p{font-size:12px;color:#aaa;margin-top:4px}
.badge{display:inline-block;background:#e50914;font-size:11px;padding:3px 8px;border-radius:5px;margin-top:8px}
.badge.green{background:#22c55e}
.watchlist-btn{width:100%;margin-top:10px;background:#222;color:#fff;border:0;padding:8px;border-radius:8px;cursor:pointer}
.watchlist-btn.saved{background:#e50914}
/* Modal */
.modal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.85);z-index:200;align-items:center;justify-content:center;padding:20px}
.modal.open{display:flex}
.modal-box{background:#1a1a1a;border-radius:15px;max-width:800px;width:100%;overflow:hidden;display:flex;flex-wrap:wrap}
.modal-box img{width:300px;object-fit:cover}
.modal-info{padding:25px;flex:1;min-width:280px}
.modal-info h2{font-size:28px}
.modal-info p{color:#bbb;font-size:14px;margin:12px 0;line-height:1.6}
.close{position:absolute;top:20px;right:25px;font-size:30px;cursor:pointer}
footer{text-align:center;padding:30px;color:#777;font-size:13px;border-top:1px solid #222;margin-top:30px}
@media(max-width:700px){
  nav{display:none}
  .hero h1{font-size:32px}
  .search-box input{width:120px}
  .modal-box img{width:100%;height:250px}
}
</style>
</head>
<body>

<header>
  <div class="logo">Cine<span>Moviez</span></div>
  <nav>
    <a href="#" onclick="filterCat('All')">Home</a>
    <a href="#" onclick="filterCat('Action')">Movies</a>
    <a href="#" onclick="filterCat('Drama')">TV Shows</a>
    <a href="#" onclick="showWatchlist()">My List ❤️</a>
  </nav>
  <div class="search-box">
    <input id="searchInput" placeholder="Movie hoyanna..." onkeyup="searchMovie()">
    <button onclick="searchMovie()">Search</button>
  </div>
</header>

<div class="hero">
  <h1>Watch Your Favourite <span>Movies</span> In 4K HD</h1>
  <p>Hollywood, Bollywood, Korean, Sinhala - okkoma ekama thanakin. Buffering nathuwa, free!</p>
  <button class="btn btn-red" onclick="scrollToMovies()">▶ Watch Now</button>
  <button class="btn btn-white" onclick="filterCat('Trending')">🔥 Trending</button>
</div>

<div class="categories" id="cats">
  <div class="cat active" onclick="filterCat('All',this)">All</div>
  <div class="cat" onclick="filterCat('Action',this)">🍿 Action</div>
  <div class="cat" onclick="filterCat('Comedy',this)">😂 Comedy</div>
  <div class="cat" onclick="filterCat('Horror',this)">👻 Horror</div>
  <div class="cat" onclick="filterCat('Romance',this)">💘 Romance</div>
  <div class="cat" onclick="filterCat('Sci-Fi',this)">🚀 Sci-Fi</div>
  <div class="cat" onclick="filterCat('Drama',this)">🎞️ Drama</div>
  <div class="cat" onclick="filterCat('Trending',this)">🔥 Trending</div>
</div>

<div class="section" id="moviesSection">
  <h2 id="sectionTitle">🎬 Trending Now</h2>
  <div class="grid" id="movieGrid"></div>
</div>

<div class="modal" id="movieModal">
  <div class="close" onclick="closeModal()">✖</div>
  <div class="modal-box">
    <img id="mImg" src="">
    <div class="modal-info">
      <h2 id="mTitle"></h2>
      <p id="mMeta"></p>
      <p id="mDesc"></p>
      <button class="btn btn-red" onclick="alert('Streaming Starting... Enjoy! 🎬')">▶ Watch in 4K</button>
      <button class="btn btn-white" onclick="toggleWatchlistFromModal()">❤️ Add to List</button>
    </div>
  </div>
</div>

<footer>
  Made with ❤️ by CineMoviez Team | © 2026 CineMoviez. All Rights Reserved.
</footer>

<script>
const movies = [
  {id:1,title:"Avengers: Endgame",cat:"Action",year:2019,rating:"8.4",quality:"4K",img:"https://image.tmdb.org/t/p/w500/or06FN3Dka5tukK1e9sl16pB3iy.jpg",desc:"Avengers la thaniyen Thanos ta viruddawa awasan satanata yanne. Universe eka beraganna puluwan weida?"},
  {id:2,title:"Interstellar",cat:"Sci-Fi",year:2014,rating:"8.7",quality:"4K",img:"https://image.tmdb.org/t/p/w500/gEU2QniE6E77NI6lCU6MxlNBvIx.jpg",desc:"Lokaya nas wenakota aluth lokayak hoyanna giya space gamanak. Adare kala walata wada balawath da?"},
  {id:3,title:"Joker",cat:"Drama",year:2019,rating:"8.2",quality:"1080p",img:"https://image.tmdb.org/t/p/w500/udDclJoHjfjb8Ekgsd4FDteOkCU.jpg",desc:"Gotham nagaraye thani wunu comedian kenek Joker wenna yana kathawa."},
  {id:4,title:"Money Heist - S5",cat:"Trending",year:2021,rating:"8.2",quality:"1080p",img:"https://image.tmdb.org/t/p/w500/reEMJA1uzscCbkpeRJeTT2bjqUp.jpg",desc:"Professor ge team eka Spain bank eka kollayak karanawa. Police la wata karala!"},
  {id:5,title:"Squid Game",cat:"Trending",year:2021,rating:"8.0",quality:"4K",img:"https://image.tmdb.org/t/p/w500/dDlEmu3EZ0Pgg93K2SVNLCjCSvE.jpg",desc:"Salli nathi 456 denek maranaya game ekakata set wenawa. Dinana kenata loku mudal thagiyak!"},
  {id:6,title:"The Conjuring",cat:"Horror",year:2013,rating:"7.5",quality:"1080p",img:"https://image.tmdb.org/t/p/w500/wVYREutTvI2tmxr6ujrHT704wGF.jpg",desc:"Aweem baya geyak gana parikshakayo dekak ena bhayanaka athdakeemak."},
  {id:7,title:"KGF Chapter 2",cat:"Action",year:2022,rating:"8.2",quality:"4K",img:"https://image.tmdb.org/t/p/w500/q6y0Go1tsGEsmtFryDOJo3dEmqu.jpg",desc:"Rocky KGF eke raja wenna hadana kathawa. Aditya Rao ta viruddawa loku satanak!"},
  {id:8,title:"Your Name",cat:"Romance",year:2016,rating:"8.4",quality:"1080p",img:"https://image.tmdb.org/t/p/w500/q719jXXEzOoYaps6babgKnONONX.jpg",desc:"Athmayak maru wunu dekak gana lassana Japanese love story ekak."},
  {id:9,title:"3 Idiots",cat:"Comedy",year:2009,rating:"8.4",quality:"1080p",img:"https://image.tmdb.org/t/p/w500/66AyoHb0s7Mf7iV6s5QyWzGnZy.jpg",desc:"College yaluwo thun denekge hina, dukai, yalu kamai gana kathawak."},
  {id:10,title:"John Wick 4",cat:"Action",year:2023,rating:"7.7",quality:"4K",img:"https://image.tmdb.org/t/p/w500/vZloFAK7NmvMGKE7VkF5UHaz0I.jpg",desc:"John Wick High Table eken berenna awasan satanata yanne."},
  {id:11,title:"Pathaan",cat:"Action",year:2023,rating:"6.0",quality:"4K",img:"https://image.tmdb.org/t/p/w500/gPbM0MK8CP8A174rmUwGsADNYKD.jpg",desc:"Indiawa beraganna SRK ge loku action film eka."},
  {id:12,title:"Wednesday",cat:"Trending",year:2022,rating:"8.5",quality:"1080p",img:"https://image.tmdb.org/t/p/w500/9PFonBhy4cQy7Jz20NpMygczOkv.jpg",desc:"Wednesday Addams ge school eke wenna rahassya maranaya gana series eka."},
];

let watchlist = JSON.parse(localStorage.getItem('cine_watchlist')||'[]');
let currentId = null;
let currentFilter = 'All';

function render(list){
  const grid = document.getElementById('movieGrid');
  grid.innerHTML = list.map(m=>`
    <div class="card" onclick="openModal(${m.id})">
      <img src="${m.img}" onerror="this.src='https://via.placeholder.com/300x400?text=${encodeURIComponent(m.title)}'">
      <div class="card-body">
        <h3>${m.title}</h3>
        <p>${m.year} • ⭐ ${m.rating} • ${m.cat}</p>
        <span class="badge">${m.quality}</span>
        <button class="watchlist-btn ${watchlist.includes(m.id)?'saved':''}" onclick="event.stopPropagation();toggleWatchlist(${m.id},this)">${watchlist.includes(m.id)?'❤️ Saved':'🤍 Watchlist'}</button>
      </div>
    </div>
  `).join('');
  if(list.length===0) grid.innerHTML = '<p style="color:#888">Movie ekak hambune na 😢</p>';
}

function filterCat(cat,el){
  currentFilter = cat;
  document.querySelectorAll('.cat').forEach(c=>c.classList.remove('active'));
  if(el) el.classList.add('active');
  document.getElementById('sectionTitle').innerText = cat==='All' ? '🎬 All Movies' : '🎬 '+cat+' Movies';
  if(cat==='All') render(movies);
  else render(movies.filter(m=>m.cat===cat));
}
function searchMovie(){
  const q = document.getElementById('searchInput').value.toLowerCase();
  render(movies.filter(m=>m.title.toLowerCase().includes(q)));
  document.getElementById('sectionTitle').innerText = '🔍 Search Result: '+q;
}
function openModal(id){
  const m = movies.find(x=>x.id===id);
  currentId = id;
  document.getElementById('mImg').src = m.img;
  document.getElementById('mTitle').innerText = m.title;
  document.getElementById('mMeta').innerText = `${m.year} • ⭐ ${m.rating} • ${m.cat} • ${m.quality}`;
  document.getElementById('mDesc').innerText = m.desc;
  document.getElementById('movieModal').classList.add('open');
}
function closeModal(){ document.getElementById('movieModal').classList.remove('open'); }
function toggleWatchlist(id,btn){
  if(watchlist.includes(id)) watchlist = watchlist.filter(x=>x!==id);
  else watchlist.push(id);
  localStorage.setItem('cine_watchlist',JSON.stringify(watchlist));
  render(movies.filter(m=> currentFilter==='All' || m.cat===currentFilter));
}
function toggleWatchlistFromModal(){ toggleWatchlist(currentId); closeModal(); }
function showWatchlist(){
  const list = movies.filter(m=>watchlist.includes(m.id));
  document.getElementById('sectionTitle').innerText = '❤️ My Watchlist';
  render(list);
}
function scrollToMovies(){ document.getElementById('moviesSection').scrollIntoView({behavior:'smooth'}); }

render(movies);
</script>
</body>
</html>