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
  #lesson h3{color:#3949ab;margin:14px 0 4px}
  .calc{background:#e8eaf6;padding:12px;border-radius:8px;margin:10px 0;white-space:pre-line}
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
  <p>Tap a subject, then tap any topic to get the definition, explanation and calculations.</p>

  <div class="tabs">
    <button id="btnMaths" class="active" onclick="showSubject('maths')">Mathematics</button>
    <button id="btnPhysics" onclick="showSubject('physics')">Physics</button>
  </div>

  <div id="grid" class="grid"></div>

  <div id="lesson">
    <button class="back" onclick="goBack()">← Back to Topics</button>
    <h2 id="lTitle"></h2>
    <h3>Definition</h3><p id="lDef"></p>
    <h3>Explanation</h3><p id="lExp"></p>
    <h3>Calculations / Examples</h3><div class="calc" id="lCalc"></div>
    <h3>Key Points to Remember</h3><p id="lKeys"></p>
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
{title:"Algebra", def:"Algebra uses letters to represent unknown numbers. The letter is called a variable.", exp:"Example: x + 3 = 7. We find x by moving 3 to the other side: x = 7 - 3 = 4. Algebra helps us solve real-life problems like finding cost, age, or distance.", calc:"1) Solve: 2x + 5 = 15\n2x = 15 - 5 = 10\nx = 5\n\n2) Expand: 3(x + 4) = 3x + 12", keys:"- Move numbers to the other side, change the sign.\n- Divide both sides by the same number to find x."},
{title:"Fractions", def:"A fraction is part of a whole. It is written as numerator / denominator.", exp:"3/4 means 3 out of 4 equal parts. To add fractions, make the denominators the same first.", calc:"1/2 + 1/4 = 2/4 + 1/4 = 3/4\n\n2/3 x 3/5 = 6/15 = 2/5", keys:"- Top number = numerator, bottom = denominator.\n- For addition/subtraction, denominators must be equal."},
{title:"Decimals & Percentages", def:"Decimal is another way to write a fraction. Percentage is parts out of 100.", exp:"0.5 = 1/2 = 50%. To find percentage of a number, multiply by the percentage and divide by 100.", calc:"25% of 200 = 25/100 x 200 = 50\n\n0.75 x 80 = 60", keys:"- 50% = 1/2, 25% = 1/4, 10% = 1/10.\n- To convert % to decimal, divide by 100."},
{title:"Geometry & Mensuration", def:"Geometry studies shapes. Mensuration is measuring area and volume.", exp:"Area is space inside a shape. Volume is space inside a solid.", calc:"Area of rectangle = L x W = 8 x 5 = 40 cm²\nArea of circle = πr² = 3.14 x 5² = 78.5 cm²\nVolume of cube = a³ = 3³ = 27 cm³", keys:"- Rectangle: LxW, Triangle: 1/2 x b x h, Circle: πr².\n- Volume units are cm³, m³."},
{title:"Trigonometry", def:"Trigonometry deals with angles and sides of a right-angled triangle. SOHCAHTOA.", exp:"Sin = Opposite/Hypotenuse, Cos = Adjacent/Hypotenuse, Tan = Opposite/Adjacent.", calc:"If opp=3, adj=4, hyp=5\nsin = 3/5 = 0.6\ncos = 4/5 = 0.8\ntan = 3/4 = 0.75", keys:"- Hypotenuse is the longest side, opposite the right angle.\n- Use SOH CAH TOA to remember."},
{title:"Probability", def:"Probability is the chance that something will happen. It is between 0 and 1.", exp:"Probability = Number of favourable outcomes / Total outcomes.", calc:"Bag has 3 red, 2 blue = 5 balls\nP(red) = 3/5 = 0.6\nP(blue) = 2/5 = 0.4", keys:"- Probability can never be more than 1.\n- P(not happening) = 1 - P(happening)."},
{title:"Statistics", def:"Statistics is collecting, arranging and analysing data. Mean, median, mode are used.", exp:"Mean is average. Median is middle value. Mode is most common value.", calc:"Data: 2,4,6,8,10\nMean = (2+4+6+8+10)/5 = 30/5 = 6\nMedian = 6, Mode = none", keys:"- Mean = sum / how many numbers.\n- Arrange numbers in order for median."},
{title:"Indices & Logarithms", def:"Indices are powers. 2³ means 2 x 2 x 2. Logarithm is the opposite of power.", exp:"Rules: a^m x a^n = a^(m+n), a^m / a^n = a^(m-n).", calc:"2³ = 8\n10² = 100\n3² x 3³ = 3⁵ = 243\nlog10 1000 = 3 because 10³ = 1000", keys:"- a⁰ = 1.\n- log base 10 of 100 = 2."},
{title:"Simultaneous Equations", def:"Two equations with two unknowns solved together.", exp:"We solve for x and y by elimination or substitution.", calc:"x + y = 10 ...(1)\nx - y = 2 ...(2)\nAdd: 2x = 12, x = 6\nPut in (1): 6 + y = 10, y = 4", keys:"- Make one variable the same, then add or subtract.\n- Check your answer in both equations."},
{title:"Number Systems", def:"Number systems include natural, whole, integers, rational and irrational numbers.", exp:"Integers include negative numbers. Rational numbers can be written as fractions.", calc:"-5, 0, 5 are integers.\n3/4 is rational.\n√2 is irrational.", keys:"- Prime numbers: 2,3,5,7,11...\n- Even numbers divide by 2."}
],
physics: [
{title:"Motion", def:"Motion is change of position with time. Speed is distance divided by time.", exp:"Speed = Distance / Time. Velocity includes direction.", calc:"Distance = 100m, Time = 20s\nSpeed = 100/20 = 5 m/s\n\nDistance = Speed x Time = 10 x 5 = 50m", keys:"- Unit of speed is m/s.\n- Average speed = total distance / total time."},
{title:"Forces", def:"Force is a push or pull. It is measured in Newtons (N).", exp:"Force = Mass x Acceleration. Balanced forces cancel out.", calc:"Mass = 5kg, a = 2 m/s²\nF = m x a = 5 x 2 = 10N", keys:"- Friction opposes motion.\n- Gravity is a force pulling to Earth."},
{title:"Energy", def:"Energy is the ability to do work. It exists in forms like kinetic and potential.", exp:"Kinetic energy is energy of movement. Potential is stored energy.", calc:"KE = 1/2 mv² = 0.5 x 2 x 5² = 25J\nPE = mgh = 2 x 10 x 3 = 60J", keys:"- Unit of energy is Joule (J).\n- Energy cannot be created or destroyed, only transformed."},
{title:"Heat", def:"Heat is energy transferred due to temperature difference.", exp:"Heat raises temperature. Specific heat capacity is heat needed to raise 1kg by 1°C.", calc:"Q = mcΔT\nQ = 2 x 4200 x 10 = 84,000J", keys:"- Temperature measured in °C or Kelvin.\n- Heat flows from hot to cold."},
{title:"Light", def:"Light travels in straight lines and moves very fast at 3 x 10⁸ m/s.", exp:"Reflection is bouncing off a mirror. Refraction is bending when entering a new medium.", calc:"Angle of incidence = Angle of reflection\nIf incidence = 30°, reflection = 30°", keys:"- Light needs no medium to travel.\n- We see objects because light reflects into our eyes."},
{title:"Sound", def:"Sound is produced by vibration and needs a medium to travel.", exp:"Sound cannot travel through vacuum. Speed in air is about 340 m/s.", calc:"Distance = Speed x Time\n= 340 x 2 = 680m", keys:"- Pitch depends on frequency.\n- Loudness depends on amplitude."},
{title:"Electricity", def:"Electricity is flow of electrons. Current is measured in Amperes (A).", exp:"Voltage pushes current. Resistance opposes flow.", calc:"V = I x R\nV = 2 x 6 = 12V\nP = V x I = 12 x 2 = 24W", keys:"- V=IR is Ohm's Law.\n- Unit of resistance is Ohm (Ω)."},
{title:"Magnetism", def:"A magnet has north and south poles. Like poles repel, unlike poles attract.", exp:"Magnetic field is area around a magnet where force acts.", calc:"Compass needle points north because Earth is a magnet.", keys:"- Cutting a magnet gives two smaller magnets.\n- Materials attracted: iron, nickel, cobalt."},
{title:"Waves", def:"A wave transfers energy without transferring matter.", exp:"Transverse waves move up and down. Longitudinal waves move back and forth.", calc:"v = f x λ\nv = 2 x 3 = 6 m/s\nFrequency = 1/Period", keys:"- Wavelength is distance between two peaks.\n- Frequency is waves per second (Hz)."},
{title:"Matter & Density", def:"Matter is anything that has mass and occupies space. Density is mass per unit volume.", exp:"Density = Mass / Volume. Solids, liquids and gases have different densities.", calc:"Mass = 20kg, Volume = 5m³\nDensity = 20/5 = 4 kg/m³", keys:"- Density unit is kg/m³.\n- Water density = 1000 kg/m³."}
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
  document.getElementById('lCalc').innerText=t.calc;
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