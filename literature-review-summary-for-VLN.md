<html>
<body>
<!--StartFragment--><h1>1. Title</h1>
<p><strong>Project Name:</strong> Vision-Language Navigation using Large Language Models</p>
<p><strong>Organization:</strong> Sabduh Foundation</p>
<p><strong>Team Members:</strong></p>
<ul>
<li>Amit Kumar Giri</li>
<li>Abhaynoor Singh</li>
<li>Birinder Singh</li>
</ul>
<p><strong>Mentor Name:</strong></p>
<ul>
<li><strong>Sukhjit Singh Sehra</strong></li>
</ul>
<hr>
<h1>2. Introduction &amp; Project Overview</h1>
<p>Vision-Language Navigation (VLN) is a research area in Artificial Intelligence where an agent navigates in an environment using natural language instructions and visual inputs.</p>
<p>The goal is to enable intelligent agents or robots to understand human instructions such as:</p>
<p>“Walk down the hallway and stop near the kitchen.”</p>
<p>This requires the agent to combine:</p>
<ul>
<li>computer vision</li>
<li>natural language understanding</li>
<li>navigation decision making</li>
</ul>
<p>Recent research has explored the use of <strong>Large Language Models (LLMs)</strong> to improve navigation reasoning capabilities.</p>
<p>This project studies recent VLN models including <strong>NavGPT, MapGPT, and NavGPT-2</strong>.</p>
<hr>
<h1>3. Problem Statement</h1>
<p>Despite progress in AI navigation systems, several challenges remain:</p>
<ul>
<li>Agents often fail to understand complex instructions.</li>
<li>Models struggle with long navigation paths.</li>
<li>Poor spatial reasoning leads to incorrect decisions.</li>
<li>Many systems rely only on local observations rather than understanding the whole environment.</li>
</ul>
<p><strong>Research Gap</strong></p>
<p>Earlier VLN models lacked strong reasoning capability and spatial understanding.</p>
<p>Therefore, new approaches like <strong>NavGPT and NavGPT-2</strong> attempt to improve navigation using <strong>LLM-based reasoning</strong>.</p>
<hr>
<h1>4. Project Objectives</h1>
<p>The main objectives of this study are:</p>
<ul>
<li>To understand Vision-Language Navigation systems.</li>
<li>To analyze recent research papers in the VLN domain.</li>
<li>To study LLM-based navigation approaches.</li>
<li>To compare different navigation models such as NavGPT, MapGPT, and NavGPT-2.</li>
<li>To identify future improvements in VLN systems.</li>
</ul>
<hr>
<h1>5. Review of Existing Literature</h1>
<p>Several research papers have explored Vision-Language Navigation.</p>
<h3>NavGPT</h3>
<p>NavGPT introduces the use of <strong>Large Language Models for navigation reasoning</strong>.</p>
<p>The model converts visual observations into text descriptions and allows the LLM to reason about navigation decisions.</p>
<h3>MapGPT</h3>
<p>MapGPT improves navigation by introducing <strong>environment maps</strong>.</p>
<p>It constructs a topological map and provides it to the LLM to help plan navigation paths.</p>
<h3>NavGPT-2</h3>
<p>NavGPT-2 focuses on improving <strong>navigation reasoning capabilities</strong>.</p>
<p>It trains models to generate <strong>structured reasoning traces</strong> before choosing navigation actions.</p>
<p>These approaches represent a shift from traditional navigation models to <strong>LLM-driven reasoning systems</strong>.</p>
<h3>Matterport-3d</h3>
<p>The Matterport3D dataset provides the foundational scale for this research, offering 10,800 panoramic RGB-D views across 90 building-scale environments, complete with precise 3D reconstructions and semantic segmentations. Building on these spatial models, the VLMaps (Visual Language Maps) framework introduces a way to fuse pretrained visual-language features directly into 3D maps</p>
<hr>
<h1>6. Techniques and Tools from Literature</h1>
<p>The following techniques are commonly used in VLN research:</p>
<h3>Techniques</h3>
<ul>
<li>Vision-language representation learning</li>
<li>Large Language Models (LLMs)</li>
<li>Reasoning-based navigation</li>
<li>Map-based navigation</li>
<li>Transformer-based architectures</li>
</ul>
<h3>Tools and Frameworks</h3>
<ul>
<li>PyTorch</li>
<li>Hugging Face Transformers</li>
<li>Habitat Simulator</li>
<li>CLIP (vision-language model)</li>
<li>GPT-based language models</li>
</ul>
<h3>Datasets Used</h3>
<ul>
<li><strong>Room-to-Room (R2R)</strong> – publicly downloadable</li>
<li><strong>RxR dataset</strong> – publicly available</li>
<li><strong>REVERIE dataset</strong> – downloadable benchmark dataset</li>
<li><strong>Matterport-3D dataset</strong></li>
</ul>
<hr>
<h1>7. Comparative Analysis</h1>

Model | Key Idea | Strengths | Weakness
-- | -- | -- | --
NavGPT | LLM-based reasoning | Good instruction understanding | Weak spatial awareness
MapGPT | Map-guided navigation | Better path planning | Map building complexity
NavGPT-2 | Improved reasoning capability | More reliable navigation decisions | Higher model complexity
<p>This comparison highlights how navigation systems are evolving from <strong>basic reasoning to structured reasoning systems</strong>.</p>

Feature | Matterport3D | Stanford 2D-3D-S | ScanNet | SUN3D | NYUv2
-- | -- | -- | -- | -- | --
Environment Type | Private Homes (Mostly) | Office Buildings | Diverse Indoor Rooms | Large Scale Video | Single Rooms
Total Scenes | 90 Buildings (2,056 rooms) | 3 Buildings (270 rooms) | 707 Distinct Rooms | 415 Sequences | 464 Rooms
Total Images | 194,400 RGB-D | ~70,000 (RGB only*) | 2.5 Million | Variable (Video) | 1,449
Panoramas | 10,800 ($360^{\circ}$) | None | None | None | None
Floor Space ($m^2$) | 46,561 | 6,020 | 34,453 | N/A | N/A
Object Categories | 40 Canonical | 13 | 20 | N/A | 40
Camera Setup | Stationary (Tripod) | Stationary (Tripod) | Handheld | Handheld | Handheld
Data Quality | High-Res HDR / No Blur | RGB only (Synthesized Depth) | Lower-Res / Motion Blur | Motion Blur / Noisy | Noisy Depth

Based on the technical comparisons provided in the paper, here are the primary advantages of **Matterport3D** over traditional datasets (such as NYUv2, ScanNet, SUN3D, and Stanford 2D-3D-S) formatted for your GitHub wiki:

### 🚀 Key Advantages of Matterport3D

#### 1. **Unprecedented Scale and Diversity**
* **Building-Scale vs. Room-Scale:** While datasets like NYUv2 and ScanNet focus on individual rooms or small sequences, Matterport3D captures **90 entire buildings** (averaging 2.6 floors per building).
* **Massive Data Volume:** It contains **194,400 RGB-D images** and **10,800 panoramas**, covering a total of **46,561 $m^2$** of floor space—significantly larger than the 6,020 $m^2$ in Stanford 2D-3D-S.

#### 2. **High-Fidelity Data Quality (Blur-Free)**
* **Stationary Capture:** Unlike ScanNet or SUN3D, which use handheld cameras prone to motion blur and rolling shutter artifacts, Matterport3D was captured using a **tripod-mounted rig**. This ensures crisp, HDR (High Dynamic Range) images.
* **Professional Hardware:** The use of Matterport Pro cameras provides much higher resolution and more reliable depth data than the consumer-grade Kinect sensors used in older "traditional" datasets.

#### 3. **Precise Global Alignment**
* **Geometric Consistency:** The dataset features a global registration error of **approx. 1cm or less**. This precision allows for highly accurate 3D reconstructions where walls and floors align perfectly across multiple rooms and levels.
* **Global Poses:** Every image is localized within a single coordinate system for the entire building, enabling long-range navigation and global path planning research.

#### 4. **$360^{\circ}$ Panoramic RGB-D**
* **Full Field of View:** Matterport3D provides **aligned color and depth panoramas** for every single viewpoint. This is a major advantage for tasks like region classification and loop closure detection, where seeing the "whole room" at once provides critical context that single-view images lack.

#### 5. **Rich Semantic Annotations**
* **Multi-Layer Labeling:** It includes 2D and 3D semantic segmentations, instance-level object labels, and **region-type labels** (e.g., "kitchen," "bedroom").
* **Canonical Taxonomy:** It uses a cleaned set of **40 canonical object categories** mapped to WordNet, making it more robust for machine learning than datasets with thousands of unorganized raw text labels.

#### 6. **Viewpoint Density**
* **Multiple Perspectives:** Due to the dense sampling of viewpoints (avg. 2.25m apart), each surface patch in a building is seen from an average of **11 different camera views**. This is invaluable for learning "view-invariant" features and robust keypoint matching.

#### 7. **Superior "Ground Truth" for Surface Normals**
* **Clean Training Data:** Because the depth maps are captured through a sophisticated continuous-spin process rather than a single-shot noisy IR sensor (like NYUv2), the **surface normals** derived from Matterport3D are much cleaner. This allows models trained on this data to capture fine architectural details that other models miss.



<hr>
<h1>8. Methodology</h1>
<p>The methodology for this literature review includes:</p>
<h3>Databases Used</h3>
<ul>
<li>arXiv</li>
<li>Google Scholar</li>
<li>IEEE Xplore</li>
</ul>
<h3>Keywords Used</h3>
<ul>
<li>Vision Language Navigation</li>
<li>VLN</li>
<li>NavGPT</li>
<li>MapGPT</li>
<li>LLM Navigation</li>
<li>AI Navigation Agents</li>
</ul>
<h3>Paper Selection Criteria</h3>
<ul>
<li>Recent research papers (2023–2024)</li>
<li>Papers focusing on LLM-based navigation</li>
<li>Papers evaluated on standard VLN datasets</li>
</ul>
<hr>
<h1>9. Current Project Progress</h1>
<p>Work completed so far:</p>
<ul>
<li>Studied fundamentals of Vision-Language Navigation.</li>
<li>Reviewed key research papers such as NavGPT, MapGPT, and NavGPT-2.</li>
<li>Understood navigation reasoning concepts.</li>
<li>Prepared literature review and presentation.</li>
</ul>
<hr>
<h1>10. Next Steps &amp; Future Work</h1>
<p>Future work for the project includes:</p>
<ul>
<li>Implementing VLN models in a simulation environment.</li>
<li>Studying navigation reasoning mechanisms in more detail.</li>
<li>Exploring improvements in spatial reasoning.</li>
<li>Evaluating navigation performance on benchmark datasets.</li>
</ul>
<hr>
<h1>11. Expected Outcomes</h1>
<p>The project aims to:</p>
<ul>
<li>Develop a deeper understanding of VLN systems.</li>
<li>Analyze modern AI navigation techniques.</li>
<li>Identify strengths and limitations of LLM-based navigation models.</li>
<li>Provide insights into future improvements for intelligent navigation agents.</li>
</ul>
<p>The study may contribute to advancements in:</p>
<ul>
<li>robotics navigation</li>
<li>autonomous systems</li>
<li>human-robot interaction</li>
</ul>
<hr>
<h1>12. References</h1>
<ol>
<li>NavGPT: Explicit Reasoning for Vision-Language Navigation</li>
<li>MapGPT: Map-Guided Prompting for Vision-Language Navigation</li>
<li>NavGPT-2: Unleashing Navigational Reasoning Capability for VLN</li>
<li>Anderson et al., Room-to-Room Dataset</li>
<li>Habitat AI Simulator</li>
<li>Matterport3d: Learning from rgb-d data in indoor environments</li>
</ol>
<!-- notionvc: 34bd937a-52a4-4f11-b645-5cdade59157c --><!--EndFragment-->
</body>
</html>