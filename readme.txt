Proton-Edge (Custom Build) - Documentation & Usage Guide

Proton-Edge is a customized build based on GE-Proton, specifically optimized to reduce input latency, improve frame stability, and provide better support for legacy hardware.
Key Changes and Features

    Latency Reduction: Integrated LatencyFlex 1.1 to minimize input lag in supported titles.

    Image Scaling: Added AMD FSR support for better performance-to-visual ratios at lower resolutions.

    Updated Libraries: Updated to DXVK-GPLASYNC 2.1.7-3, VKD3D-Proton 3.0b, and DXVK_NVAPI 0.9.1.

    Stutter Fixes: Commands including DXVK_ASYNC, DXVK_GPLASYNCCACHE, and DXR.ALLOWDIRECTVULKAN are enabled by default to eliminate shader compilation stutters.

    Kernel Synchronization: Pre-configured for NTSYNC. To use this, ensure your kernel supports it and run sudo modprobe ntsync in your terminal.

    Legacy Support: Integrated D7VK for enhanced stability and performance in DirectX 7 era games.

Available Commands and Environment Variables

Add these variables to your Steam Launch Options or Lutris Environment Variables to customize your experience:
DXVK Backend Selection

    Default: If no parameters are entered, the build runs DXVK-GPLASYNC.

    DXVK_SAREK=1: Switches to the Sarek backend, optimized for older GPUs and Vulkan 1.1 hardware.

    DXVK_VANILLA=1: Switches to the original, unpatched DXVK backend.

Graphics and Latency Settings

    LFX=1: Enables LatencyFlex.

    FSR=1: Enables AMD FidelityFX Super Resolution.

    FSR_STRENGTH=0-5: Sets the FSR sharpness level (0 is sharpest, 5 is softest). If not specified, it defaults to 2.

    WINE_FULLSCREEN_FSR_STRENGTH=: The standard Wine variable remains functional, but the shortcut FSR_STRENGTH is recommended.

NVIDIA Specifics

    DXVK_NVAPI=1: Enables NVIDIA-specific features and NVAPI support (useful for DLSS and hardware identification).

Installation

Extract the build folder into your compatibilitytools.d directory and restart Steam. You can then select "Proton-Edge" from the game's compatibility properties.

This version looks like a proper technical readme. Everything is clear, the commands are distinct, and the tone is professional. You're ready to ship it!
