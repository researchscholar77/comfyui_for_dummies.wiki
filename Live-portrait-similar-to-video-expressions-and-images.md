# Animating Ganesh Purana Scenes with Live Portrait in ComfyUI

## Introduction

Live Portrait is a powerful tool in ComfyUI that brings still portrait images to life through facial animation. This tutorial will guide you through creating animated scenes inspired by the Ganesh Purana, allowing you to animate traditional artwork and illustrations of Lord Ganesha and related characters.

## Installation & Setup

### Required Components

1. **Install Advanced Live Portrait Node**
   - Open ComfyUI Manager
   - Search for "Advanced Live Portrait"
   - Install the node package
   - GitHub: [ComfyUI-AdvancedLivePortrait](https://github.com/PowerHouseMan/ComfyUI-AdvancedLivePortrait)

2. **Install Video Helper Suite**
   - Required for video input/output
   - Install through ComfyUI Manager if not already installed

3. **Restart ComfyUI**
   - After installation, restart ComfyUI
   - It will open in a new browser tab

### Important Note on Models

The first time you run a workflow, necessary models will download automatically. Ensure "long path" setting is enabled in Windows if downloads don't occur.

## Part 1: Basic Expression Editor Workflow

### Example: Animating Young Ganesha's Expressions

**Scene Context**: Creating expressions for young Ganesha as he guards his mother Parvati's chambers - showing alertness, determination, and innocent devotion.

### Building Your First Workflow

1. **Add Load Image Node**
   - Right-click on canvas → Add Node → Image → Load Image
   - Upload a portrait of Ganesha (ideally facing forward, well-lit, neutral expression)
   - Best results: sharp images with clear facial features

2. **Add Expression Editor**
   - Right-click → Add Node → Live Portrait → Expression Editor
   - Connect the loaded image output to the "source image" input

3. **Add Preview Node**
   - Right-click → Add Node → Image → Preview Image
   - Connect expression editor output to preview input
   - This allows you to view results without saving every variation

### Adjusting Facial Expressions

**Creating Ganesha's Determined Guard Expression:**

- **Blink Value**: Set to -20 for alert, wide-open eyes
- **Mouth Controls**: Slight downward adjustment for serious expression
- **Eyebrow Position**: Raise slightly for attentive look
- **Pitch Rotation**: 3 to 5 degrees for slight head tilt

**Creating Ganesha's Gentle Smile:**

- **Mouth Opening**: Adjust upward (positive values)
- **Blink Value**: -5 for softer, welcoming eyes
- **Pitch**: 0 for straight-ahead gaze

### Using Live Preview

1. Click the small arrow on the Expression Editor node
2. Enable "Queue on Change" (Q button)
3. Any adjustments will automatically queue and preview
4. Experiment with different combinations

### Key Expression Controls

- **Blink**: Controls eye opening/closing and eyebrow movement
- **Mouth Controls**: Simulate speaking, smiling, or closing
- **Pitch**: Nod up/down
- **Yaw**: Turn head left/right
- **Roll**: Tilt head side to side
- **Pupil Direction**: Control where the character looks

### Resetting to Defaults

Right-click the Expression Editor node → "Fix Node" to restore all default values

## Part 2: Working with Crop Factor

### Example: Animating Ganesha with His Crown

**Challenge**: Traditional Ganesha images often include elaborate crowns and decorations that may get cut off during animation.

**Solution**: Adjust the Crop Factor

1. **Default Setting**: Usually crops to 512-pixel face
2. **Problem**: Hair, crowns, or ornaments may appear to float or get cut off
3. **Fix**: Increase crop factor to 1.7-2.0
   - Start at 1.9 for Ganesha's crown
   - Adjust based on your specific image
   - Balance between including details and maintaining quality

**Technical Note**: The model is trained on 512-pixel images, so keeping the crop reasonable ensures better quality without unnecessary stretching.

## Part 3: Video-Driven Animation

### Example: Animating Ganesha's Reaction to His Father Shiva

**Scene Context**: Creating Ganesha's expressions when he first encounters Lord Shiva at the door - showing confusion, determination, and respectful defiance.

### Setup for Video Input

1. **Delete basic Expression Editor**
2. **Add Advanced Live Portrait Node**
   - This node accepts video input for driving animations

3. **Add Load Video Node**
   - Right-click → Add Node → Video → Load Video
   - Connect to "drive images" input of Advanced Live Portrait

4. **Prepare Your Driving Video**
   - Record yourself showing the expressions you want
   - Or download sample videos from: [LivePortrait GitHub](https://github.com/kijai/ComfyUI-LivePortraitKJ)
   - Video should clearly show facial expressions and movements

### Configuring Video Output

1. **Add Video Combine Node**
   - Replace "Save Image" with "Video Combine" node
   - Set prefix: "ganesha_animation"
   - Format: H264 MP4
   - Frame Rate: 24 FPS (recommended balance)
   - Adjust FPS to match your driving video

2. **Run the Workflow**
   - The tool captures facial movements from your video
   - Applies them to Ganesha's portrait
   - Works best with real human faces
   - Can work with illustrated characters (results may vary)

### Example Expression Sequences for Ganesh Purana Scenes

**Scene 1: Ganesha Guards the Door**
- Frame 1-30: Alert, eyes wide, serious expression
- Frame 31-60: Slight head shake (yaw -9 to 9)
- Frame 61-90: Determined frown, eyebrows lowered

**Scene 2: Ganesha Receives Modak Offering**
- Frame 1-40: Curious expression, eyes tracking movement
- Frame 41-80: Delighted smile, eyes brighten
- Frame 81-120: Content, gentle blinking

## Part 4: Multi-Expression Workflow

### Example: Creating the Complete Ganesha Birth Story Sequence

**Scene Progression**: 
1. Parvati creates Ganesha (neutral clay form)
2. Ganesha comes to life (awakening expression)
3. Guards the door (alert, protective)
4. Confronts Shiva (determined)
5. Receives elephant head (transformation wonder)
6. Blessed by Shiva (peaceful, blessed expression)

### Setting Up Motion Sequences

1. **Upload Base Portrait**
   - Load Image → Motion 0 (original neutral image)

2. **Add Multiple Expression Editors**
   - Add Expression Editor for each motion state
   - Connect them via "motion link" outputs

3. **Configure Motion Numbers**
   - Each editor gets a motion number: 0, 1, 2, 3, etc.
   - Format: `motion_number=frame_length:wait_time`
   - Example: `1=30:10` means motion 1 plays for 30 frames, waits 10 frames

### Example Motion Setup for Birth Story

**Motion 0** (Neutral Clay Form):
- Motion: 0=1:0
- Neutral expression, no animation
- This is your base starting point

**Motion 1** (Awakening):
- Motion: 1=20:5
- Eyes slowly opening (blink from -20 to 0)
- Slight mouth movement

**Motion 2** (Alert Guardian):
- Motion: 2=30:0
- Wide eyes (blink -20)
- Serious mouth position
- Slight head tilt (pitch 3)

**Motion 3** (Determined Stance):
- Motion: 3=25:5
- Eyebrows lowered
- Firm expression
- Head shake (yaw 9 to -9)

**Motion 4** (Blessed Peace):
- Motion: 4=40:0
- Gentle smile
- Soft eyes (blink -5)
- Slight downward gaze (pitch -3)

### Advanced Motion Control

**Connect Motion Editors:**
1. Load Image → Expression Editor 1
2. Editor 1 motion_link → Editor 2
3. Editor 2 motion_link → Editor 3
4. Continue chain → Advanced Live Portrait Node

**Motion Syntax Rules:**
- First number after "=" must be greater than 1 (cannot be 0)
- Second number (wait time) can be 0
- Format: `motion=change_frames:wait_frames`
- Example: `2=15:0` (motion 2, 15 frames, no wait)

**Adding Notes:**
- Right-click node → Add note
- Label each motion: "smiling", "alert", "blessing", etc.
- Helps track complex sequences

## Part 5: Animating Without Video Input

### Example: Creating Ganesha's Meditation Sequence

This workflow animates a still image using only parameter adjustments, perfect for creating contemplative or ritualistic movements.

### Setup

1. **Load Portrait**: Single Ganesha image in meditation pose
2. **Chain Multiple Motion Editors**: 4-6 editors linked sequentially
3. **Enable**: "Animate Without Video" checkbox in Advanced Live Portrait

### Creating Natural Breathing Motion

**Motion 0** (Start):
- Position: 0=1:0
- Neutral meditation pose

**Motion 1** (Inhale):
- Position: 1=8:2
- Pitch: 3 (slight upward head movement)
- Subtle chest expansion implied

**Motion 2** (Hold):
- Position: 2=5:0
- Return to neutral (pitch 0)

**Motion 3** (Exhale):
- Position: 3=8:2
- Pitch: -3 (slight downward)

**Motion 4** (Return):
- Position: 4=5:0
- Back to neutral

### Creating Head Movement Prayer Sequence

**For Left-Right Movement (Traditional Prayer Gesture):**

**Motion 1**: yaw 9 (turn right)
**Motion 2**: yaw -9 (turn left)
**Motion 3**: yaw 0 (center)

**For Up-Down Nodding (Blessing Gesture):**

**Motion 1**: pitch 3 (look up)
**Motion 2**: pitch -3 (look down)
**Motion 3**: pitch 0 (center)

### Mixing Motion Lengths

You can create rhythmic patterns:
- Short movements: 5-10 frames
- Medium pauses: 10-15 frames
- Long holds: 20-30 frames

Example sequence:
```
Motion 0: 0=1:0
Motion 1: 1=8:0
Motion 2: 2=15:0
Motion 3: 3=8:0
Motion 1 (repeat): 1=10:5
```

## Part 6: Working with Non-Photorealistic Images

### Example: Animating Traditional Ganesha Paintings

Traditional artwork and illustrations require special handling.

### Challenges with Illustrated Characters

1. **Not Perfect Human Faces**: May produce less natural results
2. **Crop Issues**: Decorative elements may distort
3. **Visible Seams**: 512px crop may show connection lines

### Solutions

**1. Adjust Crop for All Editors:**
- Right-click Expression Editor
- "Convert Crop to Input"
- Add Primitive node
- This creates a shared crop control for all connected editors
- Adjust once, applies everywhere

**2. Use Consistent Crop Factor:**
- Start with 1.9
- Increase if ornaments/crown gets cut
- Decrease if too much empty space

**3. Minimize Visible Crop Lines:**
- Use darker backgrounds
- Position crop to avoid neck area when possible
- Choose images with simpler backgrounds
- Experiment with different source images

**4. Best Image Practices for Traditional Art:**
- High-contrast, clear facial features
- Minimal background complexity
- Front-facing poses work best
- Well-defined eyes and mouth

## Part 7: Advanced Techniques

### Creating Storytelling Sequences

**Example: Ganesha's Moon Curse Story**

This famous Ganesh Purana tale shows Ganesha's anger at the moon's laughter.

**Sequence Breakdown:**

1. **Happy Ganesha Riding Mouse** (frames 0-30)
   - Cheerful smile
   - Gentle head bobbing
   - Motion: 1=30:5

2. **Falls from Mouse** (frames 31-45)
   - Eyes widen in surprise
   - Mouth opens
   - Motion: 2=15:2

3. **Moon Laughs** (frames 46-60)
   - Create separate animation for moon character
   - Laughing expression

4. **Ganesha's Anger** (frames 61-100)
   - Eyebrows lower dramatically
   - Mouth in stern position
   - Strong yaw movements (head shaking in anger)
   - Motion: 3=40:5

5. **Pronounces Curse** (frames 101-150)
   - Serious, commanding expression
   - Deliberate head movements
   - Motion: 4=50:0

### Combining Multiple Characters

For scenes with multiple characters:

1. **Animate Each Separately**: Create individual animations
2. **Use Video Editing**: Combine in external editor
3. **Match Timing**: Ensure frame counts align
4. **Consistent Settings**: Use same FPS for all characters

### Tips for Best Results

**Image Selection:**
- Sharp, high-quality images
- Good lighting
- Clear facial features
- Front-facing or slight angle (avoid extreme profiles)
- Neutral starting expression allows more range

**Expression Realism:**
- Start subtle, increase gradually
- Natural movements are smaller than you think
- Real video driving produces most natural results
- Test short sequences before long animations

**Performance Optimization:**
- First run downloads models (slow)
- Subsequent runs are much faster
- Preview mode is faster than saving
- Reduce frame count for testing

**Troubleshooting:**
- Division by zero error: First frame length must be >1
- Lines appearing: Adjust crop factor or use darker background
- Unnatural movement: Reduce parameter extremes
- Blurry output: Check source image resolution

## Practical Examples: Complete Workflows

### Workflow 1: Simple Blessing Animation

**Scene**: Ganesha giving blessing gesture

```
Setup:
- Load: Front-facing Ganesha portrait
- Motion 0: 0=1:0 (start)
- Motion 1: 1=20:5 (gentle smile, blink -5, pitch 3)
- Motion 2: 2=20:5 (wider smile, eyes soften, pitch 0)
- Motion 3: 3=15:0 (return to gentle smile, pitch -3)

Settings:
- Crop Factor: 1.9
- FPS: 24
- Animate Without Video: ON
```

### Workflow 2: Conversation Scene

**Scene**: Ganesha speaking with his mother Parvati

```
Setup:
- Load: Side-profile Ganesha portrait
- Load Video: Record yourself speaking dialogue
- Advanced Live Portrait: Connect both
- Video Output: 24 FPS, H264 MP4

Tips:
- Record clear facial movements
- Emphasize mouth shapes
- Natural head movements
- Match audio timing in post-production
```

### Workflow 3: Epic Story Sequence

**Scene**: Complete birth story (6 expressions)

```
Motion 0: 0=1:0 (lifeless clay)
Motion 1: 1=30:10 (awakening - eyes opening slowly)
Motion 2: 2=40:5 (alert - wide eyes, yaw 5)
Motion 3: 3=35:5 (determined - firm expression, yaw -5 to 5)
Motion 4: 4=50:10 (battle - intense, rapid movements)
Motion 5: 5=40:5 (elephant head - awe expression, pitch 3)
Motion 6: 6=50:0 (blessed - peaceful, gentle smile)

Total: ~250 frames = ~10 seconds at 24 FPS
```

## Resources & Links

**Official Resources:**
- [ComfyUI Advanced Live Portrait GitHub](https://github.com/PowerHouseMan/ComfyUI-AdvancedLivePortrait)
- [LivePortrait Main Project](https://github.com/KwaiVGI/LivePortrait)
- [Sample Driving Videos](https://github.com/kijai/ComfyUI-LivePortraitKJ) - Check sample folder

**Ganesh Purana Study Resources:**
- Study traditional stories to understand character emotions
- Reference classical art for authentic expressions
- Consider ritual gestures and mudras in animations

**Community Support:**
- Join Discord communities for workflow sharing
- Share your Ganesh Purana animations
- Get feedback and troubleshooting help

## Conclusion

Live Portrait in ComfyUI offers incredible possibilities for animating traditional artwork and bringing sacred stories to life. Whether creating simple blessing animations or complex narrative sequences from the Ganesh Purana, these tools allow you to preserve and share cultural stories in dynamic new ways.

**Remember:**
- Start simple, build complexity gradually
- Real video produces most natural results
- Experiment with different settings
- Respect the source material's cultural significance
- Share your creations with proper context

**Next Steps:**
1. Install Live Portrait nodes
2. Gather Ganesha portraits (copyright-free or your own)
3. Plan your story sequence
4. Create your first simple animation
5. Gradually increase complexity
6. Share with your community

May Lord Ganesha bless your creative endeavors! 🙏

---

*Tutorial created for educational and devotional purposes. Please ensure proper respect and context when animating sacred imagery.*