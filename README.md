<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Na'eem Fields | Quantitative Research & Cybersecurity</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

:root{
    --bg:#070b14;
    --panel:#0f172a;
    --panel2:#111827;
    --text:#f8fafc;
    --muted:#94a3b8;
    --accent:#3b82f6;
    --accent2:#60a5fa;
    --border:rgba(255,255,255,.08);
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

html{
    scroll-behavior:smooth;
}

body{
    background:var(--bg);
    color:var(--text);
    font-family:'Inter',sans-serif;
    overflow-x:hidden;
}

body::before{
    content:'';
    position:fixed;
    width:700px;
    height:700px;
    top:-250px;
    left:-250px;
    background:#2563eb;
    opacity:.15;
    filter:blur(180px);
    z-index:-2;
}

body::after{
    content:'';
    position:fixed;
    right:-100px;
    bottom:-150px;
    width:500px;
    height:500px;
    background:#06b6d4;
    opacity:.12;
    filter:blur(180px);
    z-index:-2;
}

nav{
    position:fixed;
    top:0;
    width:100%;
    backdrop-filter:blur(12px);
    background:rgba(7,11,20,.85);
    border-bottom:1px solid var(--border);
    z-index:999;
}

.nav-inner{
    max-width:1400px;
    margin:auto;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 30px;
}

.logo{
    font-size:1.1rem;
    font-weight:800;
}

.nav-links{
    display:flex;
    gap:30px;
}

.nav-links a{
    color:white;
    text-decoration:none;
}

.nav-links a:hover{
    color:var(--accent2);
}

.hero{
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    padding:120px 30px;
}

.hero-content{
    max-width:1000px;
}

.hero-label{
    color:var(--accent2);
    letter-spacing:2px;
    margin-bottom:20px;
}

.hero h1{
    font-size:5rem;
    line-height:1;
    margin-bottom:15px;
}

.hero h2{
    font-size:2rem;
    font-weight:500;
    color:#a5b4fc;
    margin-bottom:30px;
}

.hero p{
    color:var(--muted);
    line-height:1.8;
    max-width:700px;
    font-size:1.1rem;
}

.btn{
    display:inline-block;
    margin-top:40px;
    background:var(--accent);
    border-radius:10px;
    text-decoration:none;
    color:white;
    padding:14px 28px;
    font-weight:600;
}

.section{
    padding:100px 30px;
}

.container{
    max-width:1400px;
    margin:auto;
}

.window{
    background:rgba(15,23,42,.8);
    border:1px solid var(--border);
    border-radius:18px;
    overflow:hidden;
    margin-bottom:50px;
    backdrop-filter:blur(20px);
}

.window-bar{
    display:flex;
    gap:8px;
    padding:18px;
    border-bottom:1px solid var(--border);
}

.dot{
    width:12px;
    height:12px;
    border-radius:50%;
}

.red{background:#ff5f57;}
.yellow{background:#febc2e;}
.green{background:#28c840;}

.window-content{
    padding:40px;
}

.window-content h2{
    margin-bottom:20px;
    font-size:2rem;
}

.window-content p{
    line-height:1.8;
    color:var(--muted);
}

.card{
    background:rgba(255,255,255,.03);
    border:1px solid var(--border);
    border-radius:14px;
    padding:25px;
    margin-top:20px;
}

.card h3{
    margin-bottom:15px;
}

.project{
    margin-top:50px;
    border-top:1px solid var(--border);
    padding-top:50px;
}

.project-label{
    color:var(--accent2);
    letter-spacing:2px;
    font-size:.8rem;
    margin-bottom:12px;
}

.project h3{
    font-size:1.8rem;
    margin-bottom:15px;
}

/* FIXED: images now keep their natural aspect ratio */
.project-image{
    margin-top:30px;
    border:1px solid rgba(255,255,255,.1);
    border-radius:14px;
    overflow:hidden;
    background:rgba(255,255,255,.02);
}

.project-image img{
    display:block;
    width:100%;
    height:auto;
}

.caption{
    color:#94a3b8;
    margin-top:10px;
}

.skills{
    display:flex;
    flex-wrap:wrap;
    gap:10px;
}

.skill{
    background:#172554;
    color:#dbeafe;
    padding:10px 18px;
    border-radius:50px;
}

.contact-link{
    color:#60a5fa;
}

footer{
    text-align:center;
    padding:60px;
    color:#64748b;
}

@media(max-width:900px){

    .hero h1{
        font-size:3rem;
    }

    .hero h2{
        font-size:1.3rem;
    }

    .nav-links{
        display:none;
    }

}

</style>

</head>

<body>

<nav>

<div class="nav-inner">

<div class="logo">
Na'eem Fields
</div>

<div class="nav-links">

<a href="#about">About</a>
<a href="#education">Education</a>
<a href="#experience">Experience</a>
<a href="#trading">Trading</a>
<a href="#projects">Projects</a>
<a href="#contact">Contact</a>

</div>

</div>

</nav>

<section class="hero">

<div class="hero-content">

<div class="hero-label">
CYBERSECURITY • ECONOMICS • MATHEMATICS
</div>

<h1>
Na'eem Fields
</h1>

<h2>
Quantitative Researcher • Futures Trader • Software Developer
</h2>

<p>
I combine cybersecurity, economics, mathematics, software engineering, and market research to build quantitative trading systems, statistical models, and financial-market tools. My work focuses on transforming complex data into actionable decision-making frameworks through technology and research.
</p>

<a href="#projects" class="btn">
Explore Workspace
</a>

</div>

</section>

<section id="about" class="section">

<div class="container">

<div class="window">

<div class="window-bar">

<div class="dot red"></div>
<div class="dot yellow"></div>
<div class="dot green"></div>

</div>

<div class="window-content">

<h2>About Me</h2>

<p>
I am a University of Detroit Mercy student pursuing studies in Cybersecurity, Economics, and Mathematics with a strong interest in quantitative finance, software development, market research, and probabilistic modeling.
</p>

<br>

<p>
My work focuses on building systems that transform complex information into actionable insights. Whether analyzing information security risks, market behavior, economic conditions, or statistical relationships, I approach problems through data, structure, and measurable outcomes.
</p>

<br>

<p>
Outside of academics, I develop custom TradingView indicators, quantitative trading systems, probabilistic market-state models, and financial research frameworks used in futures-market analysis and live trading environments.
</p>

<br>

<p>
My long-term interests include financial technology, quantitative research, cybersecurity, market microstructure, and the development of analytical software systems that improve decision-making under uncertainty.
</p>

</div>

</div>

</div>

</section>

<section id="education" class="section">

<div class="container">

<div class="window">

<div class="window-bar">

<div class="dot red"></div>
<div class="dot yellow"></div>
<div class="dot green"></div>

</div>

<div class="window-content">

<h2>Education</h2>

<div class="card">

<h3>University of Detroit Mercy</h3>

<p>

Bachelor's Studies

<br><br>

Cybersecurity

<br>

Economics

<br>

Mathematics

</p>

<br>

<p>
Relevant areas of study include:
</p>

<ul style="margin-left:20px;color:#94a3b8;line-height:2;">

<li>Digital Forensics</li>

<li>Network Security</li>

<li>Linux Administration</li>

<li>Probability Theory</li>

<li>Statistics</li>

<li>Economic Analysis</li>

<li>Microeconomics</li>

<li>Macroeconomics</li>

<li>Risk Modeling</li>

<li>Quantitative Research</li>

</ul>

</div>

</div>

</div>

</div>

</section>

<section id="experience" class="section">

<div class="container">

<div class="window">

<div class="window-bar">

<div class="dot red"></div>
<div class="dot yellow"></div>
<div class="dot green"></div>

</div>

<div class="window-content">

<h2>Professional Experience</h2>

<div class="card">

<h3>General Motors</h3>

<p>
Cybersecurity Intern Team Lead
</p>

<br>

<p>
June 2022 – August 2022
</p>

<br>

<p>
Provided leadership and coordination within a cybersecurity internship environment while supporting security-focused initiatives and team objectives. Developed experience in project coordination, cybersecurity operations, collaboration, and problem solving inside a large enterprise environment.
</p>

</div>

<div class="card">

<h3>Citibank</h3>

<p>
Contracted Floor Trader
</p>

<br>

<p>
September 12, 2025 – October 15, 2026
</p>

<br>

<p>
Focused on lower-timeframe futures-market execution, market structure analysis, risk management, and trade decision frameworks.
</p>

<br>

<p>
Designed and developed proprietary trading tools from the ground up to support market analysis, signal generation, execution workflows, and quantitative research. Combined auction-market concepts, volatility analysis, trend classification, and statistical methods to improve decision making in active trading environments.
</p>

</div>

</div>

</div>

</div>

</section>

<section id="trading" class="section">

<div class="container">

<div class="window">

<div class="window-bar">

<div class="dot red"></div>
<div class="dot yellow"></div>
<div class="dot green"></div>

</div>

<div class="window-content">

<h2>Trading Experience</h2>

<p>
Active futures trader with experience operating through proprietary trading firms, live funded environments, and independent live trading accounts.
</p>

<br>

<p>
My trading methodology combines quantitative research, market structure analysis, auction market theory, statistical modeling, probability, and risk management.
</p>

<h3 style="margin-top:40px;">
Live Proprietary Trading Firms
</h3>

<div class="card">

<ul style="margin-left:20px;color:#94a3b8;line-height:2;">

<li>Topstep (Live)</li>

<li>Take Profit Trader (Live)</li>

<li>Funded Futures Network (Live)</li>

<li>Blue Guardian (Live)</li>

<li>BluSky Trading (Live)</li>

<li>Independent Live Trading Accounts</li>

</ul>

</div>

<h3 style="margin-top:40px;">
Markets Traded
</h3>

<div class="card">

<ul style="margin-left:20px;color:#94a3b8;line-height:2;">

<li>Nasdaq Futures (NQ)</li>

<li>E-mini S&P 500 (ES)</li>

<li>Russell 2000 Futures (RTY)</li>

</ul>

</div>

<h3 style="margin-top:40px;">
Research Areas
</h3>

<div class="card">

<ul style="margin-left:20px;color:#94a3b8;line-height:2;">

<li>Auction Market Theory</li>

<li>Market Structure Analysis</li>

<li>VWAP Analysis</li>

<li>Volume Profile</li>

<li>Volatility Modeling</li>

<li>Markov Regime Analysis</li>

<li>Statistical Testing</li>

<li>Risk Management</li>

<li>Probabilistic Forecasting</li>

</ul>

</div>

</div>

</div>

</div>

</section>

<section id="projects" class="section">

<div class="container">

<div class="window">

<div class="window-bar">

<div class="dot red"></div>
<div class="dot yellow"></div>
<div class="dot green"></div>

</div>

<div class="window-content">

<h2>Research & Development Projects</h2>

<p>
These projects represent the intersection of quantitative finance, software development, market research, probability theory, and statistical analysis. Each system was either developed for active market participation or to improve trading decision frameworks through objective and repeatable methodologies.
</p>

<!-- PROJECT 1 -->

<div class="project">

<div class="project-label">
TRADINGVIEW DEVELOPMENT
</div>

<h3>Failed Auction Indicator</h3>

<p>
Developed a proprietary TradingView indicator from the ground up using Pine Script to automate the identification of failed auction conditions in futures markets.
</p>

<br>

<p>
The project converts auction-market theory concepts into objective and repeatable trading signals while reducing discretionary interpretation and improving consistency across varying market conditions.
</p>

<br>

<p>
The indicator became a core component of a broader trading framework used across proprietary trading firms, live funded accounts, and independent trading environments.
</p>

<br>

<p>
Key Features:
</p>

<ul style="margin-left:20px;color:#94a3b8;line-height:2;">

<li>Automated Failed Auction Detection</li>

<li>Reversal Identification</li>

<li>Market Structure Validation</li>

<li>Volatility Filtering</li>

<li>Risk Management Integration</li>

<li>TradingView Automation</li>

</ul>

<br>

<p>

GitHub Repository:

<br><br>

<a
class="contact-link"
target="_blank"
href="https://github.com/Celembrimbor/Failed-auction">

Celembrimbor / Failed-Auction

</a>

</p>

<div class="project-image">

<img src="images/failed.png"
alt="Failed Auction Indicator">

</div>

<div class="caption">

Custom Pine Script indicator identifying failed auction conditions within futures markets.

</div>

</div>

<!-- PROJECT 2 -->

<div class="project">

<div class="project-label">
PROBABILISTIC MODELING
</div>

<h3>Russell 2000 Markov Regime Strategy</h3>

<p>
Developed a probabilistic market-state classification framework used to evaluate bullish, bearish, and neutral market environments through transition probabilities and regime persistence analysis.
</p>

<br>

<p>
The model analyzes trend behavior, market volatility, and state transitions to determine favorable trading conditions while reducing exposure during unfavorable environments.
</p>

<br>

<p>
Research Areas:
</p>

<ul style="margin-left:20px;color:#94a3b8;line-height:2;">

<li>Markov Processes</li>

<li>State Classification</li>

<li>Transition Probabilities</li>

<li>Volatility Analysis</li>

<li>Trend Persistence Modeling</li>

<li>Regime Detection</li>

</ul>

<div class="project-image">

<img src="images/mok.png" alt="Markov Dashboard">

</div>

<div class="caption">

Russell 2000 regime-classification model displaying probability transitions and state analysis.

</div>

</div>

<!-- PROJECT 3 -->

<div class="project">

<div class="project-label">
QUANTITATIVE VALIDATION
</div>

<h3>Strategy Validation & Performance Analytics</h3>

<p>
Performed extensive historical testing and validation of trading frameworks to evaluate robustness, profitability, expectancy, and drawdown characteristics across changing market environments.
</p>

<br>

<p>
Objective:
</p>

<ul style="margin-left:20px;color:#94a3b8;line-height:2;">

<li>Measure Risk-Adjusted Returns</li>

<li>Evaluate Trade Expectancy</li>

<li>Analyze Drawdowns</li>

<li>Identify Statistical Edge</li>

<li>Validate Long-Term Performance</li>

</ul>

<div style="
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:20px;
margin-top:30px;
">

<div class="card">
<h3>Profit Factor</h3>
<p>1.628</p>
</div>

<div class="card">
<h3>Win Rate</h3>
<p>51.94%</p>
</div>

<div class="card">
<h3>Net Profit</h3>
<p>$8,745</p>
</div>

<div class="card">
<h3>Max Drawdown</h3>
<p>$1,212</p>
</div>

</div>

<div class="project-image">

<img src="images/mokR.png" alt="Performance Analytics">

</div>

<div class="caption">

Historical strategy analytics used to measure risk, performance, consistency, and overall system robustness.

</div>

</div>

<!-- PROJECT 4 -->

<div class="project">

<div class="project-label">
QUANTITATIVE RESEARCH
</div>

<h3>Fibonacci Capitulation Model</h3>

<p>
Designed and developed a proprietary market-analysis framework that combines Fibonacci-based measurements with market structure, volatility modeling, and auction-market principles to identify potential capitulation events and exhaustion zones.
</p>

<br>

<p>
The objective of the framework is to locate regions where buying or selling pressure may be reaching exhaustion while providing objective areas for trade location and risk assessment.
</p>

<br>

<p>
Framework Components:
</p>

<ul style="margin-left:20px;color:#94a3b8;line-height:2;">

<li>Fibonacci Retracements</li>

<li>Fibonacci Extensions</li>

<li>Volume Profile Analysis</li>

<li>Market Structure Validation</li>

<li>VWAP Positioning</li>

<li>Volatility Measurements</li>

<li>Statistical Confirmation</li>

</ul>

<div class="project-image">

<img src="images/DD.png" alt="Fibonacci Capitulation Model">

</div>

<div class="caption">

Fibonacci Capitulation Model used to identify exhaustion zones and potential market reversals.

</div>

</div>

</div>

</div>

</div>

</section>

<section id="skills" class="section">

<div class="container">

<div class="window">

<div class="window-bar">

<div class="dot red"></div>
<div class="dot yellow"></div>
<div class="dot green"></div>

</div>

<div class="window-content">

<h2>Technical Skills</h2>

<h3 style="margin-bottom:20px;">
Cybersecurity
</h3>

<div class="skills">

<div class="skill">Digital Forensics</div>

<div class="skill">Network Security</div>

<div class="skill">Linux Administration</div>

<div class="skill">Risk Assessment</div>

<div class="skill">Cyber Defense</div>

<div class="skill">Security Analysis</div>

</div>

<h3 style="margin-top:40px;margin-bottom:20px;">
Economics & Mathematics
</h3>

<div class="skills">

<div class="skill">Microeconomics</div>

<div class="skill">Macroeconomics</div>

<div class="skill">Probability Theory</div>

<div class="skill">Statistics</div>

<div class="skill">Quantitative Analysis</div>

<div class="skill">Financial Markets</div>

<div class="skill">Economic Research</div>

<div class="skill">Data Modeling</div>

</div>

<h3 style="margin-top:40px;margin-bottom:20px;">
Software Development
</h3>

<div class="skills">

<div class="skill">Pine Script</div>

<div class="skill">Python</div>

<div class="skill">Java</div>

<div class="skill">C++</div>

<div class="skill">TradingView</div>

<div class="skill">NinjaTrader</div>

<div class="skill">Git</div>

<div class="skill">System Design</div>

</div>

<h3 style="margin-top:40px;margin-bottom:20px;">
Trading & Quantitative Research
</h3>

<div class="skills">

<div class="skill">Auction Market Theory</div>

<div class="skill">Volume Profile</div>

<div class="skill">VWAP</div>

<div class="skill">Market Structure</div>

<div class="skill">Markov Models</div>

<div class="skill">Statistical Validation</div>

<div class="skill">Risk Management</div>

<div class="skill">Futures Trading</div>

<div class="skill">Market Microstructure</div>

<div class="skill">Volatility Analysis</div>

</div>

</div>

</div>

</div>

</section>

<section id="contact" class="section">

<div class="container">

<div class="window">

<div class="window-bar">

<div class="dot red"></div>
<div class="dot yellow"></div>
<div class="dot green"></div>

</div>

<div class="window-content">

<h2>Let's Connect</h2>

<p>
Thank you for taking the time to visit my portfolio.
</p>

<br>

<p>
I am interested in opportunities involving cybersecurity, quantitative research, software development, financial technology, market analysis, and trading-system design.
</p>

<br>

<p>
For professional opportunities, project discussions, research collaborations, consulting inquiries, or to request a copy of my resume, please contact me directly.
</p>

<br><br>

<h3>Email</h3>

<br>

<p>

<a
class="contact-link"
href="mailto:mracres@icloud.com">

mracres@icloud.com

</a>

</p>

<br><br>

<h3>GitHub</h3>

<br>

<p>

<a
class="contact-link"
href="https://github.com/Celembrimbor"
target="_blank">

github.com/Celembrimbor

</a>

</p>

<br><br>

<div class="card">

<h3>
Resume Available Upon Request
</h3>

<p>
Please contact me via email for a current copy of my resume, project details, or additional information regarding professional experience and quantitative research initiatives.
</p>

</div>

</div>

</div>

</div>

</section>

<footer>

<p>
© 2026 Na'eem Fields
</p>

<br>

<p>
Cybersecurity • Economics • Mathematics
</p>

<br>

<p style="color:#94a3b8;">
Quantitative Research • Futures Trading • Software Development
</p>

</footer>

</body>

</html>
