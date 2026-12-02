# PROJECT-LEONIDA-TEST
A git for my personal LEONIDA project. 
(will contain its personal Mod manager aswell as a custom script hook and OpenVI (openiv for GTA6) This will NOT come out and is being developed solely by me to prep my mod manager for a future pc release 

static recompilation: the Xbox Series executable is loaded, its machine code is analyzed, and equivalent C/C++ source is generated. This source is then rebuilt against Windows‑compatible libraries, replacing Xbox‑only system calls with “shims” that do the same work on PC 

.

Because the Xbox Series X/S CPU uses the same x86‑64 instruction set as a PC, the project doesn’t need to emulate the CPU. Instead, it focuses on:

Rebuilding the console’s system DLLs (e.g., xmem.dll, d3d12_xs.dll) as Windows equivalents 

.

Translating GPU shaders from RDNA2 to Vulkan SPIR‑V 

.

Exporting game assets (models, textures, audio) into a format the new runtime can use 

.

The Build Pipeline
According to the project’s technical guides 

, the work is split into three main jobs:

Custom Loader & System Shims
A loader reads the Xbox build and replaces console system calls with Windows‑compatible shims. This covers the Game Development Kit (GDK) surface, memory management, and DirectX 12 calls.

Shader Translation
All 26,503 precompiled RDNA2 shaders in the Xbox build are disassembled (via LLVM’s AMDGPU backend) and re‑compiled into Vulkan SPIR‑V. This is one of the hardest parts of a console‑to‑PC port 
.

Asset Export
Game data (models, textures, audio) is extracted from the Xbox package into a format the new runtime can consume. Some formats (e.g., BCPack‑compressed textures) are not yet supported 
