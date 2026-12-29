<!doctype html>
<html lang="vi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Personal Planner 2027</title>
<meta name="claude:search" content="A Vietnamese personal planner for 2027 in a peony coral and pastel pink style. Track yearly goals, today's tasks, habits shown as roses under glass, a vinyl Pomodoro timer, mood, a photo vision board and a ten-area goal wheel.">
<link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,600;1,500&family=Be+Vietnam+Pro:wght@400;500;600&display=swap" rel="stylesheet">
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.3.1/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.3.1/umd/react-dom.production.min.js"></script>
<script>window.react = window.React</script>
<script src="https://cdn.jsdelivr.net/npm/lucide-react@0.383.0/dist/umd/lucide-react.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.5/babel.min.js"></script>
<style>
:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
body{background:#FFF9F7;color:#4A252B;font-family:'Be Vietnam Pro',sans-serif;margin:0}
.serif{font-family:Lora,Georgia,serif}
.card{background:rgba(255,239,241,.82);backdrop-filter:blur(10px);border:1px solid #fff;border-radius:28px;box-shadow:0 12px 32px rgba(255,122,112,.14);padding:20px}
.btn{background:#FF7A70;color:#4A252B;border-radius:999px;padding:8px 16px;font-weight:600;display:inline-flex;gap:6px;align-items:center}
.inp{background:#fff;border-radius:999px;padding:8px 14px;border:1px solid #ffd3d0;min-width:0;flex:1}
button:focus-visible,.inp:focus-visible{outline:2px solid #4A252B;outline-offset:2px}
.spin{animation:spin 4s linear infinite}
@media (prefers-reduced-motion:reduce){.spin{animation:none}}
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel" data-presets="react">
const {useState,useEffect}=React;
const {Home,Image,Target,CheckSquare,Flower2,BarChart3,Plus,X,Play,Pause,RotateCcw,Upload,Sparkles}=LucideReact;

function useStore(key,init){
  const [v,set]=useState(()=>{try{const s=localStorage.getItem('peony27:'+key);return s?JSON.parse(s):init}catch{return init}});
  useEffect(()=>{try{localStorage.setItem('peony27:'+key,JSON.stringify(v))}catch{alertFull()}},[v]);
  return [v,set];
}
const alertFull=()=>{const e=document.getElementById('warn');if(e)e.textContent='Không lưu được: bộ nhớ trình duyệt đầy hoặc bị chặn.'};
const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,5);
const dayKey=(d=new Date())=>[d.getFullYear(),d.getMonth()+1,d.getDate()].join('-');

const AREAS=['Sự nghiệp','Tài chính','Sức khỏe thể chất','Mối quan hệ','Phát triển bản thân','Sức khỏe tinh thần','Học tập','Môi trường sống','Cộng đồng','Niềm vui'];
const SAMPLE=['Đọc 12 cuốn sách','Lập quỹ dự phòng','Tập thể dục 3 buổi/tuần','Gọi về nhà mỗi tuần','Học một kỹ năng mới','Viết nhật ký','Đạt chứng chỉ ngoại ngữ','Dọn góc học tập','Tham gia tình nguyện','Đi một chuyến du lịch'];
const initGoals=SAMPLE.map((t,i)=>[{id:'g'+i,text:t,done:false}]);

function Ring({pct,sub}){
  return <div className="relative w-40 h-40 mx-auto rounded-full grid place-items-center" style={{background:`conic-gradient(#FF7A70 ${pct}%,#fff 0)`}}>
    <div className="w-32 h-32 rounded-full grid place-content-center text-center" style={{background:'#FFF9F7'}}>
      <b className="serif text-4xl">{pct}%</b><span className="text-xs">{sub}</span>
    </div></div>;
}

function AddRow({onAdd,placeholder}){
  const [t,setT]=useState('');
  const add=()=>{if(t.trim()){onAdd(t.trim());setT('')}};
  return <div className="flex gap-2 mt-3">
    <input className="inp" value={t} placeholder={placeholder} aria-label={placeholder} onChange={e=>setT(e.target.value)} onKeyDown={e=>e.key==='Enter'&&!e.nativeEvent.isComposing&&add()}/>
    <button className="btn" onClick={add} aria-label="Thêm"><Plus size={18}/></button></div>;
}

function CheckList({items,setItems,placeholder,empty}){
  return <div>
    {!items.length&&<p className="text-sm py-2">{empty}</p>}
    <ul className="max-h-56 overflow-auto">{items.map(x=><li key={x.id} className="flex items-center gap-3 py-2 border-b border-white">
      <input type="checkbox" className="w-5 h-5 accent-[#FF7A70]" checked={x.done} onChange={()=>setItems(items.map(y=>y.id===x.id?{...y,done:!y.done,at:y.done?undefined:dayKey()}:y))}/>
      <span className={'flex-1 break-words min-w-0 '+(x.done?'line-through opacity-60':'')}>{x.text}</span>
      <button aria-label="Xóa" onClick={()=>setItems(items.filter(y=>y.id!==x.id))}><X size={16}/></button></li>)}</ul>
    <AddRow placeholder={placeholder} onAdd={text=>setItems([...items,{id:uid(),text,done:false}])}/></div>;
}

function Rose({n}){
  const s=n===0?0:Math.min(1,.45+n*.08);
  return <svg viewBox="0 0 80 110" className="w-20 mx-auto">
    <path d="M12 94V42a28 30 0 0 1 56 0v52" fill="#ffffffaa" stroke="#FF7A70" strokeWidth="1.5"/>
    <circle cx="40" cy="10" r="4" fill="#FBBF24"/>
    <path d="M40 94V58M40 76q-14-2-16-12q14 0 16 12" stroke="#5f8d63" strokeWidth="3" fill="#8fbf8f"/>
    {s?<g transform={`translate(40 52) scale(${s})`}>
      {[0,72,144,216,288].map(a=><ellipse key={a} rx="11" ry="14" cy="-9" fill="#FF9C95" transform={`rotate(${a})`}/>)}
      <circle r="11" fill="#FF7A70"/><path d="M-5 0a5 5 0 1 1 5 5a3 3 0 1 1 0-6" fill="none" stroke="#fff" strokeWidth="1.5"/></g>
    :<ellipse cx="40" cy="55" rx="6" ry="9" fill="#FF9C95"/>}
    <rect x="8" y="94" width="64" height="10" rx="5" fill="#FBBF24"/></svg>;
}

function Garden(){
  const [habits,setHabits]=useStore('habits',initHabits);
  const today=dayKey();
  const toggle=h=>setHabits(habits.map(x=>x.id===h.id?{...x,days:x.days.includes(today)?x.days.filter(d=>d!==today):[...x.days,today]}:x));
  return <section className="card lg:col-span-3">
    <h2 className="serif text-2xl">Vườn thói quen</h2>
    <p className="text-sm">Chạm vào lồng kính khi hoàn thành hôm nay, hoa sẽ lớn dần.</p>
    <div className="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-6 gap-3 mt-3">{habits.map(h=>{const on=h.days.includes(today);return <div key={h.id} className="relative text-center">
      <button onClick={()=>toggle(h)} aria-pressed={on} className={'w-full rounded-3xl p-2 '+(on?'bg-white ring-2 ring-[#FF7A70]':'')}>
        <Rose n={h.days.length}/><div className="text-sm font-medium break-words">{h.name}</div><div className="text-xs">{h.days.length} ngày {on&&'✓'}</div></button>
      <button className="absolute top-0 right-0 p-1" aria-label={'Xóa '+h.name} onClick={()=>setHabits(habits.filter(x=>x.id!==h.id))}><X size={14}/></button></div>})}</div>
    <AddRow placeholder="Thói quen mới" onAdd={name=>setHabits([...habits,{id:uid(),name,days:[]}])}/></section>;
}

const FULL=25*60;
function Pomodoro({t,setT}){
  const [now,setNow]=useState(Date.now());
  useEffect(()=>{const i=setInterval(()=>setNow(Date.now()),500);return()=>clearInterval(i)},[]);
  const left=t.end?Math.max(0,Math.ceil((t.end-now)/1000)):t.left;
  useEffect(()=>{if(t.end&&left===0)setT({end:null,left:0})},[left,t.end]);
  const running=!!t.end&&left>0;
  const toggle=()=>{const n=Date.now();setNow(n);setT(running?{end:null,left}:{end:n+(left||FULL)*1000,left})};
  return <section className="card text-center">
    <h2 className="serif text-2xl">Pomodoro</h2>
    <div className={'w-40 h-40 mx-auto my-3 rounded-full grid place-items-center '+(running?'spin':'')} style={{background:'repeating-radial-gradient(circle,#4A252B 0 3px,#66363e 4px 5px)'}}>
      <div className="w-14 h-14 rounded-full grid place-items-center" style={{background:'conic-gradient(#FF7A70,#FBBF24,#FF7A70)'}}><i className="w-3 h-3 rounded-full bg-white"/></div></div>
    <div className="serif text-4xl tabular-nums">{String(Math.floor(left/60)).padStart(2,'0')}:{String(left%60).padStart(2,'0')}</div>
    <p className="text-sm h-5">{left===0?'Xong rồi, nghỉ 5 phút nhé!':''}</p>
    <div className="flex justify-center gap-2 mt-2">
      <button className="btn" onClick={toggle}>{running?<Pause size={16}/>:<Play size={16}/>}{running?'Tạm dừng':'Bắt đầu'}</button>
      <button className="btn" onClick={()=>setT({end:null,left:FULL})} aria-label="Đặt lại"><RotateCcw size={16}/></button></div></section>;
}

const MOODS=[['Bình yên','#9BCB9B','Bình yên'],['Hy vọng','#94BCE8','Hy vọng'],['Hạnh phúc','#FBBF24','Hạnh phúc'],['Năng lượng','#FF7A70','Năng lượng'],['Bất an','#BBA3DF','Bất an'],['Mệt mỏi','#B9AEB0','Mệt mỏi']];

function HomeTab({goals,tasks,setTasks,timer,setTimer}){
  const all=goals.flat(), done=all.filter(g=>g.done).length;
  const [moods,setMoods]=useStore('moods',{});
  const mood=moodOf(moods[dayKey()]);
  return <div className="grid lg:grid-cols-3 gap-5">
    <header className="lg:col-span-3 rounded-[36px] p-8 sm:p-12 relative overflow-hidden" style={{background:'linear-gradient(115deg,#FFD9DE,#FFB3AB 60%,#FFDFA0)'}}>
      <Flower2 className="absolute -right-6 -bottom-8 opacity-60 text-white" size={220} strokeWidth={.8}/>
      <h1 className="serif text-5xl sm:text-7xl relative">Nở rộ 2027</h1>
      <p className="serif italic text-lg mt-2 relative">Mỗi ngày chăm một chút, cả năm nở hoa.</p>
      <p className="text-sm mt-4 relative">{new Date().toLocaleDateString('vi-VN',{weekday:'long',day:'numeric',month:'long',year:'numeric'})}</p></header>
    <section className="card text-center"><h2 className="serif text-2xl mb-4">Mục tiêu năm</h2>
      <Ring pct={all.length?Math.round(done/all.length*100):0} sub={`${done}/${all.length} mục tiêu`}/>
      <p className="text-sm mt-4">Đánh dấu mục tiêu trong tab Vision.</p></section>
    <section className="card"><h2 className="serif text-2xl mb-2">Việc hôm nay</h2>
      <CheckList items={tasks} setItems={setTasks} placeholder="Thêm việc cần làm" empty="Chưa có việc nào. Thêm việc đầu tiên bên dưới."/></section>
    <Pomodoro t={timer} setT={setTimer}/>
    <Garden/>
    <section className="card lg:col-span-3"><h2 className="serif text-2xl">Hôm nay của bạn mang màu gì?</h2>
      <div className="flex flex-wrap gap-3 mt-4">{MOODS.map(([n,c,f])=><button key={n} aria-pressed={mood?.[0]===n} onClick={()=>setMoods({...moods,[dayKey()]:n})} className={'flex items-center gap-2 rounded-full px-4 py-2 bg-white border-2 '+(mood?.[0]===n?'border-[#FF7A70]':'border-transparent')}>
        <i className="w-6 h-6 rounded-full" style={{background:c}}/>{f}</button>)}</div>
      {mood&&<p className="mt-3 text-sm">Đã lưu: hôm nay là một ngày {mood[2].toLowerCase()}.</p>}</section></div>;
}

const TILES=[['🌸','Dịu dàng','#FFD9DE'],['✈️','Đi thật xa','#FFE9B8'],['📚','Học thật giỏi','#FFCFC9'],['🏡','Góc nhỏ xinh','#F6DDF0'],['💪','Khỏe mạnh','#DFF0DC'],['💌','Yêu thương','#FFD0DC']].map(([e,label,c],i)=>({id:'s'+i,e,label,c}));

function Board(){
  const [pics,setPics]=useStore('pics',TILES);
  const [bad,setBad]=useState({});
  const [msg,setMsg]=useState('');
  const add=url=>{if(!/^(https?:|data:image)/.test(url)){setMsg('Link cần bắt đầu bằng https://');return}setMsg('');setPics(p=>[...p,{id:uid(),url}])};
  const upload=e=>{const f=e.target.files[0];e.target.value='';if(!f)return;const img=new window.Image();const src=URL.createObjectURL(f);
    img.onload=()=>{const k=Math.min(1,600/Math.max(img.width,img.height));const c=document.createElement('canvas');c.width=img.width*k;c.height=img.height*k;const x=c.getContext('2d');x.fillStyle='#fff';x.fillRect(0,0,c.width,c.height);x.drawImage(img,0,0,c.width,c.height);add(c.toDataURL('image/jpeg',.8));URL.revokeObjectURL(src)};
    img.onerror=()=>setMsg('Không đọc được ảnh này, hãy thử file JPG hoặc PNG.');img.src=src};
  return <section className="card"><h2 className="serif text-2xl">Ảnh tầm nhìn ({pics.length})</h2>
    <div className="grid grid-cols-3 md:grid-cols-4 gap-2 mt-4 grid-flow-dense [&>figure:nth-child(6n+1)]:col-span-2 [&>figure:nth-child(6n+1)]:row-span-2">{pics.map(p=><figure key={p.id} className="relative aspect-square rounded-3xl overflow-hidden bg-white m-0">
      {p.url?(bad[p.id]?<p className="p-4 text-xs h-full grid place-items-center text-center">Không hiển thị được link này. Trang Artifact chặn ảnh từ web, hãy tải ảnh từ máy.</p>
        :<img src={p.url} alt="Ảnh tầm nhìn" className="w-full h-full object-cover" onError={()=>setBad(b=>({...b,[p.id]:1}))}/>)
        :<div className="h-full grid place-content-center text-center" style={{background:p.c}}><span className="text-5xl">{p.e}</span><figcaption className="serif mt-2">{p.label}</figcaption></div>}
      <button className="absolute top-2 right-2 bg-white rounded-full p-1.5" aria-label="Xóa ảnh" onClick={()=>setPics(pics.filter(x=>x.id!==p.id))}><X size={14}/></button></figure>)}</div>
    <AddRow placeholder="Dán link ảnh (https://…)" onAdd={add}/>
    <label className="btn mt-3 cursor-pointer"><Upload size={16}/>Tải ảnh từ máy<input type="file" accept="image/*" className="sr-only" onChange={upload}/></label>
    <p className="text-sm mt-2" role="status">{msg}</p></section>;
}

const pt=(r,a)=>[150+r*Math.cos(a),150+r*Math.sin(a)];
function slice(i,r){
  const a=(i*36-90+1)*Math.PI/180,b=((i+1)*36-90-1)*Math.PI/180;
  return `M${pt(58,a)}L${pt(r,a)}A${r} ${r} 0 0 1 ${pt(r,b)}L${pt(58,b)}A58 58 0 0 0 ${pt(58,a)}Z`;
}
function Wheel({goals,setGoals}){
  const [sel,setSel]=useState(0);
  const all=goals.flat();
  return <section className="card"><h2 className="serif text-3xl">Bánh xe mục tiêu</h2>
    <p className="text-sm">Chọn một lĩnh vực để xem và thêm mục tiêu nhỏ.</p>
    <div className="grid md:grid-cols-2 gap-6 mt-4">
      <div><svg viewBox="0 0 300 300" className="w-full max-w-sm mx-auto block">{AREAS.map((n,i)=>{const g=goals[i],r=g.length?g.filter(x=>x.done).length/g.length:0,[x,y]=pt(122,(i*36-72)*Math.PI/180);
        return <g key={n} role="button" tabIndex="0" aria-label={n} className="cursor-pointer" onClick={()=>setSel(i)} onKeyDown={e=>e.key==='Enter'&&setSel(i)}>
          <path d={slice(i,sel===i?150:142)} fill={sel===i?'#FFC4BF':'#fff'}/>{r>0&&<path d={slice(i,58+84*r)} fill="#FF7A70"/>}
          <text x={x} y={y+5} textAnchor="middle" fontSize="14" fontWeight="600" fill="#4A252B">{i+1}</text></g>})}
        <text x="150" y="152" textAnchor="middle" fontSize="28" className="serif" fill="#4A252B">{goals[sel].filter(g=>g.done).length}/{goals[sel].length}</text>
        <text x="150" y="172" textAnchor="middle" fontSize="9" fill="#4A252B">{AREAS[sel]}</text></svg>
        <div className="grid grid-cols-2 gap-2 mt-3">{AREAS.map((n,i)=><button key={n} aria-pressed={sel===i} onClick={()=>setSel(i)} className={'flex items-center gap-2 text-left text-xs rounded-full px-3 py-2 '+(sel===i?'bg-[#FF7A70] font-semibold':'bg-white')}><span>{String(i+1).padStart(2,'0')}</span><span className="flex-1">{n}</span><b>{goals[i].filter(g=>g.done).length}/{goals[i].length}</b></button>)}</div></div>
      <div><h3 className="serif text-xl flex gap-2 items-center"><Sparkles size={18} className="text-[#FBBF24]"/>{AREAS[sel]}</h3>
        <CheckList key={sel} items={goals[sel]} setItems={v=>setGoals(goals.map((g,i)=>i===sel?v:g))} placeholder="Thêm mục tiêu nhỏ" empty="Chưa có mục tiêu. Thêm một bước nhỏ nhé."/></div></div></section>;
}

const {ChevronLeft,ChevronRight}=LucideReact;

function shrink(file,done,fail){
  const img=new window.Image(),src=URL.createObjectURL(file);
  img.onload=()=>{const k=Math.min(1,600/Math.max(img.width,img.height)),c=document.createElement('canvas');c.width=img.width*k;c.height=img.height*k;const x=c.getContext('2d');x.fillStyle='#fff';x.fillRect(0,0,c.width,c.height);x.drawImage(img,0,0,c.width,c.height);URL.revokeObjectURL(src);done(c.toDataURL('image/jpeg',.8))};
  img.onerror=fail;img.src=src;
}

const step=(id,text,done=false)=>({id,text,done});
const initBig=[
  {id:'b1',title:'Đọc 12 cuốn sách',area:4,due:'2027-12-31',e:'📚',steps:[step('1','Lập danh sách sách',true),step('2','Đọc xong cuốn đầu tiên'),step('3','Viết cảm nhận')]},
  {id:'b2',title:'Tự tin nói tiếng Anh',area:6,due:'2027-09-30',e:'🗣️',steps:[step('1','Chọn tài liệu luyện nghe',true),step('2','Luyện nói 20 phút mỗi ngày'),step('3','Thu âm một bài nói')]}
];

function GoalsTab(){
  const [list,setList]=useStore('bigGoals',initBig);
  const [msg,setMsg]=useState('');
  const patch=(id,p)=>setList(l=>l.map(g=>g.id===id?{...g,...p}:g));
  const steps=list.flatMap(g=>g.steps);
  const achieved=list.filter(g=>g.steps.length&&g.steps.every(s=>s.done)).length;
  const pick=(id,e)=>{const f=e.target.files[0];e.target.value='';if(f)shrink(f,img=>{setMsg('');patch(id,{img})},()=>setMsg('Không đọc được ảnh này, hãy thử file JPG hoặc PNG.'))};
  return <div className="grid gap-5">
    <section className="card"><h2 className="serif text-3xl">Mục tiêu lớn</h2>
      <div className="grid grid-cols-3 gap-3 mt-4 text-center">{[[list.length,'Mục tiêu'],[achieved,'Đã đạt'],[steps.filter(s=>s.done).length+'/'+steps.length,'Bước đã xong']].map(([n,l])=><div key={l} className="bg-white rounded-3xl p-3"><b className="serif text-3xl">{n}</b><div className="text-xs">{l}</div></div>)}</div>
      <AddRow placeholder="Tên mục tiêu lớn mới" onAdd={title=>setList([{id:uid(),title,area:0,due:'2027-12-31',e:'🌷',steps:[]},...list])}/>
      <p className="text-sm mt-2" role="status">{msg}</p></section>
    <div className="grid lg:grid-cols-2 gap-5">{list.map(g=>{const pct=g.steps.length?Math.round(g.steps.filter(s=>s.done).length/g.steps.length*100):0;return <article key={g.id} className="card">
      <div className="h-40 rounded-3xl overflow-hidden relative grid place-items-center text-6xl" style={{background:'linear-gradient(135deg,#FFD9DE,#FFE9B8)'}}>
        {g.img?<img src={g.img} alt={g.title} className="w-full h-full object-cover"/>:g.e}
        <label className="btn absolute bottom-2 right-2 text-xs cursor-pointer"><Upload size={14}/>Đổi ảnh<input type="file" accept="image/*" className="sr-only" onChange={e=>pick(g.id,e)}/></label></div>
      <div className="flex gap-2 mt-3 items-start"><h3 className="serif text-xl flex-1 min-w-0 break-words">{g.title}</h3><button aria-label={'Xóa mục tiêu '+g.title} onClick={()=>setList(list.filter(x=>x.id!==g.id))}><X size={18}/></button></div>
      <div className="flex flex-wrap gap-2 mt-2 text-xs">
        <select aria-label="Lĩnh vực" className="bg-white rounded-full px-3 py-1.5" value={g.area} onChange={e=>patch(g.id,{area:+e.target.value})}>{AREAS.map((a,i)=><option key={a} value={i}>{a}</option>)}</select>
        <input type="date" aria-label="Hạn hoàn thành" className="bg-white rounded-full px-3 py-1.5" value={g.due} onChange={e=>patch(g.id,{due:e.target.value})}/></div>
      <div className="flex items-center gap-3 mt-3"><div className="h-3 flex-1 bg-white rounded-full overflow-hidden"><div className="h-full bg-[#FF7A70] transition-all" style={{width:pct+'%'}}/></div><b>{pct}%</b></div>
      <h4 className="font-semibold mt-3">Các bước thực hiện</h4>
      <CheckList items={g.steps} setItems={s=>patch(g.id,{steps:s})} placeholder="Thêm bước" empty="Chưa có bước nào. Thêm bước đầu tiên."/></article>})}</div></div>;
}

const WD=['CN','T2','T3','T4','T5','T6','T7'];
function ActionTab(){
  const [rows,setRows]=useStore('actions',initActions);
  const [mode,setMode]=useState('Tuần');
  const [cur,setCur]=useState(new Date());
  const y=cur.getFullYear(),m=cur.getMonth(),d=cur.getDate();
  const mon=d-(cur.getDay()+6)%7;
  const cols=mode==='Ngày'?[cur]:mode==='Tuần'?[0,1,2,3,4,5,6].map(i=>new Date(y,m,mon+i)):Array.from({length:new Date(y,m+1,0).getDate()},(_,i)=>new Date(y,m,i+1));
  const move=n=>setCur(mode==='Tháng'?new Date(y,m+n,1):new Date(y,m,d+n*(mode==='Tuần'?7:1)));
  const fmt=x=>x.getDate()+'/'+(x.getMonth()+1);
  const label=mode==='Ngày'?cur.toLocaleDateString('vi-VN'):mode==='Tuần'?fmt(cols[0])+' – '+fmt(cols[6])+'/'+cols[6].getFullYear():'Tháng '+(m+1)+'/'+y;
  const keys=cols.map(x=>dayKey(x)),total=rows.length*keys.length;
  const done=rows.reduce((s,r)=>s+keys.filter(k=>r.days.includes(k)).length,0);
  const wk=mode==='Tuần';
  const goal=wk?rows.reduce((s,r)=>s+(r.per||7),0):total;
  const got=wk?rows.reduce((s,r)=>s+Math.min(r.per||7,keys.filter(k=>r.days.includes(k)).length),0):done;
  const pct=goal?Math.round(got/goal*100):0;
  const toggle=(id,k)=>setRows(rows.map(r=>r.id===id?{...r,days:r.days.includes(k)?r.days.filter(x=>x!==k):[...r.days,k]}:r));
  return <section className="card">
    <h2 className="serif text-3xl">Tiến độ {mode.toLowerCase()}</h2>
    <div className="flex flex-wrap items-center gap-2 mt-3">{['Ngày','Tuần','Tháng'].map(x=><button key={x} aria-pressed={mode===x} onClick={()=>setMode(x)} className={'rounded-full px-4 py-2 '+(mode===x?'bg-[#FF7A70] font-semibold':'bg-white')}>{x}</button>)}
      <span className="flex-1"/>
      <button className="bg-white rounded-full p-2" aria-label="Trước" onClick={()=>move(-1)}><ChevronLeft size={18}/></button><b>{label}</b>
      <button className="bg-white rounded-full p-2" aria-label="Sau" onClick={()=>move(1)}><ChevronRight size={18}/></button>
      <button className="btn" onClick={()=>setCur(new Date())}>Hôm nay</button></div>
    <p className="text-sm mt-3">{got}/{goal} lượt hoàn thành ({pct}%)</p>
    <div className="h-3 bg-white rounded-full overflow-hidden mt-1"><div className="h-full bg-[#FF7A70] transition-all" style={{width:pct+'%'}}/></div>
    {wk?<WeekList {...{rows,setRows,cols,toggle}}/>:mode==='Tháng'?<MonthView key={label} {...{rows,cols,toggle}}/>:<div className="overflow-x-auto mt-4"><table className="w-full border-separate border-spacing-1 text-sm">
      <thead><tr><th className="sticky left-0 z-[1] bg-[#FFEFF1] text-left min-w-[9rem]">Công việc</th>{cols.map(x=><th key={dayKey(x)} className={'min-w-[2.5rem] rounded-xl '+(dayKey(x)===dayKey()?'bg-[#FBBF24]':'')}>{WD[x.getDay()]}<div className="text-xs font-normal">{x.getDate()}</div></th>)}</tr></thead>
      <tbody>{rows.map(r=><tr key={r.id}><th className="sticky left-0 z-[1] bg-[#FFEFF1] text-left font-medium max-w-[14rem]"><div className="flex items-center gap-2"><span className="flex-1 break-words min-w-0">{r.name}</span><button aria-label={'Xóa '+r.name} onClick={()=>setRows(rows.filter(z=>z.id!==r.id))}><X size={14}/></button></div></th>
        {cols.map(x=>{const k=dayKey(x),on=r.days.includes(k);return <td key={k}><button aria-pressed={on} aria-label={r.name+' ngày '+fmt(x)} onClick={()=>toggle(r.id,k)} className={'w-full h-10 rounded-xl font-bold '+(on?'bg-[#FF7A70]':'bg-white')}>{on?'✓':''}</button></td>})}</tr>)}</tbody></table></div>}
    {!rows.length&&<p className="text-sm">Chưa có công việc nào. Thêm công việc bên dưới.</p>}
    <AddRow placeholder="Thêm công việc" onAdd={name=>setRows([...rows,{id:uid(),name,days:[]}])}/></section>;
}

function WeekList({rows,setRows,cols,toggle}){
  const patch=(id,p)=>setRows(rows.map(r=>r.id===id?{...r,...p}:r));
  return <div className="mt-4">
    <div className="grid grid-cols-7 gap-1 sm:gap-2 text-center">{cols.map(x=><div key={dayKey(x)} className={'rounded-2xl py-2 '+(dayKey(x)===dayKey()?'bg-[#FBBF24]':'bg-white')}><div className="text-xs">{WD[x.getDay()]}</div><div className="serif text-xl">{String(x.getDate()).padStart(2,'0')}</div></div>)}</div>
    {rows.map(r=>{const per=r.per||7,n=cols.filter(x=>r.days.includes(dayKey(x))).length;return <div key={r.id} className="py-3 border-b-2 border-white">
      <div className="flex flex-wrap items-center gap-2">
        <b className="flex-1 min-w-[10rem] break-words">{r.name}</b>
        <select aria-label="Lĩnh vực" className="bg-white rounded-full px-2 py-1 text-xs" value={r.area??4} onChange={e=>patch(r.id,{area:+e.target.value})}>{AREAS.map((a,i)=><option key={a} value={i}>{a}</option>)}</select>
        <select aria-label="Số lần mỗi tuần" className="bg-white rounded-full px-2 py-1 text-xs" value={per} onChange={e=>patch(r.id,{per:+e.target.value})}>{[1,2,3,4,5,6,7].map(i=><option key={i} value={i}>{i} lần/tuần</option>)}</select>
        <span className={'text-xs rounded-full px-2 py-1 '+(n>=per?'bg-[#FBBF24] font-semibold':'')}>{n}/{per}, {n>=per?'đủ lượt':'linh hoạt'}</span>
        <button aria-label={'Xóa '+r.name} onClick={()=>setRows(rows.filter(z=>z.id!==r.id))}><X size={16}/></button></div>
      <div className="grid grid-cols-7 gap-1 sm:gap-2 mt-2">{cols.map(x=>{const k=dayKey(x);return <label key={k} className="flex flex-col sm:flex-row items-center justify-center gap-1 text-xs py-1 cursor-pointer"><span className={r.days.includes(k)?'line-through':''}>{WD[x.getDay()]}</span><input type="checkbox" className="w-5 h-5 accent-[#FF7A70]" checked={r.days.includes(k)} onChange={()=>toggle(r.id,k)}/></label>})}</div></div>})}</div>;
}

function VisionTab({goals,setGoals}){
  const [letter,setLetter]=useStore('letter','');
  const all=goals.flat(),done=all.filter(g=>g.done).length;
  return <div className="grid gap-5">
    <div className="grid lg:grid-cols-5 gap-5 items-start">
      <div className="lg:col-span-2 grid gap-5">
        <header className="rounded-[32px] p-8 min-h-[14rem] flex flex-col justify-end" style={{background:'linear-gradient(160deg,#FFDFA0,#FFB3AB 55%,#FFD9DE)'}}>
          <h1 className="serif text-5xl">Vision Board</h1><p className="serif italic mt-2">Những điều mình muốn thấy trong năm nay.</p></header>
        <section className="card"><h2 className="serif text-2xl">Gửi mình,</h2>
          <textarea aria-label="Thư gửi bản thân" rows="5" className="w-full mt-2 bg-white rounded-2xl p-3 border border-[#ffd3d0]" placeholder="Điều gì mình muốn nhớ khi nhìn lại năm nay?" value={letter} onChange={e=>setLetter(e.target.value)}/></section></div>
      <div className="lg:col-span-3"><Board/></div></div>
    <section className="card flex flex-wrap items-center gap-3"><h2 className="serif text-xl">Lĩnh vực cuộc sống</h2><span className="text-sm">{done}/{all.length} mục tiêu đã đạt</span>
      <div className="flex-1 min-w-[10rem] h-3 bg-white rounded-full overflow-hidden"><div className="h-full bg-[#FF7A70]" style={{width:(all.length?done/all.length*100:0)+'%'}}/></div></section>
    <Wheel goals={goals} setGoals={setGoals}/></div>;
}

function MonthView({rows,cols,toggle}){
  const [sel,setSel]=useState(()=>cols.find(x=>dayKey(x)===dayKey())||cols[0]);
  const k=dayKey(sel);
  return <div className="mt-4">
    <div className="grid grid-cols-7 gap-1 sm:gap-2 text-center">{['T2','T3','T4','T5','T6','T7','CN'].map(w=><b key={w} className="text-xs">{w}</b>)}
      {Array.from({length:(cols[0].getDay()+6)%7},(_,i)=><span key={'b'+i}/>)}
      {cols.map(x=>{const key=dayKey(x),n=rows.filter(r=>r.days.includes(key)).length,on=key===k;return <button key={key} aria-pressed={on} onClick={()=>setSel(x)} className={'rounded-2xl py-2 border-2 '+(on?'bg-[#FF7A70] ':rows.length&&n===rows.length?'bg-[#FBBF24] ':'bg-white ')+(key===dayKey()?'border-[#4A252B]':'border-transparent')}>
        <div className="font-semibold">{String(x.getDate()).padStart(2,'0')}</div><div className="text-xs">{n}/{rows.length}</div></button>})}</div>
    <h3 className="serif text-xl mt-5">Ngày {sel.toLocaleDateString('vi-VN')}</h3>
    {rows.map(r=><label key={r.id} className="flex items-center gap-3 bg-white rounded-2xl px-4 py-3 mt-2 cursor-pointer"><input type="checkbox" className="w-5 h-5 accent-[#FF7A70]" checked={r.days.includes(k)} onChange={()=>toggle(r.id,k)}/>
      <span className="flex-1 min-w-0 break-words"><b>{r.name}</b><span className="block text-xs">{AREAS[r.area??4]}, {r.per||7} lần/tuần</span></span></label>)}</div>;
}

const initHabits=['Uống đủ nước','Đọc sách','Ngủ trước 23h'].map((name,i)=>({id:'h'+i,name,days:[]}));
const initActions=['Học bài 1 tiếng','Tập thể dục','Ôn từ vựng'].map((name,i)=>({id:'a'+i,name,days:[]}));
const LEGACY=[['Hồng','#FF9EBB','Ngọt ngào'],['San hô','#FF7A70','Hứng khởi'],['Vàng','#FBBF24','Vui vẻ'],['Xanh lá','#9BCB9B','Bình yên'],['Xanh dương','#94BCE8','Trầm lắng'],['Tím','#BBA3DF','Mơ mộng']];
const moodOf=n=>MOODS.find(m=>m[0]===n)||LEGACY.find(m=>m[0]===n);
const parseK=k=>{const[y,m,d]=k.split('-').map(Number);return new Date(y,m-1,d)};
const next=(d,n=1)=>new Date(d.getFullYear(),d.getMonth(),d.getDate()+n);
function streak(days){const s=new Set(days);let d=new Date(),n=0;if(!s.has(dayKey(d)))d=next(d,-1);while(s.has(dayKey(d))){n++;d=next(d,-1)}return n}
function longest(days){const s=new Set(days);let best=0;s.forEach(k=>{if(s.has(dayKey(next(parseK(k),-1))))return;let d=parseK(k),n=0;while(s.has(dayKey(d))){n++;d=next(d)}best=Math.max(best,n)});return best}

function HabitsTab(){
  const [habits,setHabits]=useStore('habits',initHabits);
  const [moods,setMoods]=useStore('moods',{});
  const [notes,setNotes]=useStore('moodNotes',{});
  const [off,setOff]=useState(0),[mo,setMo]=useState(0),[adding,setAdding]=useState(false);
  const now=new Date(),today=dayKey();
  const mon=next(now,-((now.getDay()+6)%7)+off*7);
  const week=[0,1,2,3,4,5,6].map(i=>next(mon,i)),keys=week.map(x=>dayKey(x));
  const done=habits.reduce((a,h)=>a+keys.filter(k=>h.days.includes(k)).length,0);
  const toggle=(id,k)=>setHabits(habits.map(h=>h.id===id?{...h,days:h.days.includes(k)?h.days.filter(x=>x!==k):[...h.days,k]}:h));
  const first=new Date(now.getFullYear(),now.getMonth()+mo,1);
  const len=new Date(first.getFullYear(),first.getMonth()+1,0).getDate();
  const fmt=x=>x.getDate()+'/'+(x.getMonth()+1);
  const arrow=(f,I,l)=><button className="bg-white rounded-full p-2" aria-label={l} onClick={f}><I size={16}/></button>;
  return <div className="grid lg:grid-cols-2 gap-5">
    <header className="lg:col-span-2 rounded-[32px] p-8" style={{background:'linear-gradient(115deg,#FFD9DE,#FFB3AB,#FFDFA0)'}}><h1 className="serif text-5xl">Daily Rituals</h1><p className="serif italic mt-2">Chăm từng việc nhỏ mỗi ngày.</p></header>
    <section className="card lg:col-span-2 min-w-0">
      <div className="flex flex-wrap items-center gap-2"><h2 className="serif text-2xl flex-1">Nhịp thói quen</h2>
        {arrow(()=>setOff(off-1),ChevronLeft,'Tuần trước')}<b className="text-sm">{fmt(week[0])} – {fmt(week[6])}/{week[6].getFullYear()}</b>{arrow(()=>setOff(off+1),ChevronRight,'Tuần sau')}
        <button className="bg-white rounded-full px-3 py-2 text-sm" onClick={()=>setOff(0)}>Tuần này</button>
        <button className="btn" onClick={()=>setAdding(!adding)}><Plus size={16}/>Thói quen</button></div>
      {adding&&<AddRow placeholder="Tên thói quen mới" onAdd={name=>{setHabits([...habits,{id:uid(),name,days:[]}]);setAdding(false)}}/>}
      <p className="text-sm mt-3">{done}/{habits.length*7} lượt hoàn thành</p>
      <div className="h-3 bg-white rounded-full overflow-hidden"><div className="h-full bg-[#FF7A70]" style={{width:(habits.length?done/habits.length/7*100:0)+'%'}}/></div>
      <div className="overflow-x-auto mt-3"><table className="w-full border-separate border-spacing-1 text-sm">
        <thead><tr><th className="text-left min-w-[8rem]">Thói quen</th>{week.map(x=><th key={dayKey(x)} className={'min-w-[2.5rem] rounded-xl '+(dayKey(x)===today?'bg-[#FBBF24]':'')}>{WD[x.getDay()]}<div className="text-xs font-normal">{x.getDate()}</div></th>)}</tr></thead>
        <tbody>{habits.map(h=><tr key={h.id}><th className="text-left font-medium"><div className="flex gap-2 items-center"><span className="flex-1">{h.name}</span><button aria-label={'Xóa '+h.name} onClick={()=>setHabits(habits.filter(z=>z.id!==h.id))}><X size={14}/></button></div></th>
          {keys.map(k=>{const on=h.days.includes(k);return <td key={k}><button aria-pressed={on} aria-label={h.name+' '+k} disabled={parseK(k)>now} onClick={()=>toggle(h.id,k)} className={'w-full h-10 rounded-xl font-bold disabled:opacity-40 '+(on?'bg-[#FF7A70]':'bg-white')}>{on?'✓':''}</button></td>})}</tr>)}</tbody></table></div></section>
    <section className="card lg:col-span-2"><h2 className="serif text-2xl">Habit Garden</h2>
      <div className="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-6 gap-3 mt-3">{habits.map(h=>{const n=streak(h.days);return <div key={h.id} className="bg-white rounded-3xl p-3 text-center" style={{boxShadow:n?`0 0 ${Math.min(30,8+n*3)}px #ffb3ab`:'none'}}><Rose n={n}/><div className="text-sm font-medium break-words">{h.name}</div><div className="text-xs">{n} ngày liên tiếp</div></div>})}</div></section>
    <section className="card"><div className="flex items-center gap-2"><h2 className="serif text-xl flex-1">Tháng {first.getMonth()+1}/{first.getFullYear()}</h2>{arrow(()=>setMo(mo-1),ChevronLeft,'Tháng trước')}{arrow(()=>setMo(mo+1),ChevronRight,'Tháng sau')}</div>
      <div className="grid grid-cols-7 gap-1.5 mt-3 text-center text-sm">{['T2','T3','T4','T5','T6','T7','CN'].map(w=><b key={w} className="text-xs">{w}</b>)}
        {Array.from({length:(first.getDay()+6)%7},(_,i)=><span key={'b'+i}/>)}
        {Array.from({length:len},(_,i)=>{const k=dayKey(next(first,i)),m=moodOf(moods[k]);return <span key={k} title={(m?m[2]:'')+(notes[k]?': '+notes[k]:'')} className={'aspect-square rounded-full grid place-items-center border-2 '+(k===today?'border-[#4A252B]':'border-transparent')} style={{background:m?m[1]:'#fff'}}>{i+1}</span>})}</div></section>
    <section className="card"><h2 className="serif text-xl">Hôm nay của bạn mang màu gì?</h2>
      <div className="grid grid-cols-3 gap-2 mt-3">{MOODS.map(([n,c,f])=><button key={n} aria-pressed={moods[today]===n} onClick={()=>setMoods({...moods,[today]:n})} className={'bg-white rounded-2xl p-3 text-sm border-2 '+(moods[today]===n?'border-[#4A252B]':'border-transparent')}><i className="block w-8 h-8 mx-auto mb-1 rounded-full" style={{background:c}}/>{f}</button>)}</div>
      <textarea aria-label="Ghi chú tâm trạng" rows="3" maxLength="200" placeholder="Ghi chú ngắn cho hôm nay" className="w-full mt-3 bg-white rounded-2xl p-3" value={notes[today]||''} onChange={e=>setNotes({...notes,[today]:e.target.value})}/></section></div>;
}

function Dashboard(){
  const [habits]=useStore('habits',initHabits),[actions]=useStore('actions',initActions),[tasks]=useStore('tasks',[]);
  const [goals]=useStore('goals',initGoals),[big]=useStore('bigGoals',initBig),[moods]=useStore('moods',{});
  const [year,setYear]=useState(new Date().getFullYear());
  const inY=k=>k&&k.startsWith(year+'-');
  const items=[...tasks,...goals.flat(),...big.flatMap(g=>g.steps)].filter(x=>x.done&&(!x.at||inY(x.at)));
  const dates=[...actions.flatMap(a=>a.days),...items.map(x=>x.at)].filter(inY);
  const total=actions.reduce((s,a)=>s+a.days.filter(inY).length,0)+items.length;
  const kept=habits.reduce((s,h)=>s+h.days.filter(inY).length,0);
  const best=Math.max(0,...habits.map(h=>longest(h.days.filter(inY))));
  const byM=Array.from({length:12},(_,m)=>dates.filter(k=>parseK(k).getMonth()===m).length),max=Math.max(1,...byM);
  let ok=0,late=0;const today=next(new Date(),0);
  big.filter(g=>g.due&&g.due.startsWith(year+'-')).forEach(g=>g.steps.forEach(s=>{if(s.done){if(s.at)parseK(s.at)<=parseK(g.due)?ok++:late++}else if(parseK(g.due)<today)late++}));
  const rate=ok+late?Math.round(ok/(ok+late)*100):0;
  const won=big.filter(g=>g.steps.length&&g.steps.every(s=>s.done)).map(g=>{const at=g.steps.map(s=>s.at).filter(Boolean).map(parseK).sort((a,b)=>b-a)[0];return {...g,at}}).filter(g=>!g.at||g.at.getFullYear()===year);
  return <div className="grid lg:grid-cols-2 gap-5">
    <header className="card lg:col-span-2 flex flex-wrap items-center gap-3"><h1 className="serif text-4xl flex-1">Dashboard</h1>
      <button className="bg-white rounded-full p-2" aria-label="Năm trước" onClick={()=>setYear(year-1)}><ChevronLeft size={18}/></button><b className="serif text-2xl">{year}</b><button className="bg-white rounded-full p-2" aria-label="Năm sau" onClick={()=>setYear(year+1)}><ChevronRight size={18}/></button></header>
    <div className="lg:col-span-2 grid grid-cols-2 lg:grid-cols-4 gap-3">{[[total,'Tổng việc đã làm'],[new Set(dates).size,'Ngày hoàn thành công việc'],[kept,'Lần duy trì thói quen'],[best,'Streak dài nhất (ngày)']].map(([n,l])=><div key={l} className="card text-center"><b className="serif text-4xl">{n}</b><div className="text-sm">{l}</div></div>)}</div>
    <section className="card"><h2 className="serif text-xl">Theo tháng</h2><div className="flex items-end gap-1 h-48 mt-3">{byM.map((n,i)=><div key={i} className="flex-1 h-full flex flex-col justify-end items-center text-xs"><span>{n}</span><div className="w-full rounded-t-lg bg-[#FF7A70]" style={{height:n/max*75+'%',minHeight:3}}/><span>T{i+1}</span></div>)}</div></section>
    <section className="card text-center"><h2 className="serif text-xl mb-3">Tỷ lệ đúng hạn</h2><Ring pct={rate} sub={ok+late?'đúng hạn':'chưa có dữ liệu'}/><p className="mt-3 text-sm">Đúng hạn: <b>{ok}</b> việc. Trễ hạn: <b>{late}</b> việc.</p><p className="text-xs">Tính theo các bước của mục tiêu lớn có hạn trong năm.</p></section>
    <section className="card"><h2 className="serif text-xl">Theo lĩnh vực</h2>{AREAS.map((a,i)=>{const l=[...goals[i],...big.filter(g=>g.area===i).flatMap(g=>g.steps)],d=l.filter(x=>x.done).length;return <div key={a} className="mt-2 text-sm"><div className="flex justify-between"><span>{a}</span><b>{d}/{l.length}</b></div><div className="h-2 bg-white rounded-full overflow-hidden"><div className="h-full bg-[#FF7A70]" style={{width:(l.length?d/l.length*100:0)+'%'}}/></div></div>})}</section>
    <section className="card"><h2 className="serif text-xl">Mục tiêu đã đạt</h2>{!won.length&&<p className="text-sm mt-2">Tick hết các bước của một mục tiêu ở tab Goals để thấy nó ở đây.</p>}
      {won.map(g=><div key={g.id} className="flex items-center gap-3 bg-white rounded-2xl p-2 mt-2"><div className="w-14 h-14 shrink-0 rounded-xl overflow-hidden grid place-items-center text-2xl bg-[#FFD9DE]">{g.img?<img src={g.img} alt="" className="w-full h-full object-cover"/>:g.e}</div><div className="min-w-0"><b className="break-words">{g.title}</b><div className="text-xs">{g.at?'Xong ngày '+g.at.toLocaleDateString('vi-VN'):'Chưa ghi ngày xong'}</div></div></div>)}</section>
    <section className="card lg:col-span-2 min-w-0"><h2 className="serif text-xl">Tần suất thói quen</h2><div className="overflow-x-auto"><table className="w-full text-sm text-center border-separate border-spacing-1">
      <thead><tr><th className="text-left">Thói quen</th>{byM.map((_,i)=><th key={i}>T{i+1}</th>)}<th>Tổng</th><th>Streak</th></tr></thead>
      <tbody>{habits.map(h=>{const d=h.days.filter(inY);return <tr key={h.id}><th className="text-left font-medium">{h.name}</th>{byM.map((_,m)=>{const n=d.filter(k=>parseK(k).getMonth()===m).length;return <td key={m} className="rounded-lg" style={{background:n?`rgba(255,122,112,${.25+n/42})`:'#fff'}}>{n}</td>})}<td>{d.length}</td><td>{longest(d)}</td></tr>})}</tbody></table></div></section>
    <section className="card lg:col-span-2 min-w-0"><h2 className="serif text-xl">Một năm của mình</h2><div className="overflow-x-auto mt-2">{byM.map((_,m)=><div key={m} className="flex gap-1 mb-1 items-center min-w-max"><span className="w-8 text-xs">T{m+1}</span>{Array.from({length:new Date(year,m+1,0).getDate()},(_,i)=>{const x=moodOf(moods[dayKey(new Date(year,m,i+1))]);return <i key={i} title={(i+1)+'/'+(m+1)+(x?': '+x[2]:'')} className="w-4 h-4 rounded-full border border-[#ffd3d0]" style={{background:x?x[1]:'#fff'}}/>})}</div>)}</div>
      <div className="flex flex-wrap gap-3 text-xs mt-2">{MOODS.map(([n,c,f])=><span key={n} className="flex items-center gap-1"><i className="w-3 h-3 rounded-full" style={{background:c}}/>{f}</span>)}</div></section></div>;
}

const isList=(a,f)=>Array.isArray(a)&&a.every(x=>x&&typeof x==='object'&&(!f||Array.isArray(x[f])));
const isMap=o=>!!o&&typeof o==='object'&&!Array.isArray(o);
const SHAPE={habits:v=>isList(v,'days'),actions:v=>isList(v,'days'),tasks:v=>isList(v),bigGoals:v=>isList(v,'steps'),pics:v=>isList(v),goals:v=>Array.isArray(v)&&v.length===10&&v.every(x=>isList(x)),moods:isMap,moodNotes:isMap,timer:isMap,letter:v=>typeof v==='string',tab:v=>typeof v==='string'};
const ourKeys=()=>Object.keys(localStorage).filter(k=>k.startsWith('peony27:'));

function Backup({reload}){
  const [pending,setPending]=useState(null),[msg,setMsg]=useState('');
  const out=async()=>{try{
    const data={};ourKeys().forEach(k=>data[k.slice(8)]=JSON.parse(localStorage.getItem(k)));
    const text=JSON.stringify({app:'peony27',data}),filename='planner-2027-'+dayKey()+'.json';
    const dl=window.claude?.use?await window.claude.use('downloads'):null;
    if(dl)await dl.save({filename,data:text});
    else{const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([text],{type:'application/json'}));a.download=filename;a.click()}
    setMsg('')}catch{setMsg('Chưa xuất được file. Hãy bấm Xuất JSON lại.')}};
  const pick=async e=>{const f=e.target.files[0];e.target.value='';if(!f)return;try{
    const j=JSON.parse(await f.text());
    if(j.app!=='peony27'||!isMap(j.data)||!Object.keys(j.data).length||!Object.entries(j.data).every(([k,v])=>SHAPE[k]&&SHAPE[k](v)))throw 0;
    setPending(j.data);setMsg('')}catch{setPending(null);setMsg('File này không phải bản sao lưu hợp lệ của planner.')}};
  const restore=()=>{let old=[];try{
    old=ourKeys().map(k=>[k,localStorage.getItem(k)]);old.forEach(([k])=>localStorage.removeItem(k));
    Object.entries(pending).forEach(([k,v])=>localStorage.setItem('peony27:'+k,JSON.stringify(v)));reload()}
    catch{try{ourKeys().forEach(k=>localStorage.removeItem(k));old.forEach(([k,v])=>localStorage.setItem(k,v))}catch{}setMsg('Không khôi phục được: bộ nhớ trình duyệt đầy hoặc bị chặn.')}};
  return <div className="mb-4 text-sm"><div className="flex justify-end gap-2">
      <button className="bg-white border border-[#ffd3d0] rounded-full px-3 py-1.5" onClick={out}>Xuất JSON</button>
      <label className="bg-white border border-[#ffd3d0] rounded-full px-3 py-1.5 cursor-pointer">Nhập JSON<input type="file" accept=".json,application/json" className="sr-only" onChange={pick}/></label></div>
    {pending&&<div className="card mt-2 flex flex-wrap items-center gap-2"><span className="flex-1">Khôi phục sẽ thay toàn bộ dữ liệu hiện tại bằng dữ liệu trong file.</span><button className="btn" onClick={restore}>Khôi phục</button><button className="bg-white rounded-full px-4 py-2" onClick={()=>setPending(null)}>Hủy</button></div>}
    <p role="alert">{msg}</p></div>;
}
function Root(){const [v,setV]=useState(0);return <App key={v} reload={()=>setV(v+1)}/>}

const TABS=[['Home',Home],['Vision',Image],['Goals',Target],['Action',CheckSquare],['Habits',Flower2],['Dashboard',BarChart3]];
function App({reload}){
  const [tab,setTab]=useStore('tab','Home');
  const [goals,setGoals]=useStore('goals',initGoals);
  const [tasks,setTasks]=useStore('tasks',[]);
  const [timer,setTimer]=useStore('timer',{end:null,left:FULL});
  return <div className="max-w-6xl mx-auto p-3 sm:p-6">
    <nav className="card !p-2 flex gap-1 overflow-x-auto mb-5 sticky z-10" style={{top:'env(safe-area-inset-top,0px)'}}>{TABS.map(([n,I])=><button key={n} onClick={()=>setTab(n)} className={'flex-1 justify-center flex items-center gap-1.5 px-4 py-2 rounded-full text-sm whitespace-nowrap '+(tab===n?'bg-[#FF7A70] font-semibold':'')}><I size={16}/>{n}</button>)}</nav>
    <Backup reload={reload}/>
    <p id="warn" role="alert" className="text-sm font-semibold"></p>
    {tab==='Home'?<HomeTab {...{goals,tasks,setTasks,timer,setTimer}}/>
    :tab==='Vision'?<VisionTab {...{goals,setGoals}}/>
    :tab==='Habits'?<HabitsTab/>:tab==='Dashboard'?<Dashboard/>:tab==='Goals'?<GoalsTab/>:tab==='Action'?<ActionTab/>
    :<div className="card text-center !py-20"><Flower2 className="mx-auto text-[#FBBF24]" size={48}/><h2 className="serif text-3xl mt-3">{tab}</h2><p>Đang cập nhật</p></div>}
  </div>;
}
ReactDOM.createRoot(document.getElementById('root')).render(<Root/>);
</script>
</body>
</html>
