<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Attendance Tracker</title>  
  
<style>  
body{  
  font-family: Arial, sans-serif;  
  background:#0f172a;  
  color:#e5e7eb;  
  margin:0;  
  padding:10px;  
}  
h1,h2{  
  text-align:center;  
}  
.subject{  
  background:#111827;  
  margin:10px 0;  
  padding:10px;  
  border-radius:10px;  
}  
.subject h3{  
  margin:0 0 8px 0;  
}  
button{  
  padding:6px 12px;  
  margin:4px;  
  border:none;  
  border-radius:6px;  
  cursor:pointer;  
}  
.present{background:#16a34a;color:white;}  
.absent{background:#dc2626;color:white;}  
.reset{background:#334155;color:white;}  
.summary{  
  text-align:center;  
  margin-top:20px;  
  font-size:18px;  
}  
</style>  
</head>  
  
<body>  
  
<h1>📘 Attendance Tracker</h1>  
<h2>Semester 2</h2>  
  
<div id="subjects"></div>  
  
<div class="summary" id="summary"></div>  
  
<script>  
const subjects = [  
  "Physics",  
  "Mathematics-II",  
  "Data Structures Using C",  
  "Digital Logic Design",  
  "Electronics Engineering"  
];  
  
let data = JSON.parse(localStorage.getItem("attendance")) || {};  
  
function save(){  
  localStorage.setItem("attendance", JSON.stringify(data));  
}  
  
function render(){  
  const container = document.getElementById("subjects");  
  container.innerHTML = "";  
  
  subjects.forEach(sub => {  
    if(!data[sub]) data[sub]={p:0,a:0};  
  
    const div = document.createElement("div");  
    div.className="subject";  
    div.innerHTML=`  
      <h3>${sub}</h3>  
      <p>Present: ${data[sub].p} | Absent: ${data[sub].a}</p>  
      <button class="present" onclick="mark('${sub}','p')">Present</button>  
      <button class="absent" onclick="mark('${sub}','a')">Absent</button>  
      <button class="reset" onclick="resetSub('${sub}')">Reset</button>  
    `;  
    container.appendChild(div);  
  });  
  
  summary();  
}  
  
function mark(sub,type){  
  data[sub][type]++;  
  save();  
  render();  
}  
  
function resetSub(sub){  
  data[sub]={p:0,a:0};  
  save();  
  render();  
}  
  
function summary(){  
  let totalP=0,totalA=0;  
  Object.values(data).forEach(s=>{  
    totalP+=s.p;  
    totalA+=s.a;  
  });  
  document.getElementById("summary").innerText =  
    `Total Present: ${totalP} | Total Absent: ${totalA}`;  
}  
  
render();  
</script>  
  
</body>  
</html>  
