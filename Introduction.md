<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ComfyUI Tutorial</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            max-width: 900px;
            width: 100%;
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
        }

        .slide {
            display: none;
            padding: 40px;
            min-height: 500px;
            animation: fadeIn 0.5s;
        }

        .slide.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .slide h2 {
            color: #667eea;
            font-size: 2em;
            margin-bottom: 20px;
            border-bottom: 3px solid #667eea;
            padding-bottom: 10px;
        }

        .slide h3 {
            color: #764ba2;
            font-size: 1.5em;
            margin: 20px 0 10px 0;
        }

        .slide p, .slide li {
            color: #333;
            font-size: 1.1em;
            line-height: 1.8;
            margin-bottom: 15px;
        }

        .slide ul {
            margin-left: 30px;
        }

        .slide li {
            margin-bottom: 10px;
        }

        .highlight {
            background: linear-gradient(120deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 10px;
            margin: 20px 0;
        }

        .component-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }

        .component-card {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            padding: 20px;
            border-radius: 10px;
            border-left: 4px solid #667eea;
            transition: transform 0.3s;
        }

        .component-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        .component-card h4 {
            color: #667eea;
            margin-bottom: 10px;
        }

        .navigation {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 40px;
            background: #f5f7fa;
            border-top: 2px solid #e0e0e0;
        }

        button {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 12px 30px;
            border-radius: 25px;
            font-size: 1em;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: bold;
        }

        button:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        button:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: scale(1);
        }

        .progress {
            text-align: center;
            color: #667eea;
            font-weight: bold;
        }

        .use-case {
            background: #f0f4ff;
            padding: 15px;
            margin: 10px 0;
            border-radius: 8px;
            border-left: 4px solid #764ba2;
        }

        .resource-link {
            background: white;
            padding: 15px;
            margin: 10px 0;
            border-radius: 8px;
            border: 2px solid #667eea;
            transition: all 0.3s;
        }

        .resource-link:hover {
            background: #f0f4ff;
            transform: translateX(5px);
        }

        .learning-step {
            background: linear-gradient(135deg, #ffeaa7 0%, #fdcb6e 100%);
            padding: 20px;
            margin: 15px 0;
            border-radius: 10px;
            font-weight: bold;
            color: #2d3436;
        }

        .emoji {
            font-size: 1.5em;
            margin-right: 10px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🎨 ComfyUI Complete Tutorial</h1>
            <p>Master Node-Based AI Image Generation</p>
        </div>

        <!-- Slide 1: Introduction -->
        <div class="slide active" id="slide1">
            <h2>Welcome to ComfyUI! 🚀</h2>
            <p>ComfyUI is a powerful, node-based interface for Stable Diffusion that gives you complete control over your AI image generation workflow.</p>
            
            <div class="highlight">
                <h3>🎯 What You'll Learn:</h3>
                <ul>
                    <li>What ComfyUI is and why it's powerful</li>
                    <li>How to use the interface and create workflows</li>
                    <li>Common use cases and applications</li>
                    <li>Core components and nodes</li>
                    <li>Your learning path from beginner to advanced</li>
                    <li>Best resources to master ComfyUI</li>
                </ul>
            </div>

            <p style="margin-top: 30px; font-size: 1.2em; color: #764ba2; font-weight: bold;">
                Let's get started on your ComfyUI journey! →
            </p>
        </div>

        <!-- Slide 2: What is ComfyUI -->
        <div class="slide" id="slide2">
            <h2>What is ComfyUI? 🤔</h2>
            
            <p><strong>ComfyUI</strong> is a node-based graphical user interface for Stable Diffusion that allows you to design and execute complex image generation workflows visually.</p>

            <h3>Key Features:</h3>
            <div class="component-grid">
                <div class="component-card">
                    <h4>🎨 Visual Workflows</h4>
                    <p>Design pipelines with drag-and-drop nodes</p>
                </div>
                <div class="component-card">
                    <h4>⚡ Efficient</h4>
                    <p>Only re-executes changed parts</p>
                </div>
                <div class="component-card">
                    <h4>🔧 Flexible</h4>
                    <p>Complete control over every step</p>
                </div>
                <div class="component-card">
                    <h4>📦 Extensible</h4>
                    <p>Custom nodes and plugins</p>
                </div>
            </div>

            <h3>Why Choose ComfyUI?</h3>
            <ul>
                <li><strong>Power Users:</strong> Fine-grained control over generation parameters</li>
                <li><strong>Efficiency:</strong> Faster iterations, only processes what changed</li>
                <li><strong>Flexibility:</strong> Build custom workflows for any use case</li>
                <li><strong>Learning:</strong> Visual representation helps understand AI pipelines</li>
                <li><strong>Community:</strong> Share and reuse workflows easily</li>
            </ul>
        </div>

        <!-- Slide 3: How to Use ComfyUI -->
        <div class="slide" id="slide3">
            <h2>How to Use ComfyUI 🎮</h2>
            
            <h3>Basic Workflow:</h3>
            <div class="learning-step">
                <span class="emoji">1️⃣</span> Add nodes by right-clicking or double-clicking on the canvas
            </div>
            <div class="learning-step">
                <span class="emoji">2️⃣</span> Connect nodes by dragging from output (right) to input (left)
            </div>
            <div class="learning-step">
                <span class="emoji">3️⃣</span> Configure each node's parameters in the node interface
            </div>
            <div class="learning-step">
                <span class="emoji">4️⃣</span> Click "Queue Prompt" to execute your workflow
            </div>

            <h3>Essential Controls:</h3>
            <ul>
                <li><strong>Right-click:</strong> Add nodes menu</li>
                <li><strong>Double-click:</strong> Quick node search</li>
                <li><strong>Middle mouse / Space + drag:</strong> Pan canvas</li>
                <li><strong>Mouse wheel:</strong> Zoom in/out</li>
                <li><strong>Delete key:</strong> Remove selected nodes</li>
                <li><strong>Ctrl/Cmd + drag:</strong> Select multiple nodes</li>
            </ul>

            <div class="highlight">
                <p><strong>💡 Pro Tip:</strong> Save your workflows as JSON files to reuse them later or share with others!</p>
            </div>
        </div>

        <!-- Slide 4: Use Cases -->
        <div class="slide" id="slide4">
            <h2>Use Cases & Applications 💼</h2>
            
            <div class="use-case">
                <h3>🎨 Creative Art Generation</h3>
                <p>Create custom artistic workflows with multiple style passes, controlnets, and refinement stages</p>
            </div>

            <div class="use-case">
                <h3>🔄 Image-to-Image Transformation</h3>
                <p>Transform existing images with precise control over denoising, strength, and style transfer</p>
            </div>

            <div class="use-case">
                <h3>📐 ControlNet Applications</h3>
                <p>Use pose, depth, canny edge, or other control methods for precise composition control</p>
            </div>

            <div class="use-case">
                <h3>🎬 Video Frame Processing</h3>
                <p>Batch process video frames with consistent styling and temporal coherence</p>
            </div>

            <div class="use-case">
                <h3>🔍 Upscaling & Refinement</h3>
                <p>Multi-stage upscaling workflows with detail enhancement and face restoration</p>
            </div>

            <div class="use-case">
                <h3>🧪 Experimentation & Research</h3>
                <p>Test different models, samplers, and techniques in complex comparative workflows</p>
            </div>
        </div>

        <!-- Slide 5: Basic Components -->
        <div class="slide" id="slide5">
            <h2>Core Components & Nodes 🧩</h2>
            
            <h3>Essential Node Categories:</h3>

            <div class="component-card" style="margin: 15px 0;">
                <h4>📥 Loaders</h4>
                <p><strong>CheckpointLoader:</strong> Load Stable Diffusion models</p>
                <p><strong>VAELoader:</strong> Load custom VAE models</p>
                <p><strong>LoadImage:</strong> Import images for processing</p>
            </div>

            <div class="component-card" style="margin: 15px 0;">
                <h4>✍️ Conditioning</h4>
                <p><strong>CLIPTextEncode:</strong> Convert text prompts to conditioning</p>
                <p><strong>ConditioningCombine:</strong> Merge multiple prompts</p>
            </div>

            <div class="component-card" style="margin: 15px 0;">
                <h4>🎲 Sampling</h4>
                <p><strong>KSampler:</strong> Main image generation node</p>
                <p><strong>KSamplerAdvanced:</strong> Fine-tuned control over sampling</p>
            </div>

            <div class="component-card" style="margin: 15px 0;">
                <h4>🖼️ Decoding</h4>
                <p><strong>VAEDecode:</strong> Convert latent to image</p>
                <p><strong>VAEEncode:</strong> Convert image to latent</p>
            </div>

            <div class="component-card" style="margin: 15px 0;">
                <h4>💾 Output</h4>
                <p><strong>SaveImage:</strong> Export generated images</p>
                <p><strong>PreviewImage:</strong> Quick preview without saving</p>
            </div>
        </div>

        <!-- Slide 6: Learning Path -->
        <div class="slide" id="slide6">
            <h2>Your Learning Path 🛤️</h2>
            
            <h3>Beginner Level (Week 1-2):</h3>
            <ul>
                <li>Install ComfyUI and required models</li>
                <li>Understand the basic default workflow</li>
                <li>Learn to connect nodes and modify prompts</li>
                <li>Experiment with different samplers and steps</li>
                <li>Save and load workflows</li>
            </ul>

            <h3>Intermediate Level (Week 3-4):</h3>
            <ul>
                <li>Explore image-to-image workflows</li>
                <li>Learn ControlNet integration</li>
                <li>Use LoRA models for style control</li>
                <li>Create multi-stage refinement workflows</li>
                <li>Understand VAE and its impact</li>
            </ul>

            <h3>Advanced Level (Month 2+):</h3>
            <ul>
                <li>Build complex custom workflows</li>
                <li>Install and use custom nodes</li>
                <li>Batch processing and automation</li>
                <li>Video frame processing pipelines</li>
                <li>Optimize for speed and quality</li>
                <li>Create and share custom solutions</li>
            </ul>
        </div>

        <!-- Slide 7: Best Resources -->
        <div class="slide" id="slide7">
            <h2>Best Resources to Learn 📚</h2>
            
            <div class="resource-link">
                <h4>🌐 Official Documentation</h4>
                <p><strong>ComfyUI GitHub:</strong> github.com/comfyanonymous/ComfyUI</p>
                <p>Complete documentation, examples, and troubleshooting</p>
            </div>

            <div class="resource-link">
                <h4>🎥 YouTube Channels</h4>
                <p><strong>Olivio Sarikas:</strong> Excellent ComfyUI tutorials</p>
                <p><strong>Sebastian Kamph:</strong> Advanced workflows and techniques</p>
                <p><strong>NerdyRodent:</strong> In-depth technical guides</p>
            </div>

            <div class="resource-link">
                <h4>💬 Community Platforms</h4>
                <p><strong>Reddit:</strong> r/StableDiffusion, r/comfyui</p>
                <p><strong>Discord:</strong> Official ComfyUI Discord server</p>
                <p><strong>CivitAI:</strong> Workflow sharing community</p>
            </div>

            <div class="resource-link">
                <h4>📦 Custom Nodes</h4>
                <p><strong>ComfyUI Manager:</strong> Essential for installing custom nodes</p>
                <p><strong>GitHub Collections:</strong> Browse community custom nodes</p>
            </div>

            <div class="resource-link">
                <h4>🎓 Practice Resources</h4>
                <p><strong>OpenArt.ai:</strong> Download and study workflows</p>
                <p><strong>ComfyUI Examples:</strong> Official example workflows</p>
            </div>
        </div>

        <!-- Slide 8: Getting Started -->
        <div class="slide" id="slide8">
            <h2>Getting Started Today! 🎯</h2>
            
            <div class="highlight">
                <h3>Quick Start Checklist:</h3>
                <ul>
                    <li>✅ Install ComfyUI (Portable or GitHub)</li>
                    <li>✅ Download a Stable Diffusion checkpoint model</li>
                    <li>✅ Launch ComfyUI and open the default workflow</li>
                    <li>✅ Change the prompt and generate your first image</li>
                    <li>✅ Experiment with different settings</li>
                </ul>
            </div>

            <h3>Next Steps:</h3>
            <ol>
                <li><strong>Practice daily:</strong> Generate images with different prompts</li>
                <li><strong>Study workflows:</strong> Download examples from the community</li>
                <li><strong>Join communities:</strong> Ask questions and share results</li>
                <li><strong>Build gradually:</strong> Start simple, add complexity over time</li>
                <li><strong>Document learning:</strong> Save your best workflows</li>
            </ol>

            <div style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; padding: 30px; border-radius: 15px; margin-top: 30px; text-align: center;">
                <h3 style="color: white; margin-bottom: 15px;">🎉 You're Ready to Start!</h3>
                <p style="color: white; font-size: 1.2em;">ComfyUI opens up endless creative possibilities. Take it one step at a time, experiment freely, and enjoy the journey!</p>
            </div>
        </div>

        <div class="navigation">
            <button id="prevBtn" onclick="changeSlide(-1)">← Previous</button>
            <div class="progress">
                <span id="slideNumber">1</span> / 8
            </div>
            <button id="nextBtn" onclick="changeSlide(1)">Next →</button>
        </div>
    </div>

    <script>
        let currentSlide = 1;
        const totalSlides = 8;

        function showSlide(n) {
            const slides = document.querySelectorAll('.slide');
            
            if (n > totalSlides) currentSlide = totalSlides;
            if (n < 1) currentSlide = 1;
            
            slides.forEach(slide => slide.classList.remove('active'));
            slides[currentSlide - 1].classList.add('active');
            
            document.getElementById('slideNumber').textContent = currentSlide;
            document.getElementById('prevBtn').disabled = currentSlide === 1;
            document.getElementById('nextBtn').disabled = currentSlide === totalSlides;
        }

        function changeSlide(direction) {
            currentSlide += direction;
            showSlide(currentSlide);
        }

        // Keyboard navigation
        document.addEventListener('keydown', (e) => {
            if (e.key === 'ArrowLeft') changeSlide(-1);
            if (e.key === 'ArrowRight') changeSlide(1);
        });

        // Initialize
        showSlide(currentSlide);
    </script>
</body>
</html>