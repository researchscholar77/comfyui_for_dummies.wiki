# Hunyuan Video Generation in ComfyUI: Creating Motion from Stillness

## Introduction: The Divine Act of Creation

*"Aum Gan Ganapataye Namah"* - We begin with a prayer to Lord Ganesha, the remover of obstacles and the deity of new beginnings.

Just as Lord Ganesha, in his wisdom, wrote the great Mahabharata as Sage Vyasa dictated it, understanding every word before inscribing, we too must understand each component before creating our videos. Ganesha's trunk moved with purpose, his hand with precision - and so must we configure each parameter with intention.

This tutorial explores the Hunyuan Video model, teaching you to breathe life into still images, transform text into moving pictures, and guide motion from one video to another.

---

## The Three Paths of Video Creation

Like the three aspects of time - past, present, and future - Hunyuan offers three approaches:

1. **Text to Video**: Creating from imagination alone (like Brahma creating the universe)
2. **Image to Video**: Animating the still (like Ganesha bringing clay to life)
3. **Video to Video**: Transforming one motion into another (like the dance of transformation)

---

## Preparation: Removing Obstacles

### Step 1: Update ComfyUI (Vighnaharta - Obstacle Removal)

Before embarking on this journey, we must ensure our tools are ready.

**Method 1: Through Manager**
1. Open ComfyUI
2. Click **Manager** button
3. Select **Update All**
4. Wait for completion
5. Restart when prompted

**Method 2: Manual Update (if Manager fails)**

Like when one path is blocked, we find another:

1. Navigate to your ComfyUI installation folder
2. Find the **Update** folder
3. Run **Update_ComfyUI.bat** file
4. Open ComfyUI after completion
5. Run **Update All** from Manager again
6. Restart

*"Ekadantaya Vidmahe"* - We know the one-tusked deity. Sometimes one method suffices, sometimes we need both approaches.

### Step 2: Install Required Nodes

**Primary Node: Guff**

This is our single essential node - simple, yet powerful.

1. Manager → **Custom Nodes Manager**
2. Search: "Guff"
3. Click **Install**
4. Restart ComfyUI

**For Video to Video (Auxiliary Node)**:
1. Search: "ComfyUI-Advanced-ControlNet (aux)"
2. Install
3. Restart

**For LoRA Acceleration**:
1. Search: "RG3 Power LoRA Loader"
2. Install
3. Restart

**For Color Correction**:
1. Search: "Easy Use"
2. Install
3. Restart

---

## Understanding Models: The Foundation

*"Buddhi Karyamcha Devashcha Siddhim Vighneshwaraya Namah"* - For success in intellectual endeavors, we salute Lord Ganesha.

### Model Selection Philosophy

Like choosing the right tools for sculpting - heavier tools remove material faster but are harder to control, lighter tools take longer but offer precision.

### Quantization Levels (Q Versions)

| Version | Size | Speed | Quality | Use Case |
|---------|------|-------|---------|----------|
| FP16 | Largest | Slowest | Best | Professional work, powerful GPU |
| Q8 | Large | Slow | Excellent | High-quality output |
| Q6 | Medium | Moderate | Good | Balanced approach |
| Q4 | Small | Fast | Acceptable | Testing, quick iterations |
| Q3 | Smallest | Fastest | Compromised | Low VRAM systems |

**Recommendation**: Start with **Q4** for testing, use **Q6** or **Q8** for final work.

**Why This Matters**:

Generation is measured in **minutes, not seconds** - even on RTX 4090. Like waiting for seeds to sprout, patience is essential.

### Downloading Models

**Main Model** (choose one):

Visit the Hunyuan model repository. Select your quantization level.

**Placement**: `ComfyUI/models/diffusion_models/`

**CLIP Text Encoder** (choose one):
- **clip_l_fp8_scaled.safetensors** (recommended - smaller)
- **clip_l_fp16.safetensors** (larger, better quality)

**Placement**: `ComfyUI/models/text_encoders/`

**VAE Model** (required):
- **hunyuan_video_vae_bf16.safetensors**

**Placement**: `ComfyUI/models/vae/`

### After Downloading

**Critical Step**:
1. Edit → **Refresh Node Definitions**
2. This allows ComfyUI to detect new models
3. Like opening your eyes after meditation - you must consciously recognize what's new

---

## Part 1: Text to Video - Creating from Imagination

*"Yato hasto tato drishti"* - Where the hand goes, the eyes follow. We guide the AI with words, and motion follows.

### Workflow Components

**Essential Nodes**:
1. Dual CLIP Text Encode (positive + negative prompts)
2. Hunyuan Video Model Loader
3. Hunyuan VAE Loader
4. Hunyuan Video to Video
5. KSampler
6. Trim Video Latent
7. Create Video
8. Save Video

### Configuration: The Sacred Dimensions

**Resolution Settings** (use multiples of 32):

**Small** (Fast, ~3-5 minutes):
- Width: 640
- Height: 384

**Medium** (Moderate, ~7-10 minutes):
- Width: 832
- Height: 480

**Large** (Slow, ~15-20 minutes):
- Width: 1024
- Height: 576

**Maximum** (Very Slow, 40+ minutes):
- Width: 1280
- Height: 720

**Warning**: Going beyond 1280 pixels leads to extreme wait times. Like fasting beyond your capacity, it may harm rather than help.

### Video Length Calculation

**Formula**: `(Seconds × FPS) + 1 = Total Frames`

**Examples**:

For **16 FPS** (recommended):
- 2 seconds: (2 × 16) + 1 = **33 frames**
- 3 seconds: (3 × 16) + 1 = **49 frames**
- 4 seconds: (4 × 16) + 1 = **65 frames**
- 5 seconds: (5 × 16) + 1 = **81 frames**

**Maximum**: 5 seconds recommended. Beyond this, generation time becomes impractical.

**Why Add 1?** Like the sacred number 108 has significance, this extra frame ensures proper video encoding.

### Crafting Prompts with ChatGPT

**The Modern Approach**:

ChatGPT has become wise in video generation. You need not memorize complex formulas.

**Simple Request**:
```
"Create a video prompt for an AI video model. 
I want: [describe your vision]
Include camera movement: [pan left, zoom in, static, etc.]"
```

**Example**:
```
User: "Create a video prompt for a cartoon bunny eating a donut 
in a magical forest. Camera should slowly zoom in."

ChatGPT: "A cute cartoon bunny with fluffy white fur sitting 
on a mossy log in an enchanted forest, delightfully eating a 
glazed pink donut, magical sparkles floating in the air, 
soft dappled sunlight through trees, whimsical atmosphere, 
slow zoom in camera movement, detailed 3D animation style, 
vibrant colors"
```

### Generation Process

1. Copy prompt from ChatGPT
2. Paste into **positive prompt** node
3. Negative prompt: "blurry, low quality, distorted, watermark"
4. Set width, height, frames
5. Click **Q Prompt**
6. Wait patiently (3-10 minutes typically)

**Visual Feedback**:
- Nodes turn green when processing
- All green = success
- Red node = error (check connections)

**Output Location**: `ComfyUI/video/` folder (default)

### Example Result

The bunny video - cute, animated, but notice limitations:
- Style may not match your exact vision
- Some unpredictability in execution
- Text-to-video offers less control

This is why image-to-video is often preferred.

---

## Part 2: Image to Video - Animating the Still

*"Sthirasya ghanavat"* - The stable becomes fluid. The still photograph awakens.

### The Advantage

Like starting with a sketch before painting, beginning with an image gives you:
- Control over style
- Defined composition
- Predictable subject
- Better quality consistency

### Modifying the Workflow

**Simple Addition**:

1. Add **Load Image** node
2. Upload your portrait/image
3. Connect: Load Image → Hunyuan Video to Video (reference_image input)

That's it. One connection transforms the workflow.

### Critical: Match Aspect Ratios

**If your image is**:
- Square (1:1): Use 832 × 832
- Portrait (2:3): Use 576 × 864
- Landscape (16:9): Use 1024 × 576

**Why This Matters**: Mismatched ratios cause stretching or cropping. Like fitting a round peg in a square hole - technically possible, but results suffer.

### Prompting with Reference Images

**Using ChatGPT Efficiently**:

1. Upload your image to ChatGPT
2. Ask: "Create a video prompt for this image. Make it realistic, not 3D."
3. ChatGPT analyzes image and creates appropriate prompt
4. Copy and paste into ComfyUI

**Example**:
```
For portrait of woman:

"A professional portrait of a young woman with brown hair 
and warm smile, gentle head turn to the left, hair flowing 
softly in the breeze, natural lighting, subtle smile emerging, 
realistic photography style, soft focus background"
```

### The Hand Problem: A Teaching Moment

*"Yad bhavam tad bhavati"* - What you think, so it becomes. What you include in prompt, so appears in video.

**Common Issue**:

Image shows no hands → Prompt mentions hand movement → AI invents hands → Glitches occur

**The Lesson**:

Like Lord Ganesha's broken tusk - what is not present cannot be animated gracefully. Only animate what is visible.

**Solution**:

Modify prompt to animate **only visible elements**:
- "Move head and hair" ✓
- "Gentle expression change" ✓
- "Hand gestures" ✗ (if hands not visible)

**Example Correction**:

❌ Original: "Woman waves her hand, smiles, and looks around"
✓ Revised: "Woman's head turns slightly, hair flows gently, subtle smile emerges"

Result: No glitches, smooth animation.

---

## Part 3: Video to Video - The Dance of Transformation

*"Nritya Ganapati"* - Ganesha as the cosmic dancer. One dance inspires another.

### The Concept

Use one video's motion to guide another video's creation. Like a puppeteer's hand guides the puppet.

### Additional Requirements

**Preprocessor Node** (if not installed):
- ComfyUI-Advanced-ControlNet (aux)
- Similar to ControlNet from previous episodes

### Workflow Structure

**New Addition**: **Load Video** node

**Flow**:
```
Load Image (target style) ────────┐
                                  ├──→ Hunyuan Video to Video → ...
Load Video (motion reference) ────┤
    ↓                             │
Preprocessor (canny/depth/pose) ──┘
```

### Preprocessor Options

Like different ways of perceiving reality:

**Canny**: Edge detection
- Captures precise outlines
- Good for defined movements
- Sharp, technical

**Depth**: Spatial understanding
- Understands 3D space
- Good for perspective changes
- Subtle, dimensional

**Pose**: Human skeleton
- Understands body positions
- Best for human motion
- Anatomically aware

**Choice**: Depends on your reference video content.

### Creating the Reference Video

**Option 1**: Use previously generated video
**Option 2**: Record your own motion
**Option 3**: Use stock footage

**Important**: Video length determines output length. If you set 3-second output but reference is 10 seconds, only first 3 seconds are used.

### Prompting for Video-to-Video

**Include**:
1. Describe the **subject** (what should appear)
2. Describe the **motion** (what should move)
3. Describe the **style** (how it should look)

**Example**:
```
"A realistic portrait of a young woman with flowing brown hair, 
head turning gently from left to right, hair swaying naturally, 
soft smile, warm lighting, cinematic quality, following the 
motion of the reference video"
```

### Example Result

Woman portrait with reference video motion:
- Preserves style from image
- Follows movement from video
- Blends both seamlessly

---

## Part 4: Acceleration with LoRA - The Path of Speed

*"Shighra Ganapati"* - Swift Ganesha. Sometimes, speed is essential.

### The Problem

Standard generation: 6-7 minutes per video
With LoRA optimization: 2-3 minutes per video

**More than double the speed!**

### Required Components

**LoRA File**:
- Download Hunyuan acceleration LoRA
- Place in: `ComfyUI/models/loras/`

**Node**:
- RG3 Power LoRA Loader

### Integration

**Workflow Modification**:

```
Load Model → Power LoRA Loader → Model Sampling
                    ↓
                  CLIP → Prompts
```

**LoRA Strength**: 0.25 (recommended)
- Lower (0.1-0.2): Subtle effect
- Higher (0.3-0.5): Stronger effect
- Test to find your balance

### Modified Sampling Settings

**Critical Changes** (without LoRA = 20 steps):

**Steps**: 4-6 (yes, drastically reduced!)
**CFG Scale**: 6
**Sampler**: euler_ancestral
**Scheduler**: beta

**Why This Works**: LoRA compensates for fewer steps through learned optimizations.

### Trade-offs

**Advantages**:
- Much faster generation
- Acceptable quality
- Good for iterations

**Disadvantages**:
- Slightly altered colors (more contrast)
- Sometimes less motion fluidity
- Seed-dependent results

**The Teaching**: Like choosing between the tortoise and the hare - speed has its place, but perfection requires patience.

---

## Part 5: Color Correction - Restoring Truth

*"Satya Ganapati"* - Truthful Ganesha. We seek true colors.

### The Contrast Problem

LoRA-accelerated videos show:
- Increased contrast
- Color shifts
- Darker shadows
- Brighter highlights

Like looking through tinted glass - reality is distorted.

### The Solution: Color Match Node

**Required**: Easy Use node (if not installed)

**Addition to Workflow**:

```
VAE Decode → Color Match → Create Video
              ↑
         Load Image (reference)
```

### Configuration

**Input**: Decoded video frames
**Reference**: Original uploaded image
**Method**: Auto (or experiment with specific algorithms)

### Settings

**Target**: All frames from VAE decode
**Reference**: Original image file
**Mode**: Match colors from reference to target

### Results

Before Color Match: High contrast, shifted colors
After Color Match: Colors closely match original image

**Not Perfect**: But much closer to truth. Like polishing a gem - imperfections remain, but beauty emerges.

---

## Comparison: Free vs Paid (Kling AI)

### The Honest Assessment

**Kling AI** (Paid):
- Better quality
- More reliable motion
- Fewer artifacts
- Smoother results
- Faster generation

**Hunyuan** (Free):
- Acceptable quality
- Occasional artifacts
- Longer generation time
- Completely free
- Constantly improving

**The Wisdom**: Like comparing gold to brass - both are valuable metals, each serves its purpose. Kling AI is currently superior, but Hunyuan offers freedom and no cost.

*"Sarve bhavantu sukhinah"* - May all be happy. The free tool brings joy to those without resources for paid services.

---

## Practical Examples: Learning Through Doing

### Example 1: Cartoon Bunny Eating Donut

**Setup**:
- Style: Cartoon 3D animation
- Subject: Cute white bunny
- Action: Eating glazed donut
- Setting: Magical forest

**Prompt** (ChatGPT generated):
```
A cute fluffy white cartoon bunny with big expressive eyes 
sitting on a mossy log in an enchanted forest, joyfully eating 
a pink glazed donut with rainbow sprinkles, magical sparkles 
floating in the air, mushrooms and flowers around, warm 
dappled sunlight through trees, whimsical 3D animation style, 
slow zoom in camera movement, vibrant cheerful colors
```

**Settings**:
- 832 × 480
- 49 frames (3 seconds)
- With LoRA acceleration

**Result**: Charming, slightly more contrast than desired, but quick generation.

### Example 2: Woman Portrait Animation

**Setup**:
- Style: Realistic photography
- Subject: Portrait of woman
- Action: Gentle head turn, hair movement
- No hand movement (not visible)

**Process**:
1. Upload portrait to ChatGPT
2. Request prompt without hand movement
3. Generate video

**First Attempt**: Hand glitches (mentioned hands in prompt)
**Second Attempt**: Removed hand mention, smooth result

**Teaching**: Observe what is present, animate only that.

### Example 3: Video-to-Video Viking

**Setup**:
- Target: Viking warrior portrait
- Reference: Woman making expressions video
- Preprocessor: Pose

**Result**: Viking's face follows woman's expressions. Medieval character with modern motion reference.

**Application**: Historical characters, fantasy beings, any style with controlled motion.

---

## Cloud Generation: RunningHub Test

### Why Use Cloud?

- Your PC lacks sufficient VRAM
- You want to test without local installation
- Need faster generation on better hardware

### Process

1. Open workflow on RunningHub
2. Upload to platform
3. **Issue**: Model not recognized
4. **Solution**: Search for "Juanvase Q6" in platform
5. Select and run

### Results

**Bunny Video** (HD resolution):
- 20 minutes generation time
- Good quality
- Expensive in credits

**Lesson**: Cloud is convenient but costly. Higher resolution = higher cost and time.

---

## Advanced Tips and Wisdom

### Tip 1: Start Small

Test with small resolutions (640×384) first:
- Verify prompt works
- Check motion is correct
- Ensure no artifacts

Then upscale to final resolution.

### Tip 2: Seed Management

**Good Result?** Note the seed number.
**Bad Result?** Change seed and try again.

Like planting seeds in a garden - not all sprout equally.

### Tip 3: Frame Rate Considerations

**24 FPS**: Cinematic, smooth
**16 FPS**: Acceptable, faster generation
**30 FPS**: Very smooth, slower generation

Match frame rate to final use case.

### Tip 4: Negative Prompts Matter

Always include:
```
blurry, low quality, distorted, warped, 
watermark, text, artifacts, glitchy
```

Like building a fence - tells AI where not to go.

### Tip 5: Motion Clarity

**In Prompts, Be Specific**:
- ❌ "moves around"
- ✓ "head turns slowly to the left"

- ❌ "looks happy"
- ✓ "gentle smile emerges, eyes crinkle softly"

Precision brings better results.

### Tip 6: Batch Generation

Generate 3-4 variations with different seeds:
- Compare results
- Choose best one
- Learn what works

Like a sculptor making multiple sketches before the final piece.

---

## Troubleshooting: Removing Obstacles

### Issue 1: Models Not Showing

**Symptoms**: Dropdown menus empty

**Solutions**:
1. Verify models in correct folders
2. Edit → Refresh Node Definitions
3. Restart ComfyUI
4. Check file names match expected patterns

### Issue 2: Out of Memory Error

**Symptoms**: Generation stops, error message

**Solutions**:
1. Use smaller quantization (Q4 or Q3)
2. Reduce resolution
3. Shorten video length
4. Close other applications
5. Restart ComfyUI

### Issue 3: Slow Generation

**Expected**: Minutes per video (normal)

**If Excessively Slow**:
1. Try smaller Q version
2. Reduce resolution
3. Enable LoRA acceleration
4. Check GPU utilization
5. Update GPU drivers

### Issue 4: Artifacts in Video

**Causes**:
- Animating invisible elements
- Too high CFG scale
- Incorrect aspect ratio
- Seed-dependent issues

**Solutions**:
1. Revise prompt (animate only visible)
2. Reduce CFG to 6-7
3. Match aspect ratios correctly
4. Try different seeds

### Issue 5: Color Shifts with LoRA

**Cause**: LoRA side effect

**Solution**: Use Color Match node (described above)

### Issue 6: Jerky Motion

**Causes**:
- Too few frames
- Wrong frame rate
- LoRA with poor settings

**Solutions**:
1. Increase frame count
2. Use 24 FPS
3. Adjust LoRA strength
4. Try without LoRA first

---

## Philosophical Reflection: The Nature of Creation

*"Vakratunda Mahakaya Suryakoti Samaprabha"*
*"Nirvighnam Kuru Me Deva Sarva-Karyeshu Sarvada"*

"O Lord with curved trunk and massive body, with the brilliance of ten million suns,
Please make all my endeavors obstacle-free, always."

### What Have We Learned?

Video generation is not instant magic - it's a process requiring:
- Patience (like meditation)
- Understanding (like study)
- Experimentation (like science)
- Acceptance (like wisdom)

### The Three Lessons of Ganesha

**Lesson 1: Wisdom Before Action**
Like Ganesha understanding before writing, we must understand models, settings, and limitations before generating.

**Lesson 2: Persistence Through Obstacles**
Like Ganesha as Vighnaharta (obstacle remover), we troubleshoot errors, adjust settings, and try again.

**Lesson 3: Joy in Creation**
Like Ganesha as Vinayaka (supreme leader in arts), we find satisfaction in bringing motion to stillness.

### The Acceptance of Imperfection

Current technology is not perfect:
- Artifacts occur
- Motion can be jerky
- Colors may shift
- Hands often fail

*"Purnamadah Purnamidam"* - That is complete, this is complete.

Even imperfect, our creations are complete in themselves. They serve their purpose, bring joy, and improve with time.

---

## Future Possibilities

### What's Coming

Technology evolves rapidly:
- Better models (already in development)
- Faster generation (optimizations ongoing)
- Higher quality (constant improvement)
- Easier workflows (community innovations)

### Your Journey Continues

This tutorial is a beginning, not an end:
- Practice with different subjects
- Experiment with settings
- Share your discoveries
- Help others learn

*"Sangha Shakti Kaliyuge"* - In this age, community strength matters most.

---

## Resources and Community

### Workflow Files

All three workflows available free on **Discord**:
1. Text to Video
2. Image to Video  
3. Video to Video (with LoRA acceleration)

### Model Downloads

Links provided in Discord:
- Hunyuan models (all Q versions)
- CLIP encoders
- VAE
- LoRA files

### Support and Learning

**Discord Community**:
- Share results
- Get help with errors
- Discuss discoveries
- Access latest workflows

**YouTube Channel**:
- Video tutorials
- Example generations
- New techniques

### Gratitude

To supporters, members, legends, and VIPs who make these tutorials possible.

*"Gurur Brahma Gurur Vishnu Gurur Devo Maheshvarah"*

Teachers (and supporters) are honored as divine - for they enable learning.

---

## Conclusion: The Gift of Motion

We began with stillness - images, text, ideas.
We end with motion - videos, animation, life.

Like Lord Ganesha who writes the cosmic story with his divine trunk, we too write our visual stories with Hunyuan, ComfyUI, and patience.

### Final Wisdom

*"Aum Gam Ganapataye Namaha"*

Each video you create is an offering:
- To your creativity
- To your learning
- To the community
- To the joy of making

May your generations be swift, your artifacts be few, and your creative vision manifest in motion.

**Go forth and create.** The divine spark of animation awaits your command.

---

*Tutorial based on ComfyUI Episode 49*  
*Written in the style of Sudha Murthy with wisdom from Ganesha Purana*  
*Last Updated: 2025*  
*Previous: [Episode 26 - Live Portrait]*  
*Next: Coming Soon*

**Practical Note**: Generation times mentioned assume RTX 4090. Your times will vary based on hardware. Patience is not just a virtue - it's a requirement.

*"Om Shanti Shanti Shanti"* - Peace, Peace, Peace.