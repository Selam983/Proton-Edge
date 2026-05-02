Proton-Edge

Proton-Edge is a specialized repack of GE-Proton designed specifically for users who prioritize frame pacing, reduced input lag, and system-level performance. Unlike a standard build, this project integrates multiple DXVK variants and latency reduction tools into a single, pre-configured package.
Key Additions

This repack is built on GE-Proton-10-34 and includes the following components:

    Integrated DXVK Variants: Includes presets for D7VK, DXVK Sarek, DXVK GPLAsync, and DXVK Low Latency, alongside the default DXVK libraries.

    Latencyflex 1.1: Included by default to help bridge the gap in input responsiveness.

    Optimized Defaults: Pre-configured environment variables to reduce overhead and improve shader compilation.

Environment Variables and Commands

You can customize the behavior of Proton-Edge by adding the following commands to your Steam Launch Options:

Manual Toggles

    LFX=1 - Enables Latencyflex.

    DXVK_NVAPI=1 - Enables NVIDIA-specific technologies (DLSS, etc.) for NVIDIA hardware.

    FSR=1 - Enables AMD’s software-based Upscaling (Default value is 2).

    FSR_STRENGTH=0-5 - Controls the sharpness of the FSR output.

Internal Optimizations (Enabled by Default)
These settings are baked into the repack to ensure maximum performance out of the box:

    Sync & Async: PROTON_USE_NTSYNC=1 for modern kernel synchronization and DXVK_ASYNC=1 to minimize shader stutter.

    Graphics Pipeline: RADV_PERFTEST=gpl is enabled for faster shader processing on compatible hardware.

    Logging & Debugging: All non-essential logs (VKD3D, WINE_MONO, GST_DEBUG) are set to none or disabled to reduce CPU cycles spent on background tasks.

    Monitoring: DXVK_HUD is set to show version and FPS. To hide this, use DXVK_HUD=0.

Installation

    Download the latest release.

    Extract the folder into your compatibility tools directory:
    ~/.steam/root/compatibilitytools.d/

    Restart Steam and select Proton-Edge from the Compatibility tab in your game settings.

Project Goal

The focus of Proton-Edge is to eliminate the manual setup usually required to get a "competitive" Linux gaming environment. By bundling GPLAsync and Latencyflex with a stripped-down logging configuration, it provides a "set and forget" solution for high-refresh-rate gaming.
