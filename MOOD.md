<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mood Journal</title>

<link href="https://fonts.googleapis.com/css2?family=Merriweather:wght@300;400;700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">

<style>
:root{
    --bg:#F9F7F2;
    --card:#FFFFFF;
    --text:#444;
    --shadow:0 4px 20px rgba(0,0,0,.05);

    --mood5:#FFD54F;
    --mood4:#81C784;
    --mood3:#90A4AE;
    --mood2:#FFB74D;
    --mood1:#E57373;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    background:var(--bg);
    font-family:'Inter',sans-serif;
    color:var(--text);
    padding:20px;
}

.container{
    max-width:900px;
    margin:auto;
}

header{
    text-align:center;
    margin-bottom:30px;
}

header h1{
    font-family:'Merriweather',serif;
    font-size:2.5rem;
    color:#2c3e50;
}

.subtitle{
    color:#777;
    margin-top:8px;
    font-style:italic;
}

.card{
    background:var(--card);
    padding:25px;
    border-radius:20px;
    box-shadow:var(--shadow);
    margin-bottom:25px;
}

.mood-section{
    text-align:center;
}

.mood-label{
    display:block;
    margin-bottom:15px;
    font-weight:600;
}

.mood-options{
    display:flex;
    justify-content:center;
    gap:12px;
    flex-wrap:wrap;
}

.mood-btn{
    border:none;
    background:#f2f2f2;
    border-radius:15px;
    width:90px;
    padding:12px;
    cursor:pointer;
    transition:.2s;
}

.mood-btn:hover{
    transform:translateY(-4px);
}

.mood-btn.selected{
    transform:scale(1.05);
    border:2px solid #333;
}

.emoji{
    font-size:1.8rem;
    display:block;
}

.mood-text{
    font-size:.75rem;
    margin-top:5px;
}

textarea{
    width:100%;
    height:130px;
    margin-top:20px;
    padding:18px;
    border-radius:15px;
    border:1px solid #ddd;
    resize:none;
    font-size:1rem;
    font-family:'Merriweather',serif;
    background:#fafafa;
    outline:none;
}

textarea:focus{
    border-color:#999;
    background:#fff;
}

.save-btn{
    width:100%;
    margin-top:15px;
    padding:14px;
    border:none;
    border-radius:12px;
    background:#2c3e50;
    color:white;
    font-size:1rem;
    cursor:pointer;
    transition:.2s;
}

.save-btn:hover{
    background:#34495e;
}

.dashboard{
    display:grid;
    grid-template-columns:220px 1fr;
    gap:20px;
}

@media(max-width:700px){
    .dashboard{
        grid-template-columns:1fr;
    }
}

.stats-box,
.calendar-container{
    background:var(--card);
    border-radius:20px;
    padding:20px;
    box-shadow:var(--shadow);
}

.stat-item{
    margin-bottom:20px;
}

.stat-value{
    font-size:1.8rem;
    font-weight:700;
    color:#2c3e50;
}

.stat-label{
    font-size:.9rem;
    color:#777;
}

.calendar-header{
    display:flex;
    justify-content:space-between;
    align-items:center;
    margin-bottom:20px;
}

.month-title{
    font-weight:700;
    font-size:1.1rem;
}

.calendar-grid{
    display:grid;
    grid-template-columns:repeat(7,1fr);
    gap:6px;
}

.day-name{
    text-align:center;
    font-size:.75rem;
    color:#888;
}

.day-cell{
    aspect-ratio:1;
    display:flex;
    align-items:center;
    justify-content:center;
    border-radius:10px;
    background:#f3f3f3;
    cursor:pointer;
    transition:.2s;
    font-size:.9rem;
}

.day-cell:hover{
    transform:scale(1.05);
}

.empty{
    background:transparent;
    cursor:default;
}

.note-viewer{
    margin-top:20px;
    padding:15px;
    background:#fafafa;
    border-left:4px solid #ccc;
    border-radius:10px;
    display:none;
}

.note-viewer.active{
    display:block;
}

.note-viewer strong{
    display:block;
    margin-bottom:8px;
}

.footer{
    text-align:center;
    margin-top:25px;
    color:#999;
    font-size:.8rem;
}
</style>
</head>

<body>

<div class="container">

<header>
    <h1>Mood Journal</h1>
    <div class="subtitle">
        hidup emang random cuyy 😭 jadi tulis aja dulu
    </div>
</header>

<div class="card">

<div class="mood-section">
<span class="mood-label">Mood hari ini?</span>

<div class="mood-options">

<button class="mood-btn" data-mood="5" onclick="selectMood(5)">
<span class="emoji">😁</span>
<span class="mood-text">Luar Biasa</span>
</button>

<button class="mood-btn" data-mood="4" onclick="selectMood(4)">
<span class="emoji">😊</span>
<span class="mood-text">Baik</span>
</button>

<button class="mood-btn" data-mood="3" onclick="selectMood(3)">
<span class="emoji">😐</span>
<span class="mood-text">Biasa</span>
</button>

<button class="mood-btn" data-mood="2" onclick="selectMood(2)">
<span class="emoji">🙁</span>
<span class="mood-text">Kurang</span>
</button>

<button class="mood-btn" data-mood="1" onclick="selectMood(1)">
<span class="emoji">😩</span>
<span class="mood-text">Berat</span>
</button>

</div>
</div>

<textarea id="noteInput" placeholder="curhat sini aja, manusia emg suka overthinking 😹"></textarea>

<button class="save-btn" onclick="saveEntry()">
Simpan Catatan
</button>

</div>

<div class="dashboard">

<div class="stats-box">

<div class="stat-item">
<div class="stat-value" id="totalNotes">0</div>
<div class="stat-label">Total Catatan</div>
</div>

<div class="stat-item">
<div class="stat-value" id="currentStreak">0</div>
<div class="stat-label">Hari Nulis</div>
</div>

<div class="stat-item">
<div class="stat-value" id="topMood">-</div>
<div class="stat-label">Mood Favorit</div>
</div>

</div>

<div class="calendar-container">

<div class="calendar-header">
<span class="month-title" id="monthTitle"></span>
</div>

<div class="calendar-grid" id="calendarGrid"></div>

<div class="note-viewer" id="noteViewer">
<strong id="viewerDate"></strong>
<p id="viewerText"></p>
</div>

</div>

</div>

<div class="footer">
Mood Journal by Rich_jr
</div>

</div>

<script>
let selectedMood = null;

const notes = JSON.parse(localStorage.getItem("moodJournal")) || {};

function selectMood(mood){
    selectedMood = mood;

    document.querySelectorAll('.mood-btn').forEach(btn=>{
        btn.classList.remove('selected');
    });

    document.querySelector(`[data-mood="${mood}"]`).classList.add('selected');
}

function saveEntry(){

    const note = document.getElementById('noteInput').value;

    if(!selectedMood){
        alert("pilih mood dulu goblok 😭");
        return;
    }

    const today = new Date().toISOString().split('T')[0];

    notes[today] = {
        mood:selectedMood,
        note:note
    };

    localStorage.setItem("moodJournal", JSON.stringify(notes));

    document.getElementById('noteInput').value = '';

    selectedMood = null;

    document.querySelectorAll('.mood-btn').forEach(btn=>{
        btn.classList.remove('selected');
    });

    renderCalendar();
    updateStats();

    alert("catatan berhasil disimpan cuy 😹");
}

function renderCalendar(){

    const calendarGrid = document.getElementById('calendarGrid');
    const monthTitle = document.getElementById('monthTitle');

    calendarGrid.innerHTML = '';

    const now = new Date();

    const year = now.getFullYear();
    const month = now.getMonth();

    const monthNames = [
        "Januari","Februari","Maret","April","Mei","Juni",
        "Juli","Agustus","September","Oktober","November","Desember"
    ];

    monthTitle.textContent = `${monthNames[month]} ${year}`;

    const dayNames = ['Min','Sen','Sel','Rab','Kam','Jum','Sab'];

    dayNames.forEach(day=>{
        const el = document.createElement('div');
        el.className = 'day-name';
        el.textContent = day;
        calendarGrid.appendChild(el);
    });

    const firstDay = new Date(year, month, 1).getDay();
    const totalDays = new Date(year, month + 1, 0).getDate();

    for(let i=0;i<firstDay;i++){
        const empty = document.createElement('div');
        empty.className = 'day-cell empty';
        calendarGrid.appendChild(empty);
    }

    for(let day=1;day<=totalDays;day++){

        const cell = document.createElement('div');

        cell.className = 'day-cell';

        cell.textContent = day;

        const dateKey = `${year}-${String(month+1).padStart(2,'0')}-${String(day).padStart(2,'0')}`;

        if(notes[dateKey]){

            const mood = notes[dateKey].mood;

            cell.style.background = getMoodColor(mood);

            cell.style.fontWeight = 'bold';

            cell.onclick = ()=>{
                showNote(dateKey);
            };
        }

        calendarGrid.appendChild(cell);
    }
}

function getMoodColor(mood){

    switch(mood){
        case 5:
            return '#FFD54F';

        case 4:
            return '#81C784';

        case 3:
            return '#90A4AE';

        case 2:
            return '#FFB74D';

        case 1:
            return '#E57373';

        default:
            return '#f3f3f3';
    }
}

function showNote(date){

    const viewer = document.getElementById('noteViewer');

    viewer.classList.add('active');

    document.getElementById('viewerDate').textContent = date;

    document.getElementById('viewerText').textContent =
        notes[date].note || "(tidak ada catatan)";
}

function updateStats(){

    const total = Object.keys(notes).length;

    document.getElementById('totalNotes').textContent = total;

    document.getElementById('currentStreak').textContent = total;

    let moodCount = {};

    Object.values(notes).forEach(entry=>{
        moodCount[entry.mood] = (moodCount[entry.mood] || 0) + 1;
    });

    let favMood = '-';
    let max = 0;

    for(let mood in moodCount){

        if(moodCount[mood] > max){
            max = moodCount[mood];
            favMood = mood;
        }
    }

    const moodMap = {
        5:'😁',
        4:'😊',
        3:'😐',
        2:'🙁',
        1:'😩'
    };

    document.getElementById('topMood').textContent =
        moodMap[favMood] || '-';
}

renderCalendar();
updateStats();
</script>

</body>
</html>