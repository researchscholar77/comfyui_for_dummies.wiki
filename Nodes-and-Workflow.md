== 🎨 ComfyUI Tutorial Series: Ep02 - Nodes and Workflow Basics ==
{{Infobox video
| title = ComfyUI Tutorial Series: Ep02 - Nodes and Workflow Basics
| channel = pixaroma
| length = ~23 minutes
| topic = Stable Diffusion, Node-based workflow
| url = http://www.youtube.com/watch?v=JE5eykLuTXI
}}
This article summarizes Episode 2 of the ComfyUI tutorial series, focusing on the fundamental concepts of nodes, links, and building a basic Text-to-Image workflow from scratch.

---

== Core Workflow Concepts: The Cake Analogy ==

The video uses a custom cake analogy to explain the purpose of the core nodes in a typical text-to-image workflow:

{| class="wikitable"
! Node
! Purpose (Baking Analogy)
! Function
|-
| <code>Load Checkpoint</code>
| Choosing a skilled Baker (Model)
| Loads the pre-trained Stable Diffusion model (e.g., Juggernaut).
|-
| <code>CLIP Text Encode Prompt</code>
| Detailed instructions (What to include/avoid)
| Converts text prompts into '''conditioning''' (numerical data) the model can process.
|-
| <code>Empty Latent Image</code>
| Deciding the size of the cake
| Creates a blank canvas/placeholder in the **latent space** with specified dimensions.
|-
| <code>KSampler</code>
| Mixing ingredients and baking the cake
| The core process that applies random noise and gradually refines it into a clear image using parameters like steps and CFG.
|-
| <code>VAE Decode</code>
| Decorating and preparing the cake
| Decompresses the data from the latent space back into a visible, pixel-based image.
|-
| <code>Save Image</code>
| Taking the cake home to display
| Saves the final generated image to the output folder.
|}

---

== Interface and Node Management ==

=== Core Interface Buttons ===
* '''Q Prompt:''' Adds the current workflow to the queue for image generation.
* '''Save / Load:''' Saves or loads the entire current node arrangement as a JSON file.
* '''Clear:''' Removes all nodes and resets the canvas to an empty state.
* '''Manager:''' Opens the ComfyUI Manager (if installed) for updates and custom node management.

=== Node Manipulation and Shortcuts ===
| Shortcut / Action | Function
| :--- | :---
| Double-Click on canvas | Opens search menu to add a new node.
| <code>ALT</code> + Click & Drag | Creates a copy of the selected node. (<code>CTRL</code>+<code>C</code> / <code>CTRL</code>+<code>V</code> also works)
| Select node and press <code>Delete</code> | Removes the selected node.
| Click small circle next to title | '''Collapses''' the node to a smaller, compact form.
| Hold <code>SHIFT</code> and Click | Selects multiple nodes individually.
| Right-Click -> Add Group | Creates a movable, resizable box to organize and group multiple nodes together.

=== Node Structure (Inputs, Outputs, Links) ===
Nodes are connected by '''links''' (or "cables") which transfer data.

* '''Inputs & Outputs:''' Connection points on the left (Inputs) and right (Outputs) must match by **name and color** to establish a link (e.g., purple <code>model</code> output connects to purple <code>model</code> input).
* '''Creating Links:''' Drag from an output and release it on the canvas; a suggestion menu will appear with nodes that can accept that data type.
* '''Reroute Node:''' This node acts as a "cable organizer" to help manage and visually straighten tangled links in complex workflows [00:20:18].
* '''Link Render Mode:''' In the settings, you can change the default "spline" (curved) links to "straight" links for a cleaner look.

---

== Building the Text-to-Image Workflow from Scratch ==

The steps below detail how to construct the basic Text-to-Image workflow:

1.  '''Load the Model:''' Add the <code>Load Checkpoint</code> node. This provides three essential outputs: '''model''' (purple), '''clip''' (yellow), and '''vae''' (pink).
2.  '''Add the Sampler:''' Add the <code>KSampler</code> node. Connect the purple '''model''' output to the <code>KSampler</code>'s '''model''' input.
3.  '''Define Prompts:'''
    * Add two <code>CLIP Text Encode Prompt</code> nodes (Positive and Negative).
    * Connect the yellow '''clip''' output from <code>Load Checkpoint</code> to the '''clip''' input on '''both''' prompt nodes.
    * Connect the output of each prompt node to the respective '''positive''' and '''negative''' conditioning inputs on the <code>KSampler</code>.
4.  '''Set Size:''' Add the <code>Empty Latent Image</code> node. Set the desired width and height (e.g., 1024x1024 for SDXL). Connect its output to the '''latent_image''' input on the <code>KSampler</code>.
5.  '''Decode the Image:''' Add the <code>VAE Decode</code> node.
    * Connect the '''latent''' output from the <code>KSampler</code> to the '''latent''' input on <code>VAE Decode</code>.
    * Connect the pink '''vae''' output from <code>Load Checkpoint</code> to the '''vae''' input on <code>VAE Decode</code>. (This VAE connection is necessary to transform data from the latent space back to pixels).
6.  '''Save the Result:''' Connect the final '''image''' output from <code>VAE Decode</code> to the input of a <code>Save Image</code> node.