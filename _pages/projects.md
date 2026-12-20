---
layout: page
title: Projects
permalink: /projects/
description: "Funded research, technology transfer, patents, and software."
nav: true
nav_order: 4
---

<style>
/* 标题样式 */
h4 {
  position: relative;
  padding-bottom: 10px;
  margin-bottom: 12px;
  margin-top: 30px;
  color: var(--global-text-color);
  font-size: 1.3em;
  font-weight: 600;
}

h4:first-of-type {
  margin-top: 0;
}

h4:after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 0;
  width: 50px;
  height: 3px;
  background: var(--global-theme-color);
  border-radius: 3px;
}

h5 {
  margin-top: 0;
  margin-bottom: 8px;
  color: var(--global-text-color);
  font-size: 1.1em;
  font-weight: 600;
  padding-left: 0;
  border-left: none;
  position: relative;
  display: inline-block;
  background: linear-gradient(120deg, rgba(33, 150, 243, 0.12), rgba(3, 169, 244, 0.05));
  padding: 5px 12px;
  border-radius: 8px;
  border: 1px solid rgba(33, 150, 243, 0.15);
  box-shadow: 0 2px 4px rgba(33, 150, 243, 0.05);
  transition: all 0.3s ease;
}

h5:hover {
  transform: none;
  box-shadow: 0 2px 4px rgba(33, 150, 243, 0.05);
  background: linear-gradient(120deg, rgba(33, 150, 243, 0.12), rgba(3, 169, 244, 0.05));
}

/* 专利相关样式 */
/* 基础列表样式 */
.artistic-list {
  list-style-type: disc;
  padding-left: 1.35em;
  margin-bottom: 0;
}

.artistic-list li {
  padding-left: 3px;
  margin-bottom: 0.5em;
}

.artistic-list li:last-child {
  margin-bottom: 0;
}

/* 链接样式 */
.artistic-list a {
  color: var(--global-theme-color);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  font-weight: 500;
}

.artistic-list a:after {
  content: "📄";
  margin-left: 5px;
  font-size: 0.9em;
}

/* 响应式调整 */
@media (max-width: 768px) {
  .artistic-list li {
    padding-left: 3px;
    margin-bottom: 0.8em;
  }
}

/* 研究方向卡片样式 */
.research-area {
  padding: 0;
  margin-bottom: 14px;
  border-bottom: none;
}

.research-area h5 {
  color: var(--global-text-color);
  font-weight: 600;
  margin-bottom: 8px;
  font-size: 1.1em;
}

.research-area p {
  margin-bottom: 12px;
  text-align: justify;
}

.funding-subheading {
  margin: 0 0 8px;
}

.funding-list {
  margin-bottom: 12px;
  padding-left: 1.35em;
}

.funding-list li {
  margin-bottom: 10px;
  padding-left: 3px;
}

.funding-list li:last-child {
  margin-bottom: 0;
}

.funding-project-title {
  display: block;
  color: var(--global-text-color);
  font-weight: 300;
  line-height: 1.45;
}

.funding-project-meta {
  display: block;
  margin-top: 2px;
  color: var(--global-text-color-light);
  font-size: 0.92em;
  line-height: 1.45;
}

/* Four-column gallery layout. */
.project-four-column-gallery {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  margin-right: -15px;
  margin-left: -15px;
}

.project-four-column-gallery > .row {
  display: contents;
}

.project-four-column-gallery .col-md-4 {
  width: auto;
  max-width: none;
  padding-right: 15px;
  padding-left: 15px;
}

.project-four-column-gallery .col-md-4 img {
  height: 165px !important;
  object-fit: cover;
}

.project-four-column-gallery p {
  margin: 8px 0 0 !important;
}

@media (max-width: 768px) {
  .project-four-column-gallery {
    grid-template-columns: 1fr;
  }
}

</style>

<h4>Funded Research Projects</h4>

<h5 class="funding-subheading">Current &amp; Upcoming Participated Projects</h5>
<ul class="funding-list">
  <li><span class="funding-project-title">World Models for Deployable Reinforcement Learning Agents: Autonomous Driving Across Simulation and Physical Domains</span><span class="funding-project-meta">Funding source: USDOT through CCAT · Award total: $250,000 · Period: starts 2027 · Role: Contributed to Proposal</span></li>
  <li><span class="funding-project-title">Domain-Specific Foundation Models for Safe and Intelligent Transportation</span><span class="funding-project-meta">Funding source: Wisconsin Alumni Research Foundation (WARF) · Award total: $56,315 · Period: 07/01/2026–06/30/2027 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">Safe and Trustworthy Human-Centered Mobility: Leveraging Foundation Models and Digital Twins for Vulnerable Road User–Vehicle Interactions</span><span class="funding-project-meta">Funding source: USDOT through CCAT with OVCR match funding · Award total: $170,000 · Period: 01/01/2026–12/31/2026 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">Towards Safe and Efficient Autonomous Driving: A Synergistic Approach with Human Expertise and Multimodal Large Language Models</span><span class="funding-project-meta">Funding source: USDOT through CCAT with OVCR match funding · Award total: $170,000 · Period: 01/01/2026–12/31/2026 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">Using Connected Intelligent Transportation to Enhance Vulnerable Road User Safety: Phase II Real-World Testing and Deployment</span><span class="funding-project-meta">Funding source: USDOT through CCAT with OVCR match funding · Award total: $250,000 · Period: 01/01/2025–12/31/2026 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">Using Connected Intelligent Transportation to Enhance Vulnerable Road User Safety</span><span class="funding-project-meta">Funding source: USDOT through CCAT · Award total: $220,000 · Period: 2024–2026 · Role: Project Core Member</span></li>
</ul>

<h5 class="funding-subheading">Previously Led Projects</h5>
<ul class="funding-list">
  <li><span class="funding-project-title">Design of a City Traffic State Monitoring System Based on RSSI Communication Signals</span><span class="funding-project-meta">Funding source: Special Fund for Science and Technology Innovation Strategy of Guangdong Province (Key Project) · Award total: ¥60,000 · Period: 04/2019–12/2021 · Role: Project Principal · Project No. pdjh2020a0030</span></li>
  <li><span class="funding-project-title">Traffic Status Perception and Monitoring Technology Based on WiFi Scanner Data</span><span class="funding-project-meta">Funding source: South China University of Technology Postgraduate Professional Competition Program (Key Project) · Award total: ¥20,000 · Period: 12/2018–12/2019 · Role: Project Principal · Project No. j2tw201904005</span></li>
  <li><span class="funding-project-title">Urban Traffic Flow Network Sensing System Based on Dedicated Short-Range Communications (DSRC)</span><span class="funding-project-meta">Funding source: South China University of Technology Postgraduate Professional Competition Program · Award total: ¥5,000 · Period: 12/2019–12/2020 · Role: Project Principal · Project No. j2tw202004010</span></li>
  <li><span class="funding-project-title">A Digital Twin-Based Approach for the Design and Multi-Objective Optimization of a Hollow Glass Production Line</span><span class="funding-project-meta">Funding source: Special Fund for Science and Technology Innovation Cultivation of Guangdong University Students · Award total: ¥20,000 + ¥10,000 · Period: 12/2016–12/2017 · Role: Project Principal · Project No. pdjh2017b0161 &amp; pdjh2017b0169</span></li>
</ul>

<h5 class="funding-subheading">Previously Participated Projects</h5>
<ul class="funding-list">
  <li><span class="funding-project-title">SafetyGPT: Domain-Specific Multi-Modal LLM for Transport Safety and Management</span><span class="funding-project-meta">Funding source: NVIDIA · Award total: $40,000 in computing resources and unrestricted gift support · Period: 04/01/2025–09/30/2026 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">EdgeTwin: An Edge AI-Enabled Digital Twin Framework for Intelligent Traffic Infrastructure Management and Safety</span><span class="funding-project-meta">Funding source: NVIDIA · Award total: $19,998 in hardware and unrestricted gift support · Period: 07/01/2025–06/30/2026 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">Physics-Enhanced Residual Learning for Autonomous Vehicle Operations</span><span class="funding-project-meta">Funding source: Wisconsin Alumni Research Foundation (WARF) · Award total: $56,460 · Period: 2025–2026 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">Security Defense of Transportation Networks against Cyber Attacks: A Physics-Informed AI Approach</span><span class="funding-project-meta">Funding source: USDOT through CCAT · Award total: $220,000 · Period: 2024–2026 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">AI in Transportation</span><span class="funding-project-meta">Funding source: Wisconsin Department of Transportation (WisDOT) · Award total: $95,000 · Period: 2024–2025 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">Your Vehicle, Your Way: Human Preference-Based AI for Personalized Autonomous Driving</span><span class="funding-project-meta">Funding source: Wisconsin Alumni Research Foundation (WARF) · Award total: $50,861 · Period: 2024–2025 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">Convergence of AI and Physics for Vehicular Traffic Control</span><span class="funding-project-meta">Funding source: Wisconsin Alumni Research Foundation (WARF) · Award total: $50,861 · Period: 2023–2024 · Role: Contributed to Proposal</span></li>
  <li><span class="funding-project-title">Promoting CAV Deployment by Enhancing the Perception Phase of Autonomous Driving Using Explainable AI</span><span class="funding-project-meta">Funding source: U.S. Department of Transportation through CCAT · Award total: $120,000 · Period: 04/01/2022–03/31/2023 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">Leveraging Control Theory to Facilitate UAV Application for CAV Deployment</span><span class="funding-project-meta">Funding source: U.S. Department of Transportation through CCAT · Award total: $100,000 · Period: 04/01/2022–03/31/2023 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">Long-Distance Bus Corridor Signal Priority and Speed Guidance Coordinated Ecological Control</span><span class="funding-project-meta">Funding source: National Natural Science Foundation of China (Youth Program) · Award total: ¥240,000 · Period: 01/2020–12/2022 · Role: Project Core Member · Project No. 61903145</span></li>
  <li><span class="funding-project-title">Research on Key Technologies for Multi-Source Data Fusion and Hidden-Danger Perception Systems</span><span class="funding-project-meta">Funding source: National Key R&amp;D Program of China, “Comprehensive Transportation and Intelligent Transportation” Key Special Project · Award total: ¥264,700 · Period: 01/2019–12/2021 · Role: Project Core Member · Project No. 2018YFB1601601</span></li>
  <li><span class="funding-project-title">Research and Development of Intelligent Patrol Robot Technology and Equipment for Unattended Substations in Hazardous Environments</span><span class="funding-project-meta">Funding source: Guangzhou Science and Technology Innovation Project, Key Technologies R&amp;D Program · Award total: ¥1,000,000 · Period: 04/2018–03/2020 · Role: Project Core Member · Project No. 201803030045</span></li>
  <li><span class="funding-project-title">Cost-Benefit Estimation and Subsidy Evaluation System for Public Transit in Baise City</span><span class="funding-project-meta">Funding source: Baise Road Transport Administration · Award total: ¥60,000 · Period: 2018–2019 · Role: Project Core Member</span></li>
  <li><span class="funding-project-title">A New Operating Model for a Mobile-Internet-Based UAV Android Ground Station</span><span class="funding-project-meta">Funding source: National Undergraduate Training Program for Innovation and Entrepreneurship · Award total: ¥20,000 · Period: 2016–2017 · Role: Project Core Member · Project No. 201611845042</span></li>
</ul>

<h4>Entrepreneurship &amp; Technology Transfer</h4>

<!-- <p style="text-align: justify;">
  Growing up in Shenzhen, China, I witnessed the city's remarkable transformation from a small fishing village into a global technology hub - what many call the "Shenzhen speed." This environment planted the seeds of entrepreneurial spirit in me from an early age. During high school, I ventured into selling phone cards, coordinating food delivery services for school, setting up market stalls, selling courses, and organizing the campus laundry market. These experiences laid the foundation for my understanding of business models. 
</p> -->
  
<p style="text-align: justify;">  
Prior to my Ph.D. studies, I co-founded two technology companies in China. Through this experience, I worked with industry professionals on practical applications of research and gained experience in technology development and commercialization. The companies also engaged in discussions concerning more than <b>3 million RMB</b> in potential investment with institutions including <b>Yueke Securities</b> and <b>CITIC Securities</b>.
</p>

<!-- Entrepreneurship images -->
<div class="project-four-column-gallery">
<div class="row">
  <div class="col-md-4 mt-3">
    <img class="img-fluid rounded z-depth-1" src="../assets/personal/entrepreneurship/2021-qinglan-3.jpg" srcset="../assets/personal/entrepreneurship/2021-qinglan-3-thumb-900.webp 900w, ../assets/personal/entrepreneurship/2021-qinglan-3-thumb-1600.webp 1600w" sizes="(max-width: 768px) 100vw, 33vw" style="width: 100%; height: 220px; object-fit: cover;" loading="lazy">
    <p style="text-align: center; margin-top: 10px; color: var(--global-text-color-light); font-size: 0.9em;">
      Qinglan Entrepreneurship Competition (2021)
    </p>
  </div>
  <div class="col-md-4 mt-3">
    <img class="img-fluid rounded z-depth-1" src="../assets/personal/entrepreneurship/2021-qinglan-4.jpg" srcset="../assets/personal/entrepreneurship/2021-qinglan-4-thumb-900.webp 900w, ../assets/personal/entrepreneurship/2021-qinglan-4-thumb-1600.webp 1600w" sizes="(max-width: 768px) 100vw, 33vw" style="width: 100%; height: 220px; object-fit: cover;" loading="lazy">
    <p style="text-align: center; margin-top: 10px; color: var(--global-text-color-light); font-size: 0.9em;">
      Qinglan Entrepreneurship Competition (2021)
    </p>
  </div>
  <div class="col-md-4 mt-3">
    <img class="img-fluid rounded z-depth-1" src="../assets/personal/entrepreneurship/2020-wininguangdong-2.jpg" srcset="../assets/personal/entrepreneurship/2020-wininguangdong-2-thumb-900.webp 900w, ../assets/personal/entrepreneurship/2020-wininguangdong-2-thumb-1600.webp 1600w" sizes="(max-width: 768px) 100vw, 33vw" style="width: 100%; height: 220px; object-fit: cover;" loading="lazy">
    <p style="text-align: center; margin-top: 10px; color: var(--global-text-color-light); font-size: 0.9em;">
      Winning Guangdong Competition (2020)
    </p>
  </div>
</div>

<div class="row mt-1">
  <div class="col-md-4 mt-3">
    <img class="img-fluid rounded z-depth-1" src="../assets/personal/entrepreneurship/2020-wininguangdong-4.jpg" srcset="../assets/personal/entrepreneurship/2020-wininguangdong-4-thumb-900.webp 900w, ../assets/personal/entrepreneurship/2020-wininguangdong-4-thumb-1600.webp 1600w" sizes="(max-width: 768px) 100vw, 33vw" style="width: 100%; height: 220px; object-fit: cover;" loading="lazy">
    <p style="text-align: center; margin-top: 10px; color: var(--global-text-color-light); font-size: 0.9em;">
      Winning Guangdong Competition (2020)
    </p>
  </div>
  <div class="col-md-4 mt-3">
    <img class="img-fluid rounded z-depth-1" src="../assets/personal/entrepreneurship/2020-wininguangdong-6.png" srcset="../assets/personal/entrepreneurship/2020-wininguangdong-6-thumb-900.webp 900w, ../assets/personal/entrepreneurship/2020-wininguangdong-6-thumb-1600.webp 1600w" sizes="(max-width: 768px) 100vw, 33vw" style="width: 100%; height: 220px; object-fit: cover;" loading="lazy">
    <p style="text-align: center; margin-top: 10px; color: var(--global-text-color-light); font-size: 0.9em;">
      Winning Guangdong Competition (2020)
    </p>
  </div>
  <div class="col-md-4 mt-3">
    <img class="img-fluid rounded z-depth-1" src="../assets/personal/entrepreneurship/2020-chuangkeguangdong-2.jpg" style="width: 100%; height: 220px; object-fit: cover;" loading="lazy">
    <p style="text-align: center; margin-top: 10px; color: var(--global-text-color-light); font-size: 0.9em;">
      Chuangke Guangdong Competition (2020)
    </p>
  </div>
</div>

<div class="row mt-1">
  <div class="col-md-4 mt-3">
    <img class="img-fluid rounded z-depth-1" src="../assets/personal/entrepreneurship/2020-chuangkeguangdong-3.jpg" style="width: 100%; height: 220px; object-fit: cover;" loading="lazy">
    <p style="text-align: center; margin-top: 10px; color: var(--global-text-color-light); font-size: 0.9em;">
      Chuangke Guangdong Competition (2020)
    </p>
  </div>
</div>
</div>


<h4>Patents &amp; Intellectual Property</h4>

<div class="research-area">
<h5>Granted Patents</h5>
<ul class="artistic-list">
<li>An RSSI fitting method for tracking low-speed moving vehicles. <a href="../assets/patents/patent_CN201811368105.7.pdf" target="_blank">PDF</a><br>
Yongjie Lin, <strong>Zilin Huang</strong>, and Lunhui Xu. <em>Invention patent · Application No. CN201811368105.7</em>.</li>

<li>A positioning method for low-speed moving vehicles based on RSSI. <a href="../assets/patents/patent_CN201811368103.8.pdf" target="_blank">PDF</a><br>
Yongjie Lin, <strong>Zilin Huang</strong>, Sheng Zhao, Lunhui Xu, and Shanyu Tang. <em>Invention patent · Application No. CN201811368103.8</em>.</li>

<li>Urban traffic operation evaluation method based on ecological index. <a href="../assets/patents/patent_CN201911419439.7.pdf" target="_blank">PDF</a><br>
Yongjie Lin, Weijia Zeng, Yanqing Yang, Yuming Cheng, Yuheng Liu, Haixia Guan, and <strong>Zilin Huang</strong>. <em>Invention patent · Application No. CN201911419439.7</em>.</li>

<li>A device for counting the number of passengers getting on and off in a portable bus. <a href="../assets/patents/patent_CN201920581476.7.pdf" target="_blank">PDF</a><br>
<strong>Zilin Huang</strong>, Yongjie Lin, and Lunhui Xu. <em>Utility model patent · Application No. CN201920581476.7</em>.</li>

<li>A device for road traffic congestion detection and dredging based on RSSI. <a href="../assets/patents/patent_CN202021751310.4.pdf" target="_blank">PDF</a><br>
<strong>Zilin Huang</strong>, Yuzhuang Pian, Yongjie Lin, Pan Wu, and Yuqing Zhan. <em>Utility model patent · Application No. CN202021751310.4</em>.</li>

<li>A vehicle positioning device based on RSSI and inertial navigation. <a href="../assets/patents/patent_CN201920574767.3.pdf" target="_blank">PDF</a><br>
Yongjie Lin, <strong>Zilin Huang</strong>. <em>Utility model patent · Application No. CN201920574767.3</em>.</li>

<li>Micro device for positioning moving target based on RSSI. <a href="../assets/patents/patent_CN201920574719.4.pdf" target="_blank">PDF</a><br>
Yongjie Lin, <strong>Zilin Huang</strong>. <em>Utility model patent · Application No. CN201920574719.4</em>.</li>

<li>Unmanned trolley obstacle avoidance system based on machine vision and infrared sensor. <a href="../assets/patents/patent_CN202020235979.1.pdf" target="_blank">PDF</a><br>
Yongjie Lin, <strong>Zilin Huang</strong>, and Lunhui Xu. <em>Utility model patent · Application No. CN202020235979.1</em>.</li>

<li>A visual navigation system for assisting unmanned vehicles. <a href="../assets/patents/patent_CN202020235977.2.pdf" target="_blank">PDF</a><br>
Yongjie Lin, <strong>Zilin Huang</strong>, and Lunhui Xu. <em>Utility model patent · Application No. CN202020235977.2</em>.</li>

<li>Target intrusion detection device based on wireless communication signals. <a href="../assets/patents/patent_CN202020965272.6.pdf" target="_blank">PDF</a><br>
Yongjie Lin, <strong>Zilin Huang</strong>, and Lunhui Xu. <em>Utility model patent · Application No. CN202020965272.6</em>.</li>

<li>RSSI-based positioning and early warning device for two-passenger and one-dangerous vehicles. <a href="../assets/patents/patent_CN202021751321.2.pdf" target="_blank">PDF</a><br>
Yuzhuang Pian, <strong>Zilin Huang</strong>, Yongjie Lin, Yuqing Zhan, and Pan Wu. <em>Utility model patent · Application No. CN202021751321.2</em>.</li>

<li>A kind of elevator apparatus of wheel. <a href="../assets/patents/patent_CN201620682753.X.pdf" target="_blank">PDF</a><br>
Chao He, Zhanqin Yu, Zequan Hong, Chengzhao Zhang, Ziping Chen, and <strong>Zilin Huang</strong>. <em>Utility model patent · Application No. CN201620682753.X</em>.</li>

<li>Tunnel vehicle accident detection and early warning device based on RSSI. <a href="../assets/patents/patent_CN202120982224.2.pdf" target="_blank">PDF</a><br>
Bin Rao, Zhihong Ye, Yongjie Lin, Haochuan Zhong, Yuqing Zhan, Jiajun Wu, Yuzhuang Pian, and <strong>Zilin Huang</strong>. <em>Utility model patent · Application No. CN202120982224.2</em>.</li>

</ul>
</div>

<div class="research-area">
<h5>Pending Patent Applications</h5>
<ul class="artistic-list">
<li>Subway changes to public transport activity recognition method, system, computer equipment and storage medium. <a href="../assets/patents/patent_CN201910051795.1.pdf" target="_blank">PDF</a><br>
<strong>Zilin Huang</strong>, and Lunhui Xu. <em>Invention patent application · Application No. CN201910051795.1</em>.</li>

<li>The recognition methods of metro passenger time getting off, system, computer equipment and storage medium. <a href="../assets/patents/patent_CN201910051785.8.pdf" target="_blank">PDF</a><br>
<strong>Zilin Huang</strong>, and Lunhui Xu. <em>Invention patent application · Application No. CN201910051785.8</em>.</li>

<li>A kind of hot spot junction of park and shift recognition methods based on IC card data. <a href="../assets/patents/patent_CN201910339482.6.pdf" target="_blank">PDF</a><br>
<strong>Zilin Huang</strong>, and Lunhui Xu. <em>Invention patent application · Application No. CN201910339482.6</em>.</li>

<li>A kind of subway station passenger flow monitoring method and system. <a href="../assets/patents/patent_CN201910338991.7.pdf" target="_blank">PDF</a><br>
<strong>Zilin Huang</strong>, Yongjie Lin, and Lunhui Xu. <em>Invention patent application · Application No. CN201910338991.7</em>.</li>

<li>A kind of traffic trip mode identification method based on wireless signal. <a href="../assets/patents/patent_CN201910581470.4.pdf" target="_blank">PDF</a><br>
Yongjie Lin, <strong>Zilin Huang</strong>. <em>Invention patent application · Application No. CN201910581470.4</em>.</li>

<li>RSSI-based smart-city pedestrian traffic collection device.<br>
Chao He, Han Wang, Guoqing Wu, Yuzhuang Pian, <strong>Zilin Huang</strong>, and Jianhong Chen. <em>Utility model application · Application No. CN202021782535.6</em>.</li>
</ul>
</div>

<div class="research-area">
<h5>Software Copyrights</h5>
<ul class="artistic-list">
<li>The Simulation System of Rapid Customization Design Platform for Hollow Glass Automatic Production Line V1.0<br>
Kuanyuan Li, <strong>Zilin Huang</strong>, Luo Fang, and Chuang Zhou. <em>Computer Software Copyright, 2017SR099863; Legal Status: Authorization</em>.</li>

<li>Intelligent Workshop Rapid Customization Design Platform System V1.0<br>
Xiaoping Li, Luo Fang, <strong>Zilin Huang</strong>, and Chuang Zhou. <em>Computer Software Copyright, 2017SR302066; Legal Status: Authorization</em>.</li>

<li>Student Organization Activity Approval System V1.0<br>
Junxing Zhang, Ruixuan Cai, Huanzeng Yang, <strong>Zilin Huang</strong>, Poyu Zhuang, Guangzheng Zhong, and Jiahao Jiang. <em>Computer Software Copyright, 2017SR099823; Legal Status: Authorization</em>.</li>

<li>Club Activities Background Management System V1.0<br>
Junxing Zhang, Huanzeng Yang, Poyu Zhuang, <strong>Zilin Huang</strong>, Guangzheng Zhong, and Jiahao Jiang. <em>Computer Software Copyright, 2017SR302060; Legal Status: Authorization</em>.</li>
</ul>
</div>
