# ComfyUI Setup Guide: Complete Beginner's Tutorial

## Introduction

Welcome to this comprehensive guide on Stable Diffusion AI using the ComfyUI interface. This tutorial takes a graphic designer's perspective to help anyone understand and use ComfyUI, progressing from beginner to advanced levels.

By the end of this guide, you'll be able to generate your first image for free using your own computer.

---

## What is ComfyUI?

ComfyUI is a user interface framework that lets you create and manage workflows by visually connecting different tasks, much like building with Lego blocks. Each block (called a **node**) represents a specific function, and by connecting them, you can easily construct complex processes.

### Available Interfaces for Stable Diffusion

When working with Stable Diffusion, you can choose from multiple interfaces:
- Automatic 1111
- Forge UI
- Invoke
- **ComfyUI** (our focus)

---

## Advantages of ComfyUI

- **Flexibility**: Create workflows quickly without being limited by preset options
- **Transparency**: Each node shows a specific function, making it easy to see the entire process
- **Collaboration**: Easily share your workflows and use ones made by others
- **No Coding Required**: Just drag and drop nodes to create and customize workflows
- **Speed**: Once set up, it's fast and efficient

## Downsides of ComfyUI

- **Inconsistent Organization**: Node layouts can vary between workflows, which can be confusing
- **Overwhelming for Beginners**: The detailed view might overwhelm average users who prefer simplicity
- **Learning Curve**: There's a learning curve to effectively use nodes and build workflows
- **Performance Impact**: Complex workflows can slow down your computer if it doesn't meet system requirements

Despite these downsides, ComfyUI remains a strong and versatile tool for users who need detailed control over their workflows.

---

## System Requirements

### Recommended Specifications

- **Operating System**: Recent version of Windows (or Mac/Linux - see GitHub for specific instructions)
- **Graphics Card**: NVIDIA RTX series (preferred for speed)
- **VRAM**: At least 8GB or more
- **RAM**: 16GB minimum for a smoother workflow
- **Storage**: Sufficient space for models (6GB+ per model)

### Minimum Specifications

- A 6GB VRAM video card will work but generate images slowly
- Any recent NVIDIA card, though RTX series is preferred

---

## Installation Guide

### Step 1: Visit the ComfyUI GitHub Page

Navigate to the ComfyUI GitHub repository where you'll find:
- Feature section with capabilities (Stable Diffusion, video, audio)
- List of available shortcuts
- Installation instructions for different operating systems

### Step 2: Download ComfyUI

For Windows with NVIDIA GPU:

1. Click on the **direct download link** for the portable version
2. Choose a folder to store it (e.g., `D:\ComfyUI`)
3. Extract the 7z archive using 7-Zip or WinRAR

### Step 3: Extract and Navigate

1. Navigate into the extracted folder (you'll see it's marked as "portable")
2. Inside you'll find several `.bat` files and a README file
3. Read the README file for important information about:
   - Which `.bat` file to run
   - Where to place models
   - Other relevant details

### Step 4: Launch ComfyUI

1. Double-click on `Run_Nvidia_GPU.bat`
2. A command window will open showing details about your graphics card (VRAM and RAM)
3. A browser window will automatically open displaying the ComfyUI interface

---

## Interface Navigation

### Basic Controls

- **Zoom**: Mouse wheel or `Alt +` / `Alt -`
- **Pan Canvas**: Click and drag, or hold `Spacebar` and move cursor
- **Move Nodes**: Click and drag individual nodes
- **Queue Prompt**: Click the "Q Prompt" button to generate an image

### Understanding Nodes

**Nodes** are the rectangular windows in ComfyUI. They work together in a step-by-step process:
- Load models
- Input text
- Create images
- Save your work

The **lines between nodes** show how information flows between them, connecting each part of your workflow.

---

## Downloading Models

Before you can generate images, you need to download Stable Diffusion models.

### Step 1: Visit CivitAI

Go to the CivitAI website and click on the **Models** tab.

### Step 2: Find Models

**Sorting Tips**:
- Sort by highest rating or most downloads
- Use filters to select specific time periods (week/month)
- Select **Safe Tensor** format (safer than CKPT format)

**Popular Model Types**:
- **v1.5**: Older standard, works on lower-end hardware
- **SDXL**: Higher quality, requires more powerful hardware
- **SD3**: Latest version

### Step 3: Download Juggernaut Models

#### For SDXL (Recommended):
1. Search for "Juggernaut"
2. Select the **XL version**
3. Choose **Version X** for better quality
4. Click the download button (arrow icon)
5. File size: ~6GB

#### For v1.5 (Lower-end Hardware):
1. Search for "Juggernaut v1.5"
2. Select the **Reborn** version (latest)
3. Check the **base model label** to confirm it's v1.5
4. Click download

### Step 4: Place Models in Correct Folder

Navigate to: `ComfyUI\models\checkpoints\`

Place all downloaded models in this folder.

---

## Understanding Base Models

**Important**: Always check the base model type before downloading!

- **v1.5 models** were trained on 512x512 pixel images
- **SDXL models** work with 1024x1024 pixel images
- Control Net and extensions must match your base model type
- Generally, newer versions = better quality

---

## Loading Your First Model

### Step 1: Refresh ComfyUI

If ComfyUI was open when you downloaded models:
1. Click the **Refresh** button
2. Your models should now appear in the list

### Step 2: Load a Model

1. Find the **Load Checkpoint** node
2. Click on the dropdown list
3. Select your downloaded model (e.g., Juggernaut XL or Reborn)
4. Resize the node from the bottom-right corner to see the full name

### Step 3: Generate Your First Image

1. Click **Q Prompt**
2. Watch the nodes turn green as they process
3. If any node turns red, there's an error to address
4. Check the command window for generation time

---

## Configuring Model Settings

Each model performs best with specific settings. Here's how to find and apply them:

### Finding Recommended Settings

1. Go to the model page on CivitAI
2. Scroll down and click **Show More**
3. Look for:
   - Image width and height
   - Number of steps
   - CFG scale
   - Sampler type
   - Scheduler type

### Example: Juggernaut v1.5 Reborn Settings

**Image Size**:
- Width: 512-768 pixels
- Height: 512-768 pixels
- Example portrait: 512 x 768

**Generation Settings**:
- Sampler: DPM++ 2M Karras
- Steps: 35
- CFG: 7

### Applying Settings in ComfyUI

#### Empty Latent Image Node:
- Set width and height values

#### KSampler Node:
- Change sampler to "DPM++ 2M"
- Set scheduler to "Karras"
- Set steps to 35
- Set CFG to 7

### Example: Juggernaut SDXL Settings

**Image Size**:
- Width: ~1024 pixels
- Height: ~1024 pixels

**Generation Settings**:
- Similar sampler, steps, and CFG as v1.5
- Higher resolution = longer generation time but better quality

---

## Understanding the Workflow

Here's what each node does in the default workflow:

1. **Load Checkpoint**: Loads your selected model
2. **CLIP Text Encode (Positive)**: Describes what you want (e.g., "glass bottle")
3. **CLIP Text Encode (Negative)**: Words to avoid (e.g., "watermark")
4. **KSampler**: Adjusts parameters (seed, steps, CFG) to generate a latent image
5. **VAE Decode**: Decodes the latent image into a viewable image
6. **Save Image**: Saves the final generated image

---

## Working with Prompts

### Copying Prompts from Examples

1. On the model page, find example images
2. Click the **i** button on an image
3. View the prompts and settings used
4. Copy the positive prompt and paste it into your workflow
5. Copy the negative prompt as well
6. Keep the seed random or use the specific seed

---

## Saving and Loading Workflows

### Saving a Workflow

1. Click **Save**
2. Create a "Workflows" folder on your drive for organization
3. Give it a descriptive name (e.g., "Juggernaut_v15_Portrait" or "SDXL_Landscape")
4. All settings are saved with the workflow

### Loading a Workflow

1. Click **Load**
2. Select your saved workflow file
3. All nodes and settings will be restored

### Clearing the Canvas

Click the **Clear** button to start fresh.

---

## Finding Generated Images

Your images are saved in: `ComfyUI\output\`

### Embedded Workflow Information

Images generated by ComfyUI embed the workflow information. This means:
- You can drag an image back into ComfyUI
- The workflow will automatically load
- All prompts and settings are preserved

---

## Installing ComfyUI Manager

The ComfyUI Manager is essential for managing custom nodes and updates.

### Installation Steps

1. Visit the ComfyUI Manager GitHub page
2. Navigate to `ComfyUI\custom_nodes\`
3. Type `cmd` in the address bar and press Enter
4. Copy the installation command from GitHub (Step 2)
5. Paste it into the command window and press Enter
6. Wait for the process to finish
7. Close the command window
8. Restart ComfyUI

### First Launch with Manager

On first launch, the manager will:
- Install necessary dependencies
- Set up initial components
- Add a **Manager** button in the bottom-right corner

### Manager Features

Click the **Manager** button to access:
- **Update ComfyUI**: Keep ComfyUI up to date
- **Update All**: Update all components
- **Restart**: Restart ComfyUI without closing the command window
- **Install Missing Nodes**: Automatically install nodes required by imported workflows

---

## Creating a Desktop Shortcut

For easier access:

1. Navigate to the ComfyUI folder
2. Right-click on `Run_Nvidia_GPU.bat`
3. Select **Send to** → **Desktop (create shortcut)**
4. Rename the shortcut to "ComfyUI"
5. Right-click → **Properties** → **Change Icon**
6. Select an icon and click Apply

Optional: Delete the original 7z archive to save space.

---

## Tips and Best Practices

### Testing Your Setup

1. Load a model
2. Try the portrait orientation (512 x 768 for v1.5)
3. Test different samplers and schedulers
4. Generate multiple images to see consistency
5. Test both v1.5 and SDXL models

### Troubleshooting

**Error: "Value is not in list"**
- The checkpoint wasn't found
- Check if the model is in the correct folder
- Click Refresh to reload the model list

**Red outline on nodes**
- There's an error in that specific node
- Read the error message
- Check if all required files are in place

**Slow generation**
- Your hardware may not meet recommendations
- Try v1.5 models instead of SDXL
- Reduce image resolution
- Close other applications

### Optimization Tips

- Use v1.5 models on lower-end hardware
- SDXL requires more powerful GPUs
- Keep image sizes within recommended ranges
- Don't exceed 768px on v1.5 models (may cause distortions)
- Organize your workflows in folders
- Name your workflows descriptively

---

## What's Next?

In the next episode, we'll cover:
- Building a workflow from scratch
- Understanding each node type in detail
- How to add, move, and connect nodes
- Creating custom workflows for specific needs
- Installing and using custom nodes
- Advanced workflow techniques

---

## Quick Reference
### Online Comfyui Server
* [comfyui.run](https://comfyai.run/workflow/4301d128-ab32-48a2-9e93-c878a2506d11)

### File Locations

- **ComfyUI Installation**: Your chosen folder (e.g., `D:\ComfyUI`)
- **Models**: `ComfyUI\models\checkpoints\`
- **Generated Images**: `ComfyUI\output\`
- **Custom Nodes**: `ComfyUI\custom_nodes\`
- **Workflows**: Create your own folder for organization

### Keyboard Shortcuts

- `Alt +` or `Alt -`: Zoom in/out
- `Spacebar + drag`: Pan canvas
- `Mouse wheel`: Zoom

### Common Settings

**v1.5 Models**:
- Resolution: 512-768px
- Steps: 30-40
- CFG: 7-8
- Sampler: DPM++ 2M Karras

**SDXL Models**:
- Resolution: 1024px
- Steps: 30-40
- CFG: 7-8
- Sampler: DPM++ 2M Karras

---

## Resources

- **ComfyUI GitHub**: Installation instructions and documentation
- **CivitAI**: Model repository
- **ComfyUI Manager GitHub**: Manager installation and features

---

## Conclusion

You now have a working ComfyUI installation with:
- ✅ ComfyUI installed and running
- ✅ Models downloaded and loaded
- ✅ Manager installed for easier workflow management
- ✅ Understanding of basic navigation
- ✅ Ability to generate your first images

Happy creating! If you found this guide helpful, please consider giving it a star on GitHub.

---

*Last Updated: 2025*