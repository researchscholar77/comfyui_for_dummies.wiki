# Creating Consistent Characters with LoRA Training: Complete Guide

## Introduction

This comprehensive guide teaches you how to create consistent characters for your projects using LoRA (Low-Rank Adaptation) training. You'll learn to generate character sheets, train custom LoRAs, and use them to create images of your character in different poses, outfits, and environments.

**What You'll Learn**:
- Generating character reference sheets
- Training LoRA models online
- Using trained LoRAs locally
- Creating consistent characters across multiple scenes
- Troubleshooting common issues

**Prerequisites**:
- Installation and Set up
- How to Use SDXL ControlNet Union
- Flux GGUF and Custom Nodes
- SDXL & Flux Inpainting Tips with ComfyUI
- How to Install & Use Flux Tools, Fill, Redux, Depth, Canny
- Live Portrait & Face Expressions

---

## Table of Contents

1. [Understanding LoRA Training](#understanding-lora-training)
2. [Hardware Requirements](#hardware-requirements)
3. [Generating Character Sheets](#generating-character-sheets)
4. [Preparing Images for Training](#preparing-images-for-training)
5. [Training Your LoRA](#training-your-lora)
6. [Using Your Trained LoRA](#using-your-trained-lora)
7. [Practical Example: Fantasy Character](#practical-example)
8. [Troubleshooting Guide](#troubleshooting-guide)

---

## Understanding LoRA Training

### What is LoRA?

LoRA (Low-Rank Adaptation) is a technique that allows you to fine-tune AI models to recognize specific characters, styles, or concepts without retraining the entire base model.

### Key Concepts

**Trigger Words**: Special keywords that activate your LoRA
- Should be unique and descriptive
- Example: "cartoon_purple_girl_2025"
- Prevents confusion with other training data

**Epochs**: Training iterations
- Each epoch = one complete pass through your training images
- Typically train for 10 epochs
- Each epoch produces a different version of the LoRA

**Overtraining vs Undertraining**:
- **Undertrained**: Character won't look consistent
- **Well-trained**: Character is recognizable but flexible
- **Overtrained**: Model rigidly copies training poses and outfits

---

## Hardware Requirements

### Minimum Specifications

**For Flux Models**:
- NVIDIA RTX 3090 or better
- 24GB+ VRAM recommended
- 32GB system RAM
- Sufficient storage for models (10GB+ per model)

**For SDXL Models** (lighter alternative):
- NVIDIA RTX 3060 or better
- 12GB+ VRAM
- 16GB system RAM

**Note**: This tutorial focuses on Flux models, which produce higher quality results but require more powerful hardware.

---

## Generating Character Sheets

### Method 1: Cartoon Characters with ControlNet

Character sheets typically include multiple poses in a single image, making them ideal for training.

#### Step 1: Create Reference Pose Image

**In Photoshop or Image Editor**:
1. Create a canvas (e.g., 2048 x 2048 pixels)
2. Add reference poses:
   - Close-up portrait
   - Medium portrait
   - Full body standing
   - Action pose or sitting

**Tips**:
- Use images of people with similar body structure to your target character
- For muscular characters, use muscular reference poses
- For tall/thin characters, use elongated reference poses
- ControlNet recognizes real people better than cartoons

#### Step 2: Set Up ComfyUI Workflow

**Required Nodes**:
- Load Checkpoint (Flux model)
- CLIP Text Encode (4 separate prompts for each pose)
- Apply ControlNet (OpenPose)
- Empty Latent Image
- KSampler
- VAE Decode
- Save Image

**ControlNet Settings**:
- Resolution: 1024 pixels
- Enable "stick to scale" option
- Use OpenPose preprocessor

**Prompt Structure**:
```
character sheet, photography collage, [detailed character description]

Pose 1: close-up portrait, [specific details]
Pose 2: medium portrait, waist up, [specific details]  
Pose 3: full body standing, [specific details]
Pose 4: [action pose], [specific details]

White background, studio lighting
```

**Example Prompt - Purple Hair Girl**:
```
character sheet, cartoon style, beautiful girl with long purple hair, 
wearing elegant red dress, magical fantasy aesthetic

Pose 1: close-up portrait, face and shoulders, gentle smile
Pose 2: medium portrait, waist up, hands visible, confident pose
Pose 3: full body standing, arms at sides, front view
Pose 4: full body walking pose, dynamic movement

White background, professional studio lighting, consistent character
```

#### Step 3: Generation Settings

**KSampler Settings**:
- Sampler: DPM++ 2M Karras
- Steps: 30-40
- CFG: 7-8
- Seed: **Fixed** (for consistency during upscaling)

**Empty Latent Image**:
- Width: 1024
- Height: 1024
- Can adjust for landscape/portrait

#### Step 4: Generate and Iterate

1. Click Q Prompt
2. Review character consistency across poses
3. If poses don't match, adjust seed and regenerate
4. Keep generating until all poses are consistent
5. **Important**: Only use poses you like in training

**Common Issues**:
- Poses might not match reference exactly
- Some angles may be inconsistent
- Balance between accuracy and image quality

### Method 2: Realistic Characters (Photography Style)

#### Prompt Strategy

**For Fashion/Portrait Photography**:
```
fashion photography collage, professional photo shoot, 
[detailed person description]

Upper left: close-up portrait, [outfit 1 description], [color 1]
Upper right: portrait, [outfit 2 description], [color 2]
Lower left: three-quarter view, [outfit 3 description], [color 3]
Lower right: side profile, [outfit 4 description], [color 4]

White background, professional lighting, same person
```

**Example - Realistic Woman**:
```
fashion photography collage, professional photo shoot, 
beautiful woman, 25 years old, brown eyes, long dark hair

Upper left: close-up portrait, emerald green cocktail dress, elegant
Upper right: portrait, black evening gown, sophisticated
Lower left: three-quarter view, red summer dress, cheerful
Lower right: side profile, white formal dress, graceful

White background, professional studio lighting, high fashion
```

**Why Different Outfits?**:
- Prevents LoRA from always generating the same outfit
- Provides variety in training data
- More flexible generation later

#### Optional: Eye Enhancement LoRA

Download "Eyes LoRA" from CivitAI:
1. Search for flux eyes enhancement
2. Download Safe Tensor format
3. Place in `ComfyUI/models/loras/`
4. Load in Power LoRA node
5. Set strength: 0.5-0.8

### Method 3: Anthropomorphic Characters

**Example - Stork Character**:
```
character sheet, cartoon style, anthropomorphic stork character,
tall and elegant, wearing wizard robes, fantasy setting

Pose 1: close-up portrait of bird head, wise expression
Pose 2: medium shot, upper body, staff in hand
Pose 3: full body standing, long legs, magical aura
Pose 4: casting spell pose, dynamic action

White background, fantasy illustration style
```

**Body Structure Tip**: Use reference poses matching your character's proportions
- Tall/thin characters → tall human reference
- Stocky characters → broader reference
- Matches bone structure better

---

## Upscaling Generated Images

### Why Upscale?

Training requires high-quality images (1024px recommended). Generated images often need enhancement.

### Upscaling Workflow

**Nodes Required**:
- Load Image
- Upscale Image node (2x)
- Optional: 4x upscale
- Optional: Downscale back to 1024px
- KSampler (for refinement)
- Save Image

**Settings**:
- First generation: Fixed seed
- Upscale pass: Random seed
- Denoise: 0.95 (allows variation and fixes errors)

**Why Random Seed on Upscale?**:
- Fixes minor errors from first generation
- Adds subtle variations
- Improves consistency
- Generate multiple versions, keep best one

**Three Saved Versions**:
1. **2x upscale**: Good balance, usually sufficient
2. **4x upscale**: Maximum detail, may be too sharp
3. **1024px downscale**: Optimized for training

**Compare both and use the best-looking version.**

---

## Alternative Method: Single Portrait Training

### When You Only Have One Image

If you only have a single portrait, you can create variations using:

#### Method 1: Live Portrait (Episode 26)

**Nodes**:
- Load Image
- Live Portrait Expression Editor
- Various expression presets
- Upscaler

**Process**:
1. Upload portrait (512px works best for Live Portrait)
2. Use Expression Editor to create different facial expressions:
   - Smiling
   - Serious
   - Looking away
   - Different angles (limited)
3. Upscale each variation
4. Collect 4-5 different expressions

**Limitation**: Output is 512px and may be blurry
**Solution**: Use upscaler workflow to improve quality

#### Method 2: Inpainting (Episodes 19, 23)

**Purpose**: Change outfit colors/styles

**Process**:
1. Load generated expression variations
2. Use inpainting to change:
   - Dress colors
   - Clothing styles
   - Accessories
3. Maintain face consistency
4. Create outfit variety

**Why This Matters**:
- AI recognizes patterns across images
- Same dress in all images = dress appears in all generations
- Variety in training = flexibility in generation

---

## Preparing Images for Training

### Splitting Character Sheets

You have two options:

#### Option 1: Crop Nodes in ComfyUI

**Advantages**:
- Automated
- Fast for multiple images

**Limitations**:
- Splits into exact quarters (512px each from 2048px)
- May cut through characters if not perfectly centered
- Small portions of other poses may appear

**Nodes**:
- Load Image
- Image Crop nodes (4x for each quadrant)
- Save Image (with different filename prefixes)

#### Option 2: Manual in Photoshop (Recommended)

**Process**:

1. **Open image in Photoshop**

2. **Clean background** (if needed):
   - Use Object Selection Tool
   - Select all characters
   - Inverse selection (Ctrl+Shift+I)
   - Fill with background color (removes shadows/artifacts)

3. **Extract each pose**:
   - Make rectangular selection around one character
   - Copy (Ctrl+C)
   - New document: 1024 x 1024 pixels
   - Paste (Ctrl+V)

4. **Adjust composition**:
   - Transform tool (Ctrl+T) to resize/position
   - For portraits: Crop where body naturally ends
   - Avoid "floating head" look
   - Keep proportions consistent

5. **Create variations**:
   - From full-body: Create medium portrait
   - From medium: Create close-up
   - Maximize training images from one character sheet

6. **Fix background**:
   - Use Eyedropper to match exact background color
   - Paint over any lines/artifacts from other poses
   - Remove unwanted elements (freckles, blemishes)
   - Keep background consistent

7. **Export**:
   - Save as JPG
   - Quality: 100%
   - Naming: Descriptive (e.g., "purple_girl_fullbody.jpg")

**Example: From One Character Sheet to Five Images**:
- Close-up portrait (face only)
- Medium portrait (waist up)
- Full body (standing)
- Full body (walking)
- Medium portrait (different angle)

### Image Requirements

**Technical Specs**:
- Format: JPG or PNG
- Size: 1024 x 1024 pixels (recommended)
- Quality: High (no compression artifacts)
- Background: Clean, preferably white or single color

**Content Guidelines**:
- **DO include**:
  - Different angles of face
  - Different poses
  - Variety of outfits (for realistic characters)
  - Clear, sharp images
  - Consistent character features

- **DON'T include**:
  - Blurry images
  - Complex backgrounds (unless you want them in generations)
  - Props you don't want repeated
  - Inconsistent character proportions
  - Poses you dislike

**Number of Images**:
- Minimum: 4 images
- Recommended: 5-10 images
- Maximum: 30+ images (longer training time)

---

## Training Your LoRA

### Platform: Tensor.art

This tutorial uses Tensor.art, but the principles apply to other platforms (Civitai, Replicate, local training).

**Why Online Training?**:
- Easier than local setup
- Faster processing
- No troubleshooting dependencies
- More time for creative work

### Step-by-Step Training Process

#### Step 1: Access Training Interface

1. Go to Tensor.art website
2. Log in to your account
3. Click on your profile
4. Select "Training"
5. Click "Online Training" button

#### Step 2: Select Model Type

**Model Selection**:
- Choose: "SD3 or Flux Model"
- Select: "Flux Dev fp8" from dropdown

**Why Flux?**:
- Better natural language understanding
- Higher quality results
- More consistent characters

#### Step 3: Upload Images

**Dataset Section**:
1. Click upload area
2. Select your prepared images (4-30 images)
3. Wait for all uploads to complete
4. System begins auto-tagging

#### Step 4: Generate Captions

**Auto-Labeling**:
1. Click "Auto Labeling" button
2. Select labeling algorithm: **Florence 2**
3. Choose: "Natural language (English)"
4. Click "Confirm"
5. Wait for caption generation

**Why Florence 2?**:
- Creates natural language descriptions
- Works better with Flux models
- More accurate than keyword tags

**Review Captions**:
1. Open each image
2. Check description accuracy
3. Edit if needed:
   - Click X to remove
   - Add custom description
   - Use ChatGPT for better descriptions
4. Ensure all details are captured

**Example Caption**:
```
A cartoon illustration of a young girl with long purple hair 
wearing an elegant red dress, standing in a confident pose 
against a white background
```

#### Step 5: Configure Parameters

**Professional Mode Settings**:

1. **Trigger Words** (Most Important):
   - Make them unique
   - Include year for uniqueness
   - Example: "cartoon_purple_girl_2025"
   - Example: "green_hair_woman_2025"
   - Example: "viking_warrior_male_2025"

2. **Resolution**: 1024 pixels
   - Higher quality than 512px
   - Costs more credits
   - Better for detailed characters

3. **Training Settings** (default usually good):
   - Epochs: 10
   - Network Rank: Auto
   - Learning Rate: Auto

4. **Sample Image Settings**:
   - Aspect Ratio: 1:1 (or your preference)
   - Sample Prompt: `portrait of [trigger words], [gender]`
   - Example: `portrait of cartoon_purple_girl_2025, girl`

**Why Sample Prompts?**:
- Preview each epoch's results
- Check for overtraining
- Identify best epoch version

#### Step 6: Check Cost and Start

**Credits Cost**:
- 5 images: ~67-90 credits
- 10 images: ~200 credits
- 30 images: ~600-700 credits
- More images = higher cost + longer time

**Pricing Reference**:
- $10 = ~3,000 credits
- Can train multiple LoRAs
- One training at a time (free tier)
- Pro version: Queue 2 trainings

**Start Training**:
1. Review all settings
2. Ensure sufficient credits
3. Click "Start Training"
4. Wait for completion

### Training Timeline

**Processing Time**:
- 5 images: ~1 hour
- 10 images: ~2 hours
- 30 images: ~5 hours

**Monitoring**:
- Go to Profile → Training
- View training status:
  - Queued
  - In Progress
  - Completed
- See epochs remaining
- Preview images appear during training

---

## Evaluating Training Results

### Understanding Epochs

Each epoch produces a LoRA version. You'll see preview images for epochs 1-10.

**Epoch Progression**:

**Epoch 1-3**: Undertrained
- Character looks different from training
- Inconsistent features
- Random variations

**Epoch 4-6**: Improving
- Character starting to look similar
- Some consistency
- Still some variation

**Epoch 7-9**: Well-trained
- Character closely matches training
- Consistent features
- Good flexibility

**Epoch 10**: Risk of Overtraining
- Character very consistent
- May rigidly copy training poses
- Difficult to change outfits
- Less flexible

### Choosing the Right Epoch

**Compare Preview Images**:
1. Click on each epoch's samples
2. Look for:
   - Facial similarity
   - Consistent hairstyle
   - Appropriate rendering style
   - Flexibility vs rigidity

**Signs of Good Training**:
- Character recognizable
- Features consistent
- Can change simple details (outfit color)
- Responds to prompts

**Signs of Overtraining**:
- Always same exact pose from training
- Cannot change outfit
- Ignores prompt instructions
- Too rigid

**Best Practice**:
- Download epochs 7, 8, 9, and 10
- Test each version
- Keep the most flexible one

### Downloading Your LoRA

1. Select desired epoch
2. Click "Download" button under preview
3. Save to: `ComfyUI/models/loras/`
4. **Naming Convention**: `[trigger_words]_v[epoch].safetensors`
   - Example: `cartoon_purple_girl_2025_v10.safetensors`
   - Example: `green_hair_woman_2025_v8.safetensors`

---

## Using Your Trained LoRA

### Basic Workflow Setup

**Required Nodes**:
- Load Checkpoint (Flux model)
- Power LoRA (load your LoRA)
- CLIP Text Encode (2x: trigger words + main prompt)
- Empty Latent Image
- KSampler
- VAE Decode
- Save Image

### Step 1: Load Your LoRA

**Power LoRA Node**:
1. If LoRA not visible: Edit → Refresh Node Definitions
2. Click Power LoRA node
3. Filter/search for your LoRA
4. Select correct version (e.g., v10)
5. Set strength: 1.0 (or 0.7-0.9 for less influence)

**Multiple LoRAs**:
- Can load multiple LoRAs simultaneously
- Each affects generation
- Adjust strength for balance

### Step 2: Structure Your Prompt

**Split Prompt Strategy**:

**CLIP Text Encode 1** (Trigger Words):
```
cartoon_purple_girl_2025
```

**CLIP Text Encode 2** (Main Prompt):
```
girl with long purple hair wearing red dress, 
walking on a forest path, dappled sunlight, 
magical atmosphere, fantasy setting, 
detailed environment, professional illustration
```

**Why Split?**:
- Keeps trigger words separate
- Easier to modify main prompt
- Better organization
- Can reuse trigger node

### Step 3: Generation Settings

**KSampler**:
- Seed: Random (for variety)
- Steps: 30-40
- CFG: 7-8
- Sampler: DPM++ 2M Karras
- Denoise: 1.0

**Empty Latent Image**:
- 1024 x 1024 (square)
- 1280 x 832 (landscape)
- 832 x 1280 (portrait)

### Step 4: Generate and Iterate

1. Click Q Prompt
2. Review result
3. Change seed for variations
4. Adjust prompt for different scenarios
5. Modify LoRA strength if needed

---

## Practical Example: Fantasy Character Journey

Let's create a complete character journey for a fantasy story.

### Character: Luna, the Forest Mage

**Training Images Used**:
- Close-up portrait with glowing purple eyes
- Medium shot showing magical staff
- Full body in flowing purple robes
- Action pose casting spell

**LoRA Details**:
- Trigger: `luna_forest_mage_2025`
- Epoch: 8 (balanced training)
- Model: Flux Dev

### Scene 1: Character Introduction

**Prompt**:
```
luna_forest_mage_2025, young woman with long purple hair, 
wearing elegant purple robes with silver embroidery, 
standing in ancient forest, mysterious atmosphere, 
magical glowing lights floating around her, 
confident expression, detailed fantasy illustration
```

**Result**: Luna standing confidently in her signature purple robes

### Scene 2: Outfit Change - Village Visit

**Prompt**:
```
luna_forest_mage_2025, young woman with long purple hair, 
wearing simple green traveling cloak and brown leather boots,
walking through medieval village market, 
daytime, cheerful atmosphere, people in background,
casual clothing, friendly expression
```

**Result**: Same character, different outfit - shows LoRA flexibility

### Scene 3: Action Scene - Spell Casting

**Prompt**:
```
luna_forest_mage_2025, young woman with long purple hair,
purple robes flowing in wind, casting powerful spell,
magical energy swirling around her hands, bright glowing effects,
dramatic lighting, intense expression, dynamic pose,
fantasy battle scene, epic illustration
```

**Result**: Character in action, maintaining consistency

### Scene 4: Emotional Moment - Reflection

**Prompt**:
```
luna_forest_mage_2025, young woman with long purple hair,
wearing simple white dress, sitting by peaceful lake,
sunset lighting, gentle ripples in water, 
contemplative mood, soft expression, 
romantic lighting, detailed background
```

**Result**: Same character in peaceful setting, different mood

### Scene 5: Close-up Portrait

**Prompt**:
```
luna_forest_mage_2025, close-up portrait, 
young woman with long purple hair, purple eyes glowing softly,
gentle smile, magical sparkles in hair,
soft lighting, detailed facial features,
fantasy character portrait, professional illustration
```

**Result**: Detailed face shot maintaining character consistency

### Upscaling the Best Shots

**For Each Favorite**:
1. Enable upscaler workflow
2. First KSampler: Fixed seed (preserves original)
3. Second KSampler: Random seed, denoise 0.95
4. Generate multiple versions
5. Compare 2x and 4x upscales
6. Keep best version

**Common Issues to Fix**:
- Hands: Generate until correct
- Face consistency: Upscaler with LoRA helps
- Details: 4x upscale adds texture

---

## Advanced Techniques

### Using ChatGPT for Prompts

**Workflow**:
1. Upload one of your training images to ChatGPT
2. Prompt: "Generate a Stable Diffusion prompt for this character. Include details about hair, outfit, and setting. The character should be [doing X] in [location Y]."
3. ChatGPT provides detailed prompt
4. Copy and paste into ComfyUI
5. Adjust as needed

**Example**:
```
You: "Create a prompt for this character walking through a hobbit home"

ChatGPT: "A cartoon illustration of a young girl with long purple 
hair wearing an elegant red dress with gold trim, walking through 
a cozy hobbit home interior, warm fireplace lighting, wooden beams, 
round door in background, detailed fantasy environment, whimsical 
atmosphere, comfortable and magical setting"
```

### Changing Character Elements

**What You Can Change**:
- Outfits (if not overtrained)
- Environment/background
- Lighting/mood
- Actions/poses
- Camera angle
- Art style (somewhat limited)

**What Stays Consistent**:
- Face structure
- Hair color/style (unless specifically prompted otherwise)
- Body proportions
- General appearance

**Testing Flexibility**:
```
Rigid training: "Cannot change dress color"
Good training: "Can change to blue dress successfully"
Perfect training: "Can change outfit entirely while keeping face"
```

### Multiple Characters in One Scene

**Using Multiple LoRAs**:
1. Load first character LoRA
2. Load second character LoRA  
3. Prompt: `[trigger1] and [trigger2], both characters [doing action], [setting]`

**Example**:
```
luna_forest_mage_2025 and knight_warrior_2025, 
both standing side by side in castle courtyard,
fantasy scene, detailed environment
```

**Challenges**:
- LoRAs may interfere
- Reduce strength: 0.7-0.8 each
- May need multiple attempts

---

## Troubleshooting Guide

### Character Doesn't Look Consistent

**Possible Causes**:
- LoRA undertrained (too early epoch)
- Not enough training images
- Training images too different

**Solutions**:
- Try higher epoch (9 or 10)
- Retrain with more images
- Use upscaler with LoRA enabled
- Check training image quality

### Cannot Change Outfit

**Cause**: Overtraining

**Solutions**:
- Download earlier epoch (6-8)
- Reduce LoRA strength to 0.7
- Add specific outfit details to prompt
- Retrain with varied outfits

### Wrong Body Proportions

**Cause**: Inconsistent training images

**Example Issue**: One image has large head, another has small head

**Solutions**:
- Review all training images
- Fix proportions in Photoshop before training
- Use consistent reference poses
- Retrain with corrected images

### Hands Have Extra Fingers

**Cause**: AI common issue, not LoRA-specific

**Solutions**:
- Generate with different seeds
- Use inpainting to fix (Episode 19)
- Add to prompt: "perfect hands, correct anatomy"
- Multiple attempts usually resolve

### Face Looks Blurry

**Causes**:
- Low resolution generation
- Flux blur issue
- Poor training images

**Solutions**:
- Generate multiple times
- Use upscaler workflow
- Enable LoRA in upscaler pass
- Check training image sharpness

### Character Appears in Wrong Pose

**Cause**: Overtraining on specific poses

**Solutions**:
- Use earlier epoch
- Add specific pose to prompt
- Train with more pose variety
- Reduce LoRA strength

### Background Elements from Training Appear

**Cause**: Training images had consistent backgrounds/props

**Example**: Forest appears because all training had forests

**Solutions**:
- **Prevention**: Use white/neutral backgrounds in training
- Add negative prompt: "forest, trees" (for unwanted elements)
- Retrain with clean backgrounds
- Reduce LoRA strength

---

## Bringing Characters to Life: Video Generation

### Using Kling AI

Once you have your final upscaled images, create videos:

1. Go to Kling AI website
2. Navigate to: AI Video → Image to Video
3. Upload your character image
4. Select latest model (currently v1.6)
5. Enable Professional Mode

**Prompt Formula**:
```
Slow cinematic camera movement, [character action], 
[environment details], smooth motion, realistic movement,
[mood/atmosphere]
```

**Example**:
```
Slow cinematic camera movement, woman walking through 
enchanted forest, magical particles floating in air, 
gentle breeze moving her hair and dress, smooth graceful motion,
mystical atmosphere, golden hour lighting
```

**Settings**:
- Duration: 5 or 10 seconds
- Quality: Maximum
- Camera movement: Subtle

**Tips**:
- Static poses work best
- Avoid complex hand movements
- Simple actions more reliable
- Test multiple generations

**For more video tutorials**: AI2Play YouTube channel

---

## Training Cost Analysis

### Tensor.art Pricing Breakdown

**Credit Package**:
- $10 = 3,000 credits

**Training Costs**:
| Images | Credits | Per $10 | Time |
|--------|---------|---------|------|
| 4-5 | 67-90 | ~30 LoRAs | 1 hour |
| 10 | ~200 | ~15 LoRAs | 2 hours |
| 20 | ~400 | ~7 LoRAs | 3-4 hours |
| 30 | 600-700 | ~4 LoRAs | 5 hours |

**Budget-Friendly Tips**:
- Start with 4-5 high-quality images
- Test one LoRA before batch training
- Use free workflows (available on Discord)
- Download multiple epochs to test

---

## Best Practices Summary

### For Training Images

✅ **DO**:
- Use consistent, high-quality images (1024px)
- Include variety of angles and poses
- Keep backgrounds simple (white preferred)
- Ensure sharp, clear images
- Check proportions across all images
- Use 4-10 images for best results

❌ **DON'T**:
- Include blurry images
- Use complex backgrounds
- Include props you don't want repeated
- Mix different body proportions
- Include poses you dislike
- Exceed 2 megapixels for Flux

### For Prompting

✅ **DO**:
- Always include trigger words
- Use detailed, specific descriptions
- Split trigger words from main prompt
- Use ChatGPT for complex prompts
- Experiment with different seeds

❌ **DON'T**:
- Forget trigger words
- Use vague descriptions
- Expect perfection first try
- Give up after one generation

### For Generation

✅ **DO**:
- Generate multiple variations
- Test different LoRA strengths
- Use upscaler for final images
- Save different epoch versions
- Check hands and face carefully

❌ **DON'T**:
- Use first generation without review
- Set expectations too high
- Rush the process
- Ignore hand/face errors

---

## Workflow Files

All workflows mentioned in this tutorial are available for free on Discord:

- Consistent Cartoon Character Girl
- Consistent Boy Character  
- Anthropomorphic Character
- AI Influencer Style
- Live Portrait Expression
- Upscaler Workflows
- Video Generation Setup

---

## Additional Resources

### Recommended Episodes

- **Episode 1**: Installation basics
- **Episode 9**: ControlNet depth/canny
- **Episode 10**: Flux models setup
- **Episode 19**: Inpainting techniques
- **Episode 23**: Advanced inpainting
- **Episode 26**: Live Portrait

### Community

- **Discord**: Free workflows, support, examples
- **AI2Play Channel**: Video generation tutorials
- **CivitAI**: Download additional LoRAs and models

---

## Conclusion

Creating consistent characters requires:
1. Quality training images (4-10 recommended)
2. Proper LoRA training (epochs 7-10)
3. Effective prompting with trigger words
4. Patience with iteration
5. Upscaling for final quality

The process isn't perfect - expect to:
- Generate multiple times
- Test different epochs
- Adjust prompts
- Fix minor issues

But the results are worth it: truly consistent characters you can use across unlimited scenes, poses, and scenarios.

---

*Last Updated: 2025*  
