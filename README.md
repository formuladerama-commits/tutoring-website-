<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Yaw Asomani Tutoring - Maths & Physics</title>
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
  body{background:#f4f7fb;color:#12263a}
  .hero{background:#0b2a4a;color:white;text-align:center;padding:40px 20px}
  .hero h1{font-size:28px;margin-bottom:10px}
  .hero p{opacity:.9}
  .photo{width:130px;height:130px;border-radius:50%;object-fit:cover;border:4px solid #ff8c1a;margin-bottom:15px}
  .btn{display:inline-block;background:#25D366;color:white;padding:14px 22px;border-radius:30px;text-decoration:none;font-weight:bold;margin:8px 5px}
  .btn2{background:#ff8c1a}
  .section{max-width:700px;margin:20px auto;background:white;padding:25px;border-radius:16px;box-shadow:0 4px 20px rgba(0,0,0,.08)}
  .section h2{color:#0b2a4a;margin-bottom:12px}
  .section li{margin:8px 0}
  .price{background:#fff4e6;border:1px solid #ffd9a8;padding:15px;border-radius:12px;margin-top:15px}
  .tabs{display:flex;gap:10px;justify-content:center;margin:20px 0 14px}
  .tabs button{padding:10px 18px;border:none;border-radius:20px;font-weight:bold;cursor:pointer;background:#c5cae9;color:#0b2a4a}
  .tabs button.active{background:#0b2a4a;color:white}
  .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px}
  .card{background:#f8f9ff;padding:16px;border-radius:12px;box-shadow:0 2px 8px rgba(0,0,0,.08);cursor:pointer;text-align:center;border:1px solid #e3e7ff}
  .card:hover{transform:translateY(-2px)}
  .card b{display:block;margin-bottom:6px;color:#0b2a4a}
  #lesson{display:none;background:#f8f9ff;padding:18px;border-radius:12px;border:1px solid #e3e7ff;line-height:1.6}
  #lesson h2{color:#0b2a4a;margin:10px 0}
  #lesson h3{color:#3949ab;margin:16px 0 4px}
  .calc{background:#e8eaf6;padding:12px;border-radius:8px;margin:10px 0;white-space:pre-line}
  .q{background:#fff8e1;padding:12px;border-radius:8px;margin:8px 0;border-left:4px solid #ff8c1a;white-space:pre-line}
  button.back{background:#0b2a4a;color:white;border:none;padding:10px 16px;border-radius:20px;cursor:pointer}
  .footer{text-align:center;padding:20px;color:#777;font-size:13px}
</style>
</head>
<body>

<div class="hero">
  <img src="https://i.imgur.com/Wp2flSN.jpg" class="photo" alt="Yaw Asomani">
  <h1>Maths & Physics Tutoring</h1>
  <p>For JHS & SHS Students • Online on WhatsApp / Zoom</p>
  <p>By Yaw Asomani</p>
  <a class="btn" href="https://wa.me/233556728517?text=Hello%20Yaw,%20I%20need%20tutoring%20for%20my%20child">💬 Chat on WhatsApp</a>
  <a class="btn btn2" href="https://wa.me/233596254688?text=Hello%20Yaw,%20I%20need%20tutoring">📲 Second Number</a>
</div>

<div class="section">
  <h2>What I Teach</h2>
  <ul>
    <li>Mathematics - JHS & SHS</li>
    <li>Physics - JHS & SHS</li>
    <li>Exam preparation and homework help</li>
    <li>Simple explanations, step by step</li>
  </ul>
  <div class="price">
    <strong>Affordable rates • Flexible times</strong><br>
    DM me on WhatsApp to book a class or ask for the price.
  </div>
</div>

<div class="section">
  <h2>📚 Learn Free Topics Here</h2>
  <p>Tap a subject, then tap any topic. Inside you get plain explanation, examples, calculations, and practice questions with answers.</p>

  <div class="tabs">
    <button id="btnMaths" class="active" onclick="showSubject('maths')">Mathematics</button>
    <button id="btnPhysics" onclick="showSubject('physics')">Physics</button>
  </div>

  <div id="grid" class="grid"></div>

  <div id="lesson">
    <button class="back" onclick="goBack()">← Back to Topics</button>
    <h2 id="lTitle"></h2>
    <h3>1. Definition - In Plain Words</h3><p id="lDef"></p>
    <h3>2. Plain Explanation</h3><p id="lExp"></p>
    <h3>3. Examples From Real Life</h3><p id="lEx"></p>
    <h3>4. Calculations - Step by Step</h3><div class="calc" id="lCalc"></div>
    <h3>5. Practice Questions</h3><div id="lQ"></div>
    <h3>6. Answers & Solutions</h3><div class="calc" id="lAns"></div>
    <h3>7. Key Points to Remember</h3><p id="lKeys"></p>
  </div>
</div>

<div class="section">
  <h2>How To Book</h2>
  <p>1. Tap the WhatsApp button above<br>
     2. Tell me the class and subject<br>
     3. We fix a time that works for you</p>
</div>

<div class="footer">Yaw Asomani Tutoring • 0556728517 / 0596254688</div>

<script>
const data = {
maths: [
{title:"Algebra", def:"Algebra means using letters like x, y, a to stand for numbers we don't know yet.", exp:"Think of x as a box. If x + 3 = 7, the box plus 3 makes 7, so the box must be 4. We move numbers to the other side and change the sign. We do the same thing to both sides.", ex:"- Finding money: You buy 2 pens for GH₵10 each plus GH₵5 delivery = GH₵25. 2x+5=25, x=10.\n- Finding age: In 5 years Ama will be 20. So now she is 15.", calc:"Solve 2x+5=15\n2x=15-5=10\nx=10/2=5\n\nExpand: 3(x+4)=3x+12\nSimplify: 5x+3x-2=14 => 8x=16 => x=2", q:"Q1. Solve: x-4=9\nQ2. Solve: 3x=21\nQ3. Solve: 2x+6=20\nQ4. Expand: 4(a+5)\nQ5. If x=3, find 2x+7", ans:"A1. x=13 (9+4)\nA2. x=7 (21/3)\nA3. 2x=14, x=7\nA4. 4a+20\nA5. 2(3)+7=13", keys:"- Opposite sign when moving.\n- Divide both sides to get x alone."},
{title:"Fractions", def:"A fraction is part of a whole thing. Example: half a loaf is 1/2.", exp:"Top number is how many parts you have. Bottom number is how many equal parts the whole is cut into. To add, make bottom numbers the same.", ex:"- 1/2 of a pizza + 1/4 of a pizza = 3/4 of a pizza.\n- Sharing GH₵100 between 4 people = 100/4 = 25 each.", calc:"1/2+1/4=2/4+1/4=3/4\n3/4-1/8=6/8-1/8=5/8\n2/3 x 3/5=6/15=2/5\n4/5 ÷ 2/3=4/5 x 3/2=12/10=1 1/5", q:"Q1. 1/3+1/6=?\nQ2. 5/8-1/4=?\nQ3. 3/4 x 2/3=?\nQ4. Convert 7/4 to mixed number.\nQ5. Which is bigger, 2/3 or 3/5?", ans:"A1. 2/6+1/6=3/6=1/2\nA2. 5/8-2/8=3/8\nA3. 6/12=1/2\nA4. 1 3/4\nA5. 2/3 = 0.66, 3/5=0.6, so 2/3 bigger", keys:"- Same denominator for + and -.\n- Flip second fraction for ÷."},
{title:"Decimals & Percentages", def:"Decimal is fraction written with a dot. Percentage means out of 100.", exp:"50% means 50 out of 100, which is half. To find % of a number, multiply and divide by 100.", ex:"- Discount: 20% off GH₵200 shirt = GH₵40 off, you pay GH₵160.\n- Marks: 45 out of 50 = 90%.", calc:"25% of 200=25/100x200=50\n0.75x80=60\nConvert 0.35 to % = 35%\nConvert 70% to decimal = 0.70", q:"Q1. 10% of 350?\nQ2. 15% of GH₵400?\nQ3. 0.6 as percentage?\nQ4. 80% as decimal?\nQ5. A bag costs GH₵120 after 20% discount. Original price?", ans:"A1. 35\nA2. 60\nA3. 60%\nA4. 0.8\nA5. 120 is 80%, so original = 120/0.8=GH₵150", keys:"- 50%=1/2, 25%=1/4, 10%=1/10.\n- % to decimal: divide by 100."},
{title:"Geometry & Mensuration", def:"Geometry is shapes. Mensuration is measuring their size - area and volume.", exp:"Area = how much surface. Volume = how much space inside. Use the right formula for each shape.", ex:"- Area of your classroom floor = length x width.\n- Volume of a water tank = length x width x height.", calc:"Rectangle L=8,W=5 => A=40cm²\nTriangle b=10,h=6 => A=1/2x10x6=30cm²\nCircle r=7 => A=22/7x49=154cm²\nCube a=3 => V=27cm³", q:"Q1. Area of rectangle 12x7?\nQ2. Area of triangle base 8 height 5?\nQ3. Circumference of circle r=14 (π=22/7)?\nQ4. Volume of cuboid 4x3x2?\nQ5. Perimeter of square side 9?", ans:"A1. 84cm²\nA2. 20cm²\nA3. 2πr=2x22/7x14=88cm\nA4. 24cm³\nA5. 36cm", keys:"- Rectangle LxW, Triangle 1/2bh, Circle πr².\n- Volume units cm³."},
{title:"Trigonometry", def:"Trigonometry uses triangles with a right angle to find missing sides and angles.", exp:"Remember SOH CAH TOA: Sin=Opp/Hyp, Cos=Adj/Hyp, Tan=Opp/Adj. Hyp is the longest side.", ex:"- Finding height of a building using angle from ground.\n- Ladder against wall: ladder is hypotenuse.", calc:"Opp=3, Adj=4, Hyp=5\nSin=3/5=0.6\nCos=4/5=0.8\nTan=3/4=0.75\nPythagoras: Hyp²=Opp²+Adj²", q:"Q1. Hyp=10, Opp=6, find Adj.\nQ2. Sin=0.5, Hyp=20, find Opp.\nQ3. Tan=1, Adj=5, find Opp.\nQ4. Angle 30°, Hyp=10, find Opp using sin30=0.5.\nQ5. Define SOHCAHTOA.", ans:"A1. Adj²=100-36=64, Adj=8\nA2. Opp=0.5x20=10\nA3. Opp=TanxAdj=5\nA4. Opp=0.5x10=5\nA5. Sin=O/H, Cos=A/H, Tan=O/A", keys:"- Hyp is opposite right angle.\n- Use Pythagoras if you need missing side."},
{title:"Probability", def:"Probability is the chance something will happen. 0 = impossible, 1 = sure.", exp:"Probability = Favourable outcomes / Total outcomes. Example: tossing a coin, head is 1 out of 2.", ex:"- Rolling a die: P(6)=1/6.\n- Picking a red ball from 3 red, 2 blue: P(red)=3/5.", calc:"P(red)=3/5=0.6\nP(blue)=2/5=0.4\nP(not red)=1-3/5=2/5", q:"Q1. Coin toss, P(head)?\nQ2. Die roll, P(even)?\nQ3. Bag 4 red 6 blue, P(blue)?\nQ4. P(not blue) in Q3?\nQ5. 52 cards, P(King)?", ans:"A1. 1/2\nA2. 3/6=1/2 (2,4,6)\nA3. 6/10=3/5\nA4. 1-3/5=2/5\nA5. 4/52=1/13", keys:"- Answer must be between 0 and 1.\n- P(not)=1-P."},
{title:"Statistics", def:"Statistics helps us arrange numbers and find what is typical - mean, median, mode.", exp:"Mean is average: add all then divide. Median is middle number when arranged. Mode is most frequent.", ex:"- Class average marks.\n- Most sold shoe size in a shop is mode.", calc:"2,4,6,8,10: Mean=(30)/5=6, Median=6\n5,5,7,9: Mode=5, Mean=26/4=6.5", q:"Q1. Mean of 4,6,8,10?\nQ2. Median of 3,5,7,9,11?\nQ3. Mode of 2,3,3,5,7?\nQ4. Mean of 10,20,30?\nQ5. Median of 2,4,6,8?", ans:"A1. 28/4=7\nA2. 7\nA3. 3\nA4. 20\nA5. (4+6)/2=5", keys:"- Arrange in order for median.\n- Mode can be none or two."},
{title:"Indices & Logarithms", def:"Indices are powers like 2³. Logarithm asks: power of what gives this number?", exp:"2³=8 means 2x2x2. log10 1000=3 because 10³=1000. Rules help us multiply powers easily.", ex:"- Bacteria doubling: 2^10 = 1024.\n- Money growth: GH₵100 x 1.1².", calc:"2³=8, 5²=25, 10³=1000\n3²x3³=3⁵=243\n10⁴/10²=10²=100\nlog10 100=2", q:"Q1. 4²?\nQ2. 2⁵?\nQ3. 5³x5²?\nQ4. log10 10000?\nQ5. 7⁰?", ans:"A1. 16\nA2. 32\nA3. 5⁵=3125\nA4. 4\nA5. 1", keys:"- Any number^0 =1.\n- Add powers when multiplying."},
{title:"Simultaneous Equations", def:"Two equations with two unknowns, x and y, solved together.", exp:"We make x or y the same in both, then add or subtract to eliminate one.", ex:"- 2 adult + 3 children tickets = GH₵50. 1 adult+2 children=GH₵30. Find each price.", calc:"x+y=10\nx-y=2\nAdd:2x=12,x=6\nThen y=4\nCheck:6+4=10,6-4=2 ✓", q:"Q1. x+y=7, x-y=3, find x,y.\nQ2. 2x+y=10, x+y=6, find x,y.\nQ3. x=2y, x+y=9, find x,y.\nQ4. Solve 3x+2y=16, x-y=2.\nQ5. Check if x=5,y=2 solves x+y=7.", ans:"A1. x=5,y=2\nA2. x=4,y=2 (subtract)\nA3. 3y=9,y=3,x=6\nA4. x=4,y=2\nA5. 5+2=7 ✓ Yes", keys:"- Eliminate one letter first.\n- Always check in both equations."},
{title:"Number Systems", def:"Numbers include natural (1,2,3), whole (0,1,2), integers (-2,-1,0,1,2), rational and irrational.", exp:"Prime numbers have only 2 factors: 1 and itself. Even numbers end in 0,2,4,6,8.", ex:"- Temperature -5°C is integer.\n- √2 is irrational because it goes forever.", calc:"Factors of 12:1,2,3,4,6,12\nPrime:2,3,5,7,11,13\nLCM of 4,6=12, HCF=2", q:"Q1. Is 17 prime?\nQ2. List integers between -3 and 3.\nQ3. HCF of 12 and 18?\nQ4. LCM of 5 and 7?\nQ5. Is 22/7 rational?", ans:"A1. Yes\nA2. -2,-1,0,1,2\nA3. 6\nA4. 35\nA5. Yes, it is a fraction", keys:"- 1 is not prime.\n- HCF = biggest common factor."}
],
physics: [
{title:"Motion", def:"Motion is moving from one place to another. Speed tells how fast.", exp:"Speed = Distance/Time. If you go far in short time, speed is high. Velocity also tells direction.", ex:"- Car travels Accra to Kumasi 250km in 5h: speed=50km/h.\n- Usain Bolt runs 100m in 10s: 10m/s.", calc:"Speed=100/20=5m/s\nDistance=SpeedxTime=10x5=50m\nTime=Distance/Speed=120/60=2h", q:"Q1. Distance 300km, time 3h, speed?\nQ2. Speed 20m/s, time 5s, distance?\nQ3. Distance 150m, speed 10m/s, time?\nQ4. What is velocity?\nQ5. Unit of speed?", ans:"A1. 100km/h\nA2. 100m\nA3. 15s\nA4. Speed in a direction\nA5. m/s or km/h", keys:"- Speed = D/T, D=SxT, T=D/S.\n- m/s is SI unit."},
{title:"Forces", def:"Force is a push or pull. Measured in Newtons (N).", exp:"Push a table, pull a rope - both are forces. Force = Mass x Acceleration. Friction slows things.", ex:"- Gravity pulls you down.\n- Pushing a trolley needs force to move it.", calc:"F=mxa=5x2=10N\nF=10x3=30N\nResultant: 10N right -6N left=4N right", q:"Q1. Mass 4kg, a=5m/s², F?\nQ2. F=20N, m=5kg, a?\nQ3. What is friction?\nQ4. Two forces 8N opposite, resultant?\nQ5. Unit of force?", ans:"A1. 20N\nA2. 4m/s²\nA3. Force opposing motion\nA4. 0N balanced\nA5. Newton", keys:"- F=ma.\n- Balanced forces = no movement."},
{title:"Energy", def:"Energy is ability to do work. It can be kinetic (moving) or potential (stored).", exp:"A moving ball has kinetic energy. A ball on a hill has potential energy. Energy changes form but is not lost.", ex:"- Falling water: potential -> kinetic -> electricity.\n- Torch: chemical -> light + heat.", calc:"KE=1/2mv²=0.5x2x25=25J\nPE=mgh=2x10x3=60J\nWork=Fx d=10x5=50J", q:"Q1. KE of 2kg at 3m/s?\nQ2. PE of 5kg at height 2m (g=10)?\nQ3. Work done by 20N over 3m?\nQ4. Forms of energy name 3.\nQ5. Unit of energy?", ans:"A1. 9J\nA2. 100J\nA3. 60J\nA4. Heat, light, sound, kinetic, potential\nA5. Joule", keys:"- KE=1/2mv², PE=mgh.\n- g=10m/s² for calculations."},
{title:"Heat", def:"Heat moves from hot to cold. It makes things expand and temperature rise.", exp:"Specific heat capacity is heat to raise 1kg by 1°C. Water has high SHC so it heats slowly.", ex:"- Iron in sun becomes hot.\n- Ice melts when heat enters it.", calc:"Q=mcΔT=2x4200x10=84,000J\nQ=1x1000x20=20,000J", q:"Q1. Q for 2kg water ΔT=5°C (c=4200)?\nQ2. What is temperature?\nQ3. Heat flows which direction?\nQ4. Unit of heat?\nQ5. Why sea breeze?", ans:"A1. 42,000J\nA2. Degree of hotness\nA3. Hot to cold\nA4. Joule\nA5. Land heats faster than water", keys:"- Q=mcΔT.\n- c for water=4200 J/kg°C."},
{title:"Light", def:"Light travels in straight lines very fast, 3x10^8 m/s, and needs no medium.", exp:"Reflection bounces off mirror. Refraction bends in water/air. Angle in = angle out for reflection.", ex:"- Seeing yourself in mirror = reflection.\n- Spoon in water looks bent = refraction.\n- Shadows show light travels straight.", calc:"If incidence=30°, reflection=30°\nDistance light travels in 1s=3x10^8m", q:"Q1. Speed of light?\nQ2. Incidence 45°, reflection?\nQ3. What is refraction?\nQ4. Why shadow?\nQ5. Medium needed for light?", ans:"A1. 3x10^8 m/s\nA2. 45°\nA3. Bending of light\nA4. Light travels straight, blocked\nA5. No medium needed", keys:"- Straight line travel.\n- Mirror law: i=r."},
{title:"Sound", def:"Sound is made by vibrations and needs a medium like air or water.", exp:"Sound cannot travel in vacuum. Speed in air ~340m/s. Pitch = frequency, loudness = amplitude.", ex:"- Drum sound from vibration.\n- Thunder heard after lightning because light faster.", calc:"Distance=340x2=680m\nTime=Distance/Speed=680/340=2s", q:"Q1. Speed of sound in air?\nQ2. Can sound travel in vacuum?\nQ3. What makes pitch high?\nQ4. Loudness depends on?\nQ5. Echo distance if time 2s?", ans:"A1. 340m/s\nA2. No\nA3. High frequency\nA4. Amplitude\nA5. 680m", keys:"- Needs medium.\n- Light faster than sound."},
{title:"Electricity", def:"Electricity is flow of electrons. Current in Amps, Voltage in Volts, Resistance in Ohms.", exp:"Ohm's Law: V=IR. Power = VxI. Series and parallel circuits behave differently.", ex:"- Torch battery pushes current.\n- Resistor controls flow like narrow pipe.", calc:"V=IxR=2x6=12V\nP=VxI=12x2=24W\nI=V/R=12/4=3A", q:"Q1. V=6V,R=3Ω,I?\nQ2. I=2A,R=5Ω,V?\nQ3. P if V=12,I=3?\nQ4. Unit of resistance?\nQ5. Series current same or different?", ans:"A1. 2A\nA2. 10V\nA3. 36W\nA4. Ohm Ω\nA5. Same in series", keys:"- V=IR, P=VI.\n- Series: same I, Parallel: same V."},
{title:"Magnetism", def:"Magnet has North and South poles. Like poles repel, unlike attract.", exp:"Magnetic field is around magnet. Earth itself is a big magnet, compass points north.", ex:"- Fridge magnet sticks.\n- Two north poles push away.", calc:"Compass points north.\nIron, nickel, cobalt are magnetic.", q:"Q1. Like poles do what?\nQ2. Unlike poles do what?\nQ3. Name 3 magnetic materials.\nQ4. What is magnetic field?\nQ5. Cutting magnet gives?", ans:"A1. Repel\nA2. Attract\nA3. Iron, nickel, cobalt\nA4. Area of force around magnet\nA5. Two smaller magnets", keys:"- N-N repel, N-S attract.\n- Earth is a magnet."},
{title:"Waves", def:"Wave carries energy without carrying matter. Example: water waves, sound waves, light waves.", exp:"Transverse: up-down (light, water). Longitudinal: back-forth (sound). v=fλ.", ex:"- Ocean waves move to shore.\n- Radio waves carry signals.", calc:"v=fxλ=2x3=6m/s\nf=1/T, T=0.5 => f=2Hz\nλ=v/f=340/170=2m", q:"Q1. v if f=5Hz, λ=2m?\nQ2. λ if v=300,f=100?\nQ3. Transverse example?\nQ4. Longitudinal example?\nQ5. Unit of frequency?", ans:"A1. 10m/s\nA2. 3m\nA3. Light/water\nA4. Sound\nA5. Hertz", keys:"- v=fλ.\n- Frequency = waves per second."},
{title:"Matter & Density", def:"Matter is anything with mass that takes space. Density = Mass/Volume.", exp:"Solids dense, gases light. Ice floats because less dense than water.", ex:"- Wood floats, stone sinks in water.\n- Oil floats on water.", calc:"Density=20/5=4kg/m³\nMass=DensityxVolume=1000x2=2000kg\nVolume=Mass/Density=10/2=5m³", q:"Q1. Mass 30kg, Vol 10m³, density?\nQ2. Density 500, Vol 4, mass?\nQ3. Water density?\nQ4. Why does ice float?\nQ5. States of matter?", ans:"A1. 3kg/m³\nA2. 2000kg\nA3. 1000kg/m³\nA4. Less dense than water\nA5. Solid, liquid, gas", keys:"- Density = m/v.\n- Less dense floats."}
]
};

let current = 'maths';
function showSubject(s){
  current = s;
  document.getElementById('btnMaths').className = s==='maths'?'active':'';
  document.getElementById('btnPhysics').className = s==='physics'?'active':'';
  document.getElementById('lesson').style.display='none';
  document.getElementById('grid').style.display='grid';
  const grid = document.getElementById('grid');
  grid.innerHTML='';
  data[s].forEach((t,i)=>{
    const d=document.createElement('div');
    d.className='card';
    d.innerHTML=`<b>${i+1}. ${t.title}</b><span>Tap to learn →</span>`;
    d.onclick=()=>openTopic(i);
    grid.appendChild(d);
  });
}
function openTopic(i){
  const t=data[current][i];
  document.getElementById('grid').style.display='none';
  document.getElementById('lesson').style.display='block';
  document.getElementById('lTitle').innerText = (current==='maths'?'Mathematics: ':'Physics: ') + t.title;
  document.getElementById('lDef').innerText=t.def;
  document.getElementById('lExp').innerText=t.exp;
  document.getElementById('lEx').innerText=t.ex;
  document.getElementById('lCalc').innerText=t.calc;
  document.getElementById('lQ').innerHTML = `<div class="q">${t.q}</div>`;
  document.getElementById('lAns').innerText=t.ans;
  document.getElementById('lKeys').innerText=t.keys;
  window.scrollTo(0,0);
}
function goBack(){
  document.getElementById('lesson').style.display='none';
  document.getElementById('grid').style.display='grid';
}
showSubject('maths');
</script>
</body>
</html>