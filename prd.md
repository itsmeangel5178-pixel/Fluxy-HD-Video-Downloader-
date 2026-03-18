# Fluxy - HD Video Downloader Requirements Document

## 1. Application Overview

### 1.1 Application Name
Fluxy - HD Video Downloader

### 1.2 Application Description
A high-performance universal media utility designed to provide a seamless, Zero-Loss video acquisition experience. Fluxy stands out as a lightweight, clutter-free alternative to generic downloaders, focusing on extreme speed and maximum resolution retention with a premium user interface. Built with Vite, React, and TypeScript, using Supabase for backend services. Supports multiple platforms including YouTube, TikTok, Instagram, Facebook, Snapchat, Twitter (X), Pinterest, and more.

## 2. Core Features

### 2.1 Unified Interface & Experience
- Create a main dashboard with clearly separated Video and Audio tabs
- Create a main screen for quick Paste → Analyze → Download tasks
- Create a dedicated Batch Workspace for playlists and multiple URLs
- Create a dedicated /trimmer page for Custom Segment Downloader (Video Trimmer)
- Implement asynchronous extraction engine to ensure UI remains smooth while fetching data
- Build streamlined user journey with responsive state transitions
- Ensure bulk/playlist downloader works without errors

### 2.2 Universal Quality Support & Muxing
- Support all available resolutions from 120p to 4K
- Create dynamic selection menu that appears after link analysis
- Display available file sizes and formats (MP4/MKV/MP3/M4A)
- Ensure architecture handles stream manifests efficiently for superior audio-video sync
- For 1080p and higher resolutions, ensure audio and video are correctly muxed (combined) into one playable file
- Fix universal quality settings to handle all resolution ranges properly

### 2.3 Separate Audio & Video Options
- Provide distinct choices for audio-only downloads (MP3/M4A)
- Provide separate button or section for audio extraction
- Ensure audio and video options are not bundled in a confusing way
- Audio-only must be a separate, easy-to-find option, not mixed with video settings
- Clearly separate Video and Audio tabs on the main dashboard

### 2.4 Batch Logic & Functionality
- Create system that parses entire playlists
- Present list where users can select/deselect videos
- Provide Apply quality setting to all option
- Provide Set individual quality option for batch downloads
- Support full video downloads for all items in the batch (not just audio)
- Fetch video streams for the entire batch with proper quality selection

### 2.5 Smart Trimmer with Live Preview & Audio
- Finalize the /trimmer page with working live preview
- When user pastes a long video link, display Trim & Download interface
- Implement draggable slider or time-input fields for selecting specific start and end time
- When user drags the slider to select a video segment, display Live Preview of the frames with audio playback
- Enable real-time audio playback during segment selection
- Allow users to specify time range (e.g., from 02:30 to 05:00)
- Implement smart segment cutting functionality
- Download and cut only the selected segment in user's chosen quality (120p to 4K)
- Output must be a clean cut of the specific part in the selected quality

### 2.6 Universal Media Recognition (Stories & Profiles)
- Identify and fetch Facebook/Instagram Stories, even if they are temporary
- Profile Picture Downloader: If a profile link is pasted, show the DP
- Security Bypass: Even if the profile has a Guard or Shield on it, fetch the direct CDN link to download the full-size image
- Display exact Title and Thumbnail of the source (e.g., Facebook Story by UserX)

### 2.7 Private Content Access Solution
- Implement solution to bypass privacy restrictions
- Use method (like session handling or headless scraping) that allows downloading any media as long as the original link is available
- Enable downloads regardless of creator's privacy changes after link is obtained
- Handle scenarios where videos (TikTok, Instagram, YouTube) are made Private after link is shared
- Ensure stable downloading from all supported platforms including private content

### 2.8 All-Platform Integration
- Ensure stable downloading from YouTube, TikTok, Instagram, Facebook, Snapchat, Twitter (X)
- Support EVERY major platform including Pinterest and others
- Display correct metadata (Thumbnail/Title) for each specific platform
- Ensure platform-specific data extraction accuracy
- UI must show the exact Title and Thumbnail of the source
- Support stories and private content access across all platforms

### 2.9 Metadata Management
- Ensure all downloaded files include correct metadata
- Include title in file metadata
- Include thumbnail in file metadata
- Preserve original source information
- Maintain metadata accuracy across all supported platforms

### 2.10 Design & User Experience
- Implement modern, dark-themed UI in React
- Create clear progress indicators
- Focus on Premium Feel with smooth state transitions for loading and processing
- Ensure lightweight and clutter-free interface
- Clean up the main dashboard for better user experience
- Clearly separate Video and Audio tabs

### 2.11 Google AdMob Integration
- Initialize Mobile Ads SDK using App ID: ca-app-pub-3710354145877304~7775798916
- Implement Top Banner Ad (Small Strip) with Ad Unit ID: ca-app-pub-3710354145877304/9504514257
  - Place at the very top of the main screen
  - Ensure it doesn't overlap with any buttons
- Implement Bottom Banner Ad (Small Strip) with Ad Unit ID: ca-app-pub-3710354145877304/5669211022
  - Place at the bottom of the screen (above the navigation bar if any)
- Use Adaptive Banners to fit the screen width perfectly
- Ensure ads load in empty spaces to keep the UI clean and maintain smooth user experience

## 3. Technical Architecture

### 3.1 Technology Stack
- Frontend: Vite, React, TypeScript
- Backend: Supabase

### 3.2 Performance Requirements
- Asynchronous processing for high-bitrate (HD/4K) manifests
- Efficient stream manifest handling
- Responsive UI during data fetching operations
- Fast and accurate link analysis across all supported platforms
- Real-time video frame preview and audio playback capability for trimmer
- Proper audio-video muxing for 1080p and higher resolutions

### 3.3 Output Specifications
- Supported video formats: MP4, MKV
- Supported audio formats: MP3, M4A
- Supported resolutions: 120p to 4K (all available qualities)
- Zero-Loss quality retention focus
- Audio-video muxing for 1080p and higher resolutions
- Clean segment cuts with selected quality preservation
- Complete metadata inclusion in all downloaded files